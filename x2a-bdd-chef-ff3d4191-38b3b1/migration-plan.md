# MIGRATION FROM CHEF TO ANSIBLE

This is a small Chef Solo/local-mode repository containing three local cookbooks, a Vagrant/libvirt development environment, and a locked set of external Chef dependencies. The migration is moderate in implementation risk rather than scale: the inventory is small, but the nginx cookbook combines multi-site configuration, development TLS generation, encrypted data bags, firewall/SSH hardening, and custom templates. The FastAPI and cache cookbooks also contain application/database credentials and imperative workarounds that should be redesigned rather than translated line-for-line. A focused team should be able to complete an initial Ansible implementation in approximately 2–4 weeks, including role development, secret migration, Fedora validation, and parity testing; production hardening and deployment integration may add 1–2 weeks.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

**CRITICAL PATH VERIFICATION:**
Only modules whose paths are present in the supplied repository tree are included below.

- **nginx-multisite**:
    - Description: Nginx web server configuration for three SSL-enabled virtual hosts (`ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`), with static site content, security headers/configuration, fail2ban, firewall rules, SSH hardening, and development certificate generation.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef cookbook
    - Key Features: Nginx service and configuration templates, data-driven virtual hosts, `/etc/nginx/sites-available` and `sites-enabled` links, self-signed RSA certificates, encrypted site token deployment, fail2ban, UFW rules, sysctl settings, disabled root SSH login, and disabled SSH password authentication.
    - Migration target: Ansible role, likely split into `nginx_multisite`, `security_hardening`, and optionally `tls` sub-roles/tasks for ownership and testing.

- **cache**:
    - Description: Installs and configures Memcached and Redis, including a Redis server on port 6379, service enablement, logging, and a compatibility cleanup of generated Redis configuration.
    - Path: `cookbooks/cache`
    - Technology: Chef cookbook
    - Key Features: External `memcached` and `redisio` cookbooks, Redis password authentication, Fedora PID-directory override to `/run/redis`, Redis log directory, SELinux-related dependency, and an imperative configuration cleanup workaround.
    - Migration target: Ansible role using native package, template, service, and Redis modules/tasks; replace the post-generation file rewrite with an explicit managed configuration where possible.

- **fastapi-tutorial**:
    - Description: Provisions a Python FastAPI tutorial application from GitHub, installs Python and PostgreSQL prerequisites, creates a virtual environment, installs requirements, creates a PostgreSQL database/user, and runs Uvicorn through systemd on port 8000.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef cookbook
    - Key Features: Fedora/RHEL and Debian-family package branches, PostgreSQL initialization, Git checkout of `https://github.com/dibanez/fastapi_tutorial.git` at `main`, virtualenv, pip installation, systemd unit, and local PostgreSQL database setup.
    - Migration target: Ansible application role with explicit package/service/database tasks, a pinned application revision, a systemd template, and Ansible Vault-backed database credentials.

### Infrastructure Files

- `Berksfile`: Chef dependency source and local cookbook declarations. It references Supermarket cookbooks `nginx ~> 12.0`, `memcached ~> 6.0`, and `redisio ~> 7.2.4`; the lock resolves the cache-related dependencies separately. Replace with `requirements.yml` only if using Ansible Galaxy roles, otherwise implement the required functionality in repository roles.
- `Policyfile.rb`: Defines the Chef policy name `chef-examples`, local cookbook paths, and the run list for all three cookbooks. Its run list maps directly to the initial Ansible playbook role order.
- `Policyfile.lock.json`: Reproducibility lock. It records local cookbook version `1.0.0`, `memcached 6.1.0`, `redisio 8.0.0`, and `selinux 6.2.4`. Preserve this information in migration documentation and test against equivalent package/role versions.
- `solo.rb`: Chef Solo configuration, cookbook and data bag paths, cache path, and encrypted data bag secret path. Its data-bag behavior must be replaced by Ansible Vault or an external secrets manager.
- `solo.json`: Chef run list and global attributes for SSL paths and security behavior. Convert these into group/host variables with secure values separated from non-secret configuration.
- `Vagrantfile`: Fedora 42 base box, hostname `chef-nginx`, private IP `192.168.121.10`, forwarded HTTP/HTTPS ports, 2 GB RAM, 2 CPUs, libvirt provider, and rsync of the repository to `/chef-repo`. It is the primary local validation harness and can be adapted to install Ansible or invoke an Ansible control node.
- `vagrant-provision.sh`: Installs Ruby/Chef 18.8.54 and Berkshelf, vendors dependencies, and runs Chef local mode as root. Replace with an Ansible provisioning path; retain Fedora package and connectivity checks as migration smoke tests.
- `data_bags/nginx_sites/*.json`: Declarative site inventory for the three virtual hosts, document roots, and SSL enablement. Convert to a list/map in Ansible variables.
- `data_bags/nginx_secrets/site.json`: Encrypted Chef data bag item containing the Nginx site token. Convert and rotate it rather than copying the Chef ciphertext into Ansible.
- `test/fixtures/encrypted_data_bag_secret`: Chef data bag decryption key fixture. Treat as compromised test material if it has ever been used outside isolated testing; do not place it in the Ansible repository or CI logs.
- `x2a-rules/65428b0d-57cd-4a66-b0c4-d3d8a7e1e886.md`: A repository-adjacent rules/documentation file whose operational role is not established by the reviewed configuration. Determine ownership before migration and preserve or retire it explicitly.

