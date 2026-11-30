# MIGRATION FROM CHEF TO ANSIBLE

This repository is a small Chef Solo/local-mode deployment comprising three local cookbooks, a Vagrant/libvirt test environment, Chef data bags, and Supermarket cookbook dependencies. The target Ansible implementation is a moderate, contained migration: approximately 1–2 weeks for an experienced engineer to create the playbooks and validate behavior, or 2–3 weeks including security review, secret rotation, cross-platform testing, documentation, and team handoff. The highest-risk areas are plaintext credentials in cookbook code, encrypted data-bag handling, self-signed TLS behavior, and preserving ordering/idempotence across services.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **nginx-multisite**:
    - Description: Installs and configures Nginx for three data-bag-defined sites (`ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`), including site directories, static index files, virtual hosts, HTTPS certificates, and host security controls.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef
    - Key Features: Nginx service management, generated `/etc/nginx/sites-available` and `sites-enabled` configuration, self-signed RSA certificates, Fail2ban, UFW default-deny firewall rules, SSH hardening, sysctl settings, and an encrypted site token written to `/etc/nginx/secrets/site_token`.
    - Migration notes: Split into Ansible roles/tasks for Nginx, security hardening, TLS, and virtual hosts. Convert the three site data bags to structured variables. Preserve handler-driven Nginx/Fail2ban reloads and validate the Fedora Nginx layout.

- **cache**:
    - Description: Installs and enables Memcached and Redis as local caching services, with Redis configured on port 6379 and a Redis password.
    - Path: `cookbooks/cache`
    - Technology: Chef
    - Key Features: Inclusion of the external Memcached cookbook, Redisio installation and enablement, `/run/redis` PID directory compatibility, Redis log directory creation, and a post-configuration Ruby workaround that removes selected replication directives.
    - Migration notes: Replace external cookbooks with Ansible package/service/template tasks or a vetted role. Model Redis configuration explicitly rather than reproducing the Ruby file-edit workaround; confirm whether replication settings are still required.

- **fastapi-tutorial**:
    - Description: Installs a Python FastAPI tutorial application from Git, provisions PostgreSQL, creates the application database/user, builds a Python virtual environment, and runs Uvicorn through systemd on port 8000.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef
    - Key Features: Fedora/RHEL versus Debian-family package branching, PostgreSQL initialization, Git checkout of `https://github.com/dibanez/fastapi_tutorial.git` at `main`, pip requirements installation, `.env` creation, and a root-owned `fastapi-tutorial.service`.
    - Migration notes: Use Ansible package facts and distribution-specific variables, `community.postgresql` for database/user creation, `ansible.builtin.git`, `pip`/virtualenv tasks, a systemd unit template, and handlers. Pin the Git revision and Python dependencies before production migration.

**CRITICAL PATH VERIFICATION:**
Only modules whose paths were present in the repository tree and whose primary `recipes/default.rb` files were reviewed are listed above. No external cookbook is treated as a local module.

### Infrastructure Files

- `Berksfile`: Declares local cookbooks and external Chef dependencies: `nginx ~> 12.0`, `memcached ~> 6.0`, and `redisio ~> 7.2.4`; the `ssl_certificate` dependency is commented out. Replace this dependency resolution with Ansible collections/roles and pinned package versions.
- `Policyfile.rb`: Defines the `chef-examples` policy and run list for all three local cookbooks.
- `Policyfile.lock.json`: Locks local cookbook versions and external `memcached 6.1.0`, `redisio 8.0.0`, and `selinux 6.2.4`. Use it as migration input, but reconcile the apparent Redis version mismatch with the Berksfile constraint.
- `solo.rb`: Defines Chef Solo paths, the encrypted data-bag secret location, logging, and cookbook/data-bag roots. Replace with Ansible inventory, `group_vars`, role paths, and Vault configuration.
- `solo.json`: Supplies the Chef run list and Nginx/security attributes. Convert these values into inventory/group variables and role defaults, with secrets removed.
- `Vagrantfile`: Provisions Fedora 42 (`jtarpley/fedora42_base`) under libvirt with 2 GB RAM, 2 CPUs, private IP `192.168.121.10`, and ports 8080/8443 forwarded to guest 80/443. Retain or replace as the local Ansible acceptance environment.
- `vagrant-provision.sh`: Installs Chef 18.8.54/Berkshelf, vendors dependencies, and executes Chef local mode. Replace with Ansible installation/invocation and a controlled requirements file.
- `data_bags/nginx_sites/*.json`: Defines the three HTTPS sites and their document roots; migrate to non-secret YAML variables.
- `data_bags/nginx_secrets/site.json`: Contains an encrypted site token consumed by the Nginx cookbook. Migrate the plaintext-after-decryption value to Ansible Vault or an external secret manager.
- `test/fixtures/encrypted_data_bag_secret`: Chef data-bag decryption key material. It must not be copied into the Ansible repository or exposed in CI logs.
- `cookbooks/nginx-multisite/templates/` and `files/`: Source Nginx, security, Fail2ban, sysctl, virtual-host, and static site content. Convert templates to Jinja2 and static content to role files/templates.
- `x2a-rules/221508ff-2fad-4c57-bc6a-693a94890b30.md`: Repository-specific migration guidance artifact; review it with the migration owner before finalizing conventions.

