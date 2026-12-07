# MIGRATION FROM CHEF TO ANSIBLE

This repository is a small Chef Solo/local-mode environment with three first-party cookbooks, a Vagrant/libvirt Fedora test VM, Chef Policyfile/Berkshelf dependency management, data bags, and a shell-based provisioning workflow. The migration is modest in module count but moderate in implementation risk because it combines Nginx multi-site TLS/security hardening, Redis and Memcached, a PostgreSQL-backed FastAPI service, encrypted data-bag material, and several imperative shell workarounds. A realistic delivery estimate is approximately 2–4 weeks for one engineer, or 1–2 weeks for a small team, including implementation, secret rotation/validation, Vagrant or equivalent test coverage, and service cutover. This estimate assumes the current development-oriented self-signed certificates and locally hosted application remain in scope.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **nginx-multisite**:
    - Description: Nginx installation and configuration for three SSL-enabled static virtual hosts (`test.cluster.local`, `ci.cluster.local`, and `status.cluster.local`), including site content, TLS certificates, security headers, firewalling, Fail2ban, SSH hardening, and sysctl settings.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef cookbook
    - Key Features: Nginx service management, generated per-site configuration, HTTP-to-HTTPS redirects, TLS 1.2/1.3, HSTS, CSP and other security headers, UFW rules, Fail2ban, encrypted site token deployment, and self-signed certificate generation.
    - Migration shape: An Ansible role with separate task files for Nginx, sites, TLS, and host security; Jinja2 templates; loop-driven site variables; handlers for reload/restart; and vaulted secret input.

- **cache**:
    - Description: Caching layer that installs/configures Memcached and Redis, enables Redis, creates its log directory, sets Redis authentication and runtime directory behavior, and removes selected generated Redis configuration directives through an imperative workaround.
    - Path: `cookbooks/cache`
    - Technology: Chef cookbook
    - Key Features: Memcached dependency, RedisIO dependency, Redis password, `/run/redis` PID directory, log directory ownership, Redis enablement, and post-generation configuration cleanup.
    - Migration shape: An Ansible role using package/service tasks and either a maintained Redis configuration template or carefully scoped `lineinfile`/`blockinfile` tasks. The current Redis workaround must be understood and tested before reproducing it.

- **fastapi-tutorial**:
    - Description: Installs Python 3, pip, Git, PostgreSQL and development libraries; clones the FastAPI tutorial repository; creates a virtual environment; installs application requirements; initializes PostgreSQL on Fedora/RHEL; creates a database/user; writes an environment file; and runs Uvicorn as a systemd service on port 8000.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef cookbook
    - Key Features: Cross-family package selection for Fedora/RHEL versus other platforms, Git checkout at the `main` revision, Python virtualenv, PostgreSQL initialization and service, application database provisioning, systemd unit, and automatic service restart behavior.
    - Migration shape: An application role with OS-family package variables, PostgreSQL role/dependency, `community.postgresql` database/user modules, virtualenv/dependency tasks, a systemd template, and handlers. The service should be changed from root execution and plaintext credentials to a dedicated account and vaulted configuration where feasible.

**CRITICAL PATH VERIFICATION:**

Only paths present in the supplied repository tree and confirmed by reading their primary entrypoints are included above. The three local cookbooks are run by `Policyfile.rb`, `Policyfile.lock.json`, and `solo.json`.

### Infrastructure Files