### Target Details

- **Operating System**: Fedora 42 is explicitly selected by `Vagrantfile`. Cookbook metadata also claims Ubuntu >=18.04 and CentOS >=7 support, and the FastAPI recipe has Fedora/RHEL versus Debian branches. The first Ansible target should be Fedora 42; cross-platform support should be a deliberate follow-up. Validate the UFW assumption because Fedora commonly uses firewalld rather than UFW.
- **Virtual Machine Technology**: Vagrant with the libvirt provider; 2 CPUs and 2048 MB memory. The private guest address is `192.168.121.10`.
- **Cloud Platform**: Not specified. No AWS, Azure, GCP, or cloud-init configuration is present.

## Migration Approach

### Key Dependencies to Address

- **Nginx**: Chef `nginx` is declared as `~> 12.0` but is not directly included by the local cookbook recipes; the local cookbook installs the package itself. Use Ansible package/service tasks and managed templates, and verify Fedora's Nginx layout and service name.
- **Memcached 6.1.0**: Resolved through the Chef lock via `memcached ~> 6.0`. Replace the external cookbook with Fedora package/service configuration, including bind address and any required limits.
- **Redis/redisio 8.0.0**: The Berksfile constraint says `~> 7.2.4`, while the lock resolves `8.0.0`; resolve this version discrepancy before cutover. Use an Ansible Redis role or explicit tasks, preserve authentication, PID path, service enablement, and SELinux behavior.
- **SELinux 6.2.4**: Pulled by `redisio`; on Fedora, retain SELinux enforcing compatibility and create required file contexts/ports using Ansible modules rather than disabling SELinux.
- **PostgreSQL**: Installed from the Fedora/RHEL package branch and initialized with `postgresql-setup --initdb`. Use `community.postgresql` plus package/service tasks, and make initialization idempotent.
- **Python and application dependencies**: Python 3, pip, venv, Git, and the remote repository's `requirements.txt`. Pin the Git revision and ideally lock Python dependencies to avoid deploying an uncontrolled `main` branch.
- **Fail2ban, firewall, OpenSSL/CA certificates, SSH, sysctl**: Replace package and imperative Chef resources with Ansible packages, templates, `ansible.posix.firewalld` or `community.general.ufw` as appropriate, `ansible.posix.sysctl`, and `ansible.builtin.lineinfile`/templates. Select one firewall implementation for Fedora.
- **Chef data bags and encrypted data bags**: Replace with `group_vars`/`host_vars` for public site metadata and Ansible Vault or an enterprise secret manager for the token and database passwords.
- **Systemd**: Render the FastAPI unit with a handler for daemon reload, then enable/start it using Ansible service tasks.

### Security Considerations

- **Hardcoded Redis credential**: `cookbooks/cache/recipes/default.rb` contains `redis_secure_password_123`. Move it to Vault/external secret storage, rotate it, and template Redis configuration with restrictive permissions.
- **Hardcoded PostgreSQL credentials**: The FastAPI recipe creates user `fastapi` with password `fastapi_password` and writes the same value into a world-readable (`0644`) `.env` file. Treat the credential as exposed, rotate it, store the environment file at least `0600`, and use `community.postgresql.postgresql_user` and `postgresql_db` with Vault variables.
- **Database command injection/idempotence risk**: PostgreSQL creation is performed through shell commands with `|| true`, masking errors and making state verification weak. Replace with idempotent PostgreSQL modules and avoid secrets in command arguments.
- **Chef encrypted data bag**: `data_bags/nginx_secrets/site.json` contains an encrypted token and `test/fixtures/encrypted_data_bag_secret` contains the decryption fixture. Do not attempt a mechanical ciphertext conversion; retrieve the plaintext through an approved process, rotate it, and re-encrypt in Ansible Vault or a secret manager.
- **TLS certificates and private keys**: The cookbook generates self-signed 2048-bit certificates for each site under `/etc/ssl/certs` and keys under `/etc/ssl/private`. These are explicitly development certificates, not a production PKI solution. Use managed certificate deployment or ACME/enterprise PKI in production, keep keys `0600`/appropriate group-readable, and avoid regenerating certificates unexpectedly.
- **SSH hardening**: Root login and password authentication are disabled. Preserve this only after confirming that key-based administrative access is established, and validate the rendered `sshd_config` before restarting SSH.
- **Firewall and fail2ban**: Default-deny behavior allows SSH/HTTP/HTTPS. Confirm administrative source restrictions and use Fedora's supported firewall stack. Test fail2ban jails so the migration does not lock out operators.
- **Nginx token and configuration permissions**: The token is written to `/etc/nginx/secrets/site_token` with mode `0600`; preserve this ownership and sensitivity. Review all templates for accidental logging or exposure.
- **Application privilege**: FastAPI currently runs as `root`. Create a dedicated service account, make the application directory owned by that account, and use systemd hardening options unless compatibility testing proves otherwise.

