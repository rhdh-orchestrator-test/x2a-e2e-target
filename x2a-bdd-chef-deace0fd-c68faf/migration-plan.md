# MIGRATION FROM CHEF TO ANSIBLE

This repository is a small Chef Solo/local-mode environment with three local cookbooks, three primary services/application concerns, Chef Supermarket dependencies, Vagrant/libvirt test infrastructure, and Chef encrypted data bags. The migration is moderate in implementation risk rather than size: the cookbook count is low, but the nginx security/TLS behavior, Redis configuration workaround, encrypted secret handling, and application database credentials require deliberate redesign. A pilot and functional migration can reasonably be completed in approximately 2–4 weeks for one engineer familiar with Ansible, with an additional 1–2 weeks for hardening, CI validation, and operational handover.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **cache**:
    - Description: Installs and configures Memcached and Redis caching services, including an authenticated Redis listener, Redis runtime directory handling, logging directory creation, service enablement, and a post-generation configuration cleanup workaround.
    - Path: `cookbooks/cache`
    - Technology: Chef
    - Key Features: Memcached 6.x dependency, RedisIO dependency, Redis on port 6379, Redis password configuration, Fedora `/run/redis` handling, modification of `/etc/redis/6379.conf`

- **fastapi-tutorial**:
    - Description: Provisions a Python FastAPI tutorial application from GitHub, installs Python/PostgreSQL operating-system packages, initializes PostgreSQL where required, creates a virtual environment, installs application requirements, and runs the application with systemd and Uvicorn.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef
    - Key Features: Python 3 and pip, PostgreSQL server/client development packages, repository synchronization from `https://github.com/dibanez/fastapi_tutorial.git` at `main`, virtualenv, PostgreSQL database/user creation, systemd service on port 8000

- **nginx-multisite**:
    - Description: Installs and runs nginx for three data-bag-defined virtual hosts, creates static document roots and site content, generates per-site nginx configurations, redirects HTTP to HTTPS, creates development self-signed certificates, and applies host, SSH, firewall, fail2ban, sysctl, and TLS security settings.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef
    - Key Features: `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`; HTTP-to-HTTPS redirect; TLS 1.2/1.3; security headers; gzip; fail2ban; UFW; root-login/password-auth restrictions; encrypted nginx site token; nginx and site templates

**CRITICAL PATH VERIFICATION:**

All three cookbook paths above were present in the supplied repository tree and their `recipes/default.rb` entrypoints were reviewed. No Puppet, Salt, PowerShell, or DSC modules were found in the supplied tree.

### Infrastructure Files

- `Berksfile`: Chef Supermarket and local cookbook dependency declarations. It references local `nginx-multisite`, `cache`, and `fastapi-tutorial`, plus `nginx ~> 12.0`, `memcached ~> 6.0`, and `redisio ~> 7.2.4`.
- `Policyfile.rb`: Defines the `chef-examples` policy and the three-cookbook run list.
- `Policyfile.lock.json`: Locks local cookbook versions at 1.0.0 and records resolved `memcached 6.1.0`, `redisio 8.0.0`, and `selinux 6.2.4`. It is the most concrete dependency snapshot, although its Redis version differs from the Berksfile constraint and nginx is not represented in the locked cookbook list.
- `solo.rb`: Chef Solo/local-mode paths, data-bag location, encrypted data-bag secret location, and logging settings.
- `solo.json`: Runtime run list plus nginx certificate paths and security attributes. Its run list confirms all three cookbooks are intended to be applied together.
- `Vagrantfile`: Fedora 42 base box, hostname `chef-nginx`, private IP `192.168.121.10`, HTTP/HTTPS forwarded ports, 2 GB RAM, 2 CPUs, libvirt provider, and rsync of the repository into `/chef-repo`.
- `vagrant-provision.sh`: Installs build prerequisites, pins Chef 18.8.54, installs Berkshelf, vendors dependencies, and executes Chef local mode as root.
- `data_bags/nginx_sites/*.json`: Defines the three nginx sites, their document roots, and `ssl_enabled: true`.
- `data_bags/nginx_secrets/site.json`: Chef encrypted data bag containing the nginx site token.
- `test/fixtures/encrypted_data_bag_secret`: Existing Chef encrypted-data-bag key material that must not be copied into normal Ansible inventory or source control workflows.
- `cookbooks/*/attributes/default.rb`: Default application, SSL-path, and security settings. These should become role defaults or environment/group variables.
- `x2a-rules/fbbc468f-12c5-4eb0-a89d-51f515e04042.md`: Repository-local migration/rules documentation; review it as part of project governance before implementation.

## Target Details

