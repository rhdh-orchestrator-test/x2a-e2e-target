# MIGRATION FROM CHEF TO ANSIBLE

This repository is a small Chef Solo/local-mode configuration with three local cookbooks, three active run-list entries, external caching cookbook dependencies, and a Vagrant/libvirt Fedora test environment. The migration is moderate in operational risk rather than volume: the cookbook count is low, but the implementation includes security policy, generated TLS keys, encrypted data-bag handling, PostgreSQL/application provisioning, Redis customization, and platform-specific behavior. A focused team could complete an initial Ansible implementation in approximately 2–4 weeks, including validation on the Vagrant target; production hardening, secret-system integration, and acceptance testing may extend this to 4–6 weeks.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

**CRITICAL PATH VERIFICATION:**
Only modules whose paths were present in the repository tree and whose primary recipe entrypoints were reviewed are listed below. External cookbooks are dependencies, not local module inventory entries.

- **nginx-multisite**:
  - Description: Nginx multi-site web serving for three cluster-local hostnames, with per-site document roots, generated Nginx virtual-host configuration, SSL enablement, and development content.
  - Path: `cookbooks/nginx-multisite`
  - Technology: Chef cookbook
  - Key Features: Nginx installation and service management; `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local` data-bag-driven sites; self-signed RSA certificates; Nginx security configuration; Fail2ban; UFW default-deny firewall; SSH root-login and password-authentication restrictions; sysctl hardening; encrypted site-token deployment.
  - Migration shape: An Ansible role (or coordinated roles for `nginx`, `security`, and `sites`) using templates, handlers, `ansible.builtin.firewalld` or an explicitly supported UFW approach, `community.crypto`, and Ansible Vault or an external secret manager.

- **cache**:
  - Description: Installs and configures Memcached and Redis as local caching services, including an authenticated Redis instance on port 6379 and service enablement.
  - Path: `cookbooks/cache`
  - Technology: Chef cookbook
  - Key Features: Memcached cookbook inclusion; Redisio-backed Redis installation; Redis password configuration; `/run/redis` PID directory adjustment for Fedora; Redis log directory creation; post-generation configuration cleanup; Redis service enablement.
  - Migration shape: An Ansible cache role using distribution packages or vendor repositories, service modules, templated Redis configuration, and an idempotent configuration model rather than the current text-rewrite workaround.

- **fastapi-tutorial**:
  - Description: Provisions a FastAPI tutorial application from GitHub, installs Python and PostgreSQL prerequisites, creates a Python virtual environment, initializes PostgreSQL, creates the application database/user, writes an environment file, and runs Uvicorn through systemd.
  - Path: `cookbooks/fastapi-tutorial`
  - Technology: Chef cookbook
  - Key Features: Fedora/RHEL versus non-Fedora package branching; repository checkout at the `main` revision; Python virtualenv and requirements installation; PostgreSQL initialization and service startup; `fastapi` database/user; root-owned systemd service listening on the configured port (default 8000).
  - Migration shape: An Ansible application role using package/service modules, `ansible.builtin.git`, `ansible.builtin.pip`, `community.postgresql`, a systemd template, and Vault-managed database credentials.

### Infrastructure Files

- `Berksfile`: Chef dependency source and constraints. It declares local cookbooks plus `nginx` `~> 12.0`, `memcached` `~> 6.0`, and `redisio` `~> 7.2.4`; the latter two are consumed by `cache`. Replace with Ansible collection requirements and role documentation.
- `Policyfile.rb`: Chef policy named `chef-examples`; defines the three local cookbooks and their run list. The equivalent should be an Ansible playbook/site entrypoint and inventory/group variables.
- `Policyfile.lock.json`: Resolved Chef dependency state. It records local cookbook version 1.0.0, `memcached` 6.1.0, `redisio` 8.0.0, and `selinux` 6.2.4. Note the lock conflicts with the Berksfile redisio constraint, so dependency intent must be reconciled during migration.
- `solo.json`: Chef run list and node attributes, including security flags and SSL paths. Convert to inventory/group/host variables, with secrets removed from plaintext variables.
- `solo.rb`: Chef Solo paths, data-bag location, encrypted data-bag secret path, and logging settings. Replace with Ansible inventory, Vault/secrets configuration, and execution documentation.
- `Vagrantfile`: Fedora 42 base box, hostname, private address `192.168.121.10`, ports 80/443 forwarded to 8080/8443, 2 GB RAM, 2 CPUs, libvirt provider, and rsync of the repository.
- `vagrant-provision.sh`: Installs build tooling, Chef 18.8.54 and Berkshelf, vendors cookbooks, and executes Chef local mode. Replace with Ansible installation/provisioning or a Vagrant Ansible provisioner while retaining equivalent test networking.
- `data_bags/nginx_sites/*.json`: Three site definitions and document roots; these become structured Ansible variables.
- `data_bags/nginx_secrets/site.json`: Chef encrypted-data-bag representation of an Nginx site token; migrate the plaintext-after-decryption value into Ansible Vault or a secret manager, not into Git variables.
- `test/fixtures/encrypted_data_bag_secret`: Chef decryption key fixture. Treat as compromised if it is usable outside isolated tests; rotate the associated token and omit the key from the Ansible repository.
- `cookbooks/nginx-multisite/templates/` and `files/`: Nginx, security, Fail2ban, sysctl, site templates, and static HTML assets that must be ported as Ansible templates/files.

