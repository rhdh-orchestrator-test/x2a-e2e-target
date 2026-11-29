# MIGRATION FROM CHEF TO ANSIBLE

This repository is a small Chef Solo/local-mode estate with three local cookbooks and a Vagrant/libvirt test environment. The migration scope is moderate rather than large: the cookbook count is low, but the implementation combines Nginx multi-site hosting, generated development certificates, firewall/SSH hardening, encrypted Chef data bags, Redis and memcached, and a PostgreSQL-backed FastAPI service. A focused team should be able to produce an initial Ansible implementation in approximately 2–4 weeks, including validation and security review; production-quality hardening, secret rotation, and cross-platform testing may extend this to 4–6 weeks.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

**CRITICAL PATH VERIFICATION:**
Only modules confirmed from the repository tree and their primary recipes are listed below. External cookbooks are listed under dependencies, not as local modules.

- **nginx-multisite**:
    - Description: Nginx reverse proxy/static-site cookbook that provisions three data-driven SSL-enabled virtual hosts, static content, local certificates, and host security controls.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef
    - Key Features: Nginx installation and service management; generated `/etc/nginx/sites-available` and `sites-enabled` configurations; three `nginx_sites` data-bag entries; self-signed RSA certificates; Fail2ban; UFW default-deny firewall; sysctl and SSH hardening; protected site token file.
    - Migration complexity: High. This is the central cookbook and contains several recipes (`nginx`, `security`, `ssl`, and `sites`), ERB templates, data-bag iteration, certificate handling, and platform-specific Fedora assumptions.

- **cache**:
    - Description: Caching services cookbook that installs/enables memcached and Redis with an authenticated Redis instance and a Redis configuration cleanup workaround.
    - Path: `cookbooks/cache`
    - Technology: Chef
    - Key Features: memcached dependency; Redis via `redisio`; Redis on port 6379; Redis password configuration; `/run/redis` PID path; Redis log directory; post-generation configuration editing; service enablement.
    - Migration complexity: Moderate. The service installation is straightforward, but Redis authentication and the imperative configuration workaround need to be replaced with explicit Ansible-managed configuration and idempotent handlers.

- **fastapi-tutorial**:
    - Description: FastAPI application deployment cookbook that installs Python/PostgreSQL prerequisites, clones a Git repository, creates a virtual environment, initializes PostgreSQL, creates an application database/user, and runs Uvicorn through systemd.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef
    - Key Features: Fedora/RHEL and Debian-family package branches; repository revision `main`; Python virtual environment; pip requirements installation; PostgreSQL initialization; `fastapi` database and user; `.env` file; root-owned systemd service on port 8000.
    - Migration complexity: Moderate to high. The application deployment is compact, but database idempotency, application secrets, systemd ownership, and source revision reproducibility require redesign during migration.

### Infrastructure Files

- `Berksfile`: Chef Supermarket and local cookbook dependency declaration. It references local cookbooks plus `nginx ~> 12.0`, `memcached ~> 6.0`, and `redisio ~> 7.2.4`; the lock resolves memcached 6.1.0 and redisio 8.0.0, so dependency constraints should be reconciled before migration.
- `Policyfile.rb`: Defines the `chef-examples` policy and run list for all three local cookbooks. Translate the run-list into Ansible playbook roles and ordered plays.
- `Policyfile.lock.json`: Reproducibility record. It confirms local cookbook versions 1.0.0, memcached 6.1.0, redisio 8.0.0, and selinux 6.2.4. Preserve it as migration evidence, not as an Ansible dependency mechanism.
- `solo.rb`: Chef Solo/local-mode paths, including the data-bag location and encrypted data-bag secret path. Replace with Ansible inventory, group variables, Vault configuration, and controller-side secret handling.
- `solo.json`: Chef run list and global security/SSL attributes. Convert these values into role defaults and environment/group variables.
- `Vagrantfile`: Fedora 42 base box, hostname `chef-nginx`, private IP `192.168.121.10`, forwarded ports 8080/8443, 2 GiB RAM, 2 CPUs, and libvirt provider. It syncs the repository to `/chef-repo` and invokes the shell provisioner.
- `vagrant-provision.sh`: Installs build prerequisites, Chef 18.8.54, Berkshelf, vendors cookbook dependencies, and runs Chef local mode as root. Replace with an Ansible provisioner or a documented `ansible-playbook` command while retaining the Vagrant test topology.
- `data_bags/nginx_sites/*.json`: Three site definitions: `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`, all SSL-enabled with separate `/var/www/...` document roots. Convert to structured Ansible variables.
- `data_bags/nginx_secrets/site.json`: Encrypted Chef data-bag item containing the Nginx site token. Migrate the plaintext-after-decryption value into Ansible Vault or an external secret manager; do not copy the encrypted Chef format into role variables.
- `test/fixtures/encrypted_data_bag_secret`: Chef data-bag decryption secret fixture. Treat as compromised/test-only material and rotate any related real secret.
- `cookbooks/nginx-multisite/templates/` and `files/`: Nginx, security, site, Fail2ban, sysctl templates and static `ci`, `status`, and `test` index pages. Convert ERB to Jinja2 and static files to role files/templates.
- `cookbooks/nginx-multisite/resources/lineinfile.rb`: Custom Chef resource present in the cookbook; inspect and port its behavior if referenced by recipes not covered by the primary entrypoint review.

