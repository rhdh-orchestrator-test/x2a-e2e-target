# MIGRATION FROM CHEF TO ANSIBLE

This repository is a small Chef Solo/local-mode demonstration stack with three local cookbooks, three active run-list entries, external cookbook dependencies, Vagrant/libvirt test infrastructure, and encrypted data-bag handling. The target migration is moderate in implementation risk rather than scale: approximately 1–2 weeks for a production-ready Ansible conversion by one engineer, or 2–4 weeks including validation, security remediation, team review, and documentation. The highest-risk areas are secret handling, the deliberately destructive security changes, Redis configuration workarounds, PostgreSQL/application credentials, and preservation of the multi-site Nginx behavior.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **cache**:
    - Description: Installs and configures Memcached and Redis caching services, including a Redis server on port 6379, a Redis log directory, service enablement, and a post-configuration workaround for redisio-generated configuration.
    - Path: `cookbooks/cache`
    - Technology: Chef
    - Key Features: Memcached dependency, Redis via redisio, Redis password authentication, `/run/redis` PID directory, SELinux-related compatibility, configuration cleanup, enabled services.

- **fastapi-tutorial**:
    - Description: Prepares a Python FastAPI tutorial application host with Python tooling, PostgreSQL, a checked-out application repository, a virtual environment, Python requirements, a PostgreSQL database/user, an environment file, and a systemd-managed Uvicorn service.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef
    - Key Features: Fedora/RHEL and Debian-family package branching, PostgreSQL initialization, Git deployment, virtualenv creation, database provisioning, systemd service, Uvicorn bound to all interfaces.

- **nginx-multisite**:
    - Description: Builds an Nginx reverse/web-serving host for three SSL-enabled cluster-local sites, with static site content, per-site virtual host configuration, development certificates, firewall and SSH hardening, Fail2ban, sysctl settings, and an encrypted site token.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef
    - Key Features: Nginx configuration and service management, `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`, site roots and static files, self-signed certificates, UFW rules, Fail2ban, SSH hardening, encrypted data-bag secret deployment.

**CRITICAL PATH VERIFICATION:**
The three module paths above were present in the supplied repository tree and their primary `recipes/default.rb` entrypoints were read. No Puppet modules, Chef cookbooks using another nested module structure, PowerShell modules, or Salt states were identified.

### Infrastructure Files

- `Berksfile`: Declares the three local cookbooks plus external `nginx` (~> 12.0), `memcached` (~> 6.0), and `redisio` (~> 7.2.4). The migration should replace these cookbook relationships with Ansible roles/collections and native modules.
- `Policyfile.rb`: Defines the Chef policy name and active run list: `nginx-multisite`, `cache`, and `fastapi-tutorial`.
- `Policyfile.lock.json`: Locks local cookbooks at 1.0.0 and resolves `memcached` 6.1.0, `redisio` 8.0.0, and `selinux` 6.2.4. Notably, the lock resolves redisio 8.0.0 despite the Berksfile's 7.2.4-compatible constraint; preserve the tested versions only as migration reference, not as Ansible dependencies.
- `Berksfile`: Runtime dependency installation source and vendor workflow for Chef.
- `solo.rb`: Chef Solo paths, data-bag location, cache location, and encrypted data-bag secret path. These map to Ansible inventory, role paths, vaulted variables, and deployment configuration.
- `solo.json`: Run list, Nginx certificate/key directories, and security defaults. These values should become explicit group/host variables.
- `Vagrantfile`: Fedora 42 base box, libvirt provider, 2 GB RAM/2 CPUs, private IP `192.168.121.10`, HTTP/HTTPS forwarding, and rsync of the repository.
- `vagrant-provision.sh`: Installs Chef 18.8.54 and Berkshelf, vendors dependencies, and runs Chef local mode. Replace with Ansible provisioner or an Ansible-compatible Vagrant provision step.
- `data_bags/nginx_sites/*.json`: Defines the three site names, document roots, and SSL enablement.
- `data_bags/nginx_secrets/site.json`: Chef encrypted data-bag representation of the Nginx site token.
- `test/fixtures/encrypted_data_bag_secret`: Local Chef decryption key fixture; treat as sensitive and do not carry it into the Ansible repository or CI artifacts.
- `cookbooks/nginx-multisite/templates/` and `files/`: Nginx, security, Fail2ban, sysctl, and site templates plus static index pages that must become Ansible templates/files.
- `x2a-rules/943a525b-842a-401a-9b98-08be49befad3.md`: Repository-adjacent rule/documentation file; review its operational requirements before finalizing generated roles, even though it is not an active Chef module.

