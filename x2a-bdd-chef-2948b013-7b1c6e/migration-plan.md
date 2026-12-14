# MIGRATION FROM CHEF TO ANSIBLE

This repository is a small Chef Solo/local-mode deployment targeting a Fedora 42 Vagrant/libvirt VM. The migration scope is three local cookbooks, their templates and data bags, and the supporting Chef/Vagrant bootstrap. The main functional areas are an Nginx multi-site web tier, Redis/Memcached caching, and a FastAPI/PostgreSQL application. The estimated effort is **2–4 weeks for an experienced engineer**, including implementation, secret redesign, Fedora validation, and functional/security testing; allow additional time if production certificate, DNS, or application-service requirements are not represented here.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **nginx-multisite**:
    - Description: Nginx web server configuration for three SSL-enabled static sites, with shared security hardening, site-specific roots, HTTP-to-HTTPS redirects, and development self-signed certificates.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef
    - Key Features: Nginx installation and service management, templated `nginx.conf` and virtual hosts, `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`, security headers, TLS 1.2/1.3, rate limiting, Fail2ban, UFW commands, SSH hardening, sysctl settings, encrypted data bag token deployment, and static test content.

- **cache**:
    - Description: Installs and configures Memcached and Redis, including a Redis server on port 6379, service enablement, logging, and a Redis password.
    - Path: `cookbooks/cache`
    - Technology: Chef
    - Key Features: Inclusion of external `memcached` and `redisio` cookbooks, Redis authentication, Fedora-specific PID directory handling, Redis configuration cleanup workaround, `/var/log/redis`, and service enablement.

- **fastapi-tutorial**:
    - Description: Installs a FastAPI tutorial application from Git, creates a Python virtual environment, provisions local PostgreSQL, and runs the application as a systemd service.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef
    - Key Features: Fedora/RHEL and Debian-family package branching, PostgreSQL initialization, repository checkout at `main`, pip dependency installation, database/user creation, `.env` generation, Uvicorn on the configured port (attribute default is not shown in the reviewed attribute file beyond the cookbook’s use), and systemd service management.

**CRITICAL PATH VERIFICATION:**
The three cookbook paths above were present in the supplied repository tree. Their primary entrypoints and relevant central recipes were reviewed. No Puppet modules, Salt states, or PowerShell modules were identified.

### Infrastructure Files

- `Berksfile`: Declares the three local cookbooks plus external `nginx ~> 12.0`, `memcached ~> 6.0`, and `redisio ~> 7.2.4`. Ansible replaces this dependency resolution with collections, roles, and native modules.
- `Policyfile.rb`: Defines the Chef policy and run list for all three local cookbooks.
- `Policyfile.lock.json`: Locks local cookbook versions at 1.0.0 and external dependencies including `memcached 6.1.0`, `redisio 8.0.0`, and `selinux 6.2.4`. Preserve this as migration evidence, not as an Ansible runtime dependency.
- `solo.rb`: Configures Chef Solo paths, data bags, encrypted data bag secret location, and logging. Its secret path must be replaced by Ansible Vault or an enterprise secret manager.
- `solo.json`: Supplies the run list and security/SSL attributes, including disabling root SSH login and password authentication.
- `Vagrantfile`: Defines Fedora 42, hostname `chef-nginx`, private IP `192.168.121.10`, HTTP/HTTPS forwarded ports, 2 GB RAM, 2 CPUs, libvirt, and an rsync-mounted repository.
- `vagrant-provision.sh`: Installs build dependencies, Chef 18.8.54 and Berkshelf, vendors cookbooks, and runs Chef locally. Replace with an Ansible provisioner or an Ansible-compatible Vagrant provision step.
- `data_bags/nginx_sites/*.json`: Defines the three site names, document roots, and SSL enablement. These become group/host variables or a structured site list.
- `data_bags/nginx_secrets/site.json`: Contains an encrypted site token. The required decryption key is not in the reviewed repository.
- `test/fixtures/encrypted_data_bag_secret`: Chef encrypted-data-bag test secret material; handle as sensitive and rotate or retire during migration.
- `x2a-rules/3de8127a-0533-479d-afe9-3ec0611355a0.md`: Supporting rule/documentation file; assess ownership and applicability before carrying it into the Ansible repository.

### Target Details

- **Operating System**: Fedora 42, explicitly specified by Vagrant. The cookbooks also claim support for Ubuntu >=18.04 and CentOS >=7, but the implementation is most clearly exercised on Fedora/RHEL-family systems. Ansible roles should initially target Fedora/RHEL package and service behavior, with cross-platform support treated as a separate test objective.
- **Virtual Machine Technology**: Vagrant with the `libvirt` provider; 2 vCPUs and 2048 MB RAM. The private network address is `192.168.121.10` and ports 80/443 are forwarded to host ports 8080/8443.
- **Cloud Platform**: Not specified. No AWS, Azure, or GCP configuration was identified.

## Migration Approach

