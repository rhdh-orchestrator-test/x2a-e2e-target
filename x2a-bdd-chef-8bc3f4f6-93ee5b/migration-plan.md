# MIGRATION FROM CHEF TO ANSIBLE

This repository is a small Chef Solo/local-mode deployment with three first-party cookbooks, three external cookbook dependencies, a Fedora 42 Vagrant test environment, and a deliberately security-focused Nginx multi-site configuration. The migration is moderate in implementation risk rather than broad in scope: the inventory is small, but it includes encrypted Chef data bags, generated certificates, firewall/SSH hardening, Redis configuration workarounds, PostgreSQL application provisioning, and a remote Git application source. A realistic estimate is **2–3 weeks for one engineer** (or approximately 8–12 engineer-days), including role conversion, secret redesign, Fedora validation, and functional regression testing. Production hardening and certificate/secret integration may extend this to 3–4 weeks.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **nginx-multisite**:
    - Description: Nginx installation and operation of three SSL-enabled static virtual hosts (`test.cluster.local`, `ci.cluster.local`, and `status.cluster.local`), with per-site document roots and bundled test/status/index content.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef
    - Key Features: Nginx service and configuration templates, HTTP-to-HTTPS redirects, self-signed certificate generation, TLS 1.2/1.3 settings, security headers, gzip, site symlinks, encrypted site token deployment, fail2ban, UFW, sysctl and SSH hardening.
    - Ansible shape: A role with separate tasks for package/service, hardening, certificates, sites, and content; Jinja2 templates; data-driven site variables.

- **cache**:
    - Description: Installs and enables Memcached and Redis, then configures a single Redis listener on port 6379 with password authentication and Fedora-compatible PID/log paths.
    - Path: `cookbooks/cache`
    - Technology: Chef
    - Key Features: External Memcached and Redis cookbook integration, Redis password, `/run/redis` PID directory, Redis log directory, and a post-install configuration cleanup workaround.
    - Ansible shape: A cache role using native package/service/configuration tasks, with Redis authentication stored in Ansible Vault and an explicit replacement for the Chef `ruby_block` workaround.

- **fastapi-tutorial**:
    - Description: Provisions a FastAPI tutorial application from Git, installs Python and PostgreSQL prerequisites, creates a virtual environment, creates a PostgreSQL database/user, and runs Uvicorn as a systemd service on port 8000.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef
    - Key Features: Fedora/RHEL versus Debian package branching, PostgreSQL initialization, Git revision `main`, pip requirements installation, `.env` generation, and root-owned systemd service.
    - Ansible shape: An application role with package/database/service handlers, a virtualenv task, a templated systemd unit and secret-backed application environment.

**CRITICAL PATH VERIFICATION:**
All module paths above were present in the supplied repository tree and their primary Chef entrypoints were reviewed. No Puppet, Salt, or PowerShell modules were identified.

### Infrastructure Files

- `Berksfile`: Chef Supermarket and local cookbook dependency declarations. Its external constraints include `nginx ~> 12.0`, `memcached ~> 6.0`, and `redisio ~> 7.2.4`; replace with Ansible roles/collections or native modules.
- `Policyfile.rb`: Defines policy `chef-examples`, local cookbook sources, and the active run list.
- `Policyfile.lock.json`: Resolved run list and versions. It records `memcached 6.1.0`, `redisio 8.0.0`, and transitive `selinux 6.2.4`; preserve these as migration input, not as Ansible runtime dependencies.
- `solo.rb`: Chef Solo paths, data-bag location, cache, logging, and the encrypted data-bag secret path. These become Ansible inventory, `group_vars`, role paths, and Vault inputs.
- `solo.json`: Runtime attributes for the run list, SSL paths, and security posture. Convert to inventory/group variables with environment-specific overrides.
- `Vagrantfile`: Fedora 42 base box, hostname, private IP `192.168.121.10`, forwarded ports 8080/8443, 2 GB RAM, 2 CPUs, and libvirt provider. Use it as the initial Ansible integration-test target.
- `vagrant-provision.sh`: Installs Chef 18.8.54/Berkshelf and executes local-mode Chef. Replace with an Ansible provisioner or a shell step that installs a supported `ansible-core` on the controller and invokes the playbook.
- `data_bags/nginx_sites/*.json`: Three site definitions containing IDs, document roots, and SSL enablement. Convert to structured site variables.
- `data_bags/nginx_secrets/site.json`: Chef encrypted data-bag payload for the Nginx site token; do not copy the ciphertext/key workflow directly into Ansible.
- `test/fixtures/encrypted_data_bag_secret`: Chef decryption material. Treat as compromised if it is usable outside isolated testing; rotate the token and replace with Vault or an external secret manager.
- `x2a-rules/8f9d2849-741f-49ec-b8b2-b902d2652053.md`: Migration acceptance requirement for an `ansible/Makefile` with `generate_artifacts` creating `123as.txt`, `c.txt`, and `b.txt`, and `push_artifacts` uploading `c.txt` with `curl` to the configured artifact URL. This is a migration deliverable, not a service cookbook.

