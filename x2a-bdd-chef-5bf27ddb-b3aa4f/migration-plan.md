# MIGRATION FROM CHEF TO ANSIBLE

This repository is a small Chef Solo/local-mode environment with three local cookbooks, a Vagrant/libvirt Fedora test VM, Chef data bags, and external Supermarket cookbook dependencies. The migration scope is moderate rather than large: the number of cookbooks is low, but the nginx cookbook combines firewall, SSH hardening, TLS generation, encrypted data bags, and data-driven virtual hosts, while the application cookbook embeds database credentials and application deployment logic. A realistic initial migration is approximately 2–4 weeks for one engineer familiar with Ansible, including role development, secret redesign, Fedora testing, and parity validation; production hardening and operational rollout should be planned separately.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **nginx-multisite**:
    - Description: Nginx reverse proxy/web server configuration for three SSL-enabled sites (`ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`), including static site roots, Nginx configuration, firewall policy, fail2ban, sysctl settings, and SSH hardening.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef
    - Key Features: Nginx service management, data-bag-driven virtual hosts, `/etc/nginx/sites-available` and `sites-enabled` links, self-signed RSA certificates, UFW default-deny rules, fail2ban, root-login/password-auth restrictions, and an encrypted site token written to `/etc/nginx/secrets/site_token`
    - Migration complexity: High relative to the repository because it spans several Ansible roles or role tasks and requires explicit secret and certificate handling.

- **cache**:
    - Description: Installs and enables Memcached and Redis, configures Redis on port 6379 with authentication and a Fedora-compatible PID directory, creates its log directory, and applies a post-generation configuration workaround.
    - Path: `cookbooks/cache`
    - Technology: Chef
    - Key Features: External Memcached cookbook, external Redis cookbook, Redis password, `/run/redis` PID path, log directory creation, and removal of replication-related settings through a Ruby block
    - Migration complexity: Moderate; the service installation is straightforward, but the Redis configuration workaround must be replaced with a supported, idempotent Ansible configuration model.

- **fastapi-tutorial**:
    - Description: Deploys a FastAPI tutorial application from GitHub, installs Python and PostgreSQL packages, initializes PostgreSQL on Fedora/RHEL-family systems, creates a Python virtual environment, installs requirements, creates a database/user, and runs Uvicorn through systemd.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef
    - Key Features: Git checkout at the `main` revision, Python virtualenv, PostgreSQL initialization and service management, database/user creation, `.env` generation, and a systemd service listening on the configured application port (8000)
    - Migration complexity: Moderate to high due to application release reproducibility, PostgreSQL idempotency, embedded credentials, systemd ownership, and external repository availability.

**CRITICAL PATH VERIFICATION:**
The three cookbook paths above were present in the supplied repository tree and their metadata and default/central recipes were inspected. No Puppet modules, Chef recipes outside these cookbooks, PowerShell modules, or Salt states were identified.

### Infrastructure Files

- `Berksfile`: Chef Supermarket and local cookbook dependency declarations. It references `nginx ~> 12.0`, `memcached ~> 6.0`, and `redisio ~> 7.2.4`; these must be replaced by Ansible roles, collections, or project-owned tasks.
- `Policyfile.rb`: Chef policy defining the local cookbook set and run list. Its run list is the direct source for the initial Ansible convergence scope.
- `Policyfile.lock.json`: Locks local cookbook versions and external `memcached 6.1.0`, `redisio 8.0.0`, and `selinux 6.2.4`. It should be retained as migration evidence, not treated as an Ansible dependency lock.
- `solo.rb`: Chef Solo paths, including the encrypted data-bag secret at `test/fixtures/encrypted_data_bag_secret`, and the local Chef cache. These paths become Ansible inventory/group-vars/Vault conventions.
- `solo.json`: Run list plus security and SSL path attributes. It confirms root SSH login and password authentication are intended to be disabled and UFW/fail2ban enabled.
- `Vagrantfile`: Fedora 42 base box, hostname `chef-nginx`, libvirt provider, 2 GB RAM/2 CPUs, private address `192.168.121.10`, and HTTP/HTTPS forwarded ports. It is the principal local acceptance environment.
- `vagrant-provision.sh`: Installs Chef 18.8.54/Berkshelf and runs Chef local mode. It should be replaced with Ansible provisioning, ideally using `ansible_local` or host-side Ansible while preserving the Fedora test matrix.
- `data_bags/nginx_sites/*.json`: Three site definitions containing IDs, document roots, and SSL flags. These should become structured Ansible variables, preferably one site list in group vars or a role defaults/vars file.
- `data_bags/nginx_secrets/site.json`: Chef encrypted data-bag item containing the Nginx site token. It must not be copied as plaintext into Git; migrate it to Ansible Vault or an external secret manager.
- `test/fixtures/encrypted_data_bag_secret`: Chef data-bag decryption material. Treat as sensitive/legacy material, rotate the associated token, and remove it from the Ansible workflow.
- `x2a-rules/13a2d927-b220-4643-b4c7-7b06d1322121.md`: Repository-specific migration/rules documentation; review it during implementation if it contains acceptance constraints.

