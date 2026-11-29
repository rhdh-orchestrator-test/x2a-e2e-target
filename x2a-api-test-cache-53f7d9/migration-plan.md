# MIGRATION FROM CHEF TO ANSIBLE

This repository is a small Chef Solo/local-mode deployment containing three local cookbooks: an Nginx multi-site/security stack, caching services, and a FastAPI tutorial application with PostgreSQL. The target Ansible implementation is modest in module count but has meaningful security and idempotency work because the source contains hardcoded application/database credentials, an encrypted Chef data bag, self-signed certificate generation, shell-based configuration edits, and platform-specific Fedora behavior. A focused migration should take approximately 2–4 weeks for one engineer, including playbook implementation, secret conversion, Fedora validation, and parallel acceptance testing; allow 4–6 weeks if production-grade certificate issuance, application deployment, and operational documentation are also required.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **nginx-multisite**:
    - Description: Nginx reverse proxy/web server configuration for three SSL-enabled virtual hosts (`ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`), including static site content, security hardening, firewall configuration, fail2ban, SSH restrictions, and per-site certificates.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef
    - Key Features: Nginx package and service management, templated global and site configuration, symlinked enabled sites, encrypted data-bag token deployment, UFW default-deny rules, fail2ban, sysctl hardening, disabling root SSH login and password authentication, development self-signed certificates.

- **cache**:
    - Description: Installs and configures Memcached and Redis as local caching services, with Redis authentication and service enablement.
    - Path: `cookbooks/cache`
    - Technology: Chef
    - Key Features: Memcached dependency, Redis via `redisio`, Redis port 6379, password protection, `/run/redis` PID directory, Redis log directory, and a post-generation configuration cleanup workaround.

- **fastapi-tutorial**:
    - Description: Provisions a Python FastAPI tutorial application from Git, creates a Python virtual environment, installs requirements, initializes PostgreSQL where required, and runs the application under systemd.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef
    - Key Features: Fedora/RHEL versus non-RHEL package branching, PostgreSQL initialization and service management, Git checkout, virtualenv/pip installation, database/user creation, `.env` generation, and a root-owned Uvicorn systemd service listening on the configured port.

**CRITICAL PATH VERIFICATION:**
All module paths above were present in the supplied repository tree and their primary entrypoints were reviewed. No Puppet, Salt, or PowerShell modules were identified.

### Infrastructure Files

- `Berksfile`: Chef dependency source and constraints. It references local cookbooks plus external `nginx`, `memcached`, and `redisio` cookbooks; the `ssl_certificate` dependency is commented out.
- `Policyfile.rb`: Defines the Chef policy named `chef-examples` and the three local cookbook run-list entries.
- `Policyfile.lock.json`: Locks local cookbook versions and external `memcached` 6.1.0, `redisio` 8.0.0, and `selinux` 6.2.4. It records the resolved dependency graph.
- `solo.rb`: Chef Solo paths, including cookbook/data-bag locations and the encrypted data-bag secret path.
- `solo.json`: Chef run list and Nginx/security attributes, including certificate locations, firewall enablement, and SSH hardening flags.
- `Vagrantfile`: Fedora 42 development VM definition using libvirt, 2 GB RAM, 2 CPUs, private IP `192.168.121.10`, forwarded HTTP/HTTPS ports, and an rsync-mounted repository.
- `vagrant-provision.sh`: Installs Chef 18.8.54 and Berkshelf, vendors dependencies, and runs Chef in local mode.
- `data_bags/nginx_sites/*.json`: Declarative site inventory and document roots for the three virtual hosts; all set `ssl_enabled` to true.
- `data_bags/nginx_secrets/site.json`: Encrypted site token consumed by the Nginx cookbook.
- `test/fixtures/encrypted_data_bag_secret`: Chef encrypted-data-bag key fixture; it must not be promoted as an Ansible secret without confirming whether it is a test-only value.
- `cookbooks/nginx-multisite/templates/` and `files/default/`: Nginx, fail2ban, sysctl, and virtual-host templates plus static `index.html` content that must become Ansible templates/copy files.

### Target Details