### Target Details

- **Operating System**: Fedora 42 is explicit in `Vagrantfile`. Cookbook metadata also claims Ubuntu >=18.04 and CentOS >=7, while the implementation specifically branches for Fedora/RHEL and uses Fedora-compatible paths. Initial migration target should be Fedora 42, with a deliberate compatibility decision for RHEL-family and Ubuntu rather than assuming all declared platforms work identically.
- **Virtual Machine Technology**: Vagrant using the libvirt provider; 2 vCPUs and 2 GB RAM. The private test address is `192.168.121.10`.
- **Cloud Platform**: Not specified. No AWS, Azure, or GCP configuration was identified.

## Migration Approach

### Key Dependencies to Address

- **Ansible core and collections**: Establish a pinned `ansible-core` version and `requirements.yml`. Likely collections include `community.crypto` for certificates, `community.postgresql` for database operations, and possibly `ansible.posix` for sysctl/firewall/SELinux tasks.
- **Nginx**: Replace direct Chef package/resource management and custom templates with an Ansible role. Preserve the three data-driven virtual hosts and handler-based reload behavior.
- **Memcached 6.1.0 resolved dependency**: Implement package/service configuration directly or use a vetted Ansible role; verify Fedora package names and defaults.
- **Redisio 8.0.0 and SELinux 6.2.4 resolved dependencies**: Replace Chef Redisio behavior with an explicit Redis role, including `/run/redis`, authentication, service enablement, and SELinux labeling/policy validation. Resolve the Berksfile/lock mismatch (`~> 7.2.4` versus locked 8.0.0) as part of requirements baselining.
- **PostgreSQL**: Use Fedora PostgreSQL packages and `community.postgresql`; replace `postgresql-setup --initdb` with a guarded initialization task and use idempotent database/user modules.
- **FastAPI source and Python dependencies**: The application is cloned from `https://github.com/dibanez/fastapi_tutorial.git` at mutable `main`, then installs its repository `requirements.txt`. Pin a commit or release and decide whether dependency installation should be done from a lock file.
- **Systemd**: Convert the generated unit to an Ansible-managed template with daemon-reload and restart handlers. Prefer a non-root service account if the application supports it.
- **Firewall/security tooling**: The source installs UFW even though the target is Fedora, where firewalld is normally native. Select one supported firewall implementation and verify SSH/HTTP/HTTPS rules before enabling enforcement.
- **Vagrant test harness**: Use Vagrant's Ansible provisioner or invoke `ansible-playbook` against the Fedora guest, retaining equivalent forwarded ports and hostname testing.

### Security Considerations

- **Hardcoded Redis credential**: `cache/recipes/default.rb` contains `redis_secure_password_123`. Move it immediately to Ansible Vault or an external secret store, rotate it, and template Redis configuration with restrictive permissions.
- **Hardcoded PostgreSQL credentials**: `fastapi-tutorial` embeds `fastapi_password` in SQL commands and the application `.env` file. Treat it as exposed, rotate it, and use Vault-backed variables. Ensure `.env` is mode 0600 rather than the current 0644 unless the application requires otherwise.
- **Encrypted data-bag secret/token**: The Nginx site token is represented in `data_bags/nginx_secrets/site.json`, and the Chef decryption-key fixture is present under `test/fixtures`. Preserve confidentiality only through Ansible Vault/external secret management; rotate credentials if repository access was broad.
- **TLS certificates and private keys**: Self-signed per-site certificates and keys are generated under `/etc/ssl/certs` and `/etc/ssl/private`. Decide whether these remain development-only or are replaced by organization-issued certificates/ACME. Protect private keys, validate ownership/group permissions, and avoid regenerating production certificates unexpectedly.
- **SSH hardening**: Root login is disabled and password authentication is disabled through shell edits. Implement with `lineinfile`/drop-in configuration plus syntax validation and a safe handler; verify key-based access before enforcement.
- **Firewall and fail2ban**: Default deny with SSH, HTTP, and HTTPS exceptions is security-sensitive. Test connectivity and fail2ban jail behavior before activation, especially on remote hosts.
- **Application privilege**: The FastAPI systemd service currently runs as `root` and exposes Uvicorn on `0.0.0.0:8000`. Create a least-privilege service user, restrict binding/network exposure where possible, and place it behind Nginx if intended.
- **Supply-chain controls**: Pin the Git revision and Python dependencies, pin Ansible collections, review external roles, and retain reproducible dependency manifests.