### Target Details

- **Operating System**: The test target is Fedora 42 (`jtarpley/fedora42_base`) using `dnf`, systemd, Fedora-style PostgreSQL initialization, and Fedora Nginx conventions. Cookbook metadata also claims Ubuntu >=18.04 and CentOS >=7, but the actual tested provisioning path is Fedora. The first Ansible target should be Fedora/RHEL-family Linux; cross-platform support should be an explicit follow-up rather than assumed.
- **Virtual Machine Technology**: Vagrant with the libvirt provider; 2 vCPUs and 2 GB RAM.
- **Cloud Platform**: Not specified. No AWS, Azure, or GCP deployment configuration is present.

## Migration Approach

Create an Ansible project with an inventory for the Vagrant host, roles such as `nginx_multisite`, `cache`, and `fastapi_tutorial`, and a top-level site playbook preserving the Chef run-list order. Use `ansible.builtin.package`, `service`, `template`, `copy`, `file`, `systemd`, `git`, `user`, `command`/`shell` only where unavoidable, and `community.postgresql` for database/user operations. Convert Chef data bags into structured group variables and Ansible Vault-encrypted variables. Keep development-only self-signed certificate generation separate from production certificate issuance.

### Key Dependencies to Address

- **Nginx cookbook 12.x**: Replace with an Ansible Nginx role or a repository-owned role using package/service/template tasks. Preserve `nginx.conf`, security configuration, site symlinks, reload handlers, and Fedora path behavior.
- **Memcached cookbook 6.1.0**: Replace with package/service tasks or a vetted Ansible role; define listen address, firewall exposure, and service policy explicitly.
- **redisio 8.0.0 and SELinux 6.2.4**: Replace with Redis package/service/configuration tasks and Ansible SELinux modules/policy packages as needed. Revalidate the `/run/redis` PID path and the Chef `ruby_block` configuration cleanup rather than copying the workaround blindly.
- **PostgreSQL server/client development packages**: Use OS-family-specific package variables, `community.postgresql.postgresql_db` and `postgresql_user`, and an idempotent initialization strategy. Decide whether PostgreSQL remains local or becomes a managed/external service.
- **Python, pip, virtualenv, Git, and Uvicorn**: Use a controlled Python installation, `ansible.builtin.git`, `ansible.builtin.pip` (preferably a requirements lock), and a templated systemd unit. Pin the application repository revision and package versions.
- **Fail2ban, UFW, OpenSSL/CA certificates, and sysctl**: Use package/service tasks, `community.general.ufw` only where supported, `ansible.posix.sysctl`, and controlled certificate tasks. Validate that UFW is appropriate on Fedora; firewalld may be the native alternative.
- **Chef encrypted data bags**: Decrypt only during controlled migration and re-home values in Ansible Vault or an external secret manager. Do not implement a direct plaintext conversion.

### Security Considerations

- **Hardcoded Redis credential**: `cache` embeds `redis_secure_password_123` in the recipe. Rotate it, put it in Ansible Vault/external secret storage, and template Redis configuration with restrictive permissions.
- **Hardcoded PostgreSQL credentials**: `fastapi-tutorial` embeds user `fastapi`, password `fastapi_password`, and a connection URL in shell commands and a world-readable `.env` file (`0644`). Rotate the password, use Vault, set `.env` to least privilege, and avoid exposing credentials in process listings or logs.
- **Encrypted Nginx token**: `nginx_secrets/site.json` contains an encrypted token, while the test fixture contains the Chef decryption secret. Replace the Chef data bag with Vault or a secret manager, limit `/etc/nginx/secrets/site_token` to root mode 0600, and rotate the token if the fixture or plaintext has ever been exposed.
- **TLS certificates and private keys**: The current implementation generates 365-day self-signed RSA certificates for development under `/etc/ssl`. Production should use an approved CA/certificate lifecycle, renewal, validation, and key rotation. Keep private key ownership/group/mode restrictions.
- **Firewall and SSH hardening**: The cookbook defaults to deny, allows SSH/HTTP/HTTPS, disables root login, and disables password authentication. Validate administrative access and an out-of-band recovery path before applying these settings; make SSH source ranges explicit rather than globally allowing port 22.
- **Nginx and application exposure**: Uvicorn listens on `0.0.0.0`; determine whether it should be localhost-only behind Nginx. Review headers, TLS protocols, virtual host defaults, and access/error logging during acceptance testing.
- **Privilege and file ownership**: The FastAPI service runs as root and the application checkout is root-owned. Create a dedicated non-root service account, define writable directories, and constrain systemd capabilities where possible.
- **Secret scanning and CI**: Add repository secret scanning, Vault-backed CI variables, no-secret logging, and rotation procedures before merging the Ansible implementation.

