# MIGRATION FROM CHEF TO ANSIBLE

This repository is a small Chef Solo/local-mode deployment targeting a Fedora-based Vagrant VM. The migration scope is three local cookbooks, their external cookbook dependencies, three nginx virtual hosts, a FastAPI/PostgreSQL service, caching services, host security controls, and the local Vagrant test workflow. The implementation is modest in module count but has meaningful security and idempotency risk because it contains embedded passwords, a Chef encrypted data bag, shell-based configuration changes, generated development certificates, and an application repository pinned only to `main`. A focused team should plan approximately **2–3 weeks** for design, playbook implementation, secret conversion, and functional testing; allow **3–5 weeks** if production-grade certificate issuance, database hardening, CI, cross-OS support, and cutover documentation are included.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **nginx-multisite**:
    - Description: Installs and runs nginx as a multi-site HTTPS web server, creates three virtual hosts from Chef data bags, publishes static site content, and applies host and nginx security configuration.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef cookbook
    - Key Features: `nginx.conf`, security and site templates; `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local` vhosts; generated self-signed certificates; fail2ban; UFW; sysctl settings; root-login and SSH password-authentication restrictions; encrypted nginx site token deployment.

- **cache**:
    - Description: Installs and enables Memcached and Redis, configures a Redis server on port 6379, creates its log directory, and applies a compatibility cleanup to the generated Redis configuration.
    - Path: `cookbooks/cache`
    - Technology: Chef cookbook
    - Key Features: external `memcached` and `redisio` cookbooks; Redis authentication; Fedora `/run/redis` PID path; SELinux-related dependency through `redisio`; custom Ruby-based post-configuration workaround.

- **fastapi-tutorial**:
    - Description: Installs Python and PostgreSQL prerequisites, clones a FastAPI tutorial application, creates a virtual environment, installs application requirements, initializes PostgreSQL, creates the application database/user, writes `.env`, and manages a systemd/Uvicorn service.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef cookbook
    - Key Features: Fedora/RHEL versus non-Fedora package branching; PostgreSQL initialization; application checkout from GitHub at `main`; Python venv; PostgreSQL database and user creation; FastAPI service on port 8000 running as root.

**CRITICAL PATH VERIFICATION:**

All three cookbook paths above were present in the supplied repository tree, and each primary `recipes/default.rb` was reviewed. No Puppet modules, Salt states, or PowerShell modules were identified.

### Infrastructure Files

- `Berksfile`: Chef dependency source and local cookbook declarations. It requests external `nginx ~> 12.0`, `memcached ~> 6.0`, and `redisio ~> 7.2.4`; the commented `ssl_certificate` dependency is not active.
- `Policyfile.rb`: Defines policy `chef-examples`, the three local cookbooks, and the active run list.
- `Policyfile.lock.json`: Resolved local cookbook versions to 1.0.0 and records `memcached 6.1.0`, `redisio 8.0.0`, and `selinux 6.2.4`. It is the most authoritative dependency snapshot, although it does not show the Berksfile's nginx cookbook as part of the policy solution.
- `solo.rb`: Chef Solo/local-mode paths, data bag location, cache location, logging, and the encrypted data bag secret path.
- `solo.json`: Run list plus nginx certificate paths and security defaults. These values should become Ansible group/host variables, with secrets removed from ordinary vars.
- `Vagrantfile`: Provisions Fedora box `jtarpley/fedora42_base` using libvirt, 2 GB RAM, 2 CPUs, private IP `192.168.121.10`, and ports 80/443 forwarded to host ports 8080/8443.
- `vagrant-provision.sh`: Installs build tooling and Chef 18.8.54/Berkshelf, vendors dependencies, and runs Chef local mode as root. It should be replaced by an Ansible provisioner or an explicit `ansible_local`/`ansible` Vagrant configuration.
- `data_bags/nginx_sites/*.json`: Declarative site inventory for three HTTPS sites and their document roots.
- `data_bags/nginx_secrets/site.json`: Chef encrypted data bag item containing the nginx site token.
- `test/fixtures/encrypted_data_bag_secret`: Local key used to decrypt the Chef data bag; it must not be reused as an Ansible secret store without rotation and access review.
- `cookbooks/nginx-multisite/templates/` and `files/`: nginx, security, fail2ban, sysctl, and site configuration sources plus static HTML fixtures. These must be selectively ported to Jinja2/templates and managed files.
- `x2a-rules/a841e603-035a-458c-8960-2d8961ff6135.md`: Present repository documentation/rules artifact; review during implementation for any organizational conversion requirements, but it was not needed to identify the Chef module inventory.