- `Berksfile`: Chef Supermarket source, local cookbook paths, and declared external cookbook constraints (`nginx`, `memcached`, and `redisio`; an `ssl_certificate` dependency is commented out). Replace with Ansible Galaxy requirements, collection requirements, and role-level dependency documentation.
- `Policyfile.rb`: Defines the `chef-examples` policy and run list for all three local cookbooks. Its run list becomes the initial Ansible site playbook role order.
- `Policyfile.lock.json`: Locks local cookbook versions and external dependencies: `memcached` 6.1.0, `redisio` 8.0.0, and transitive `selinux` 6.2.4. Use this as the baseline behavior/version inventory, not as a direct Ansible dependency source.
- `solo.rb`: Chef Solo paths, including cookbooks, data bags, cache, and the encrypted data-bag secret at `test/fixtures/encrypted_data_bag_secret`. Replace with Ansible inventory, group variables, role paths, and Vault/key handling.
- `solo.json`: Current run list and host security/Nginx defaults, including certificate directories, Fail2ban/UFW enablement, root-login disablement, and password-authentication disablement. These settings should become explicit Ansible variables with documented defaults.
- `Vagrantfile`: Fedora 42 base box, hostname `chef-nginx`, private IP `192.168.121.10`, ports 80/443 forwarded to 8080/8443, and a libvirt VM with 2 GB RAM and 2 CPUs. Retain or replace with an Ansible provisioner for repeatable integration tests.
- `vagrant-provision.sh`: Installs Fedora build prerequisites, pins Chef 18.8.54, installs Berkshelf, vendors dependencies, and runs Chef local mode as root. Replace with an Ansible provisioner or bootstrap only; do not retain Chef installation in the target workflow.
- `data_bags/nginx_sites/*.json`: Three site definitions, each with a document root and SSL enabled flag. Convert to structured inventory/group/host variables or a role variable list.
- `data_bags/nginx_secrets/site.json`: Chef encrypted data bag containing the Nginx site token. Decrypt/rotate as necessary and migrate to Ansible Vault or an external secret manager; do not commit decrypted content.
- `cookbooks/*/templates`, `files`, and `attributes`: Source material for Jinja2 templates, static site files, and role defaults. Preserve behavior while converting ERB interpolation and Chef resource notifications to Jinja2 variables and Ansible handlers.

## Target Details

- **Operating System**: Fedora 42 is the explicit integration-test target in `Vagrantfile`. The cookbooks also declare support for Ubuntu 18.04+ and CentOS 7+, and use Fedora/RHEL package names and PostgreSQL initialization commands. The Ansible baseline should explicitly target Fedora/RHEL-family systems first, with a separately tested Debian/Ubuntu variable map. CentOS 7 and Ubuntu 18.04 are legacy platforms and should not be assumed supported without validation.
- **Virtual Machine Technology**: Vagrant using the libvirt provider; 2 CPUs and 2048 MB memory. The migration can keep Vagrant/libvirt for acceptance testing, but production VM technology is not specified.
- **Cloud Platform**: Not specified. No AWS, Azure, GCP, metadata-service, or cloud provisioning configuration was identified.
- **Network/application endpoints**: The test VM uses `192.168.121.10`; HTTP/HTTPS are forwarded to host ports 8080/8443; the FastAPI service listens on `0.0.0.0:8000`, although no Nginx proxying to that service was found in the reviewed entrypoints.

## Migration Approach

### Key Dependencies to Address

- **Ansible core and collections**: Establish a supported Ansible version and pin `ansible.posix` for firewall/sysctl/mount-like operations, `community.general` where required, and `community.postgresql` for database management.
- **Nginx cookbook 12.0**: Replace with an in-house Nginx role or a vetted Ansible Galaxy role, retaining the repository's custom templates and site loop. Validate Fedora package layout and module includes.
- **memcached cookbook 6.1.0**: Replace with explicit package, configuration, service, and firewall tasks or a vetted role. Confirm the required bind/listen behavior, which is not visible in the reviewed local cookbook.
- **redisio cookbook 8.0.0**: Replace with an Ansible Redis role or controlled native tasks/templates. Preserve authentication, service enablement, `/run/redis`, logging, and SELinux behavior. Review why the Chef recipe removes replication-related directives before implementing an equivalent.
- **selinux cookbook 6.2.4**: Treat SELinux as a first-class Fedora/RHEL concern. Add policy/context tasks only where needed and test Nginx, Redis, certificate, document-root, and log access in enforcing mode.
- **PostgreSQL and Python runtime**: Use distribution packages and `community.postgresql`; ensure PostgreSQL initialization differs correctly between Fedora/RHEL and Debian/Ubuntu. Pin the Git revision rather than relying indefinitely on `main`, and use a lockable Python dependency strategy where possible.
- **Chef data bags and Policyfile**: Convert policy/run-list ordering into a site playbook and inventory variables. Replace encrypted data bags with Ansible Vault or an organization-approved external secret backend.
- **OpenSSL/certificates**: Current certificates are generated locally with OpenSSL and are self-signed for development. Decide whether production requires ACME/Let’s Encrypt or externally managed certificates before implementation.