- **Operating System**: Fedora 42 is explicit in `Vagrantfile`. The cookbooks also contain Ubuntu and CentOS branches/support declarations. The first Ansible target should therefore be Fedora/RHEL-family compatible, while package names, PostgreSQL service names, firewall implementation, nginx paths, and SELinux behavior should be validated separately for Fedora 42 and any production RHEL/Ubuntu target.
- **Virtual Machine Technology**: libvirt via Vagrant, with 2 CPUs, 2048 MB RAM, private networking, and forwarded ports.
- **Cloud Platform**: Not specified. No AWS, Azure, or GCP configuration was identified.

## Migration Approach

Create an Ansible project with roles corresponding to the three cookbooks, rather than one monolithic playbook:

- `roles/nginx_multisite`: packages, nginx service, global/site templates, static content, certificates, firewall/fail2ban/SSH/sysctl controls, and secret deployment.
- `roles/cache`: Memcached and Redis packages/services/configuration, Redis authentication, log directory, and an explicit replacement for the Chef Redis configuration workaround.
- `roles/fastapi_tutorial`: OS packages, PostgreSQL initialization/service, database/user, Git checkout, virtualenv/dependencies, `.env`, systemd unit, and application service.
- A site/environment inventory should define hosts and the three virtual-host records. A top-level playbook should preserve the current application order and make cross-role dependencies explicit.

Use `ansible.builtin.package`, `service`, `systemd`, `template`, `copy`, `file`, `git`, `community.postgresql`, `ansible.posix.firewalld` or the selected firewall collection, and `ansible.posix.sysctl` where appropriate. Use handlers for nginx, fail2ban, Redis, PostgreSQL, and systemd reloads. Replace shell-based `sed`, `ufw`, and database commands with idempotent modules whenever platform support permits.

### Key Dependencies to Address

- **nginx Supermarket cookbook (~> 12.0)**: No direct nginx cookbook dependency is declared in the local metadata, but it is present in `Berksfile`; reproduce only the required package/service behavior and validate Fedora nginx layout.
- **memcached 6.1.0**: Replace with Ansible package/service tasks and explicit configuration variables; preserve the intended cache service behavior.
- **redisio 8.0.0**: Replace with an Ansible Redis role or internally maintained tasks/templates. Confirm the target Redis package/version, service account, config path, persistence, and authentication format.
- **selinux 6.2.4**: Replace with `ansible.posix.selinux` and appropriate file-context/port-label tasks. Do not disable SELinux merely to simplify migration.
- **PostgreSQL**: Replace Chef package/commands with distribution-specific package tasks and `community.postgresql.postgresql_user`/`postgresql_db`; decide how authentication and initial database access are managed.
- **Python dependencies from the application `requirements.txt`**: Pin and validate dependencies rather than blindly installing the current Git branch's unpinned latest requirements.
- **GitHub repository at revision `main`**: Replace with `ansible.builtin.git`, preferably pinning a commit or release for repeatable deployments.
- **Vagrant/libvirt/Fedora 42**: Retain as an Ansible Molecule or Vagrant integration test target during the transition, but do not assume it represents production.

### Security Considerations

- **Hardcoded Redis password**: `cookbooks/cache/recipes/default.rb` contains `redis_secure_password_123`. Move it immediately to Ansible Vault or an external secret manager, rotate it, and avoid exposing it in task output or rendered configuration backups.
- **Hardcoded PostgreSQL credentials**: The FastAPI cookbook creates user `fastapi` with password `fastapi_password` and writes the same credential into a world-readable (`0644`) `.env` file. Rotate the credential, store it in Vault, restrict the environment file to the service user, and use a least-privilege database account.
- **Chef encrypted data bag**: `data_bags/nginx_secrets/site.json` contains an encrypted site token and `solo.rb` references `test/fixtures/encrypted_data_bag_secret`. Decrypt only during controlled migration, re-encrypt in Ansible Vault/external secret storage, rotate the token if the fixture key has been exposed, and ensure the key is excluded from Git and CI logs.
- **TLS private keys and certificates**: nginx writes keys under `/etc/ssl/private` and generates self-signed 365-day RSA certificates for all three sites. For production, use an approved CA/certificate automation process, protect private keys, establish renewal/expiry monitoring, and keep self-signed certificates limited to development.
- **nginx security posture**: Preserve TLS 1.2/1.3, HSTS, security headers, hidden-file rules, and HTTP-to-HTTPS redirects, but test compatibility and consider removing legacy `X-XSS-Protection` and tightening the CSP based on application requirements.
- **Host hardening**: The source disables root SSH login and password authentication, enables UFW with default deny and SSH/HTTP/HTTPS allowances, enables fail2ban, and applies sysctl settings. Reimplement these with platform-aware, tested tasks and ensure Ansible connectivity remains available before applying SSH changes.
- **Privilege and service identity**: The FastAPI systemd unit runs as `root`; migrate it to a dedicated non-root user unless the application has a documented requirement otherwise. Review nginx, Redis, PostgreSQL, and static-content ownership before cutover.
- **Command injection/idempotence risk**: The source uses shell commands for PostgreSQL creation, SSH edits, UFW, OpenSSL, and direct Redis config rewriting. Replace them with modules/templates and validate configuration before reload/restart.

