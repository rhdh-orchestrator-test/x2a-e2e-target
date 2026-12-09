# MIGRATION FROM CHEF TO ANSIBLE

This is a small Chef Solo/local-mode repository with three local cookbooks, a Vagrant/libvirt test environment, three nginx virtual hosts, cache services, and a FastAPI/PostgreSQL application. The migration is moderate rather than large: the cookbook count is low, but nginx templating, encrypted data bags, service ordering, firewall/SSH hardening, and the deliberately imperative Redis/PostgreSQL setup require careful behavioral testing. A reasonable first implementation is approximately 2–4 weeks for one engineer, or 1–2 weeks with parallel application, platform, and security work, followed by a dedicated validation/hardening pass.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **nginx-multisite**:
    - Description: Nginx reverse-proxy/web-server configuration for three SSL-enabled sites (`ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`), including site content, security controls, certificates, and an encrypted site token.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef
    - Key Features: Nginx service and configuration templates, per-site document roots and enabled-site links, development self-signed certificates, Fail2ban, UFW rules, sysctl hardening, root-login/password-auth restrictions, and encrypted data-bag secret deployment.

- **cache**:
    - Description: Host-level caching services using Memcached and Redis, with Redis authentication, logging, service enablement, and a Fedora/RHEL runtime-directory workaround.
    - Path: `cookbooks/cache`
    - Technology: Chef
    - Key Features: Memcached inclusion, RedisIO configuration, Redis password, `/run/redis` PID directory, Redis log directory, and post-generation configuration cleanup for replication-related settings.

- **fastapi-tutorial**:
    - Description: Deployment of a Python FastAPI tutorial application from GitHub with PostgreSQL, a Python virtual environment, dependencies, environment configuration, and a systemd service.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef
    - Key Features: Platform-specific Python/PostgreSQL packages, PostgreSQL initialization on Fedora/RHEL, repository sync at `main`, pip installation from `requirements.txt`, database/user creation, `.env` generation, and Uvicorn service on port 8000.

**CRITICAL PATH VERIFICATION:**
All module paths above were present in the supplied repository tree, and each module's `recipes/default.rb` and metadata was reviewed. External Chef cookbooks are dependencies, not local modules, and are intentionally not listed as inventory entries.

### Infrastructure Files

- `Berksfile`: Chef dependency source and constraints. It references local cookbooks plus `nginx ~> 12.0`, `memcached ~> 6.0`, and `redisio ~> 7.2.4`; the migration should treat the lock file as the historical resolved state and replace cookbook resolution with explicit Ansible collection/package choices.
- `Policyfile.rb`: Defines the `chef-examples` policy and run list for all three local cookbooks.
- `Policyfile.lock.json`: Resolved local cookbook versions and external dependencies, including Memcached 6.1.0, RedisIO 8.0.0, and SELinux 6.2.4. Note that this differs from the Berksfile RedisIO constraint and should be reconciled before baselining behavior.
- `solo.rb`: Chef Solo paths, data-bag location, cache location, logging, and the encrypted data-bag secret path.
- `solo.json`: Run list plus nginx certificate paths and security defaults. These values should become Ansible group/host variables, with secrets moved to Vault.
- `Vagrantfile`: Fedora 42 base box, hostname `chef-nginx`, private address `192.168.121.10`, ports 80/443 forwarded to 8080/8443, 2 GB RAM/2 CPUs, and libvirt provider.
- `vagrant-provision.sh`: Installs build tooling and Chef 18.8.54/Berkshelf, vendors dependencies, then runs Chef local mode. Replace with `ansible-playbook` provisioning or an Ansible-compatible Vagrant provisioner.
- `data_bags/nginx_sites/*.json`: Declarative definitions for the three site names, document roots, and SSL enablement; convert to structured Ansible variables.
- `data_bags/nginx_secrets/site.json`: Encrypted site token data bag; preserve only as migration input and rotate/re-home the secret in Ansible Vault or an external secrets manager.
- `test/fixtures/encrypted_data_bag_secret`: Chef data-bag decryption material. It is sensitive and must not be carried into the target repository or exposed in CI.
- `x2a-rules/0f203970-3015-4f24-8c39-6682e2e8c259.md`: Requires a functional Ansible/Makefile artifact workflow with `generate_artifacts` creating `123as.txt`, `c.txt`, and `b.txt`, and `push_artifacts` uploading `c.txt` with `curl` to a configured submission URL. Implement and secure this as a separate migration deliverable.

### Target Details