### Technical Challenges

- **Chef resource ordering and idempotency**: Chef includes recipes and relies on notifications, `execute` guards, and shell commands. Translate these to explicit Ansible task ordering, handlers, check-mode-safe logic, and database existence checks.
- **Redis workaround semantics**: The `ruby_block` removes several redisio-generated directives. Determine why those directives are removed on the target Redis version and replace the workaround with a supported configuration template or documented compatibility task.
- **Fedora versus metadata claims**: Metadata advertises Ubuntu/CentOS while the Vagrant path uses Fedora 42, UFW is installed despite Fedora commonly using firewalld, and PostgreSQL commands differ by OS. Test the chosen target and decide whether cross-platform variables are required.
- **Multi-site data model**: Chef enumerates data bags dynamically and creates site files/symlinks. Convert all three JSON records into validated Ansible data, preserve ordering and safe removal behavior, and test Nginx config validation before reload.
- **Certificate behavior**: Self-signed certificates are generated only when absent, so renewal is not automatic. Separate development behavior from production TLS automation and establish ownership of certificates.
- **Application deployment completeness**: The recipe assumes the cloned repository contains `requirements.txt` and `app.main:app`, but the application repository is external and not present here. Validate revision, dependency lock, migrations, health checks, and service readiness.
- **Migration test parity**: Reproduce Vagrant/libvirt tests for ports 8080/8443, the private IP, all three hostnames, Redis/Memcached, PostgreSQL, SSH policy, and service restarts before retiring Chef.

### Migration Order

1. **Foundation and inventory**: Build the Fedora/libvirt inventory, common variables, Vault workflow, linting, check-mode CI, and a non-destructive facts/package baseline.
2. **`nginx-multisite`**: Migrate static files, Nginx templates, site records, service handlers, and development TLS. It is the externally visible critical path, so validate each hostname and forwarded port.
3. **`cache`**: Migrate Memcached and Redis with rotated Vault credentials, SELinux/firewall decisions, and configuration/service tests.
4. **`fastapi-tutorial`**: Migrate PostgreSQL, application checkout, virtualenv/dependencies, secret configuration, dedicated service user, and systemd service. This has the greatest application/runtime uncertainty.
5. **Security hardening and cutover**: Apply SSH/firewall/sysctl/Fail2ban controls after access validation, run side-by-side acceptance tests, then remove Chef provisioning and document rollback.

### Assumptions

- The intended primary target is the Fedora 42 Vagrant VM, despite cookbook metadata listing Ubuntu and CentOS support.
- The external FastAPI Git repository URL, revision, application source, and actual attribute defaults are not included in the reviewed files; they must be confirmed before implementation.
- The Nginx templates were not exhaustively reviewed; their exact proxying, headers, logging, and TLS directives require template-level parity testing.
- The three site JSON files are the complete active site inventory.
- Self-signed certificates are development-only and are not acceptable for production.
- The encrypted data-bag token is still required, but its plaintext value is intentionally unavailable and must be reissued or migrated through an approved secret process.
- The Chef lock contains the tested external versions; Ansible does not need to reproduce cookbook versions, but equivalent package/service behavior must be validated.
- No cloud platform, load balancer, DNS automation, external PostgreSQL, backup policy, monitoring integration, or production certificate authority is specified.
- The current run list is the desired provisioning scope; no unlisted Chef recipes are required.
- Firewall policy, SSH source restrictions, service ports, application deployment ownership, and rollback requirements need confirmation from the operations and application teams.
- Migration completion requires functional, security, and idempotency tests, not merely a successful Ansible run.
