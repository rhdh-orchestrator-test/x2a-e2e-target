# MIGRATION FROM CHEF TO ANSIBLE

This repository is a small Chef Solo/local-mode deployment targeting a Fedora 42 Vagrant VM, with three local cookbooks: Nginx multisite security and content hosting, cache services, and a FastAPI/PostgreSQL application. The migration is moderate in operational risk rather than size: approximately three primary Ansible roles, several external service integrations, generated TLS material, encrypted Chef data bags, and multiple credentials that must be redesigned before implementation. A focused team should be able to complete an initial functional migration in roughly 2–4 weeks, including validation and security review; production hardening and cutover should be planned separately.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **nginx-multisite**:
    - Description: Installs and manages Nginx as a multi-site web server, creates three site document roots and sample index pages, enables SSL virtual hosts, stores an encrypted site token, and applies host security controls.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef
    - Key Features: Nginx package/service management, generated self-signed certificates for `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`, site templates and symlinks, encrypted data bag secret, Fail2ban, UFW, SSH hardening, and sysctl settings.

- **cache**:
    - Description: Installs and configures Memcached and Redis, including a Redis server on port 6379, authentication, logging, service enablement, and a compatibility workaround for generated Redis configuration.
    - Path: `cookbooks/cache`
    - Technology: Chef
    - Key Features: Memcached inclusion, RedisIO integration, Redis password, `/run/redis` PID directory, `/var/log/redis`, and post-generation configuration editing.

- **fastapi-tutorial**:
    - Description: Provisions a Python FastAPI tutorial application from Git, creates a virtual environment, installs its requirements, initializes and starts PostgreSQL, creates an application database/user, writes an environment file, and runs Uvicorn through systemd on port 8000.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef
    - Key Features: Fedora/RHEL versus Debian-family package branching, PostgreSQL initialization, Git checkout of `https://github.com/dibanez/fastapi_tutorial.git` at `main`, Python virtualenv, systemd unit, and database bootstrap.

**CRITICAL PATH VERIFICATION:**
The three module paths above were present in the supplied repository tree and their primary `recipes/default.rb` entrypoints were reviewed. No Puppet, Salt, or PowerShell modules were identified.

### Infrastructure Files

- `Berksfile`: Chef Supermarket and local cookbook dependency declarations. It names external `nginx ~> 12.0`, `memcached ~> 6.0`, and `redisio ~> 7.2.4`; the Nginx and SSL cookbook lines should be reconciled with the actual Policyfile lock.
- `Policyfile.rb`: Chef policy definition and local cookbook run list.
- `Policyfile.lock.json`: Resolved versions and dependency graph. It locks local cookbooks at 1.0.0, Memcached 6.1.0, RedisIO 8.0.0, and SELinux 6.2.4. The declared RedisIO constraint and locked version differ, and Nginx is not present in the displayed lock even though it is in Berksfile.
- `solo.rb`: Chef Solo paths, data bag path, cache path, logging, and encrypted data bag secret location.
- `solo.json`: Chef run list and security/Nginx attributes.
- `Vagrantfile`: Fedora 42 base VM, libvirt provider, 2 GB RAM, 2 CPUs, private IP `192.168.121.10`, forwarded HTTP/HTTPS ports, and repository rsync mount.
- `vagrant-provision.sh`: Installs build prerequisites, pins Chef 18.8.54, installs Berkshelf, vendors dependencies, and executes Chef local mode as root.
- `data_bags/nginx_sites/*.json`: Three site definitions with document roots and SSL enabled.
- `data_bags/nginx_secrets/site.json`: Encrypted site token data bag item.
- `test/fixtures/encrypted_data_bag_secret`: Chef encrypted data bag key fixture; it must not become an Ansible secret or be retained in a production repository.
- `files/` and `templates/` under `nginx-multisite`: Static sample site pages and Nginx, security, Fail2ban, sysctl, and virtual-host templates to port into Ansible templates/files.

### Target Details