- **Operating System**: Fedora 42 is explicit in `Vagrantfile`. The cookbooks also claim Ubuntu >=18.04 and CentOS >=7 support, but the active and tested path is Fedora/RHEL-family. The Ansible target should initially standardize on Fedora 42 for parity, or explicitly define a supported RHEL-compatible target and validate package/service names separately.
- **Virtual Machine Technology**: Vagrant with the `libvirt` provider; the guest uses a private network and forwarded ports.
- **Cloud Platform**: Not specified. No AWS, Azure, or GCP-specific configuration is present.

## Migration Approach

Create an Ansible project with an inventory/group for the Vagrant host, separate roles for `nginx_multisite`, `cache`, and `fastapi_tutorial`, and a site playbook that preserves the current ordering. Use `ansible.builtin.package`, `service`, `template`, `copy`, `file`, `systemd`, `git`, `pip`, `postgresql_db`, and `postgresql_user` modules where applicable. Replace Chef data bags with version-controlled non-secret site variables and Ansible Vault or an external secret manager for credentials. Keep static site data and configuration templates under role `files/` and `templates/`. Add Molecule or equivalent converge checks and HTTP/TLS/service smoke tests before cutover.

### Key Dependencies to Address

- **memcached 6.1.0**: Replace the Chef cookbook with Ansible package/service tasks and an explicit Memcached configuration. Confirm the Fedora package and service names and whether it is actually required by the application.
- **redisio 8.0.0**: Replace with native Ansible tasks/templates for Redis installation, `/run/redis`, logging, authentication, and enablement. The Chef lock also pulls **selinux 6.2.4**; reproduce only the required SELinux labels/policies using `ansible.posix.seboolean`, `sefcontext`, and `restorecon`-style tasks after validation.
- **nginx cookbook ~> 12.0**: The Berksfile declares it, but the local Nginx cookbook directly manages the package, service, and templates and the policy lock does not show it as a resolved dependency. Confirm whether it is unused before omitting it from Ansible.
- **Chef encrypted data bags**: Convert the `nginx_secrets/site` token to Ansible Vault, preferably backed by a managed secret store. Do not commit decrypted values or reuse the fixture key in production.
- **PostgreSQL**: Replace shell `psql` commands with PostgreSQL Ansible modules or carefully idempotent commands. Preserve database/user ownership while changing the plaintext password handling.
- **Python dependencies and Git repository**: `fastapi-tutorial` relies on the repository URL/revision and its `requirements.txt`, which are defined in cookbook attributes not reviewed as primary entrypoints. Pin the revision and preferably use a locked Python dependency file.
- **Vagrant/libvirt provisioning**: Replace the Chef installation/vendor flow with an Ansible provisioner or an explicit `ansible-playbook` invocation while retaining the Fedora 42/libvirt test fixture.

### Security Considerations

- **Hardcoded Redis password**: `cookbooks/cache/recipes/default.rb` contains `redis_secure_password_123`. Move it to Vault/external secrets, render Redis configuration with restrictive permissions, and rotate it during migration.
- **Hardcoded PostgreSQL credentials**: The FastAPI recipe embeds the `fastapi` database password in both SQL commands and the generated `.env`. Replace with a vaulted variable, ensure `.env` is mode `0600`, and avoid exposing secrets in command output or process arguments.
- **Encrypted Nginx token**: `data_bags/nginx_secrets/site.json` contains an encrypted token and `solo.rb` points to a fixture key. Establish ownership, rotation, backup, and deployment procedures for the corresponding Ansible secret. Keep the destination `/etc/nginx/secrets/site_token` root-owned and mode `0600`.
- **TLS certificates**: The source generates 365-day RSA self-signed certificates for development. Use a real CA/ACME or managed certificate process for non-development environments; protect private keys and validate renewal/reload behavior.
- **Firewall and SSH hardening**: Preserve default-deny behavior, SSH/HTTP/HTTPS allowances, disabling root login, and disabling password authentication, but make tasks distribution-aware and ensure a break-glass access path exists before applying them.
- **Fail2ban and sysctl**: Port the templates and validate their settings against Fedora 42. Apply sysctl changes safely and test that fail2ban does not lock out administrative access.
- **Privilege reduction**: The FastAPI service currently runs as `root`, and the application directory is root-owned. Create a dedicated service account, restrict filesystem permissions, and explicitly document any required bind ports or capabilities.
- **Sensitive logging**: Ensure Ansible task output does not reveal passwords or tokens; use `no_log: true` for secret-bearing tasks and avoid embedding secrets in command strings.