### Target Details

- **Operating System**: Fedora 42 is explicitly used by Vagrant. The cookbooks also claim Ubuntu >=18.04 and CentOS >=7 support, but the actual tested path is Fedora/RHEL-family. Validate Fedora 42 first and decide whether RHEL 9 compatibility is a supported target; do not assume Debian UFW semantics are portable.
- **Virtual Machine Technology**: libvirt via Vagrant, with rsync of the repository into `/chef-repo`; 2 CPUs and 2 GB memory.
- **Cloud Platform**: Not specified. No AWS, Azure, or GCP configuration is present.

## Migration Approach

### Key Dependencies to Address

- **Nginx**: Replace the Chef `nginx` cookbook dependency with Ansible package/service tasks and managed Jinja2 templates. Verify Fedora include paths and systemd behavior.
- **Memcached 6.1.0**: Replace the `memcached` cookbook with the `ansible.builtin.package` and `service` modules plus explicit configuration variables and firewall policy.
- **Redisio 8.0.0 / requested ~> 7.2.4**: Resolve the source/lock mismatch before migration. Prefer the Fedora Redis package and a role-managed config, or pin a tested Ansible collection/role. Reproduce password, PID, service enablement, and the intentional config-line cleanup without shell-heavy non-idempotent edits.
- **selinux 6.2.4**: The lock file shows this as a Redisio transitive dependency. Use `ansible.posix.selinux` and `semanage`/file-context tasks where required, and test labels for Redis, Nginx, and certificates.
- **PostgreSQL**: Use `community.postgresql` for database/user/grants, plus Fedora package initialization and service tasks. Install the collection and its Python driver on the managed host/controller as appropriate.
- **Python/FastAPI**: Use `ansible.builtin.git`, package, `pip`/virtualenv, template, and systemd tasks. Pin the application Git revision and preferably lock application dependencies rather than following `main`.
- **OpenSSL/certificates**: Use `community.crypto` for development self-signed certificates, while production should consume an ACME/private CA or enterprise certificate service.
- **fail2ban and firewall**: Use native packages/services and `community.general`/`ansible.posix` firewall modules where supported. UFW is not a natural Fedora default; prefer firewalld on Fedora/RHEL or explicitly install and test UFW.
- **Artifact workflow**: Implement the required Makefile targets with a configurable, allowlisted HTTPS submission URL and fail-closed curl behavior. Do not embed credentials in the Makefile.

### Security Considerations

- **Secrets**: `nginx_secrets/site.json` contains an encrypted token, and `solo.rb` identifies a local decryption secret. Migrate the plaintext result only through `ansible-vault`, HashiCorp Vault, or a cloud secret manager; keep Vault passwords out of Git and CI logs. Rotate the site token and any credentials exposed in repository history.
- **Hardcoded credentials**: The cache cookbook hardcodes `redis_secure_password_123`; the FastAPI cookbook hardcodes PostgreSQL password `fastapi_password` in SQL and `.env`. These must be replaced with generated/externally supplied secrets, restrictive file modes, and ideally peer/TLS/database network controls.
- **Certificate handling**: Three self-signed 365-day RSA certificates are generated under `/etc/ssl/certs`, with private keys under `/etc/ssl/private`. Preserve root ownership and restricted group access, but use real managed certificates for non-development environments and define renewal/expiry monitoring.
- **Network and host hardening**: The source enables fail2ban, default-deny UFW, SSH-only access, disables root SSH login and password authentication, applies sysctl settings, and limits Nginx request buffers/timeouts. Validate the equivalent Fedora firewalld rules and ensure the playbook cannot lock out the automation/admin account.
- **Nginx security**: Preserve TLS protocol/cipher policy, HSTS, security headers, hidden metadata paths, request limits, and fail2ban log paths. Review the legacy `X-XSS-Protection`, CSP `unsafe-inline`, and very small 1 KB request limits for application compatibility.
- **Privilege and service identity**: FastAPI currently runs as `root`; create a dedicated unprivileged service account, restrict application and `.env` permissions, and avoid shell commands containing passwords. Confirm Redis, Nginx, and PostgreSQL ownership/SELinux contexts.
- **Supply chain**: The application follows Git `main`, pip installs from its requirements file, and Chef dependencies are resolved from Supermarket. Pin Git commits, package repositories, Python hashes where practical, and approved Ansible collection versions.