- **Operating System**: Fedora 42 is explicitly used by Vagrant. The cookbooks also declare Ubuntu 18.04+ and CentOS 7+ support, but the observed commands and paths are especially Fedora/RHEL-oriented (`dnf`, `postgresql-setup`, `/run/redis`, SELinux dependency). Define supported target platforms explicitly; do not assume old Ubuntu/CentOS compatibility. If production is not Fedora, add platform-specific task vars and tests.
- **Virtual Machine Technology**: libvirt through Vagrant, with rsync synchronization. No production virtualization target is specified.
- **Cloud Platform**: Not specified. No cloud provider integration is present.

## Migration Approach

### Key Dependencies to Address

- **Nginx**: Replace the Chef `nginx` cookbook/package behavior with `ansible.builtin.package`, `template`, `file`, `link`, and `service` tasks; retain the existing nginx templates only after reviewing them for Fedora paths and Ansible variables.
- **Memcached 6.1.0 resolved**: Use distribution packages and an Ansible role/tasks for installation, configuration, and service enablement. Confirm whether the current cookbook applies non-default settings before declaring equivalence.
- **RedisIO 8.0.0 resolved (Berksfile requests `~> 7.2.4`)**: Use a maintained Redis role or explicit package/template/service tasks. Reproduce authentication, `/run/redis`, logging, SELinux labels, and the intentional removal of replication directives without relying on an opaque shell hack.
- **SELinux 6.2.4**: Preserve enforcing-mode compatibility and file-context handling on Fedora/RHEL using `ansible.posix.sefcontext`/`restorecon` where required; validate nginx, Redis, certificates, and data directories.
- **Python 3, pip, venv, Git, PostgreSQL**: Replace package resources and shell commands with platform-aware package tasks, `community.postgresql` for database/user management, and `ansible.builtin.git` plus `pip`/virtualenv tasks.
- **PostgreSQL initialization and schema state**: Replace `postgresql-setup --initdb` with distribution-appropriate initialization or package role behavior, and make database/user creation idempotent rather than using `|| true`.
- **Systemd/Uvicorn**: Use a systemd unit template, `ansible.builtin.systemd`, daemon reload handlers, and explicit ownership/privilege decisions for the application process.
- **Fail2ban and UFW**: Use package/service tasks and dedicated configuration modules/templates. UFW may not be the native firewall tool on Fedora; decide whether to use firewalld/nftables instead and document the compatibility choice.
- **OpenSSL/self-signed certificates**: Use `community.crypto` or controlled OpenSSL commands for development certificates. Production certificates and private keys should come from a certificate authority or secret store, not be generated indiscriminately on hosts.
- **GitHub application source**: The source revision is `main`, which is mutable. Pin a commit or release and define an update policy before production migration.
- **Artifact rule**: Add a root `Makefile` or `ansible/Makefile` with the required targets, and make the upload URL a protected variable rather than a hardcoded credential or endpoint.

### Security Considerations

- **Hardcoded Redis credential**: `cookbooks/cache/recipes/default.rb` contains `redis_secure_password_123`. Remove it from source history where possible, rotate it, and store the replacement in Ansible Vault or an external secret manager.
- **Hardcoded PostgreSQL credential**: `fastapi-tutorial` creates user `fastapi` with password `fastapi_password` and writes it into `.env` and a systemd-adjacent application configuration. Rotate it, use Vault-backed variables, restrict file mode (preferably 0600), and avoid command-line password exposure.
- **Encrypted nginx token**: The nginx site token is held in an encrypted data bag and decrypted using `test/fixtures/encrypted_data_bag_secret`. Migrate the plaintext result only through a secure secret pipeline; do not commit the Chef secret or copy the data-bag ciphertext as a substitute for a tested Ansible Vault workflow.
- **TLS/private keys**: Certificates and keys are written under `/etc/ssl/certs` and `/etc/ssl/private`; generated keys receive restricted ownership/group settings. Preserve restrictive permissions, use real certificates in production, and validate renewal/rotation procedures.
- **SSH hardening**: Root login is disabled and password authentication is disabled. Implement with `sshd_config` drop-ins and validation before restarting, ensuring the deployment account has working key-based access to prevent lockout.
- **Firewall and exposure**: The source allows SSH, HTTP, and HTTPS and enables a default deny policy. Reconcile this with Vagrant forwarded ports and the application port 8000; avoid exposing 8000 unless explicitly required.
- **Web content and service privilege**: Site content is owned by nginx, while the FastAPI service runs as root. Create a dedicated least-privilege application user in the target design unless compatibility testing proves otherwise.
- **Shell commands and idempotency**: Existing `sed`, `openssl`, `psql`, `ufw`, and pip shell commands can conceal failures or drift. Replace with Ansible modules and handlers, using `check_mode`, validation, and explicit changed-state behavior.
- **Artifact upload**: The required `curl` upload must use an authenticated, TLS-validated URL and avoid printing tokens in logs; define ownership and retention for generated artifacts.

