# MIGRATION FROM CHEF TO ANSIBLE

This is a small Chef Solo repository with three local cookbooks executed together: an Nginx multi-site/security stack, caching services, and a FastAPI/PostgreSQL application. The target migration is moderate in operational risk rather than size: the cookbook count is low, but the repository combines service installation, firewall and kernel hardening, TLS material, encrypted data bags, database credentials, application deployment, and a Vagrant-based Fedora test environment. A reasonable delivery estimate is 2–4 weeks for one engineer (including validation and documentation), or 1–2 weeks of implementation with a second week for security and compatibility testing. The migration should preserve behavior first, then remove development-only secrets and improve idempotency and platform portability.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

**CRITICAL PATH VERIFICATION:**
Only modules whose paths are present in the repository tree are listed below. External cookbooks are dependencies, not local modules.

- **nginx-multisite**:
    - Description: Installs and manages Nginx as a hardened multi-site web server, creates three SSL-enabled virtual hosts, publishes static site content, and configures host-level security controls.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef
    - Key Features: Nginx and systemd service management, generated per-site server blocks, HTTP-to-HTTPS redirects, self-signed certificates for development, encrypted data-bag token deployment, Fail2ban, UFW rules, SSH hardening, sysctl hardening, security headers, rate limits, gzip, and static content.
    - Ansible shape: One role or a small role group for Nginx, TLS, sites, and host hardening; use `template`, `package`, `service`, `file`, `copy`, `ansible.posix.firewalld`/platform-appropriate firewall modules, `ansible.posix.sysctl`, and `community.general.ini_file` or templates.

- **cache**:
    - Description: Installs and enables Memcached and Redis, configures a Redis server on port 6379 with password authentication, creates the Redis log directory, and applies a compatibility cleanup to the generated Redis configuration.
    - Path: `cookbooks/cache`
    - Technology: Chef
    - Key Features: Memcached cookbook inclusion, Redisio integration, Redis password, `/run/redis` PID directory for Fedora behavior, SELinux-related dependency, custom log directory, and post-generation configuration rewrite.
    - Ansible shape: A cache role using native package/service/template tasks or supported community roles; model Redis configuration explicitly rather than reproducing the Ruby `ruby_block` hack, and test SELinux labels and service names on the target OS.

- **fastapi-tutorial**:
    - Description: Provisions a FastAPI tutorial application from Git, installs Python and PostgreSQL prerequisites, initializes PostgreSQL where required, creates a Python virtual environment, installs application requirements, creates a PostgreSQL database/user, writes an environment file, and runs Uvicorn as a systemd service on port 8000.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef
    - Key Features: Fedora/RHEL versus non-RHEL package branching, PostgreSQL initialization, Git checkout of `https://github.com/dibanez/fastapi_tutorial.git` at `main`, virtualenv, pip requirements, database bootstrap, systemd unit, automatic restart, and configurable application path/port.
    - Ansible shape: Application, PostgreSQL, and systemd tasks in a role or separate coordinated roles; use `community.postgresql.postgresql_user` and `postgresql_db` with idempotent state rather than shell commands.

### Infrastructure Files

- `Berksfile`: Chef Supermarket and local cookbook dependency declarations. It lists local `nginx-multisite`, `cache`, and `fastapi-tutorial`, plus external `nginx ~> 12.0`, `memcached ~> 6.0`, and `redisio ~> 7.2.4`; the commented `ssl_certificate` dependency is not active. Replace with Ansible collections/role requirements and pin collection versions.
- `Policyfile.rb`: Defines the `chef-examples` policy and run list for all three local cookbooks. Its run list is the source execution boundary to reproduce in the Ansible site playbook.
- `Policyfile.lock.json`: Locks local cookbook versions at 1.0.0 and resolves `memcached 6.1.0`, `redisio 8.0.0`, and `selinux 6.2.4`. Note that the lock differs from the Berksfile Redis constraint and does not lock the declared Nginx cookbook, indicating dependency drift or an unused declaration.
- `solo.rb`: Chef Solo paths, data-bag location, cache path, logging, and encrypted data-bag secret path. Map these to Ansible inventory, `group_vars`, Vault, and role paths.
- `solo.json`: Chef run list plus Nginx certificate paths and security defaults. Convert to version-controlled non-secret variables with secure overrides.
- `Vagrantfile`: Fedora 42 base box, hostname, private IP `192.168.121.10`, ports 80/443 forwarded to 8080/8443, libvirt provider with 2 GB RAM and 2 CPUs, and rsync of the repository to `/chef-repo`.
- `vagrant-provision.sh`: Installs Chef 18.8.54 and Berkshelf, downloads/vendors dependencies, and runs Chef local mode as root. Replace with an Ansible provisioner or an explicit `ansible_local`/host-based Vagrant provisioner and remove Chef bootstrap dependencies.
- `data_bags/nginx_sites/*.json`: Three site definitions (`ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`) with document roots and SSL enabled. Convert to a list/map of site variables.
- `data_bags/nginx_secrets/site.json`: Encrypted Chef data-bag token consumed by the Nginx role. Migrate the plaintext-at-runtime value to Ansible Vault or an external secret manager; do not copy the encrypted Chef representation as an Ansible secret.
- `test/fixtures/encrypted_data_bag_secret`: Chef encrypted-data-bag key fixture. Treat as compromised test material until proven otherwise; rotate any associated real secret and exclude it from production deployment.
- `x2a-rules/2c55146e-17d6-479b-aff1-5ffb43e5c180.md`: Repository rule/documentation artifact. Review its policy requirements during playbook design; it was not needed to identify the configuration modules.