### Security Considerations

- **Hardcoded Redis credential**: `cookbooks/cache/recipes/default.rb` contains `redis_secure_password_123`. Remove it from source history where policy requires, rotate it, and store the replacement in Vault/external secrets. Restrict Redis binding and firewall access explicitly; the reviewed recipe does not establish a network exposure policy.
- **Hardcoded PostgreSQL credentials**: `fastapi-tutorial` embeds `fastapi_password` in SQL commands and the application `.env` file, which is mode `0644`. Rotate the database password, use Vault, set restrictive permissions, and avoid shell command interpolation; use idempotent PostgreSQL modules instead of `|| true` SQL commands.
- **Root application service**: The FastAPI systemd unit runs Uvicorn as `root` and binds to all interfaces. Create a dedicated service account, restrict listening/proxy exposure, and define filesystem permissions and systemd hardening options.
- **Encrypted site token**: `data_bags/nginx_secrets/site.json` contains an encrypted token using Chef data-bag encryption. The key path is exposed in `solo.rb` and the test fixture exists in the repository tree. Audit repository access, rotate the token if the secret/key was exposed, and migrate per-module secrets to Vault with CI-safe retrieval.
- **TLS certificates and private keys**: Per-site keys are placed under `/etc/ssl/private` with `root:ssl-cert` ownership and mode `0640`; certificate generation uses self-signed RSA 2048 certificates. Preserve least privilege, avoid logging secret material, and replace development certificates for production.
- **Nginx security policy**: Preserve TLS protocol restrictions, HSTS, CSP, frame/content/referrer headers, hidden-file denial, and HTTP-to-HTTPS redirects, but review the CSP use of `unsafe-inline` and the legacy `X-XSS-Protection` header. Validate cipher compatibility before carrying it forward.
- **Host hardening**: UFW defaults to deny and permits SSH/HTTP/HTTPS; Fail2ban is enabled; root SSH login and password authentication are disabled; sysctl hardening is templated. Sequence firewall changes safely to avoid lockout, test console access, and ensure the Fedora firewall implementation is appropriate rather than assuming UFW is the preferred RHEL control plane.
- **File and template permissions**: Retain restrictive modes for keys and tokens, and verify Nginx/Redis/PostgreSQL service account ownership. Do not expose generated `.env` files or private keys through Ansible facts, verbose logs, or CI artifacts.

### Technical Challenges

