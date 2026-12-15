# MIGRATION FROM CHEF TO ANSIBLE

This repository is a small Chef local-mode/Vagrant deployment with three local cookbooks and a small set of external cookbook dependencies. The migration scope is moderate rather than large: the inventory is limited, but the nginx cookbook combines multi-site web serving, TLS generation, firewalling, fail2ban, SSH hardening, encrypted data bags, and static content. The FastAPI cookbook also embeds application, PostgreSQL, database-user, and systemd provisioning. A focused team should be able to complete an initial Ansible implementation in approximately 2–4 weeks, including validation on Fedora and security review; production hardening, secret rotation, and acceptance testing may add 1–2 weeks.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning.

### MODULE INVENTORY

**CRITICAL PATH VERIFICATION:**
All paths below are present in the supplied repository tree and their primary `recipes/default.rb` entrypoints were reviewed.

- **nginx-multisite**:
    - Description: Nginx multi-site web server configuration for three SSL-enabled cluster-local virtual hosts, with static content, security controls, firewall rules, fail2ban, SSH hardening, and development self-signed certificates.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef
    - Key Features: Includes `security`, `nginx`, `ssl`, and `sites` recipes; renders `/etc/nginx` configuration and per-site configurations; creates `/var/www/ci.cluster.local`, `/var/www/status.cluster.local`, and `/var/www/test.cluster.local`; manages UFW, fail2ban, sysctl, SSH settings, and encrypted nginx site-token material.
    - Ansible target: A role with separate task files for package/service setup, security baseline, TLS, virtual hosts, and static content; site definitions should be data-driven variables rather than Chef data-bag iteration.

- **cache**:
    - Description: Caching-service setup that installs/configures Memcached and Redis, enables Redis, creates its log directory, and applies a compatibility workaround to the generated Redis configuration.
    - Path: `cookbooks/cache`
    - Technology: Chef
    - Key Features: Includes external `memcached` and `redisio` cookbooks; Redis listens on port 6379, uses a configured password, uses `/run/redis` for its PID directory, and removes selected replication-related directives through a Ruby block.
    - Ansible target: Use distribution-aware package/service tasks and a managed Redis configuration template. Replace the imperative post-edit workaround with an explicit supported configuration and test the resulting Redis version/SELinux behavior.

- **fastapi-tutorial**:
    - Description: Fedora/RHEL- or Ubuntu-oriented FastAPI tutorial application deployment with Python, PostgreSQL, a virtual environment, application checkout, environment file, and a systemd service running Uvicorn on port 8000.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef
    - Key Features: Clones `https://github.com/dibanez/fastapi_tutorial.git` at `main`; installs Python/PostgreSQL dependencies; initializes PostgreSQL on Fedora/RHEL; creates `fastapi`/`fastapi_db`; writes a database URL; and manages a root-owned `fastapi-tutorial.service`.
    - Ansible target: Role covering OS packages, PostgreSQL initialization, database/user modules, Git checkout, Python virtualenv and requirements, systemd unit, and secret-backed environment configuration.

### Infrastructure Files

- `Berksfile`: Declares local cookbooks and external Supermarket dependencies (`nginx`, `memcached`, and `redisio`; the SSL cookbook is commented out). Replace cookbook resolution with Ansible Galaxy requirements only where useful, and prefer maintained collections/modules or local roles.
- `Policyfile.rb`: Defines the Chef policy name, local cookbooks, and run list for all three cookbooks. Its run list is the source orchestration to reproduce in an Ansible site playbook.
- `Policyfile.lock.json`: Locks local cookbook versions and external `memcached` 6.1.0, `redisio` 8.0.0, and `selinux` 6.2.4. Preserve these versions as migration test references, but do not assume their behavior maps directly to Ansible.
- `solo.rb`: Configures Chef local-mode cookbook/data-bag paths, cache, logging, and the encrypted data-bag secret path. Replace with Ansible inventory, group variables, vault configuration, and role search paths.
- `solo.json`: Chef run list and default security/SSL attributes. Convert to inventory/group variables, role defaults, and encrypted variables.
- `Vagrantfile`: Defines a Fedora 42 base box, hostname `chef-nginx`, private IP `192.168.121.10`, HTTP/HTTPS forwarded ports, 2 GiB RAM, 2 CPUs, libvirt provider, rsync repository mount, and shell provisioning.
- `vagrant-provision.sh`: Installs build tooling and Ruby, pins Chef 18.8.54, installs Berkshelf, vendors dependencies, and runs Chef local mode. Replace the provisioning step with `ansible-playbook`, while retaining Vagrant/libvirt as an integration-test harness if desired.
- `data_bags/nginx_sites/*.json`: Three site definitions containing host names, document roots, and SSL enablement. Convert to structured Ansible variables.
- `data_bags/nginx_secrets/site.json`: Encrypted Chef data bag containing the nginx site token. Migrate the plaintext-at-rest secret workflow to Ansible Vault or an external secret manager; do not copy the encrypted Chef format as the target secret mechanism.
- `test/fixtures/encrypted_data_bag_secret`: Chef data-bag decryption key fixture path. Treat as sensitive test material and rotate/revoke any key that has been used outside isolated development.
- `x2a-rules/1f95f7a9-0c27-4daf-8cbf-79b196d712f3.md`: Repository rule/documentation artifact; review for operational constraints before migration, but it is not an infrastructure module based on the supplied tree.