### Target Details

- **Operating System**: Fedora 42 is explicitly used by the Vagrant base box. The cookbooks also claim Ubuntu 18.04+ and CentOS 7+ support, and FastAPI has Fedora/RHEL versus Debian package branches. The first Ansible target should be Fedora 42 or a supported RHEL-family equivalent; do not assume Ubuntu behavior for firewall, package, service, or Nginx paths without testing.
- **Virtual Machine Technology**: Vagrant with the libvirt provider. The VM has 2 CPUs, 2048 MB RAM, private address `192.168.121.10`, and host forwards for HTTP/HTTPS.
- **Cloud Platform**: Not specified. No AWS, Azure, or GCP configuration was identified.

## Migration Approach

Create an Ansible collection or repository with three roles (`nginx_multisite`, `cache`, and `fastapi_tutorial`) and an environment playbook that preserves the Chef run-list order. Start with explicit Fedora variables, then add Debian-family support only if required. Use handlers for Nginx, Fail2ban, SSH, Redis, PostgreSQL, and systemd reloads. Recreate the Vagrant test flow with Ansible provisioner support and verify both idempotency and service reachability.

### Key Dependencies to Address

- **Nginx cookbook `~> 12.0`**: The local Nginx recipe installs and configures Nginx directly. Replace with `ansible.builtin.package`, `template`, `file`, `service`, and `community.general` or native modules as appropriate; validate Fedora package layout.
- **memcached 6.1.0**: Replace the Chef cookbook with Ansible package/service tasks and an explicit configuration policy. Confirm whether memcached is consumed by the application.
- **redisio 8.0.0**: Replace with an Ansible Redis role or maintained collection role, or implement package/config/service tasks. Preserve port, authentication, PID directory, log directory, and SELinux requirements. Note the Berksfile says `~> 7.2.4` while the lock resolves 8.0.0.
- **selinux 6.2.4**: Assess required labels and booleans for Nginx, Redis, generated certificates, and application directories. Use Ansible SELinux modules and restorecon/semanage where necessary rather than disabling SELinux.
- **PostgreSQL server/client**: Use distribution packages and `community.postgresql` for database/user/grant creation. Replace shell commands and `|| true` with idempotent database modules and explicit credentials.
- **Python, pip, virtualenv, Git, Uvicorn**: Use Ansible package, `ansible.builtin.git`, `ansible.builtin.pip`, and systemd templates. Pin the Git revision and Python dependency set for reproducibility.
- **Fail2ban, UFW, OpenSSL/CA certificates**: Use package/service tasks and templates. On Fedora, verify whether UFW is supported and whether firewalld should be the preferred implementation.
- **Chef encrypted data bags**: Decrypt only during controlled migration, then store the site token in Ansible Vault or an approved external secret backend.

### Security Considerations

- **Hardcoded Redis credential**: `cookbooks/cache/recipes/default.rb` contains `redis_secure_password_123`. Remove it from source history where feasible, rotate it, and store the replacement in Ansible Vault or a secret manager.
- **Hardcoded PostgreSQL credential**: The FastAPI recipe creates user `fastapi` with password `fastapi_password` and writes the same password into a world-readable (`0644`) `.env` file. Rotate it, use Vault, restrict file mode, and consider a dedicated non-root application user.
- **Application privilege**: The systemd service runs Uvicorn as `root`. Migrate to a dedicated service account with only the required filesystem and network permissions.
- **Encrypted data-bag secret and token**: `nginx_secrets/site.json` contains an encrypted token, while `solo.rb` points to a repository test fixture secret. Do not expose or reuse the fixture; rotate the token and use Ansible Vault with `no_log` on secret-bearing tasks.
- **TLS certificates and keys**: Self-signed 2048-bit RSA certificates are generated for all three sites and keys are placed under `/etc/ssl/private` with group `ssl-cert`. Decide whether this remains development-only; production should use managed CA certificates, controlled renewal, correct SELinux labels, and restricted key access.
- **Firewall and SSH hardening**: The intended policy is default-deny with SSH/HTTP/HTTPS allowed, root login disabled, and password authentication disabled. Validate console/key access before applying these tasks, and use Ansible firewall modules rather than shell parsing where possible.
- **Fail2ban/sysctl**: Preserve the templates and test resulting kernel/network settings and jail behavior. Add platform-specific validation and avoid applying security settings without an operational rollback path.
- **Nginx secret file**: The site token is written with mode `0600`, which should be retained. Ensure task output is suppressed and backups do not leak it.