### Target Details

- **Operating System**: The tested target is Fedora 42, with cookbook support also declared for Ubuntu >=18.04 and CentOS >=7. The migration should initially target Fedora/RHEL-family behavior because Vagrant is Fedora-based, then validate Ubuntu separately. Default Ansible package/service names and firewall behavior must be distribution-specific.
- **Virtual Machine Technology**: Vagrant using the libvirt provider; 2 vCPUs and 2 GB memory. No production VM platform is specified.
- **Cloud Platform**: Not specified. No AWS, Azure, or GCP-specific configuration is present.

## Migration Approach

### Key Dependencies to Address

- **Chef local mode / Chef 18.8.54**: Replace `chef-client --local-mode` with an Ansible controller workflow, inventory, roles, `ansible-playbook`, and CI lint/check execution.
- **Berkshelf and Supermarket resolution**: Remove Berkshelf. Use `ansible-galaxy` requirements with pinned collection/role versions and OS package repositories. Prefer built-in modules where practical.
- **memcached 6.1.0**: Replace with `ansible.builtin.package`, service, and configuration tasks, or a reviewed Ansible role. Validate the desired listen address and access policy.
- **redisio 8.0.0 / `selinux` 6.2.4**: Replace with explicit Redis installation/configuration and `ansible.posix.seboolean`/SELinux tasks as needed. Investigate the Berksfile request for redisio `~> 7.2.4` versus the lockfile's 8.0.0 before implementation.
- **nginx cookbook declaration (`~> 12.0`)**: The local cookbook installs the package directly and does not declare a metadata dependency, but the Berksfile includes the external cookbook. Determine whether it is actually required, then use Ansible Nginx tasks/templates and handlers.
- **PostgreSQL**: Use `community.postgresql.postgresql_db` and `postgresql_user`, with the required Python driver and privilege escalation. Replace shell commands using `sudo -u postgres` and tolerate-existing (`|| true`) behavior with idempotent modules.
- **Python application dependencies**: Use a pinned interpreter/virtualenv and requirements lock or hash policy. Avoid installing from a moving `main` branch in production.
- **Vagrant/libvirt**: Keep Vagrant as a smoke-test harness or replace it with the team's standard test platform; document how the controller reaches `192.168.121.10`.

### Security Considerations

- **Hardcoded credentials**: `cookbooks/cache/recipes/default.rb` contains `redis_secure_password_123`; `fastapi-tutorial/recipes/default.rb` contains `fastapi_password` in both SQL commands and the `.env`/`DATABASE_URL`. Remove these values, rotate them, and store replacements in Ansible Vault or an external secret manager.
- **Encrypted data-bag secret**: `nginx_secrets/site.json` is encrypted Chef data-bag content and `solo.rb` references a repository fixture key. Decrypt only at runtime, migrate the token to Vault/secret-manager storage, rotate it, restrict permissions, and remove the Chef key from source and CI artifacts.
- **TLS keys and certificates**: Nginx generates self-signed 2048-bit certificates for all three sites and places private keys under `/etc/ssl/private` with group `ssl-cert`. This is suitable only for development. Production Ansible should deploy CA-signed certificates, protect keys with mode 0600/appropriate group ownership, and define renewal/rotation ownership.
- **Firewall and SSH hardening**: UFW is installed and enabled with default deny while allowing SSH/HTTP/HTTPS; root login and password authentication are disabled through shell edits. Implement validated Ansible hardening tasks, use `lineinfile`/templates safely, preserve console access, and test the effective SSH configuration before restarting `sshd`.
- **Nginx secret file**: The site token is written with mode 0600 and `sensitive true` in Chef. Preserve strict permissions and Ansible `no_log` on secret-bearing tasks.
- **Application service privilege**: FastAPI runs as `root`, and its `.env` is mode 0644. Create a dedicated least-privilege service account, tighten environment-file permissions, and bind only as broadly as required (possibly behind Nginx).
- **Network exposure**: Uvicorn listens on `0.0.0.0:8000`, while Redis/Memcached exposure is not fully shown. Bind caches to localhost or an explicitly trusted network and add firewall rules based on actual consumers.
- **Supply chain**: Git tracks the application at `main`, pip installs an unpinned requirements file, and external Chef artifacts are resolved from Supermarket. Pin revisions, hashes, and collection/package sources, and scan dependencies.