### Technical Challenges

- **Chef data bags to Ansible variables/secrets**: Site records and encrypted token data must be separated into ordinary inventory data and secret data. Build a conversion document and test decryption/rotation before deleting Chef artifacts.
- **Fedora versus Debian assumptions**: UFW, `/var/log/auth.log`, service names, package names, Nginx layouts, and PostgreSQL initialization differ. The source already has partial platform branching but its fail2ban configuration uses Debian-style auth logs. Use OS-family variables and Fedora-native validation.
- **Idempotency and shell workarounds**: `ruby_block`, `sed`, inline SQL with `|| true`, certificate shell commands, and unconditional pip installation hide state and errors. Replace with purpose-built modules, handlers, check-mode-safe tasks, and explicit database existence/password management.
- **Nginx template correctness**: The site template dynamically creates two server blocks and symlinks. Validate rendered configuration with `nginx -t`, reload only on change, and test all three hostnames, HTTP redirects, certificates, headers, and static content.
- **Service ordering**: PostgreSQL initialization, Redis service account creation, application deployment, and systemd reloads have implicit Chef ordering. Express dependencies through role task order and handlers, then test clean and repeated runs.
- **Scope ambiguity**: `nginx-multisite` does not proxy FastAPI; the API listens on 8000 while Nginx serves static sites. Confirm whether the desired target is independent services or whether a future reverse-proxy integration is expected.
- **Artifact acceptance requirement**: The `x2a-rules` requirement introduces a custom Makefile/artifact path not represented in the Chef run list. Define the submission URL, authentication, retention, and CI test contract before implementing `push_artifacts`.

### Migration Order

1. **Foundation and test harness**: Create Ansible inventory for Fedora 42/libvirt, common variables, linting, check-mode CI, Vault workflow, and the required `ansible/Makefile` artifact targets.
2. **cache**: Migrate Memcached/Redis first as a bounded service role, resolving the Redis version mismatch and secret design.
3. **fastapi-tutorial**: Migrate PostgreSQL, the virtualenv, application checkout, environment file, and unprivileged systemd service; validate database connectivity and port 8000.
4. **nginx-multisite security baseline**: Migrate packages, SSH policy, firewall, fail2ban, sysctl, and SELinux contexts with an out-of-band recovery path.
5. **nginx-multisite sites and certificates**: Convert site data, templates, static files, certificates, and secret token delivery; test all three names and port-forwarded access.
6. **Cutover and decommissioning**: Run repeated idempotency tests, compare rendered configs and service behavior with Chef, perform security review, then retire Chef/Berkshelf/data-bag decryption material.

### Assumptions

- The supplied tree is complete and the three directories with `metadata.rb` and `recipes/default.rb` are the only first-party cookbooks.
- Fedora 42/libvirt is the authoritative development target; Ubuntu/CentOS metadata claims are not proof of current compatibility.
- The three `nginx_sites` records are the complete intended site inventory.
- The self-signed certificates are development-only; production certificate ownership and renewal are not specified.
- No cloud provider, production inventory, DNS automation, load balancer, monitoring, backup, or disaster-recovery configuration is present.
- The encrypted data-bag secret fixture may be test-only, but its exposure and repository history have not been assessed; rotation is assumed necessary.
- PostgreSQL and Redis are intended to run locally on the same VM as FastAPI and Nginx; topology is not otherwise documented.
- The FastAPI repository, its `requirements.txt`, application schema, and expected health checks were not included, so application-level validation remains an external task.
- The `redisio` Berksfile constraint and the locked Redisio 8.0.0 version conflict and require an explicit approved target version.
- The exact artifact submission URL and authentication requirements for `push_artifacts` are unspecified.
- Team ownership, CI platform, deployment environments, rollback strategy, and production change windows are unspecified; assign owners for platform/security, application, and validation work before implementation.
- The migration should preserve behavior initially, but security improvements (secret rotation, non-root FastAPI, pinned dependencies, and production certificates) may intentionally change behavior and require stakeholder approval.
