# MIGRATION FROM CHEF TO ANSIBLE

This repository is a small Chef Solo/local-mode example environment with three local cookbooks, a Vagrant/libvirt Fedora test VM, Chef data bags, and a multi-service web/application stack. The migration is moderate in implementation risk despite the small module count: the direct Ansible translation is manageable, but secret handling, database idempotency, cross-distribution behavior, generated TLS certificates, and the existing custom Chef resource behavior require validation. A realistic delivery estimate is **2–4 weeks for one engineer**, or **1–2 weeks with two engineers** working in parallel, including playbook development, secret migration, Molecule/integration tests, and cutover documentation.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **nginx-multisite**:
    - Description: Nginx installation and operation for three SSL-enabled virtual hosts (`ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`), with static document roots, site enablement, security configuration, and an encrypted site token deployed under `/etc/nginx/secrets`.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef cookbook
    - Key Features: Nginx service management, generated per-site configuration, self-signed RSA certificates for development, fail2ban, UFW rules, sysctl hardening, SSH root/password-login restrictions, encrypted data bag consumption, and static site files.
    - Ansible shape: A role for nginx installation/configuration, a separate hardening role or role dependency, Jinja2 templates for global/site configuration, handlers for reload/restart, and explicit certificate/secret tasks.

- **cache**:
    - Description: Installs and enables Memcached and Redis, configures a Redis server on port 6379, creates its log directory, and applies a compatibility cleanup to the generated Redis configuration.
    - Path: `cookbooks/cache`
    - Technology: Chef cookbook
    - Key Features: Memcached inclusion, RedisIO-backed Redis setup, Redis authentication, Fedora `/run/redis` PID directory handling, log directory creation, configuration post-processing, and service enablement.
    - Ansible shape: A cache role using distribution-aware package/service variables, `ansible.builtin.package`, `service`, `template`, and a purpose-built Redis configuration rather than a fragile post-install text rewrite.

- **fastapi-tutorial**:
    - Description: Provisions a FastAPI tutorial application from GitHub, installs Python and PostgreSQL system dependencies, creates a Python virtual environment, initializes PostgreSQL, creates the application database/user, writes an environment file, and runs Uvicorn through systemd on port 8000.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef cookbook
    - Key Features: Git checkout of `https://github.com/dibanez/fastapi_tutorial.git` at `main`, Python virtualenv and pip requirements installation, PostgreSQL initialization/service management, database bootstrap, generated systemd unit, and application startup.
    - Ansible shape: An application role plus PostgreSQL tasks, preferably using `community.postgresql` modules and a systemd template; application credentials must move to Ansible Vault or an external secret manager.

**CRITICAL PATH VERIFICATION:**
All module paths above are present in the supplied repository tree. No external cookbooks are listed as modules; they are dependencies and are covered below.

### Infrastructure Files

- `Berksfile`: Chef dependency source and constraints. It declares the three local cookbooks plus external `nginx` `~> 12.0`, `memcached` `~> 6.0`, and `redisio` `~> 7.2.4`; the commented `ssl_certificate` dependency is not active. Replace dependency resolution with Ansible Galaxy requirements and pinned collection/role versions where needed.
- `Policyfile.rb`: Defines the Chef policy name `chef-examples`, local cookbook sources, and the three-cookbook run list. This is the authoritative high-level convergence composition to reproduce in an Ansible site playbook.
- `Policyfile.lock.json`: Locks local cookbook versions at `1.0.0`, Memcached `6.1.0`, RedisIO `8.0.0`, and SELinux `6.2.4`. Note that the lock's RedisIO version conflicts with the Berksfile constraint (`~> 7.2.4`), so dependency intent must be reconciled before migration.
- `solo.rb`: Chef Solo paths, data bag location, encrypted data bag secret path, cache path, and logging configuration. Map these to Ansible inventory, `group_vars`, role paths, Vault files, and controller-side logging.
- `solo.json`: Chef run list and global nginx/security attributes. Convert these values into inventory/group variables and role defaults, with security-sensitive values protected.
- `Vagrantfile`: Defines Fedora 42 (`jtarpley/fedora42_base`) on libvirt, 2 GB RAM, 2 CPUs, private IP `192.168.121.10`, HTTP/HTTPS forwarded ports, and an rsync-mounted repository. Replace the Chef shell provisioner with `ansible_local`, `ansible`, or a documented controller-driven Vagrant provisioner.
- `vagrant-provision.sh`: Installs build tools, pins Chef 18.8.54, installs Berkshelf, vendors dependencies, and runs Chef local mode. It should be retired or reduced to installing Ansible prerequisites and invoking the target playbook.
- `data_bags/nginx_sites/*.json`: Desired virtual-host inventory and document roots for the three cluster-local sites. Convert to structured YAML variables or a data-driven `sites` list.
- `data_bags/nginx_secrets/site.json` and `test/fixtures/encrypted_data_bag_secret`: Chef encrypted secret material. Do not copy this format directly; rotate the token and store the replacement in Ansible Vault or an enterprise secret manager.
- `x2a-rules/38de0362-a900-4c9d-9f03-d1b0e70848d6.md`: Repository migration-rule/documentation input. Review it with the migration owners before finalizing automation conventions; it was not required to identify the Chef modules.