### Technical Challenges

- **Chef data-bag and attribute semantics**: Site discovery currently iterates all data-bag items and derives static content names from hostnames. Model sites as a structured list/map in Ansible and retain deterministic ordering, paths, SSL flags, and content mapping.
- **Fedora versus Ubuntu assumptions**: The recipes mix Fedora/RHEL package logic with UFW, Debian-style Nginx directories, and `nginx`/`sshd` service assumptions. Validate package names, firewall backend, SELinux contexts, and Nginx include paths on Fedora before broadening platform support.
- **Redis configuration workaround**: The Chef `ruby_block` removes generated Redis directives after `redisio` runs. Determine why those directives are incompatible, then express the desired configuration directly rather than porting the file mutation.
- **Certificate and Nginx reload ordering**: Site templates reference certificate paths and notify reloads. Ansible handlers must ensure certificates exist before Nginx validation/reload and should use `nginx -t` before activation.
- **Non-idempotent shell operations**: PostgreSQL creation uses `|| true`, and UFW/SSH changes use grep/sed commands. Replace these with idempotent modules and explicit validation to avoid masking failures.
- **Application deployment lifecycle**: Git synchronization, pip installation, systemd daemon reload, restart policy, migrations, and rollback are not separated in Chef. Define a release strategy and health check for the FastAPI service.
- **Missing reviewed attribute values**: The FastAPI cookbook's `attributes/default.rb` and Nginx attribute file determine application path, revision, and port, but were not primary entrypoints. Confirm these values during implementation rather than assuming defaults.

### Migration Order

1. **Foundation and inventory**: Reproduce the Fedora 42/libvirt test host, define Ansible inventory, Vault workflow, package facts, and baseline validation.
2. **cache**: Migrate Memcached and Redis first; it is relatively isolated but establishes secret handling and SELinux conventions.
3. **fastapi-tutorial**: Migrate PostgreSQL, the application checkout/virtualenv, service account, `.env`, and systemd unit after resolving the source attributes and repository revision.
4. **nginx-multisite security baseline**: Implement firewall, SSH, sysctl, fail2ban, Nginx package/service, and secret file handling with a staged rollout to avoid losing access.
5. **nginx sites and TLS**: Port site data, static content, templates, certificate strategy, and handler ordering; validate all three hostnames and both forwarded ports.
6. **Cutover and decommissioning**: Run Chef and Ansible in parallel where safe, compare service/configuration outcomes, perform acceptance tests, then remove Chef/Berkshelf provisioning from the standard workflow.

### Assumptions

- Chef is the sole source configuration technology; no Puppet, Salt, or PowerShell components require migration.
- The active environment is the Fedora 42 Vagrant/libvirt VM, despite metadata declaring Ubuntu and CentOS support.
- The three JSON site data bags are the complete intended virtual-host inventory.
- The self-signed certificates are development-only and should not be treated as production PKI.
- The encrypted token and fixture key are test/example material until their operational ownership and real secret source are confirmed.
- The external `nginx` Berkshelf dependency may be unused because the local cookbook manages Nginx directly; dependency usage must be confirmed before removal.
- The FastAPI repository URL, revision, application path, and service port are defined in `cookbooks/fastapi-tutorial/attributes/default.rb` and need confirmation during implementation.
- The required Ansible collection versions, target Python version, PostgreSQL version, and Redis/Memcached package versions are not pinned by the source and must be selected and tested.
- No DNS, external load balancer, ACME account, monitoring, backup, or production secret-management integration is represented in this repository.
- Migration estimates assume access to the application repository and a safe test environment, and include team review of security changes.
- The team should assign owners for platform/SELinux, application/database, Nginx/TLS, and secrets; maintain a Chef-to-Ansible behavior matrix; document rollback; and require peer review for all vaulted variables and firewall/SSH changes.