Create an Ansible project with an inventory for the Vagrant VM, a site playbook, and separate roles (or clearly separated task files) for `nginx-multisite`, `cache`, and `fastapi-tutorial`. Move data-bag records into validated YAML variables, use Jinja2 templates for the existing Nginx and systemd configuration, and use handlers for Nginx/Fail2ban/SSH/sysctl/systemd reloads. Establish Molecule or equivalent Fedora integration tests before decommissioning Chef.

### Key Dependencies to Address

- **Nginx cookbook 12.x / package `nginx`**: Replace with `ansible.builtin.package`, a maintained Nginx role if desired, and explicit configuration templates. Validate Fedora include paths and service behavior.
- **Memcached cookbook 6.1.0**: Replace with package/service tasks and an explicit Memcached configuration policy; confirm whether Memcached is actually consumed by the application.
- **redisio cookbook 8.0.0**: Replace with a reviewed Redis role or native package/template/service tasks. Preserve port 6379, PID path, logging, and authentication semantics, but do not copy the password into Git.
- **selinux 6.2.4**: Replace with `ansible.posix.selinux`, `semanage`/`community.general.sefcontext` where required, and validation of labels for Nginx, Redis, certificates, and application paths.
- **PostgreSQL packages and initialization**: Replace Chef shell commands with idempotent `ansible.builtin.package`, service, `community.postgresql.postgresql_user`, and `postgresql_db` tasks. Install and use the PostgreSQL Ansible collection and a suitable Python PostgreSQL driver.
- **Python/Git/Uvicorn dependencies**: Use package, Git, virtualenv, and pip tasks. Pin the application revision and preferably use a locked requirements file rather than installing an unbounded repository `main` branch.
- **Vagrant/libvirt bootstrap**: Replace Chef installation and Berkshelf vending with an Ansible Vagrant provisioner or a documented `ansible-playbook` command. Keep the VM definition as a test harness, not as application configuration.

### Security Considerations

- **Hardcoded Redis credential**: `cookbooks/cache/recipes/default.rb` contains `redis_secure_password_123`. Remove it from source, rotate it, store it in Ansible Vault or an external secret manager, and template Redis configuration with restrictive permissions.
- **Hardcoded PostgreSQL credentials**: The FastAPI recipe creates user `fastapi` with password `fastapi_password` and writes the same value into a world-readable (`0644`) `.env` file. Rotate the credential, use Vault/secret-manager data, set restrictive ownership/mode, and make database creation idempotent.
- **Chef encrypted data bag**: The Nginx token is represented by AES-256-CBC encrypted data-bag content in `data_bags/nginx_secrets/site.json`; the decryption key is referenced from `test/fixtures/encrypted_data_bag_secret`. Do not migrate the Chef ciphertext/key blindly. Re-encrypt or replace the token in Ansible Vault/external secret storage and audit repository history.
- **TLS certificates and private keys**: The current development path generates self-signed RSA certificates and stores keys under `/etc/ssl/private` with group `ssl-cert`. Production migration must define certificate issuance/renewal, key distribution, permissions, and rotation; do not treat self-signed certificates as production TLS.
- **SSH hardening**: Root login and password authentication are disabled. Implement with an idempotent `sshd_config` template/drop-in, validate with `sshd -t`, and ensure an administrative key-based access path exists before restarting SSH.
- **Firewall and Fail2ban**: The cookbook installs Fail2ban and attempts to enable UFW. UFW is not the normal Fedora firewall mechanism, so confirm whether firewalld/nftables is active and migrate to an explicit least-privilege policy for SSH, HTTP, and HTTPS. Preserve and test Fail2ban jails.
- **Nginx controls**: Preserve TLS protocol restrictions, HSTS, security headers, hidden-file rules, request-size/timeouts, and rate limits, but review the restrictive 1 KB client body limit and the use of `unsafe-inline` in CSP before production adoption.
- **Privilege and service identity**: The FastAPI service runs as `root`; create a dedicated non-login application user and restrict application, virtualenv, log, and `.env` access. Validate SELinux contexts and systemd sandboxing options.
- **Supply-chain controls**: The application is cloned from GitHub at the mutable `main` branch and pip installs dependencies at provisioning time. Pin a commit and dependency hashes, scan dependencies, and define repository/network trust requirements.

### Technical Challenges

- **Chef resource semantics versus Ansible idempotence**: The Redis `ruby_block`, shell-based PostgreSQL commands with `|| true`, and `sed` SSH edits conceal state and can report success after partial failure. Replace them with purpose-built Ansible modules and explicit checks.
- **Fedora-specific service and firewall behavior**: The source mixes Ubuntu-oriented UFW with Fedora 42 and uses Fedora-specific Redis PID handling. Validate package names, systemd units, firewalld/nftables, SELinux labels, and Nginx include locations on the target image.
- **Data-bag-driven dynamic sites**: Convert three JSON data bags into a typed list/map and preserve deterministic creation of roots, content, certificates, vhost files, symlinks, and reload handlers. Add schema validation so a missing certificate or document root fails early.
- **Certificate lifecycle**: Self-signed generation is suitable for the Vagrant demo only. Production requirements for trusted certificates, DNS names, renewal, and secret delivery are absent and must be resolved with stakeholders.
- **Application readiness and reverse proxying**: The reviewed Nginx site configurations serve static files; no confirmed proxy mapping to FastAPI port 8000 is present. Determine whether the FastAPI service is independently accessed or must be exposed through Nginx before implementing the target design.
- **External cookbook behavior**: Important defaults from `memcached`, `redisio`, `nginx`, and `selinux` are not present in this repository. Capture the resulting runtime configuration before replacing them and test service ownership, paths, and SELinux behavior.
- **Cross-platform claims**: Metadata claims Ubuntu and CentOS support, while the tested Vagrant target is Fedora. Either narrow the supported matrix or add explicit CI coverage for each supported OS family.
- **Test and rollback coverage**: The repository exposes a Vagrant smoke-test environment but no evident automated acceptance suite. Add checks for services, ports, TLS, site content, credentials, firewall state, SSH access, and application health before cutover.

