# MIGRATION FROM CHEF TO ANSIBLE

This is a small Chef Solo/local-mode repository with three local cookbooks and a Vagrant/libvirt Fedora test environment. The migration is moderate in operational risk rather than scale: the cookbook count is low, but the repository combines web serving, host hardening, TLS generation, caching, PostgreSQL, and application deployment. A focused implementation can be completed in approximately 2–4 weeks, including Ansible role development, secret migration, Fedora validation, and acceptance testing. Production readiness should not be assumed until the plaintext credentials and development certificate behavior are resolved.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

**CRITICAL PATH VERIFICATION:**
Only modules whose paths were present in the repository tree and whose primary entrypoints were reviewed are listed below.

- **nginx-multisite**:
    - Description: Nginx installation and service management for three SSL-enabled virtual hosts, with static site content, security headers/configuration, firewall and SSH hardening, Fail2ban, sysctl settings, and development certificate generation.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef cookbook
    - Key Features: `nginx.conf` and security templates, per-site Nginx configurations, `/etc/nginx/sites-available` and `sites-enabled` links, encrypted data-bag token deployment, UFW default-deny rules, Fail2ban, SSH hardening, and self-signed RSA certificates.

- **cache**:
    - Description: Installs and enables Memcached and Redis, configures a Redis server on port 6379, creates its log directory, and applies a post-generation configuration workaround.
    - Path: `cookbooks/cache`
    - Technology: Chef cookbook
    - Key Features: Memcached dependency, RedisIO dependency, Redis authentication, Fedora `/run/redis` PID path adjustment, Redis service enablement, and a Ruby-based configuration rewrite.

- **fastapi-tutorial**:
    - Description: Provisions a FastAPI tutorial application from Git, installs Python and PostgreSQL prerequisites, creates a virtual environment, initializes PostgreSQL, creates the application database/user, writes `.env`, and manages a systemd Uvicorn service.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef cookbook
    - Key Features: Fedora/RHEL and Debian-family package branching, Git checkout of `https://github.com/dibanez/fastapi_tutorial.git` at `main`, Python virtualenv and requirements installation, PostgreSQL setup, database initialization, and service startup on the configured application port (from attributes).

### Infrastructure Files

- `Berksfile`: Declares the three local cookbooks and external `nginx`, `memcached`, and `redisio` sources. Ansible replaces this dependency resolution with collections/roles and explicit package/service tasks.
- `Policyfile.rb`: Defines the Chef policy name and run list for all three local cookbooks. Its run list becomes play/role orchestration.
- `Policyfile.lock.json`: Locks local cookbook versions and external `memcached` 6.1.0, `redisio` 8.0.0, and transitive `selinux` 6.2.4. Preserve this as migration evidence and pin Ansible collection/role versions separately.
- `solo.rb`: Defines Chef Solo paths, data bags, encrypted data-bag secret location, and logging. Replace with Ansible inventory, `group_vars`, Vault configuration, and controller logging.
- `solo.json`: Defines the run list, SSL paths, and security defaults. Its values should become role defaults or environment-specific variables.
- `Vagrantfile`: Creates a Fedora 42 base VM named `chef-nginx` using libvirt, 2 GiB RAM, 2 CPUs, private address `192.168.121.10`, and HTTP/HTTPS forwarded ports. Adapt provisioning to `ansible_local` or controller-side Ansible.
- `vagrant-provision.sh`: Installs build tooling, Chef 18.8.54 and Berkshelf, vendors dependencies, and runs Chef local mode. It should be removed or retained only as a historical comparison script after Ansible provisioning is validated.
- `data_bags/nginx_sites/*.json`: Defines `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`, their document roots, and SSL enablement. Convert to structured inventory/group variables or per-site YAML data.
- `data_bags/nginx_secrets/site.json` and `test/fixtures/encrypted_data_bag_secret`: Chef encrypted data-bag material for the Nginx site token. Migrate the plaintext-equivalent secret value through Ansible Vault or an external secret manager; do not copy the fixture into the target repository.
- `x2a-rules/f3c92d3c-f3f4-464a-90ca-0c66f5fd6ac8.md`: Repository-side rule/documentation artifact. Review ownership and applicability to the Ansible project before carrying it forward.
- `test/fixtures/` and static files under `cookbooks/nginx-multisite/files`: Test fixtures and static HTML content that require explicit Ansible `copy`/template tasks and test coverage.

### Target Details