- **Operating System**: The active test target is Fedora 42 (`jtarpley/fedora42_base`) using `dnf`, Fedora/RHEL-style PostgreSQL initialization, and Fedora Nginx paths. Cookbook metadata also claims Ubuntu >=18.04 and CentOS >=7 support, but the implementation is not fully distribution-neutral. Ansible should initially target Fedora/RHEL-family systems and explicitly test any Ubuntu support rather than assuming parity.
- **Virtual Machine Technology**: Vagrant with the libvirt provider; 2 vCPUs, 2 GB memory, private networking, forwarded ports 8080/8443, and rsync-mounted source.
- **Cloud Platform**: Not specified. No AWS, Azure, or GCP configuration is present.

## Migration Approach

### Key Dependencies to Address

- **Ansible and supported collections**: Replace Chef resources with `ansible.builtin` modules, primarily `package`, `service`, `template`, `copy`, `file`, `git`, `command`/`shell` only where unavoidable, `systemd`, `uri` or database modules as appropriate, and `ansible.posix` for firewall/sysctl controls.
- **Nginx**: Replace the external Chef Nginx cookbook and local templates with an Ansible Nginx role or a repository-owned role. Preserve the three site data definitions as group/host variables and use handlers for reloads.
- **Memcached 6.1.0**: Install and configure the OS package/service directly or use a vetted Ansible role. Confirm the required bind address, firewall exposure, and authentication expectations; the reviewed recipe only includes the cookbook and does not show detailed Memcached settings.
- **RedisIO 8.0.0 and SELinux 6.2.4**: Replace cookbook behavior with Redis package/service configuration, SELinux labels/policies, and idempotent configuration management. Resolve the Berksfile `~> 7.2.4` versus lockfile 8.0.0 discrepancy before migration.
- **PostgreSQL**: Use the distribution packages and `community.postgresql` modules for database/user/grants, with explicit idempotence. Replace shell commands that append `|| true`.
- **Python/FastAPI**: Use `ansible.builtin.git`, `package`, `pip`/virtualenv handling, a managed systemd unit, and a deploy/restart handler. Pin the application revision and dependency set rather than tracking mutable `main` in production.
- **Vagrant/libvirt**: Keep Vagrant as a development harness initially, but replace the shell-driven Chef bootstrap with `ansible_local` or a host-run Ansible workflow and document inventory/private-key requirements.

### Security Considerations

- **Hardcoded credentials**: The cache cookbook embeds `redis_secure_password_123`; the FastAPI recipe embeds `fastapi_password` in SQL commands and the application `.env`. Move both to Ansible Vault or an approved external secret manager, rotate them, and avoid exposing them through command-line arguments or logs.
- **Encrypted data bag migration**: `nginx_secrets/site.json` contains an encrypted token and `solo.rb` points to a fixture key. Extract/rotate the secret through a controlled process; do not mechanically copy the Chef encrypted data bag key into Ansible. Store the replacement token in Vault and deploy `/etc/nginx/secrets/site_token` with mode 0600.
- **TLS certificates and private keys**: Current SSL is development-only self-signed RSA 2048 certificates valid for 365 days, with keys under `/etc/ssl/private` and group `ssl-cert`. Use Ansible Vault/certificate management or an enterprise CA/ACME process for production, preserve restrictive key permissions, and do not generate certificates on every host without an ownership/renewal plan.
- **Firewall and SSH hardening**: The source enables UFW, allows SSH/HTTP/HTTPS, disables root login, and disables password authentication. Fedora commonly uses firewalld rather than UFW; choose one supported firewall, verify console/key-based access before applying SSH changes, and validate the required forwarded/test ports.
- **Fail2ban and sysctl**: Port the jail and sysctl templates, validate Fedora service names and settings, and test that the hardening does not block deployment or health checks.
- **Least privilege**: The FastAPI service currently runs as `root`, and the application directory and `.env` are broadly readable (`0644`). Create a dedicated service account, restrict the environment file, and define ownership explicitly as part of the migration.
- **Supply-chain controls**: The application clones a public Git repository at `main` and installs unconstrained requirements. Pin a commit/release, verify dependencies, and use an internal mirror or approved artifact process where applicable.
- **Sensitive data review per module**: `nginx-multisite` has an encrypted token and private-key material; `cache` has a Redis password; `fastapi-tutorial` has database credentials in commands and `.env`. The site JSON files themselves contain no credentials but identify internal hostnames and paths.