### Target Details

- **Operating System**: Fedora 42 is explicitly selected by Vagrant. Cookbook metadata additionally claims Ubuntu >=18.04 and CentOS >=7 support, but the implementation has Fedora/RHEL-specific PostgreSQL handling and uses Fedora-oriented provisioning. Validate Fedora 42 first; decide separately whether Ubuntu/RHEL compatibility is required.
- **Virtual Machine Technology**: libvirt via Vagrant, with a 2-vCPU/2-GiB test VM and rsync-mounted repository.
- **Cloud Platform**: Not specified. No AWS, Azure, or GCP configuration is present.

## Migration Approach

Create an Ansible project with an inventory for the Vagrant host, a site playbook matching the current run list, and three roles named `nginx_multisite`, `cache`, and `fastapi_tutorial`. Use check mode where practical, Molecule or equivalent VM tests, and idempotence runs. Preserve the current host names and ports for initial parity, then separate development defaults from production values.

### Key Dependencies to Address

- **nginx package and configuration**: Replace the Chef `nginx` cookbook and ERB templates with `ansible.builtin.package`, `template`, `file`, `link`, and `service` tasks. Validate Fedora nginx include paths because the source creates Debian-style `sites-available`/`sites-enabled` directories manually.
- **memcached 6.1.0**: Replace the external cookbook with OS package/service tasks or a maintained Ansible role; explicitly define listen address, firewall exposure, and service defaults.
- **redisio 8.0.0 plus selinux 6.2.4**: Replace with an explicit Redis role/configuration and Fedora SELinux tasks. Reproduce only the intended Redis settings, not the brittle Ruby post-edit hack. Confirm package version and service name on Fedora 42.
- **PostgreSQL**: Use `community.postgresql` for databases/users and distribution package modules. Account for Fedora initialization and authentication defaults; do not use shell commands with `|| true` as the steady-state implementation.
- **Python/Git/application dependencies**: Use package, `ansible.builtin.git`, `pip`/virtualenv, and a managed systemd unit. Pin the repository revision and preferably application dependency versions rather than retaining the moving `main` branch.
- **OpenSSL and certificates**: Use `community.crypto` or controlled `openssl` tasks for development certificates. Production certificates should come from an approved CA/ACME or secret/certificate system, not automatic self-signed generation.
- **Dependency lock discrepancy**: `Berksfile` requests `redisio ~> 7.2.4`, while the lock resolves `redisio` 8.0.0. Resolve the intended baseline before parity testing.

### Security Considerations

- **Hardcoded Redis credential**: `cookbooks/cache/recipes/default.rb` contains `redis_secure_password_123`. Move it to Ansible Vault or an external secret manager, rotate it, and avoid exposing it in task output.
- **Hardcoded FastAPI database credential**: The FastAPI recipe embeds `fastapi_password` in SQL and the generated `.env`. Replace with a vaulted variable, use PostgreSQL modules with `no_log` where needed, and ensure the environment file is owner-readable only (the current mode is 0644).
- **Encrypted data bag and nginx token**: The nginx cookbook reads `data_bags/nginx_secrets/site.json` using the Chef key at `test/fixtures/encrypted_data_bag_secret`, then writes a 0600 token file. Import the logical secret into Ansible Vault/external secret storage, protect vault keys in CI, and rotate if the fixture/key was shared.
- **TLS certificates and private keys**: The source generates 365-day RSA self-signed certificates and places private keys under `/etc/ssl/private`. Keep private-key permissions restrictive, use `no_log` for secret-bearing operations, and replace self-signed certificates for any non-development deployment.
- **SSH and firewall posture**: The source disables root SSH login and password authentication, allows SSH/HTTP/HTTPS, and enables UFW. Confirm an administrative key-based access path before applying these tasks; Fedora may use firewalld/SELinux conventions rather than UFW.
- **Application privilege**: The systemd unit runs Uvicorn as `root`. Create a dedicated service account, restrict filesystem access, and evaluate binding through Nginx rather than exposing port 8000 broadly.
- **Repository and supply chain**: The app clones an unpinned `main` branch and pip-installs its requirements. Pin a commit and review/lock dependencies before production use.
- **Secret exposure during migration**: Scan repository history and CI artifacts, exclude vault passwords and test keys from source control, and establish a documented rotation/ownership process per environment.