- **Operating System**: Fedora 42 is explicit in the Vagrant box and the provisioning script uses `dnf`; cookbook metadata also claims Ubuntu >=18.04 and CentOS >=7. The primary migration target should therefore be Fedora/RHEL-compatible systems, with Debian support treated as a separate validation target. Package names, service names, SELinux behavior, firewall implementation, and PostgreSQL initialization must be tested on the actual production OS.
- **Virtual Machine Technology**: Vagrant with the libvirt provider; 2 CPUs, 2048 MB RAM, private networking, rsync-mounted repository, and forwarded ports.
- **Cloud Platform**: Not specified. No AWS, Azure, or GCP configuration was identified.

## Migration Approach

Create an Ansible project with an inventory for the Vagrant host and future environments, then implement separate roles for `nginx_multisite`, `cache`, and `fastapi_tutorial`. Keep cross-cutting hardening either in the Nginx role initially or, preferably, extract it into a clearly owned `host_security` role once behavior is verified. Use handlers for Nginx, Fail2ban, SSH, sysctl, Redis, PostgreSQL, and systemd reloads. Convert data-bag site iteration into validated variables and use Molecule or equivalent idempotence tests plus Vagrant integration tests.

### Key Dependencies to Address

- **nginx cookbook (~> 12.0 in Berksfile)**: Replace with Ansible `package`, `template`, `file`, `link`, and `service` tasks, or a vetted Ansible Nginx role. Preserve the custom Nginx templates and validate Fedora include paths.
- **memcached 6.1.0**: Replace with the Ansible `package` module and service configuration; define listen address, firewall exposure, and resource settings explicitly because the Chef cookbook defaults are not automatically reproduced.
- **redisio 8.0.0**: Replace with a vetted Redis role or explicit package/configuration tasks. Reproduce port, authentication, PID path, service enablement, SELinux labeling, and the current configuration workaround without relying on shell text mutation where possible.
- **selinux 6.2.4**: Replace with `ansible.posix` SELinux modules and Fedora/RHEL policy/package tasks. Confirm labels for Redis, Nginx content, certificates, and nonstandard paths.
- **PostgreSQL server/client packages**: Use distribution-specific Ansible package names and `community.postgresql` for database/user/database privilege management. Replace the non-idempotent SQL shell commands with declarative tasks.
- **Python, pip, virtualenv, Git, and Uvicorn**: Use package, git, `ansible.builtin.pip`, template, and systemd tasks. Pin application dependencies and preferably pin the Git revision instead of tracking `main`.
- **Chef encrypted data bags**: Replace with `ansible-vault` encrypted variables, HashiCorp Vault, or the organization’s secret manager; define CI retrieval and rotation procedures.

### Security Considerations

- **Hardcoded Redis credential**: `cookbooks/cache/recipes/default.rb` contains `redis_secure_password_123`. Rotate it and place the replacement in Vault/secret-manager data. Do not preserve it in role defaults, Git history, command lines, or logs.
- **Hardcoded PostgreSQL credentials**: The FastAPI cookbook embeds `fastapi_password` in SQL commands and the application `.env`/`DATABASE_URL`. Treat the credential as compromised, rotate it, use `community.postgresql`, and template the environment file with restrictive permissions (preferably `0600`).
- **Encrypted Nginx token**: The Nginx recipe reads the encrypted `site` data bag and writes a token to `/etc/nginx/secrets/site_token` mode `0600`. Migrate the secret semantically, not the Chef ciphertext, and ensure Ansible no-log behavior for secret tasks.
- **TLS certificates and private keys**: Certificates are generated as self-signed 365-day RSA certificates for development and private keys are stored under `/etc/ssl/private` with group `ssl-cert`. Production needs an approved certificate issuance/renewal process, key rotation, permissions, and Ansible Vault or a certificate manager for private material.
- **Host firewall and SSH**: The source sets UFW default deny and allows SSH/HTTP/HTTPS, disables root login and password authentication. On Fedora, UFW availability and behavior may differ; use the approved firewall backend (often firewalld) and validate console/recovery access before applying SSH changes.
- **Fail2ban and sysctl**: Carry over the reviewed templates and tune them for the actual log paths and kernel baseline. Apply sysctl changes with validation and rollback planning.
- **Nginx content and token exposure**: Static content is world-readable by design, while the token is root-only. Confirm that Nginx cannot serve secret directories and add configuration/security regression tests.
- **Privileges and service identity**: FastAPI currently runs as `root`; migrate to a dedicated least-privilege service account, with explicit ownership of the application tree and no writable code path for the service.
- **Supply chain**: The application clones the mutable `main` branch and installs unconstrained `requirements.txt` contents. Pin a commit and dependency lock, verify repository provenance, and define offline/reproducible build expectations.