### Technical Challenges

- **Chef data-driven resources to Ansible loops**: Nginx sites are enumerated from data bags at converge time. Build a normalized `nginx_sites` variable and ensure site files, document roots, links, certificates, and reload handlers are all driven from the same list.
- **Fedora versus Debian assumptions**: The cookbook creates Debian-style site directories on Fedora and installs UFW despite the Fedora base image. Verify actual package names, Nginx include behavior, firewall backend, SELinux labels, PostgreSQL commands, and service names on Fedora 42.
- **Imperative configuration workarounds**: Redis uses a Ruby block to delete generated directives. Determine why those directives are incompatible, then manage the intended Redis configuration directly instead of reproducing a fragile text mutation.
- **TLS migration semantics**: Existing self-signed certificates are generated only if files do not exist. Define whether Ansible should preserve existing development certificates, replace them deterministically, or integrate with a real certificate authority.
- **Application reproducibility**: The application tracks Git `main` and installs an unconstrained requirements file. Pin a commit and dependency artifact before production migration, and test Uvicorn startup, database connectivity, and port 8000.
- **Configuration ownership and handler ordering**: Nginx, fail2ban, sysctl, SSH, and systemd changes require coordinated validation and delayed/immediate handlers. Use check mode, syntax validation, and staged service restarts.
- **External cookbook behavior is implicit**: The lock includes behavior from `memcached`, `redisio`, and `selinux` not visible in this repository. Capture current effective configuration before replacing them and compare service/package defaults during acceptance testing.
- **Test coverage**: No cookbook test suites are shown. Add Molecule or equivalent Fedora integration tests for idempotence, listeners, virtual hosts, TLS files, firewall rules, Redis/Memcached, PostgreSQL, and FastAPI health.

### Migration Order

1. **Foundation and inventory**: Establish an Ansible collection/repository layout, Fedora 42 inventory, Vault workflow, linting, Molecule/integration harness, and a baseline capture of current Chef-managed state.
2. **cache**: Migrate Memcached and Redis first because it is relatively isolated, while resolving the redisio 7.2.4 versus locked 8.0.0 discrepancy and validating SELinux/service behavior.
3. **fastapi-tutorial**: Migrate PostgreSQL, application checkout, virtualenv, systemd, and database configuration after secrets and service conventions are established. Add a health check and non-root service account.
4. **nginx-multisite security foundation**: Implement packages, SELinux-compatible paths, firewall, fail2ban, sysctl, and SSH hardening in a staged role. Validate out-of-band access before enabling lockout-related settings.
5. **nginx-multisite sites and TLS**: Migrate Nginx templates, three site definitions, static content, secret token, certificates, and reload handlers. Perform end-to-end HTTP/HTTPS and certificate tests.
6. **Cutover and decommissioning**: Run Chef and Ansible in comparison mode where practical, perform an idempotence pass, switch ownership to Ansible, remove Chef bootstrap dependencies, and retain Vagrant as a regression environment or replace it with the team's standard test platform.

### Assumptions

- The supplied tree is complete and the three directories containing `metadata.rb` and `recipes/default.rb` are the only local cookbooks requiring migration.
- The intended initial target is the Fedora 42 Vagrant guest, not an undocumented production platform.
- The three `nginx_sites` data bag entries are the complete intended virtual-host inventory.
- The static HTML files under `cookbooks/nginx-multisite/files/default` are development content and do not require an application build pipeline.
- Self-signed certificates are suitable only for local development; production certificate ownership and renewal are not specified.
- The Chef encrypted data bag plaintext is not available in the reviewed files, so secret rotation/recovery must be coordinated with the system owner.
- The FastAPI repository, its `main` branch, requirements, application module (`app.main`), and port 8000 remain valid; this was not independently inspected.
- No cloud provider, production inventory, DNS management, load balancer, CI/CD system, monitoring, backup policy, or rollback process is defined in the repository.
- The current Chef run order is the intended dependency order, although the policy run list does not itself document readiness checks between services.
- Existing service data may exist outside the repository; migration must include backup/restore and preservation checks for Redis and PostgreSQL before replacement.
- UFW is assumed by the cookbook but may not be the supported Fedora firewall implementation; platform owners must approve the firewall design.
- The repository's `x2a-rules` Markdown file is not understood to be executable configuration; its ownership and migration relevance require confirmation.
- Ansible controller connectivity, privilege escalation, Python availability, and secret distribution mechanisms are not specified and must be established during foundation work.