### Technical Challenges

- **Chef data-bag iteration to Ansible data model**: Three site JSON files are discovered dynamically by Chef. Consolidate them into validated lists/maps in group variables or Vault while retaining per-site document roots, names, certificate paths, and content.
- **Platform differences**: The source targets Fedora 42 but declares Ubuntu/CentOS support. UFW, package names, service names, SELinux contexts, and Nginx layout differ. Establish Fedora acceptance tests first and add a separate Debian variable set only when required.
- **Certificate generation idempotency**: Chef checks for both files but uses shell `openssl`. Use Ansible certificate modules or a carefully guarded command, and ensure key permissions, ownership, and renewal semantics are explicit.
- **Redis workaround**: The Chef `ruby_block` deletes several generated Redis directives. Determine why `redisio` emits them and model the desired configuration directly rather than porting an opaque file mutation.
- **Database idempotency and ordering**: PostgreSQL initialization, service startup, role/database creation, application checkout, pip install, and systemd startup must be ordered with handlers and readiness checks. Avoid shell commands that silently succeed on partial failure.
- **External source drift**: The FastAPI repository tracks `main`, and pip installs an unshown requirements file. Pin a commit and establish dependency lock expectations before production migration.
- **Nginx template behavior**: ERB templates and static files were not all reviewed line-by-line. Port them to Jinja2, compare rendered output, and test all three hostnames over HTTP/HTTPS.
- **Vagrant/Ansible integration**: The current VM syncs the entire repository and installs Chef inside the guest. Decide whether Ansible runs from the host or guest and avoid carrying Chef bootstrap dependencies into the new image.

### Migration Order

1. **Priority 1 – Establish target and test harness**: Convert the Vagrant workflow to invoke Ansible against Fedora 42, define inventory, Vault workflow, linting, and idempotency checks.
2. **Priority 2 – `cache`**: Implement memcached and Redis with secret handling and service verification. This is relatively isolated but should be validated before application startup.
3. **Priority 3 – `fastapi-tutorial`**: Implement PostgreSQL, application checkout, virtualenv/dependencies, non-root systemd service, and secret-backed environment configuration.
4. **Priority 4 – `nginx-multisite` security baseline**: Implement packages, Nginx service, Fail2ban, firewall, sysctl, and SSH hardening with a safe access/rollback procedure.
5. **Priority 5 – `nginx-multisite` sites and TLS**: Port templates, site content, data-driven virtual hosts, certificates, links, and token deployment; validate all three sites and reload behavior.
6. **Priority 6 – Cutover and decommissioning**: Run Chef and Ansible in a controlled comparison window, compare rendered configuration and service state, rotate credentials/certificates, then remove Chef bootstrap and data-bag dependencies.

### Assumptions

- Chef is the only source configuration technology in the supplied tree; no Puppet, Salt, or PowerShell modules were identified.
- The three directories under `cookbooks/` are the complete local cookbook inventory.
- Fedora 42 is the primary migration target because it is the explicit Vagrant box; Ubuntu/CentOS support is declared but not independently verified.
- The checked-in static pages and data-bag site definitions are intended to remain part of the deployment.
- The self-signed certificates are for development/testing, as indicated by the provisioning output; production certificate ownership and renewal requirements are not specified.
- The real value of the encrypted Nginx token is not visible in the reviewed files; migration requires authorized secret access and likely rotation.
- The encrypted data-bag fixture is not assumed to be a production secret, but its presence in the repository requires handling as sensitive material.
- The exact contents of the Nginx ERB templates, Fail2ban jail, sysctl policy, and custom `lineinfile` resource require a focused implementation review before final parity sign-off.
- The application repository, its `requirements.txt`, expected health endpoint, and production deployment requirements are external to this repository.
- No cloud provider, load balancer, DNS automation, monitoring, backup, or high-availability requirement is specified.
- Chef dependency behavior should be confirmed because Berksfile constraints and Policyfile lock versions differ, and the Berksfile declares an Nginx dependency that is not represented in the shown lock entries.
- Team coordination should assign separate owners for platform/bootstrap, security/secrets, cache/database, application runtime, and Nginx/TLS; require peer review for firewall/SSH changes and a shared acceptance checklist before cutover.