### Technical Challenges

- **Chef ordering and idempotence**: Chef recipes rely on include order and imperative `ruby_block`/`execute` operations. Design Ansible roles with explicit dependencies and handlers, and replace the Redis configuration rewrite with a complete managed template or validated line-level settings.
- **Cross-platform behavior**: The cookbook advertises Ubuntu and CentOS but branches only partially and uses Fedora-specific PostgreSQL initialization, Nginx conventions, and UFW assumptions. Define supported OS matrices and test Fedora first.
- **Nginx site and certificate lifecycle**: Three data bags drive directories, content, templates, symlinks, and certificates. Model them as a list variable, ensure reloads occur only after valid configuration, and decide whether the `/etc/nginx/sites-*` layout is retained on Fedora.
- **Database bootstrap correctness**: `CREATE USER` and `CREATE DATABASE` commands are hidden behind `|| true`, which can mask failures. Implement declarative database/user/grant tasks and a migration strategy for existing data.
- **Application deployment reproducibility**: A mutable Git branch and unrestricted pip requirements can produce drift. Establish release versioning, health checks, rollback behavior, and a service restart policy before cutover.
- **Dependency drift and unused declarations**: Berksfile, Policyfile, and lockfile are not fully aligned, and `nginx` is declared in Berksfile but not visible in the policy lock. Inventory the effective Chef runtime and baseline it before comparing Ansible behavior.
- **Test coverage**: The repository shows Vagrant fixtures but no clear automated ChefSpec/Inspec suite. Build Molecule or equivalent tests for packages, services, ports, files, permissions, TLS, firewall, and application health.

### Migration Order

1. **Priority 1 — platform and security baseline**: Create Fedora/RHEL inventory, Ansible Vault workflow, common package/service conventions, SSH/firewall/sysctl safeguards, and Molecule/Vagrant test coverage.
2. **Priority 2 — cache role**: Migrate Memcached and Redis with secrets, SELinux, service enablement, logging, and explicit configuration; validate clients and persistence expectations.
3. **Priority 3 — Nginx multisite role**: Port site variables, static content, templates, TLS strategy, token deployment, Fail2ban, and reload handlers. Validate all three hostnames and forwarded ports.
4. **Priority 4 — FastAPI/PostgreSQL role**: Migrate PostgreSQL declaratively, application release checkout, virtualenv/dependencies, dedicated service user, systemd unit, environment secrets, and readiness checks.
5. **Priority 5 — integration and cutover**: Run parallel validation against the Chef/Vagrant baseline, compare rendered configuration and service behavior, perform security review, document rollback, then retire Chef provisioning and update team runbooks.

### Assumptions

- The requested target is Ansible-managed Fedora/RHEL-family hosts, with Fedora 42 used for development; no production inventory or cloud target was supplied.
- The three local cookbooks are the complete migration scope; external cookbook source code was not available in this repository, so only their locked versions and observed integration points were assessed.
- `memcached` and `redisio` are intended to be provisioned by the `cache` cookbook even though the exact Memcached configuration is not visible in the local source.
- The application repository is expected to remain the FastAPI workload, but its code and requirements were not included; application-specific health checks and migrations require owner input.
- The three listed site data bags are the complete current site inventory. DNS, certificate trust, and external load-balancer behavior are not specified.
- Self-signed TLS is acceptable only for the current development/demo environment; production certificate ownership and renewal are unresolved.
- The encrypted data bag fixture is a sample/test secret. It is assumed compromised by repository exposure and should be rotated rather than decrypted and reused.
- Existing Redis/PostgreSQL data migration, backup, replication, and persistence requirements are not documented and must be confirmed before replacing services.
- No cloud provider, CI/CD system, production secrets backend, monitoring platform, or disaster-recovery process is defined in the source.
- Timeline estimate assumes one platform engineer and one application/security reviewer, with access to a representative Fedora test host and owners available for credential, database, and certificate decisions.