### Target Details

- **Operating System**: The tested target is Fedora 42 (`jtarpley/fedora42_base`) with `dnf`, Fedora-specific PostgreSQL initialization, `/run/redis`, and Fedora Nginx module paths. Cookbook metadata additionally claims Ubuntu >=18.04 and CentOS >=7, but the implementation is not uniformly portable: UFW and `/var/log/auth.log` are Debian-oriented, while Fedora normally uses firewalld and `/var/log/secure`. Select and test a supported target, preferably Fedora/RHEL-compatible, before generalizing.
- **Virtual Machine Technology**: Vagrant with the libvirt provider; 2 vCPUs and 2048 MB memory. The private test network is `192.168.121.10`.
- **Cloud Platform**: Not specified. No AWS, Azure, GCP, or cloud metadata integration is present.

## Migration Approach

### Key Dependencies to Address

- **Ansible core and collections**: Pin tested versions in `requirements.yml`; likely use `ansible.posix` for sysctl/firewall-related functionality and `community.postgresql` for database management.
- **Nginx**: Replace the declared Chef Nginx dependency and local package resource with Ansible package/service tasks and maintained Nginx templates. Validate Fedora module includes and site enablement paths.
- **Memcached 6.1.0**: Replace the Chef `memcached` cookbook with native package/service/configuration tasks or a pinned Ansible role. Confirm required bind address and memory settings, which are not visible in the reviewed local recipe.
- **Redisio 8.0.0**: Replace with native Redis package/service/configuration tasks or a maintained role. Preserve password authentication, port, PID path, logging, and SELinux behavior. Resolve the Berksfile `~> 7.2.4` versus lockfile 8.0.0 discrepancy before migration.
- **SELinux 6.2.4**: Preserve enforcing-mode compatibility and file contexts for Redis, Nginx content, certificates, and application paths. Prefer `ansible.posix.sefcontext`/`restorecon` rather than disabling SELinux.
- **PostgreSQL and Python**: Use distribution packages, `ansible.builtin.git`, `ansible.builtin.pip`/virtualenv, and `community.postgresql` modules. Pin the application revision instead of tracking `main` for reproducibility.
- **systemd**: Generate a unit with `template`, call `daemon_reload`, and use `systemd` with enabled/started state. Ensure service ordering after PostgreSQL and network readiness.
- **Vagrant/libvirt**: Replace shell-installed Chef tooling with Ansible provisioning while retaining the Fedora/libvirt test harness and port mappings for acceptance tests.

### Security Considerations

- **Hardcoded credentials**: The cache cookbook contains the Redis password `redis_secure_password_123`; the FastAPI recipe contains PostgreSQL password `fastapi_password` in SQL and the `.env` file. Move both to Ansible Vault or an external secret manager, rotate them, and never place them in task arguments that can leak through logs.
- **Database idempotency and privilege**: Existing `psql` commands run through `sudo` and suppress errors with `|| true`, which can hide failures and is not safely idempotent. Use PostgreSQL modules, least-privilege users, and controlled `pg_hba.conf` rules.
- **Encrypted data-bag token**: Nginx reads an encrypted `site` token and writes it to `/etc/nginx/secrets/site_token` mode 0600. Preserve root-only access, use `no_log: true` for secret tasks, and use Ansible Vault/external secret lookup. The corresponding encryption key fixture must not be treated as a production secret store.
- **TLS certificates and private keys**: Development certificates are generated as self-signed RSA 2048 certificates for all three sites, with keys under `/etc/ssl/private` and group `ssl-cert`. Decide whether production will use an enterprise CA, ACME, or another certificate service; protect keys and avoid automatic self-signed certificates outside development.
- **Network hardening**: Preserve TLS 1.2/1.3, HSTS, security headers, Nginx request limits, Fail2ban, SSH root-login/password-auth disabling, sysctl anti-spoofing and redirect controls, and default-deny firewall behavior. Validate that the firewall implementation is correct for Fedora/RHEL; do not blindly run UFW there.
- **Application exposure**: Uvicorn binds to `0.0.0.0:8000` and runs as root. Prefer a dedicated non-root service account, bind locally behind Nginx where appropriate, and explicitly decide whether port 8000 should be firewalled.
- **Supply chain**: The app is cloned from an external GitHub `main` branch and installs unconstrained requirements. Pin a commit/tag and use a controlled dependency lock or artifact source.
- **File and template safety**: Preserve restrictive modes for keys and secrets, use validation (`nginx -t`, systemd checks, PostgreSQL connectivity), and avoid exposing secret values in check output.