### Technical Challenges

- **Chef data bags to Ansible data model**: Three JSON site records and an encrypted token must be transformed into group variables and secret variables without losing per-site templating behavior. Define a schema and validation checks before implementation.
- **Platform mismatch**: The declared Ubuntu/CentOS support, Fedora 42 test box, UFW usage, and Fedora-specific Redis PID path are inconsistent. Validate package names, service names, SELinux contexts, firewall tooling, and Nginx layout on the chosen supported OS matrix.
- **Non-idempotent Chef workarounds**: Redis uses a Ruby block to delete generated configuration lines, and PostgreSQL uses `CREATE ... || true`. Replace both with declarative templates/modules and explicit existence handling so failures are visible.
- **TLS lifecycle**: Current certificates are self-signed and generated only when files do not exist. Define renewal, trust distribution, hostname validation, and development/production separation.
- **Application reproducibility**: The `main` branch and unpinned requirements can change independently of infrastructure. Establish immutable application revisions and a deployment/rollback policy.
- **Ordering and readiness**: PostgreSQL must be initialized before database creation; Redis must have its service account and directories before configuration; Nginx must reload only after certificates and site configs exist. Use Ansible handlers, dependencies, and explicit readiness checks.
- **Verification coverage**: The repository has a Vagrant workflow but no visible automated infrastructure test suite. Add Molecule or equivalent converge/verify tests for services, ports, virtual hosts, firewall state, credentials, and systemd health.

### Migration Order

1. **Foundation and test harness**: Pin Ansible/collections, create inventory and Fedora 42 Vagrant provisioning, capture current ports/hostnames, and document the target variable schema.
2. **Security baseline**: Implement SSH hardening, firewall policy, sysctl settings, Fail2ban, SELinux expectations, and safe validation/rollback. This should be tested before exposing services.
3. **cache**: Migrate Memcached and Redis because it is comparatively isolated, but complete secret rotation and verify Redis authentication and service behavior.
4. **fastapi-tutorial**: Provision PostgreSQL, the application checkout/virtualenv, database credentials, and systemd unit. Add health checks and least-privilege execution.
5. **nginx-multisite**: Port Nginx templates, static files, site variables, token delivery, and TLS. Integrate reverse-proxy behavior only after the application and security baseline are stable.
6. **Cutover and decommissioning**: Run Chef and Ansible in a controlled comparison where possible, validate rendered configurations and service states, perform acceptance tests for all three hostnames, then remove Chef-only provisioning and rotate any remaining legacy secrets.

### Assumptions

- The three local cookbooks are the complete migration scope; no additional cookbooks or environment repositories are referenced by the supplied tree.
- The intended initial target is the Fedora 42 Vagrant/libvirt guest, despite metadata declaring Ubuntu and CentOS support.
- The three `nginx_sites` records are the authoritative site inventory and all have SSL enabled.
- The checked-in self-signed certificates are generated for development/testing; production certificate ownership and issuance requirements are not specified.
- The GitHub FastAPI repository is reachable during provisioning and its `main` branch currently contains the expected `requirements.txt` and `app.main` entrypoint; this was not independently inspected.
- Redis and PostgreSQL are intended to run locally on the same host as the application and Nginx unless deployment topology is clarified.
- The Chef encrypted-data-bag fixture may be test-only, but its exposure status and rotation history are unknown.
- The `nginx` Berksfile dependency is declared but the custom cookbook installs Nginx directly and does not declare it in its metadata; actual runtime reliance should be confirmed before removing it.
- The Policyfile lock resolves `redisio` 8.0.0 despite the Berksfile's `~> 7.2.4` constraint; the desired Redis behavior/version must be confirmed.
- The source's UFW commands are expected to work on Fedora, but native firewalld policy and operational access requirements have not been confirmed.
- No cloud platform, production inventory, DNS ownership, certificate authority, backup policy, monitoring, or CI/CD integration is specified.
- The migration estimate assumes one team can obtain application, database, security, and platform decisions promptly; production approvals and secret-manager integration may increase the schedule.
- Team coordination should assign owners for the Ansible role structure, security review, PostgreSQL/application validation, Nginx/TLS validation, and Vagrant acceptance testing. Agree on variable naming, secret ownership, code-review gates, and a rollback window before parallel implementation.