### Target Details

- **Operating System**: Fedora 42 is explicitly used by Vagrant. The cookbook metadata also claims Ubuntu 18.04+ and CentOS 7+, but the recipes contain Fedora/RHEL-specific behavior (`dnf`, `postgresql-setup`, Fedora Nginx paths). The first Ansible target should therefore be Fedora 42, with a later compatibility decision for supported RHEL-family and Debian-family systems.
- **Virtual Machine Technology**: Vagrant with the libvirt provider; 2 vCPUs and 2048 MB memory. The repository does not specify a production virtualization platform.
- **Cloud Platform**: Not specified. No AWS, Azure, or GCP configuration was identified.

## Migration Approach

### Key Dependencies to Address

- **Nginx Supermarket cookbook 12.x**: Replace with an Ansible Nginx role or a project-owned role using `ansible.builtin.package`, `template`, `file`, `service`, and `notify` handlers. Preserve the three data-driven vhosts and site enablement behavior.
- **memcached 6.1.0**: Replace with explicit Fedora package/service tasks or a vetted Ansible collection role. Validate package and service names on Fedora 42.
- **redisio 8.0.0**: Replace with an Ansible Redis role or project-owned tasks. Model the password and PID path through variables and a managed config template rather than post-editing generated files.
- **selinux 6.2.4**: Determine whether Redis/Nginx requires custom SELinux labels or booleans on the target. Use `ansible.posix.seboolean`, `community.general.sefcontext`, and restorecon-related tasks only where required; do not assume permissive mode.
- **fail2ban, UFW, OpenSSL/CA packages, PostgreSQL, Python, Git, and systemd**: Use Fedora package modules and service handlers. UFW is unusual on Fedora; confirm whether firewalld is the supported target firewall or intentionally install/use UFW for parity.
- **FastAPI source repository**: The cookbook clones `https://github.com/dibanez/fastapi_tutorial.git` at mutable `main`. Pin a commit or release, define a deployment/update policy, and validate the repository’s required Python dependencies before production use.
- **Chef data bags and local attributes**: Convert site definitions and non-secret configuration to inventory/group variables. Convert the encrypted token and all application/database credentials to Ansible Vault or an external secret manager.

### Security Considerations

- **Hardcoded Redis credential**: `cookbooks/cache/recipes/default.rb` contains `redis_secure_password_123`. Replace it with a rotated secret stored in Vault/external secret management, with restrictive Redis configuration and file permissions.
- **Hardcoded PostgreSQL credentials**: The FastAPI recipe embeds `fastapi_password` in SQL commands and the generated `.env` file. Rotate it, store it securely, avoid shell command interpolation, and use idempotent PostgreSQL modules where possible.
- **Encrypted Nginx token**: `data_bags/nginx_secrets/site.json` is encrypted using Chef AES data-bag semantics. The Ansible implementation must decrypt through Ansible Vault or a secret backend and write the resulting token with mode `0600`; do not reuse the exposed/test decryption fixture.
- **TLS certificates and keys**: The current implementation generates self-signed, 365-day RSA certificates for each site under `/etc/ssl/certs` and `/etc/ssl/private`. This is suitable only for development. Production migration must define certificate issuance/renewal, key custody, SANs, rotation, and Nginx reload behavior.
- **Firewall and SSH hardening**: Preserve default-deny intent, SSH access, HTTP, and HTTPS, but test lockout prevention before applying. Use Ansible-managed `sshd_config` fragments or `ansible.posix.authorized_key` workflows instead of broad `sed` edits; validate configuration before restart.
- **File ownership and permissions**: Preserve root-only secret directories, private-key group permissions, web-root ownership, and systemd unit permissions. Review whether the FastAPI service should run as root; create a dedicated non-root service account as a security improvement.
- **Secrets in logs/process lists**: Avoid plaintext passwords in shell commands, command output, or generated diffs. Mark sensitive tasks and use PostgreSQL modules or protected temporary files.
- **Repository and dependency trust**: Pin Git revisions and validate package/cookbook/role sources. Establish CI checks for Ansible Vault handling, YAML linting, secret scanning, and idempotence.