### Technical Challenges

- **Chef resource semantics to Ansible idempotency**: Chef `include_recipe`, notifications, `ruby_block`, shell commands, and `|| true` do not translate one-for-one. Build explicit desired-state tasks and handlers, especially for Redis config cleanup and PostgreSQL initialization.
- **Platform mismatch**: The Vagrant target is Fedora while security recipes use UFW and an Ubuntu-style auth log. Implement OS-family variables and choose firewalld/journald paths for Fedora/RHEL, with a separately tested Debian path only if required.
- **Nginx configuration correctness**: Three generated site files, symlinks, custom include directories, and multiple templates must be migrated together. Run `nginx -t` before reload and retain a rollback path so a bad template does not interrupt all sites.
- **TLS lifecycle**: Self-signed development generation is easy to reproduce but unsuitable for production. Define certificate ownership, renewal, deployment, and reload behavior before splitting environments.
- **Secret conversion**: Chef encrypted data bags and a fixture key have a different cryptographic and operational model from Ansible Vault. Perform a controlled secret re-entry/rotation rather than attempting format conversion.
- **Application reproducibility**: The recipe depends on remote source state, pip requirements, database initialization, and a root-owned service. Pin source/dependencies, define migrations if needed, and add health checks before declaring deployment successful.
- **Dependency drift**: Berksfile, metadata, and Policyfile do not fully agree: Nginx is declared externally but not in local metadata or the lock, and Redis versions differ. Establish the actual runtime dependency graph from a successful Chef run before freezing Ansible requirements.
- **Unverified source behavior**: The FastAPI repository contents, Nginx data-bag token use, and exact dependency configuration were not opened in this high-level survey. Acceptance testing must validate these assumptions.

### Migration Order

1. **Foundation and test harness**: Capture a known-good Fedora/Vagrant baseline, inventory variables, Ansible collection pins, check mode expectations, and backup/rollback procedures.
2. **cache**: Migrate Memcached and Redis first because it is comparatively isolated, then validate service accounts, SELinux, authentication, and ports. Remove hardcoded Redis credentials during this phase.
3. **fastapi-tutorial**: Migrate packages, PostgreSQL, application checkout, virtualenv, database/user provisioning, environment secrets, and systemd. Add a health check and run the app as a dedicated user.
4. **nginx-multisite security and TLS**: Migrate host hardening and firewall carefully before enabling enforcement, then Nginx base configuration, certificates, site data, static content, and secret token handling. Validate each site and both forwarded ports.
5. **Integration and cutover**: Run repeated convergences, reboot tests, failure/rollback tests, TLS and firewall checks, and side-by-side comparison with Chef. Retire Chef only after Ansible produces equivalent service and security state.

### Assumptions

- The repository is a Chef Solo/local-mode project; no Chef Server, roles, environments, or additional external data sources are present.
- The three local cookbooks are the complete intended migration scope.
- Fedora 42/libvirt is the primary acceptance platform because it is the only explicit runtime platform in the repository.
- Ubuntu and CentOS support declarations represent intended compatibility, not proof that the current implementation works on those systems.
- The three `nginx_sites` entries are the complete production/test site inventory and all currently require SSL.
- The checked-in static files under the Nginx cookbook are intended to remain the site content.
- Self-signed certificates are development behavior; production certificate requirements have not been specified.
- The encrypted data-bag token and database/Redis passwords may be test values, but they must be treated as sensitive until rotated and confirmed otherwise.
- The external FastAPI Git repository and its `requirements.txt` are available at deployment time; its application contract and health endpoint were not inspected.
- No application database schema migration, backup, replication, monitoring, DNS automation, or cloud integration is represented in the reviewed files.
- The exact desired firewall exposure for PostgreSQL, Redis, Memcached, and FastAPI port 8000 is unspecified; default to localhost/private access unless requirements say otherwise.
- The current Chef run order is the behavioral baseline, but Chef dependency resolution may have installed resources not obvious from the local recipes.
- Teams should assign separate owners for platform/security, cache/database, application deployment, and Nginx/TLS; maintain a conversion matrix from each Chef resource/template to its Ansible task/handler and require security review before production cutover.