- **Chef resource semantics and idempotence**: Several actions are shell commands (`sed`, `openssl`, `ufw`, `psql`) and some suppress errors with `|| true`. Replace them with idempotent modules and explicit changed/failed conditions, then test repeated runs.
- **Cross-platform behavior**: The source mixes Fedora/RHEL and Debian/Ubuntu package names, service names, firewall tools, and PostgreSQL initialization. Begin with Fedora 42, then add platform-specific variables and acceptance tests rather than claiming universal support.
- **Nginx configuration layout**: The source creates Debian-style `sites-available`/`sites-enabled` directories on Fedora and includes both `conf.d` and `sites-enabled`. Preserve the intended layout only after validating the Fedora package's include paths and avoid duplicate/default server conflicts.
- **Dynamic data-bag iteration**: Nginx and TLS recipes enumerate all data-bag items. Convert the three known sites into a typed list/map and define validation for hostname, document root, SSL flag, certificate path, and content source.
- **Certificate lifecycle**: The current `not_if` behavior creates certificates once and never renews them. Decide ownership and renewal before migration; development self-signed behavior is not sufficient for production.
- **Redis generated configuration workaround**: The Ruby block edits a generated Redis config to remove selected replication directives. This may reflect a package/cookbook incompatibility and could be unsafe to reproduce blindly. Capture the desired Redis topology and use a supported configuration template.
- **Application deployment drift**: Cloning `main` and installing an unconstrained `requirements.txt` can change behavior between runs. Pin the revision and dependency artifacts, add health checks, and define upgrade/rollback procedures.
- **Testing and cutover**: Current validation is largely Vagrant output and manual URLs. Add Ansible check mode where meaningful, Molecule or equivalent role tests, service health checks, Nginx config validation, TLS checks, database connectivity checks, and a parallel-run comparison before retiring Chef.
- **Potential missing integration**: The reviewed Nginx site configuration serves static roots; it does not show reverse proxying to FastAPI on port 8000. Confirm whether these are intentionally separate services or whether the migration must add an application upstream.

### Migration Order

1. **Foundation and test harness**: Inventory the Fedora 42 Vagrant target, establish Ansible collections/version pins, create inventory/group variables, and reproduce baseline package/service facts without changing production.
2. **fastapi-tutorial**: Implement PostgreSQL, Python virtualenv, application checkout, dedicated service account, systemd unit, and vaulted database configuration. It has a clear boundary but exposes important credential and idempotence issues.
3. **cache**: Migrate Memcached and Redis after deciding the intended Redis configuration and network exposure. Validate SELinux, persistence, authentication, service startup, and repeatability.
4. **nginx-multisite security and TLS**: Migrate host hardening and Nginx base configuration first, then certificates and site templates/static content. Apply firewall changes late in each test run and verify SSH access.
5. **Integration and cutover**: Run all roles in the Policyfile-equivalent order, compare ports, services, files, permissions, headers, certificates, logs, and application/database behavior, then perform staged replacement and secret rotation.

## Assumptions

- The three directories under `cookbooks/` are the complete first-party Chef module inventory; no Puppet, Salt, PowerShell, or additional Chef cookbooks are present in the supplied tree.
- `Policyfile.rb` and `solo.json` represent the intended execution order: Nginx, cache, then FastAPI, although the services have limited explicit cross-role integration.
- Fedora 42 is a development/test target, not necessarily the production OS; production OS, topology, sizing, DNS, and persistence requirements are not specified.
- The external cookbook behavior is inferred from lock metadata and local calls; external cookbook source was not present and must be functionally validated during migration.
- The encrypted data-bag secret fixture and any encryption key handling may be test-only, but their exposure status is unknown and requires security review.
- `fastapi_password` and `redis_secure_password_123` are example credentials or active credentials; they must be treated as compromised until confirmed otherwise and rotated.
- The GitHub FastAPI repository, its `main` branch, `requirements.txt`, and application entrypoint `app.main:app` are external dependencies and were not audited here.
- The three static site files under the cookbook `files/default` tree are the intended content for the corresponding data-bag sites; content ownership and release workflow are not specified.
- Self-signed certificates are acceptable only for development. Production certificate authority, DNS validation, renewal, and trust distribution are unresolved.
- UFW is currently used even though Fedora commonly uses firewalld; the target firewall standard must be decided with operations/security teams.
- No cloud provider, production secrets backend, monitoring, backup, load balancing, or rollback platform is specified. These should be confirmed before the implementation estimate is treated as a committed schedule.
- Team coordination should assign separate owners for platform/security hardening, Nginx/TLS, data services, and FastAPI deployment; require peer review for firewall, SSH, secret, and certificate changes; and use the Vagrant/libvirt environment as a shared acceptance baseline before production promotion.