### Technical Challenges

- **Chef resource semantics to Ansible idempotence**: The Chef recipes use `execute`, `ruby_block`, and shell-based SQL/configuration edits. Replace them with declarative modules/templates and handlers; reserve `command` for unavoidable initialization and guard it with explicit state checks.
- **Nginx data-bag iteration and templating**: Three JSON data bags drive both content roots and vhost files. Define a stable schema and loop over sites consistently for directories, templates, links, certificates, and reload notifications.
- **Redis post-configuration hack**: The Ruby block removes several generated directives. First identify why the installed Redis/redisio version emits incompatible replication settings, then express the desired complete configuration in a template or supported role rather than deleting lines after convergence.
- **Fedora versus metadata claims**: Cookbook metadata advertises Ubuntu/CentOS support, while the tested box is Fedora 42 and uses Fedora-specific PostgreSQL initialization. Establish the supported OS matrix and test package names, firewall implementation, SELinux behavior, Nginx user, and PostgreSQL service naming.
- **Database/application ordering**: PostgreSQL must be initialized and started before database creation; the virtual environment must exist before dependency installation; systemd must reload before starting the FastAPI service. Encode these dependencies with handlers, `creates`, and readiness checks.
- **Mutable application deployment**: Pulling `main` can change behavior between runs. Introduce immutable artifacts or commit pinning, health checks, rollback strategy, and a controlled service restart.
- **Local test topology**: The Vagrant file forwards ports 80/443 but the documented HTTPS hostnames require local DNS or `/etc/hosts` entries, which are currently commented out. Add explicit test inventory and hostname setup for acceptance tests.
- **Policy/dependency discrepancy**: `Berksfile` requests `redisio ~> 7.2.4`, while the Policyfile lock records `redisio 8.0.0`. Resolve the source-of-truth/version compatibility question before reproducing behavior in Ansible.

### Migration Order

1. **Establish Ansible project and Fedora test harness**: Replace Chef provisioning in Vagrant, create inventory/group variables, define Vault policy, and capture baseline behavior for ports, services, site files, and security settings.
2. **Migrate `cache`**: Implement Memcached and Redis packages/services, secure variables, log/PID paths, and configuration validation. This is a bounded service migration and establishes secret handling patterns.
3. **Migrate the base security portion of `nginx-multisite`**: Implement package repositories, fail2ban, firewall policy, sysctl, SSH hardening, SELinux decisions, and safe handlers. Validate access before enabling lockout-sensitive changes.
4. **Migrate Nginx and static sites**: Add Nginx configuration, the three virtual hosts, web roots, test content, certificates, secret token, and reload handlers. Validate HTTP/HTTPS and certificate behavior.
5. **Migrate `fastapi-tutorial`**: Pin the application revision, install Python/PostgreSQL, create the database securely, deploy the venv and environment file, create a dedicated systemd service account, and verify port 8000/health behavior.
6. **Parity, security, and rollout**: Run repeated convergences, compare Chef and Ansible outputs in disposable Fedora VMs, perform secret rotation, add CI, document rollback, and coordinate staged deployment.

### Assumptions

- The intended initial target is the Fedora 42 Vagrant VM; production OS and topology are not specified.
- The three local cookbooks are the complete module inventory, and external Supermarket cookbooks are dependencies rather than modules to be individually migrated.
- The Chef run list in `Policyfile.rb`/`Policyfile.lock.json` represents the desired baseline configuration.
- The three `nginx_sites` entries are all required sites and their document roots should remain unchanged unless application owners request otherwise.
- Self-signed certificates are development-only; no production certificate authority, renewal system, or certificate files are present in the repository.
- The encrypted data-bag token is required by Nginx, but its business purpose and external consumers are not documented.
- The checked-in encrypted-data-bag fixture is test material and should not be considered an acceptable production secret.
- The literal Redis and PostgreSQL credentials are examples or legacy secrets; they must be rotated regardless of whether they are currently active.
- The FastAPI GitHub repository is reachable from target hosts and its `main` branch currently contains the expected `requirements.txt` and `app.main` entry point; this must be verified during migration.
- PostgreSQL initialization behavior, package names, firewall choice, SELinux policy, and service users may differ across Fedora/RHEL versions.
- No load balancer, DNS automation, monitoring, backup, database replication, or production persistence requirements are defined.
- The target execution model will use privileged Ansible execution (`become`) with controlled SSH access; the repository does not define an Ansible control node or CI platform.
- A coordinated migration team should assign ownership for platform/security, Nginx/TLS, caching, application/PostgreSQL, and test/rollback documentation. Each role should have an acceptance checklist and an owner before production rollout.