### Technical Challenges

- **Chef data bags to Ansible variables/secrets**: Data-bag iteration dynamically discovers sites. Model the three known sites as a list/map, encrypt only sensitive values, and test that adding/removing a site produces the intended nginx config and content.
- **Nginx Fedora layout**: The source creates Debian-style `sites-available`/`sites-enabled` directories on Fedora while also using `conf.d`. Confirm the included nginx configuration actually loads those links and preserve or simplify the layout deliberately.
- **Cross-platform firewall mismatch**: UFW is configured even though the primary test OS is Fedora. Select firewalld/nftables or install UFW intentionally, then test connectivity and rollback behavior.
- **Redis configuration hack**: A Ruby block edits generated Redis configuration to remove replication directives. Identify why RedisIO emits them, express the desired configuration directly, and test persistence across package/role upgrades.
- **Application reproducibility**: Git `main`, unpinned pip requirements, and a root-running service create drift. Pin source/dependencies, add health checks, and establish upgrade/rollback procedures.
- **Database idempotency**: The Chef recipe uses `|| true`, which can mask an unavailable database or incorrect credentials. Use PostgreSQL modules and explicit readiness checks.
- **Certificate lifecycle**: Self-signed certificates are suitable for local testing only. Production CA issuance, renewal, SANs, trust distribution, and nginx reloads need a separate operational design.
- **Testing and coordination**: Build a Fedora 42 Molecule/Vagrant test scenario covering all three sites, TLS, SSH, firewall, Redis/Memcached, PostgreSQL, the FastAPI health endpoint, and artifact targets. Have platform, application, and security owners review the same acceptance checklist.

### Migration Order

1. **Foundation and test harness**: Create Ansible inventory, role/collection standards, Vault boundaries, Fedora 42 Vagrant/Molecule scenario, linting, and the required artifact Makefile targets.
2. **`cache`**: Migrate Memcached and Redis first as a bounded service role; validate authentication, service startup, SELinux, and log/PID paths.
3. **PostgreSQL/application portion of `fastapi-tutorial`**: Establish packages, database state, pinned source/dependencies, non-root service account, systemd unit, and health checks.
4. **Base `nginx-multisite` installation and site content**: Migrate package, service, templates, site directories, and data-driven virtual hosts without certificates initially.
5. **Security and TLS portions of `nginx-multisite`**: Migrate SSH/firewall/sysctl/Fail2ban and certificate handling with a controlled rollout and console access fallback.
6. **Integration, cutover, and decommissioning**: Run Chef and Ansible results in parallel where possible, compare rendered configs and service behavior, rotate secrets, pin releases, document rollback, then remove Chef provisioning and data-bag dependencies.

### Assumptions

- The supplied tree is the complete relevant repository; no hidden production inventory, CI pipeline, certificate authority, or cloud configuration was provided.
- The three local directories containing `metadata.rb` and `recipes/default.rb` are the complete cookbook inventory.
- Fedora 42 is the primary migration/test target because it is the explicit Vagrant box; declared Ubuntu/CentOS support may be historical rather than currently tested.
- The external cookbook versions in `Policyfile.lock.json` represent the last resolved state, but the Berksfile and lock file disagree on RedisIO; dependency behavior must be baselined rather than inferred.
- The `nginx` Berksfile dependency is not present in the shown Policyfile lock and the local nginx recipe directly installs/configures the package; this requires confirmation before removing or replacing it.
- The GitHub repository and its `requirements.txt` are external inputs and were not inspected; application runtime compatibility and dependency security remain open items.
- The encrypted data-bag secret shown under `test/fixtures` is a test fixture but must be treated as compromised if it can decrypt real data; rotate all visible credentials regardless.
- The current self-signed certificates and example domain names are development configuration, not production PKI requirements.
- No cloud platform, production VM platform, inventory topology, deployment account, backup/restore design, monitoring, or DNS ownership details were supplied.
- The target Ansible version, execution controller, collection mirror, and secret manager are not specified and must be selected by the platform team.
- Service ordering in the Chef run list is not necessarily a hard dependency; Ansible roles should use explicit readiness checks and handlers instead of relying on play order alone.
- The artifact submission URL and authentication method required by the x2a rule are unspecified; implementation must obtain them from the owning team and keep them out of source control.
- Timeline estimates assume one primary environment and no major application code changes; multi-environment rollout, real certificate integration, or production firewall constraints will increase the schedule.