### Technical Challenges

- **Chef ordering and idempotence translation**: Chef recipe inclusion orders security, Nginx, TLS, sites, cache, and application operations. Model explicit Ansible roles and handlers; run with `--check` and converge twice to verify no changes on the second run.
- **Cross-platform package/service differences**: Fedora uses `dnf`, `postgresql-setup`, likely `nginx`/`sshd` service conventions, and UFW may not be the native firewall. Add Fedora/RHEL variables and decide whether to use firewalld or install UFW; test Ubuntu separately because the source advertises both families.
- **Redis configuration workaround**: The Chef Ruby block deletes several generated directives after redisio runs. Determine the intended Redis topology and express the final configuration in a Jinja2 template instead of relying on fragile text mutation.
- **Dynamic site data**: Chef enumerates data bags at runtime and maps hostnames to static files by the first DNS label. Define a typed site list in YAML and explicitly map each site to content, document root, certificate, and enablement state.
- **TLS and Nginx layout**: The source creates Debian-style site directories even on Fedora and assumes the main Nginx template includes them. Verify the included configuration paths and SELinux labels before deploying.
- **Database initialization and repeatability**: Existing Chef shell commands suppress all errors with `|| true`. Ansible must distinguish already-present resources from real failures, set PostgreSQL authentication deliberately, and apply migrations if the application needs them.
- **Application lifecycle**: The current systemd unit starts as root and does not show upgrade/restart behavior for code or requirements changes. Define `daemon-reload`, restart handlers, health checks, rollback, and an upgrade policy.
- **Testing gaps**: No automated ChefSpec/InSpec or integration tests are visible. Establish Molecule or equivalent Fedora/Ubuntu tests, HTTP/TLS checks for all sites, service health checks, firewall/SSH validation, and secret redaction checks.

### Migration Order

1. **Foundation and test harness**: Create Ansible inventory, role layout, requirements, Vault conventions, Fedora Vagrant execution, linting, and baseline acceptance tests.
2. **fastapi-tutorial**: Migrate package installation, Git checkout, virtualenv, PostgreSQL, and systemd as a self-contained application role; resolve and rotate database credentials first.
3. **cache**: Migrate Memcached and Redis with explicit configuration, binding, service enablement, SELinux policy, and secret handling. Validate consumers before restricting network access.
4. **nginx-multisite security baseline**: Implement SSH, firewall, sysctl, Fail2ban, and safe handler behavior before exposing services.
5. **nginx-multisite sites/TLS**: Migrate Nginx templates, static files, site variables, certificate deployment, token secret, and the three virtual hosts. Use production certificates or clearly isolate self-signed development mode.
6. **Cutover and decommissioning**: Run parallel validation, compare rendered configuration and endpoints, rotate all migrated credentials, obtain application/security sign-off, then retire Chef/Berkshelf execution.

### Assumptions

- The requested target is Ansible-managed Linux hosts, initially matching the Fedora 42 Vagrant guest; no production inventory or cloud account is supplied.
- The three local cookbooks are the complete active module set; external cookbooks are dependencies rather than additional local modules.
- `Policyfile.lock.json` is the authoritative record of resolved external versions, although its Redis version conflicts with the Berksfile constraint and must be clarified.
- The repository is an example/development deployment; self-signed certificates and example domains are not assumed acceptable for production.
- The encrypted data-bag key and the actual decrypted token are not available for safe migration and must be supplied through an approved secret process.
- The FastAPI repository, branch, requirements, application schema, and expected health endpoint are external and require owner confirmation.
- The desired Redis/Memcached topology, bind addresses, persistence requirements, and client list are not documented.
- The source's UFW choice is intentional, but Fedora's preferred firewall technology and the production network policy are unknown.
- DNS for the three `cluster.local` names, certificate trust, and host-file setup are not configured by the visible Vagrantfile; acceptance tests must provide them explicitly.
- No rollback procedure, monitoring, backup policy, PostgreSQL version requirement, or data migration plan is present.
- No CI pipeline or automated tests were identified; the migration estimate assumes the team will add them.
- Credentials found in source must be treated as compromised examples and rotated rather than copied into Ansible variables.
- Team coordination should assign separate owners for platform/OS, security/secrets, database/cache, Nginx/TLS, and application release; require peer review of Vault and firewall changes and a documented cutover/rollback rehearsal.