### Target Details

- **Operating System**: Fedora 42 is explicitly used by Vagrant. The cookbooks also claim Ubuntu >=18.04 and CentOS >=7 support, but the implementation contains Fedora/RHEL-specific paths and package behavior. The first Ansible target should be Fedora 42, with Ubuntu/RHEL support treated as a separate validation matrix. If a production OS is not known, do not assume the cookbook support metadata proves compatibility.
- **Virtual Machine Technology**: libvirt-backed Vagrant VM, with 2 CPUs and 2048 MB memory. The private network address is `192.168.121.10`; ports 80/443 are forwarded to host ports 8080/8443.
- **Cloud Platform**: Not specified. No AWS, Azure, or GCP integration is present.

## Migration Approach

### Key Dependencies to Address

- **Ansible core and collections**: Pin a supported Ansible version and use `ansible.posix` for firewall/sysctl/mount-adjacent functionality and `community.general` where required. Use `community.postgresql` for database/user/database privilege management.
- **nginx**: Replace the Chef `nginx` dependency and cookbook resources with Ansible package/service tasks and managed templates. Preserve the three data-driven sites and reload handlers.
- **Memcached 6.1.0**: Replace the locked Chef cookbook with native package/service tasks and an explicit configuration policy. Confirm package/service names on Fedora.
- **RedisIO 8.0.0 and SELinux 6.2.4**: Replace RedisIO with native Redis packages/configuration and Ansible SELinux tasks/policies as necessary. Resolve the Berksfile/Policyfile version mismatch and verify required SELinux labels and ports.
- **PostgreSQL**: Replace shell-based initialization and SQL commands with distribution-aware package/service tasks and `community.postgresql.postgresql_db`, `postgresql_user`, and privilege modules. Ensure tasks are idempotent and execute with appropriate peer authentication/become behavior.
- **Python/Git/application dependencies**: Use package tasks, `ansible.builtin.git`, `ansible.builtin.pip` inside a virtualenv, and a systemd unit template. Pin the application revision instead of tracking `main` for repeatable deployments.
- **Vagrant/libvirt test harness**: Keep the Fedora/libvirt test VM initially, but provision it with Ansible and add repeatable convergence tests. The existing forwarded ports and hostnames should be retained for acceptance testing.

### Security Considerations

- **Hardcoded Redis credential**: `cookbooks/cache/recipes/default.rb` contains `redis_secure_password_123`. Remove it from source, rotate it, store it in Vault/external secret management, and template Redis configuration with restrictive permissions.
- **Hardcoded FastAPI database credential**: The application recipe creates user `fastapi` with password `fastapi_password` and writes it to a world-readable (`0644`) `.env` file. Rotate the credential, use Vault, set restrictive ownership/mode, and consider a dedicated non-root application user.
- **Chef encrypted data bag**: `nginx_secrets/site.json` contains an AES-256-CBC encrypted token and `solo.rb` points to a repository fixture secret. Treat both as sensitive; do not migrate the fixture key or ciphertext as a production secret. Re-encrypt/rotate the token in Ansible Vault or a managed secret store.
- **TLS certificates and private keys**: The SSL recipe generates self-signed certificates and private keys under `/etc/ssl/private` with `root:ssl-cert` ownership. Preserve strict key permissions, but use an approved certificate issuance/renewal process in production. Self-signed certificates are suitable only for the documented development VM.
- **Host hardening**: UFW defaults to deny and permits SSH/HTTP/HTTPS; fail2ban is enabled; root SSH login and password authentication are disabled; sysctl settings are rendered from a template. Implement these with explicit, tested Ansible tasks and ensure the provisioning connection uses a non-root user with sudo before disabling root/password access.
- **Service exposure**: Redis, Memcached, PostgreSQL, and Uvicorn bind behavior must be verified after migration. Ensure cache/database services are not unintentionally reachable from the private network or broader interfaces.
- **Supply-chain controls**: The FastAPI repository tracks `main`, pip installs from its requirements file, and Chef dependencies are externally resolved. Pin Git commits, review Python dependencies, and use approved package mirrors/lock files where possible.