### Target Details

- **Operating System**: Fedora 42 is the explicit migration test target through `jtarpley/fedora42_base`. Cookbook metadata also claims Ubuntu >=18.04 and CentOS >=7, and the FastAPI recipe has a Fedora/RHEL branch, but the nginx security implementation uses UFW and Debian-style conventions alongside Fedora-specific paths. Validate Fedora first, then deliberately decide whether Ubuntu/RHEL support is required.
- **Virtual Machine Technology**: Vagrant using the libvirt provider; 2 vCPUs and 2048 MB memory.
- **Cloud Platform**: Not specified. The repository is local/Vagrant-oriented and contains no AWS, Azure, or GCP configuration.

## Migration Approach

Create an Ansible collection or role layout with separate roles for `nginx_multisite`, `cache`, `fastapi_tutorial`, and `host_security`, plus a top-level site playbook. Convert the data bags into structured YAML inventory/group variables: a list of sites with names, roots, SSL settings, and content sources. Preserve handler-driven service reloads and use native modules (`package`, `service`, `template`, `file`, `ansible.posix.sysctl`, `ansible.posix.firewalld` or a carefully selected UFW module) rather than shell commands wherever possible. Keep the Vagrant workflow as a disposable integration environment while adding Molecule or equivalent converge/verify tests and a CI lint/check stage.

### Key Dependencies to Address

- **memcached 6.1.0 / Chef `memcached ~> 6.0`**: Replace with Ansible package/service tasks and an explicit Memcached configuration; verify Fedora package names, bind address, and firewall exposure.
- **redisio 8.0.0 / Chef `redisio ~> 7.2.4`**: Replace with Redis package/service/configuration tasks. Reproduce port 6379, PID directory, logging, authentication, and SELinux labeling. Resolve the version mismatch between the Berksfile constraint and locked policy before migration.
- **selinux 6.2.4**: Replace implicit cookbook behavior with explicit SELinux policy/state decisions and `ansible.posix.seboolean`, `sefcontext`, or `restorecon` tasks where required. Test Redis and nginx under enforcing mode.
- **nginx Chef dependency `~> 12.0`**: The Berksfile declares it, but the Policyfile lock does not list it and the reviewed local recipe installs nginx directly. Determine whether any vendored/transitive cookbook behavior was relied upon; otherwise use the Ansible package manager and templates.
- **Fedora packages and services**: Map `dnf`, nginx, fail2ban, PostgreSQL, Redis, Memcached, OpenSSL, and UFW behavior to Fedora 42. UFW may not be the preferred Fedora firewall; consider firewalld and document the intentional choice.
- **FastAPI Git repository and Python requirements**: Replace `git`/`pip` shell execution with `ansible.builtin.git`, `pip`, and a controlled revision. Pin the application revision and ideally dependency hashes before production use.
- **PostgreSQL**: Replace `postgresql-setup --initdb` and SQL shell commands with distribution-aware initialization and `community.postgresql` database/user modules. Ensure idempotency and password handling.
- **Vagrant/libvirt**: Use Ansible provisioner integration or run `ansible-playbook` against the VM over SSH; retain private networking and forwarded ports for verification.

### Security Considerations

- **Hardcoded credentials**: The cache recipe embeds Redis password `redis_secure_password_123`; the FastAPI recipe embeds PostgreSQL password `fastapi_password` in SQL and the application `.env`. Move both to Ansible Vault or an external secret manager, rotate them, and use `no_log` for secret-bearing tasks. Do not copy these values into the new repository.
- **Chef encrypted data bag**: `data_bags/nginx_secrets/site.json` contains an encrypted token and `test/fixtures/encrypted_data_bag_secret` supplies the decryption key. Extract/rotate the token into Ansible Vault or a secret manager; restrict permissions and avoid logging decrypted content.
- **TLS**: The current cookbook generates 365-day RSA 2048 self-signed certificates for development and stores private keys under `/etc/ssl/private`. Replace this with managed production certificates (ACME/internal CA/secret distribution), preserve restrictive key permissions, and explicitly distinguish development certificates from production material.
- **SSH and host firewall**: Root login and password authentication are disabled; SSH, HTTP, and HTTPS are allowed, with default deny. Port 8000 is not opened by the shown firewall tasks, so decide whether FastAPI should remain localhost/internal behind nginx. Use validated `sshd_config` fragments and firewall modules with safe handlers and rollback access.
- **Web and system hardening**: Port the fail2ban jail, nginx security template, and sysctl settings after reviewing their actual contents. Apply syntax checks (`nginx -t`, `sshd -t`) before reloads and test that firewall changes do not disconnect operators.
- **Privilege and file exposure**: FastAPI runs as root and its `.env` is mode 0644. Create a dedicated service account, restrict environment/database credentials, and use a systemd drop-in or unit managed with mode 0644 but secret files restricted to the service account. Review static content and nginx token usage.
- **Supply chain**: The application tracks Git `main`, and pip requirements are sourced from the cloned repository. Pin Git commits and dependency versions, use trusted package indexes, and add integrity/scanning controls.