### Migration Order

1. **Priority 1 – Inventory and target baseline**: Reproduce the Fedora 42 Vagrant host in Ansible inventory, capture current Chef outputs, decide firewall/certificate/secret policies, and establish linting plus integration tests.
2. **Priority 2 – `nginx-multisite`**: Migrate package/service, security baseline, templates, three site data records, static files, and handler behavior. This is the most visible module and establishes the common variable and secret patterns.
3. **Priority 3 – `cache`**: Migrate Memcached and Redis after resolving the password and SELinux/firewall design. Validate Redis configuration and service startup without the Chef `ruby_block` workaround.
4. **Priority 4 – `fastapi-tutorial`**: Migrate PostgreSQL, application checkout, virtualenv, dependencies, systemd, and secret configuration. This has the greatest application and data risk and should follow the platform baseline.
5. **Priority 5 – Parallel validation and cutover**: Run Chef and Ansible in separate disposable VMs, compare effective configurations, perform security tests, then switch the Vagrant/provisioning workflow and document rollback.

For one engineer, a reasonable schedule is 2–3 days for discovery/design, 4–7 days for Nginx/security, 2–4 days for cache, 4–7 days for PostgreSQL/FastAPI, and 3–5 days for integration, hardening, documentation, and handover. Parallel work by a platform engineer and application owner can shorten elapsed time, but secrets and production certificate decisions remain gating items.

### Assumptions

- The supplied tree is the complete relevant repository; no additional Chef roles, environments, CI pipelines, production inventories, or application source are available here.
- The three directories under `cookbooks/` are the complete local cookbook inventory and are all in the active Policyfile run list.
- The locked external cookbook versions are authoritative for the observed Chef run, although `Berksfile` and the lock file show a Redis constraint/version mismatch that must be reconciled during baseline capture.
- Fedora 42 is the primary migration target because it is explicitly selected by Vagrant; Ubuntu/CentOS support is unverified.
- The encrypted data-bag secret key is not assumed available to the migration team and must be rotated or obtained through an approved secure process.
- The site token’s consuming application/configuration is not visible in the reviewed files; its required format and rotation procedure need confirmation.
- The three sites are static-content sites and all currently request SSL, but the business requirement for public DNS and trusted certificates is unknown.
- The FastAPI repository, its application entrypoint, requirements, database migrations, and health endpoint are external to this repository and must be inspected separately before production migration.
- The intended FastAPI port is derived from an attribute used by the recipe, but the complete/default `service_port` value was not visible in the reviewed attribute file; confirm it before implementation.
- The desired relationship between Nginx and FastAPI is ambiguous: the reviewed Nginx templates do not clearly proxy requests to port 8000.
- UFW may be a deliberate requirement or an unsuitable Ubuntu carryover on Fedora; the target firewall implementation must be decided rather than copied mechanically.
- Self-signed certificates and Vagrant port forwarding are development/test behavior, not production deployment requirements.
- PostgreSQL is intended to be local to the application VM, and no HA, backup, migration, or external database requirements are represented.
- No cloud provider, container platform, load balancer, DNS automation, monitoring, or centralized logging integration was identified.
- Ansible control-node access, SSH keys, supported Ansible version, collection mirrors, and secret-management platform must be selected by the coordinating team.
- Team ownership should be divided among platform/security (OS, SSH, firewall, SELinux, secrets), web/platform (Nginx and certificates), caching, and application/database owners; each owner should approve the Ansible role contract and acceptance tests before Chef is retired.


## Verification Appendix

The module inventory has been checked against the supplied repository tree and Chef entrypoint convention:

| Module entry | Existing directory | Primary Chef entrypoint |
|---|---|---|
| `cache` | `cookbooks/cache` | `cookbooks/cache/recipes/default.rb` |
| `fastapi-tutorial` | `cookbooks/fastapi-tutorial` | `cookbooks/fastapi-tutorial/recipes/default.rb` |
| `nginx-multisite` | `cookbooks/nginx-multisite` | `cookbooks/nginx-multisite/recipes/default.rb` |

Each of these three directories is a separate MODULE INVENTORY entry above. No Puppet `manifests/init.pp` files or PowerShell `.psd1` module manifests are present in the supplied tree, so no additional module entries are required.