### Technical Challenges

- **Cross-platform package/service differences**: Fedora 42 is the actual test target, while metadata claims Ubuntu and CentOS. Build OS-family variables and test Fedora first; do not blindly port package names or PostgreSQL initialization commands.
- **Chef data bag to Ansible data model**: Dynamic enumeration of `nginx_sites` must become an explicit list/dictionary while preserving all three hostnames, paths, SSL flags, and static content. Validate rendered Nginx configurations before reload.
- **Idempotency gaps in source**: Database creation uses shell commands with `|| true`, and Redis uses a Ruby text-rewrite hack. Replace both with declarative modules/templates and convergence tests.
- **Ordering and service readiness**: RedisIO is installed before its service account is used, PostgreSQL must be initialized before database creation, and systemd must reload after unit changes. Model these dependencies with handlers, `become`, and readiness checks.
- **Nginx configuration semantics**: The cookbook creates Debian-style sites directories on Fedora and symlinks enabled sites. Confirm Fedora’s packaged include paths and preserve the intended default-site removal and reload behavior.
- **Certificate lifecycle**: Generated certificates are currently one-time, 365-day self-signed artifacts. Define whether Ansible should generate development certificates only or integrate with an organizational CA/ACME service.
- **Application operational model**: The service runs Uvicorn as root and installs dependencies on every Chef run. Define a non-root service account, deployment/update policy, health checks, and controlled dependency installation before production cutover.
- **Dependency drift**: Berksfile constraints and the locked Policyfile disagree for RedisIO, and the Berksfile includes dependencies not represented in the Policyfile lock. Establish a new pinned Ansible dependency baseline rather than reproducing accidental Chef resolution.

### Migration Order

1. **Foundation and test harness**: Define Ansible inventory, Fedora connection/become settings, collection requirements, Vault layout, linting, Molecule or Vagrant acceptance tests, and the site playbook equivalent of the Chef run list.
2. **cache**: Migrate Memcached and Redis first because it is isolated and exposes the source’s credential, SELinux, package, and idempotency concerns early.
3. **fastapi-tutorial**: Migrate PostgreSQL, application checkout/virtualenv, credentials, and systemd. Validate database readiness and application health independently of Nginx.
4. **nginx-multisite security baseline**: Implement SSH policy, firewall, fail2ban, sysctl, package installation, and service handlers in a controlled order to avoid locking out the Ansible connection.
5. **nginx-multisite sites and TLS**: Render global/site configuration, deploy static files, migrate the encrypted token, and implement development certificate handling or production certificate integration.
6. **Integration and cutover**: Converge the complete stack, compare service states/configuration and endpoints with Chef, test all three hostnames and forwarded ports, then retire Chef provisioning and update team runbooks.

### Assumptions

- Chef is the only infrastructure-as-code technology in scope; the `.rb` structure, Berksfile, Policyfile, cookbooks, and Chef Solo configuration confirm this.
- The three local cookbook directories are the complete module inventory; external cookbooks are dependencies, not local modules.
- Fedora 42/libvirt is the intended development and validation platform, but the production target OS and deployment topology are not supplied.
- The three `cluster.local` sites are static development/test sites and their content is represented by the files under `cookbooks/nginx-multisite/files/default`.
- SSL certificates are intentionally self-signed for development; production certificate ownership, CA, renewal, and DNS are unspecified.
- The Chef encrypted data bag fixture is available only for testing and must not be treated as a safe production secret. Existing credentials should be considered compromised because they are visible in source and rotated.
- The external FastAPI Git repository, its current `main` branch, requirements, application health endpoint, and release process were not inspected; migration must validate them before production use.
- The Nginx templates, security templates, and static files were not exhaustively audited; exact directives, proxy behavior, and sysctl values require a later focused review before parity sign-off.
- The commented `ssl_certificate` cookbook is not active and should not be recreated unless a separate requirement confirms it is needed.
- The intended network access for Redis, Memcached, PostgreSQL, and port 8000 is not documented; firewall and bind-address decisions require application-owner confirmation.
- The desired Ansible controller architecture, CI system, secret manager, inventory source, and ownership boundaries between platform, security, and application teams are unspecified.
- Team coordination should assign platform ownership of OS/services/firewall, security ownership of Vault/certificates/hardening, and application ownership of FastAPI/database schema and release pinning; each team should approve its role and acceptance tests before cutover.