### Technical Challenges

- **Chef resource semantics to Ansible idempotence**: The Ruby `execute` blocks and `ruby_block` configuration rewrite are imperative and partly tolerate failure. Replace them with declarative modules and explicit convergence checks; test repeated runs.
- **Fedora versus cookbook metadata mismatch**: Metadata advertises Ubuntu/CentOS but the Vagrant image is Fedora 42. Package names, Nginx paths, UFW, PostgreSQL initialization, Redis paths, and SELinux policy need platform-specific design and acceptance testing.
- **Nginx virtual-host layout**: The cookbook creates Debian-style `sites-available`/`sites-enabled` directories on Fedora and relies on custom templates. Confirm that `nginx.conf` includes the enabled files and preserve the three hostnames and roots.
- **Database initialization and application ordering**: PostgreSQL must be installed, initialized, started, and reachable before database creation and application startup. Use handlers/health checks and `community.postgresql` rather than shell commands.
- **TLS behavior**: Self-signed certificates are suitable only for the Vagrant demonstration. Define production certificate ownership, renewal, SANs, and trust expectations before migration sign-off.
- **Data model conversion**: Chef data bags are dynamic collections. Define a schema for site records and validate required fields such as hostname, document root, SSL state, certificate source, and content source.
- **Testing gap**: The repository provides Vagrant fixtures but no visible Ansible tests. Build convergence, service health, Nginx syntax, port/firewall, certificate, secret-permission, and application smoke tests.
- **Port and DNS expectations**: Hostnames are documented but the commented `/etc/hosts` provisioning means name resolution may depend on the operator. Make DNS or test-host mapping explicit in the test plan.

### Migration Order

1. **Foundation and inventory**: Reproduce the Fedora/libvirt test host, establish Ansible project conventions, secret handling, package/service facts, and baseline idempotence checks.
2. **cache**: Migrate Memcached and Redis first as a bounded service role, including authentication, SELinux, logs, and service health checks.
3. **fastapi-tutorial**: Migrate PostgreSQL and the application deployment after secrets, service accounts, Git pinning, and database provisioning are defined.
4. **nginx-multisite base and static sites**: Install Nginx, migrate templates and site data, deploy static content, and validate all three virtual hosts.
5. **Security hardening and TLS productionization**: Apply firewall, SSH, Fail2ban, sysctl, certificate/private-key controls, and final access tests. This ordering avoids locking out operators while the host is still being converted.
6. **Cutover and decommissioning**: Compare Chef and Ansible outputs, run repeated convergence and rollback tests, obtain application/security approval, then retire Chef provisioning and Berkshelf artifacts.

Estimated delivery: 2–4 weeks for one engineer familiar with the platform, or 3–6 weeks with review, security approval, cross-OS support, and production certificate/secret integration. The critical path is secret remediation, Fedora validation, and acceptance testing rather than the number of cookbooks.

### Assumptions

- The three directories under `cookbooks/` are the complete intended local cookbook inventory.
- The locked Policyfile is authoritative for the reviewed dependency versions, although the Berksfile and lock contents differ in some dependency details (notably `nginx` is declared in Berksfile but not represented in the shown Policyfile lock).
- The target remains Linux and must at least support Fedora/RHEL-family behavior; Ubuntu/CentOS metadata is compatibility information, not proof of tested support.
- `fastapi_tutorial` attributes are the source of the application path, repository, branch, and port, but the actual port value was not reviewed from a recipe using it; confirm it before implementation.
- The external FastAPI repository and its `requirements.txt` are trusted and available during provisioning; no vendored source or lockfile is present here.
- PostgreSQL version, production topology, backup policy, migrations, and database retention requirements are unspecified and must be supplied by the application owner.
- The three site records are the complete current virtual-host set; production DNS, traffic volume, upstream applications, and access-log/monitoring requirements are unspecified.
- Self-signed certificates are development-only and must not be promoted to production.
- The Chef encrypted data-bag secret fixture is not a safe production secret and may not decrypt the visible token without the correct key; secret rotation is required.
- The desired Ansible execution model (controller-side SSH, `ansible_local`, AWX/Automation Controller, or CI) is unspecified.
- Cloud, load balancer, external DNS, centralized logging, monitoring, backup, and disaster-recovery integrations are not present in the reviewed files.
- Existing production hosts may contain state not represented by these cookbooks; inventory discovery and a pre-cutover backup are required.
- Team ownership is assumed to be split among platform/security, database/application, and web infrastructure owners. Each owner should approve the translated role behavior and runbook before cutover.