### Technical Challenges

- **Cross-platform package/service differences**: Fedora 42, CentOS, and Ubuntu are all referenced, but the implementation has Fedora-specific Redis and nginx comments. Mitigation: define OS-family variables, test Fedora first, then explicitly support only validated distributions.
- **Chef data bags to Ansible data model**: Dynamic enumeration of `nginx_sites` must become inventory/group variables or vaulted per-environment YAML. Preserve the three hostnames and document ownership of site definitions.
- **TLS and nginx template parity**: The existing ERB template contains conditional blocks, per-site logs, redirects, headers, and hard-coded cipher policy. Port it to Jinja2 and run `nginx -t` before handlers reload nginx.
- **Redis configuration workaround**: The Chef `ruby_block` removes replication-related lines from the generated Redis config. Determine why RedisIO emits them and express the desired configuration through a maintained template or supported role rather than an untracked text mutation.
- **Database initialization and repeatability**: Current `psql` commands use `|| true`, masking failures and potentially making partial state appear successful. Use idempotent PostgreSQL modules and verify database connectivity from the FastAPI service.
- **Application deployment drift**: Tracking `main` and installing requirements on every run can change production behavior. Establish artifact/version promotion and health checks before Ansible cutover.
- **Firewall choice**: The source uses UFW even though the primary VM is Fedora, where firewalld is more conventional. Select one supported abstraction and verify it does not conflict with existing host policy.
- **Testing gaps**: The repository shows Vagrant provisioning but no evident automated cookbook tests. Add linting, syntax checks, Molecule/integration tests, nginx configuration tests, TLS checks, service health checks, and rollback procedures.

### Migration Order

1. **Foundation and inventory**: Capture the Fedora/libvirt test target, variables, package/service facts, Vault workflow, and baseline validation before changing services.
2. **nginx-multisite**: Migrate the visible site definitions, static files, nginx templates, certificates, and basic service first. Validate all three hostnames, redirects, headers, logs, and forwarded ports; then add hardening and fail2ban/firewall controls.
3. **cache**: Migrate Memcached and Redis after secret handling is established. Validate Redis authentication, service startup, SELinux labels, persistence/configuration, and the current workaround's intended behavior.
4. **fastapi-tutorial**: Migrate PostgreSQL, application checkout, virtualenv, protected environment configuration, and systemd service. Add a health check and confirm that port 8000 and database access work independently of nginx.
5. **Integrated cutover and decommissioning**: Run all three roles in the Policyfile-equivalent order, compare rendered configuration and service behavior, perform security review, then retire Chef provisioning and rotate any credentials retained during testing.

## Assumptions

- The intended migration scope is the three local cookbooks and their local Chef Solo/Vagrant execution path; external Supermarket cookbook internals are not being migrated as separate application modules.
- Fedora 42 is the primary validation OS because it is explicitly selected by Vagrant; production OS, versions, host topology, and whether all services share one host are not specified.
- The three nginx sites are development/test sites and their self-signed certificates are not acceptable for production.
- The encrypted data-bag secret fixture may be test material, but its exposure status is unknown; it must be treated as sensitive until proven otherwise.
- `Policyfile.lock.json` is the authoritative resolved dependency snapshot, but the discrepancy between `Berksfile` Redis `~> 7.2.4` and the lock's Redis 8.0.0 requires resolution before implementation.
- The nginx cookbook listed in `Berksfile` is not directly included by the reviewed local default recipe; its operational necessity and the missing lock entry should be clarified.
- The external FastAPI repository, its `requirements.txt`, application health endpoint, release process, and compatibility with Python/PostgreSQL versions were not reviewed in detail.
- Database credentials, Redis authentication, nginx site token, certificate issuance, DNS, and production secret ownership require decisions from the application/security teams.
- No cloud provider, load balancer, external monitoring, backup policy, disaster-recovery requirement, or multi-node topology is defined.
- The migration estimate assumes one primary host pattern and three site records. Additional environments, HA Redis/PostgreSQL, managed databases, or production certificate automation will increase scope.
- Team coordination should assign separate owners for platform/OS hardening, web/TLS, data services, application deployment, secrets, and validation; use a shared acceptance checklist and require security review before production cutover.