### Technical Challenges

- **Cross-platform assumptions**: The cookbook advertises Ubuntu/CentOS but explicitly targets Fedora and uses UFW plus Fedora paths. Establish a supported OS matrix; do not claim portability until package names, firewall, service names, SELinux, and PostgreSQL initialization are tested.
- **Chef data bag to Ansible data model**: Three site JSON files are enumerated dynamically by Chef. Convert them to a stable YAML schema and preserve per-site certificate paths, document roots, static content mapping, and reload behavior.
- **Non-idempotent shell workarounds**: Redis config cleanup, PostgreSQL `CREATE ... || true`, UFW commands, and `sed` edits hide failures or configuration drift. Replace them with declarative modules, conditionally guarded commands only where unavoidable, and verification tasks.
- **Certificate lifecycle**: Current certificates are generated only if files do not exist and are not renewed. Design issuance, renewal, ownership, and nginx reload workflows before production cutover.
- **Application service correctness**: The recipe assumes the cloned repository has `requirements.txt` and `app.main:app`, installs dependencies on every run, and runs Uvicorn as root. Validate the application contract, add health checks, and use a least-privilege systemd service.
- **Dependency/version drift**: Berksfile constraints, Policyfile locks, and active recipes are not fully aligned. Freeze the observed source behavior in a baseline test before translating it, then intentionally upgrade dependencies separately.
- **Testing and cutover**: There are no evident automated cookbook tests in the supplied tree. Build a disposable Fedora convergence test covering all three hostnames, HTTPS, PostgreSQL/Redis/Memcached, SSH hardening, firewall state, and service recovery before decommissioning Chef.

### Migration Order

1. **Baseline and infrastructure**: Capture current package/service/configuration behavior in the Vagrant Fedora VM; define Ansible inventory, Vault workflow, linting, and CI. Replace the Chef provisioning entry point only after baseline tests exist.
2. **Host security foundation**: Implement package prerequisites, SELinux decisions, sysctl, SSH hardening, firewall, and fail2ban with access/rollback validation.
3. **cache**: Migrate Memcached and Redis with secret rotation, explicit configuration, SELinux validation, and service checks. This is relatively isolated but security-sensitive.
4. **fastapi-tutorial**: Migrate PostgreSQL, application checkout/venv, database credentials, systemd service, and health checks. Make the service non-root and pin application/dependency revisions.
5. **nginx-multisite**: Port nginx templates, site inventory, static files, token secret, TLS strategy, and handler ordering. Validate all three virtual hosts and proxy/static behavior after backend deployment.
6. **Cutover and cleanup**: Run Chef and Ansible in parallel only in separate test environments, compare rendered configuration and service outcomes, perform a controlled production cutover, then remove Chef/Berkshelf dependencies after rollback criteria are met.

### Assumptions

- The three directories containing `recipes/default.rb` are the complete local cookbook inventory.
- Fedora 42 is the primary target because it is the explicit Vagrant base box; Ubuntu/CentOS metadata support is not assumed to be a production requirement.
- The Policyfile lock is intended to describe the deployed dependency set, despite the Berksfile's separate nginx declaration and redisio constraint discrepancy.
- The three nginx data bags are the complete intended site inventory.
- The site token is required by downstream nginx configuration or consumers even though its use is not visible in the reviewed recipe excerpt; its semantics must be confirmed before redesigning it.
- SSL certificates are development-only self-signed certificates in the current workflow; production certificate ownership and issuance are unspecified.
- The external FastAPI repository is reachable by target hosts and contains the expected `requirements.txt` and `app.main:app`; this must be verified and pinned.
- PostgreSQL is intended to run locally on the same host as FastAPI, Redis, Memcached, and nginx.
- No external database, load balancer, DNS automation, cloud secret manager, monitoring, backup, or CI system is represented in this repository.
- The desired Ansible control model (push-based controller versus `ansible-pull`) and inventory source are not specified.
- Existing credentials should be treated as compromised for migration purposes and rotated rather than decrypted and reused.
- The migration estimate assumes one infrastructure engineer and one application/security reviewer, with access to a disposable Fedora test environment and authority to define secret/certificate policy.