### Technical Challenges

- **Chef data-bag iteration to Ansible data model**: The source discovers all JSON items dynamically. Define an explicit list/map of sites while preserving the three current hostnames and document roots; add schema validation to prevent malformed virtual hosts.
- **Cross-platform behavior**: Metadata advertises Ubuntu/CentOS, but the test target is Fedora 42 and uses `dnf`, Fedora PostgreSQL initialization, and SELinux-related behavior. Start with Fedora parity and add OS-specific vars/tasks only if required.
- **Firewall implementation mismatch**: UFW is installed by the source even on Fedora. Decide whether parity requires UFW or whether Fedora-native firewalld is the supported target, and test locking out management access.
- **TLS and Nginx reload ordering**: Certificates, virtual-host links, and Nginx service reloads must be ordered correctly. Add handlers and a configuration validation task (`nginx -t`) before reload.
- **Redis configuration workaround**: The Chef Ruby block deletes generated directives after the external cookbook runs. Identify the intended Redis semantics and implement a version-specific template rather than reproducing an opaque text mutation.
- **PostgreSQL idempotence**: Shell `CREATE USER`/`CREATE DATABASE` commands are masked with `|| true`. Use declarative database modules, define authentication, and test repeated runs and existing installations.
- **Application deployment lifecycle**: The current recipe installs dependencies on every Chef run and runs as root. Introduce a deployment/update policy, service restart handlers, dedicated user, and health checks.
- **Testing parity**: Vagrant currently validates an integrated Chef run and exposes ports 8080/8443. Build equivalent Ansible integration tests for HTTP status, all virtual hosts, TLS, Redis/Memcached, PostgreSQL, FastAPI port 8000, firewall behavior, and idempotence.

### Migration Order

1. **Foundation and test harness**: Create the Ansible inventory, Vagrant provisioning path, Vault strategy, Fedora package/service facts, and baseline validation. Keep the existing Chef path available for comparison.
2. **cache**: Migrate Memcached and Redis first because it is comparatively contained and establishes secret handling, service management, and SELinux patterns.
3. **fastapi-tutorial**: Migrate PostgreSQL, application checkout, virtualenv, environment handling, and systemd. Validate database connectivity and service health before adding reverse-proxy dependencies.
4. **nginx-multisite security baseline**: Implement packages, SSH policy, firewall decision, fail2ban, sysctl, and secret file handling with safe access tests.
5. **nginx-multisite sites and TLS**: Implement Nginx configuration, three data-driven virtual hosts, static files, certificate lifecycle, and reload handlers; then run end-to-end tests through the forwarded ports.
6. **Cutover and cleanup**: Compare Chef and Ansible outcomes, rotate migrated credentials/certificates, document rollback, switch CI/Vagrant entrypoints, and retire Chef/Berkshelf artifacts only after acceptance.

Estimated effort is roughly 2–4 weeks for one engineer familiar with Ansible and the application, or 3–5 weeks for a coordinated team including security review and robust cross-platform testing.

### Assumptions

- The supplied tree is complete and contains three local Chef cookbooks; no Puppet, Salt, or PowerShell modules are present.
- `Policyfile.lock.json` represents the most reliable resolved dependency baseline, despite the Berksfile/lock Redis version mismatch.
- The intended primary target is the Fedora 42 Vagrant/libvirt environment, not an already-defined cloud platform.
- The three JSON site data bags are the complete intended site inventory.
- Static site files under the nginx cookbook are expected to be deployed as part of the migrated web role.
- SSL certificates are development certificates in the current design; production certificate issuance and renewal requirements are not specified.
- The Chef encrypted data-bag key is available only for isolated migration testing and must not be treated as a production secret-delivery mechanism.
- The FastAPI Git repository, its `requirements.txt`, and application entrypoint are external and were not inspected; compatibility, health endpoints, and runtime dependencies require confirmation.
- The desired Redis and Memcached bind addresses, authentication policy, persistence, memory limits, and production topology are not specified.
- The desired PostgreSQL version, backup/restore policy, database authentication method, and schema migration process are not specified.
- It is unclear whether UFW must remain the firewall on Fedora or should be replaced with firewalld.
- It is unclear whether the application should continue to run as root; the plan assumes a least-privilege redesign is acceptable.
- No CI pipeline, production inventory, monitoring, backup system, rollback process, or deployment ownership documentation is present in the supplied tree; these must be established during coordination.
- Teams should agree on role ownership, secret ownership, target OS support, certificate authority, application release policy, and acceptance criteria before final cutover.
