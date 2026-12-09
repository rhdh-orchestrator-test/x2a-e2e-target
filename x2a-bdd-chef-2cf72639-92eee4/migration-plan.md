# MIGRATION FROM CHEF TO ANSIBLE

This repository is a small Chef Solo/local-mode environment with three local cookbooks: an Nginx multi-site/security stack, a Redis and memcached cache stack, and a FastAPI/PostgreSQL application stack. The migration is moderate in breadth but has several security-sensitive and platform-specific behaviors. A two- to four-week effort is a reasonable initial estimate for one engineer, including implementation, test coverage, and a parallel validation run; production hardening, certificate integration, and application ownership decisions may extend this timeline.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **nginx-multisite**:
    - Description: Nginx web front end for three SSL-enabled virtual hosts, with static site content, generated server configurations, firewall policy, fail2ban, SSH hardening, sysctl settings, and development self-signed certificates.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef
    - Key Features: Nginx service management, `test.cluster.local`, `ci.cluster.local`, and `status.cluster.local` sites, encrypted site-token deployment, UFW rules, fail2ban, root-login/password-auth restrictions, and templated configuration.
    - Migration complexity: High relative to the repository because it combines multiple operating-system controls, templates, links, secrets, and certificate lifecycle behavior.

- **cache**:
    - Description: Installs and configures memcached and Redis, including an authenticated Redis listener on port 6379 and Fedora-specific runtime-directory handling.
    - Path: `cookbooks/cache`
    - Technology: Chef
    - Key Features: Memcached dependency, RedisIO dependency, Redis password configuration, `/run/redis` PID directory, Redis log directory, service enablement, and a post-configuration cleanup workaround for Redis replication directives.
    - Migration complexity: Moderate; the service setup is straightforward, but authentication and the imperative configuration workaround require careful idempotent Ansible design.

- **fastapi-tutorial**:
    - Description: Provisions a FastAPI tutorial application from GitHub, installs Python and PostgreSQL prerequisites, creates a virtual environment, initializes PostgreSQL where required, creates the application database/user, and runs Uvicorn under systemd on port 8000.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef
    - Key Features: Repository checkout at the `main` revision, Python virtualenv and requirements installation, PostgreSQL service/database setup, root-owned `.env`, and a generated `fastapi-tutorial.service`.
    - Migration complexity: Moderate to high because application deployment, database initialization, credentials, service ownership, and external source-code drift need to be clarified.

**CRITICAL PATH VERIFICATION:**
All module paths above were present in the supplied repository tree and their primary `recipes/default.rb` entrypoints were reviewed. No Puppet, Salt, or PowerShell modules were identified.

### Infrastructure Files

- `Berksfile`: Chef Supermarket and local cookbook dependency source. It declares `nginx ~> 12.0`, `memcached ~> 6.0`, and `redisio ~> 7.2.4`; translate these into explicit Ansible role/collection requirements and package/service tasks rather than carrying cookbook versions forward.
- `Policyfile.rb`: Defines policy `chef-examples`, local cookbook paths, and the three-cookbook run list. It is the closest source-of-truth for orchestration order and should map to an Ansible site playbook and role dependencies.
- `Policyfile.lock.json`: Locks local cookbook versions and resolved dependencies, including memcached 6.1.0, redisio 8.0.0, and selinux 6.2.4. Preserve this as migration evidence, but create an Ansible dependency lock/requirements file and validate package versions independently.
- `solo.rb`: Chef Solo/local-mode paths, data-bag paths, encrypted data-bag secret location, and logging settings. Replace with inventory, group variables, Vault configuration, and controller-side logging.
- `solo.json`: Run list plus Nginx SSL paths and security defaults. Convert these settings into role defaults/group variables, with security values reviewed before rollout.
- `Vagrantfile`: Defines the Fedora 42 base box, hostname, private IP `192.168.121.10`, forwarded ports 8080/8443, 2 GB RAM, 2 CPUs, libvirt provider, and rsync-mounted repository. It should become an Ansible Vagrant test target or be retained as an integration harness.
- `vagrant-provision.sh`: Installs Chef 18.8.54/Berkshelf and runs Chef local mode. Replace the Chef installation/bootstrap portion with Ansible provisioning or an Ansible-compatible Vagrant provisioner.
- `data_bags/nginx_sites/*.json`: Three site definitions containing IDs, document roots, and SSL enablement. Convert to structured inventory/group/host variables or a data-driven list consumed by the Nginx role.
- `data_bags/nginx_secrets/site.json`: Encrypted Chef data bag containing the site token. Decrypt only for controlled migration and re-encrypt in Ansible Vault or an external secret manager; do not commit plaintext.
- `test/fixtures/encrypted_data_bag_secret`: Chef encrypted-data-bag key material used by local testing. Treat as sensitive and rotate/revoke if it has been used beyond isolated development.
- `cookbooks/nginx-multisite/templates/`, `files/`, and `resources/`: Nginx, security, fail2ban, sysctl, virtual-host templates, static index files, and a custom `lineinfile` resource. These become Jinja2 templates, `copy`/`template` tasks, handlers, and native Ansible modules.
- `x2a-rules/3470c232-dfba-4c10-b6ca-105396a7d83a.md`: Repository migration-rule/documentation artifact; review it with the migration team before finalizing generated role conventions.

### Target Details

- **Operating System**: Fedora 42 is explicitly selected by Vagrant. The cookbooks also advertise Ubuntu >=18.04 and CentOS >=7 and contain Fedora/RHEL branching, so the initial target should be Fedora 42 while cross-platform support is treated as a separate acceptance criterion. Package names, UFW availability, service names, SELinux behavior, and PostgreSQL initialization must be validated on the chosen target.
- **Virtual Machine Technology**: libvirt via Vagrant, with 2 CPUs, 2048 MB memory, rsync synchronization, and private networking.
- **Cloud Platform**: Not specified. No AWS, Azure, or GCP integration was found.

## Migration Approach

### Key Dependencies to Address

- **Ansible core and collections**: Pin a supported Ansible version and document collections. Use `ansible.posix.firewalld` or another Fedora-appropriate firewall approach; do not assume UFW is the preferred Fedora implementation.
- **Nginx**: Replace the declared Chef `nginx ~> 12.0` dependency with Fedora package installation, an Ansible Nginx role or locally owned role, Jinja2 templates, and handlers. The local cookbook directly installs the package and does not visibly include the external Nginx cookbook, so confirm whether it is an unused Berks dependency.
- **memcached 6.1.0 / RedisIO 8.0.0**: Replace cookbook behavior with distro packages or vetted Ansible roles. Pin/validate Redis and memcached versions, service names, config locations, and SELinux labels.
- **SELinux 6.2.4**: Preserve enforcing-mode compatibility and file contexts rather than porting the Chef cookbook. Use `ansible.posix.seboolean`, `sefcontext`, and restorecon-style tasks where required.
- **PostgreSQL**: Use `community.postgresql` for databases/users and Fedora package/service tasks. Replace shell `psql` commands and `|| true` with idempotent database modules and explicit privilege handling.
- **Python/Git/application repository**: Use package, git, pip/virtualenv, and systemd modules. The repository is `https://github.com/dibanez/fastapi_tutorial.git` at mutable `main`; define a release commit or tag for repeatable deployment.
- **OpenSSL/certificates**: Use `community.crypto` or an approved certificate-management process. Development self-signed certificates must not be promoted to production.
- **fail2ban and firewall**: Use package/service/template tasks and handlers, with a Fedora firewall design and a documented SSH access safety procedure.

### Security Considerations

- **Credential exposure in source**: `cache` contains the literal Redis password `redis_secure_password_123`; `fastapi-tutorial` contains the database password `fastapi_password` in SQL commands and the generated `.env`. Move both to Ansible Vault or an external secret manager, rotate them, and prevent them from appearing in task output.
- **Chef encrypted data bag**: `nginx_secrets/site.json` contains an encrypted site token and `test/fixtures/encrypted_data_bag_secret` contains the local decryption key. Migrate the token to Vault/external secrets, restrict file permissions, and rotate the token/key if repository access was broad.
- **TLS/private keys**: Nginx writes keys under `/etc/ssl/private` with root/`ssl-cert` ownership and mode 0640, but the cookbook generates self-signed certificates. Define ownership, renewal, key backup, and production certificate issuance explicitly; never use the development certificate generation path for public services.
- **SSH and firewall**: Root login and password authentication are disabled, while SSH/HTTP/HTTPS are allowed. Implement with validated Ansible modules and a connection-preserving rollout; confirm the deployment user has key-based sudo access before changing SSH.
- **Application privilege**: The FastAPI systemd unit runs as `root` and binds to all interfaces. Create a dedicated unprivileged service account, restrict bind exposure through Nginx/firewall, and review filesystem ownership.
- **Secret file permissions**: The `.env` is generated mode 0644 and contains a database URL. Change to restrictive permissions and preferably inject secrets through a protected environment file or secret manager.
- **Supply-chain controls**: Pin the Git revision, Python dependencies, Ansible collections, and OS package repositories where practical. Review the external GitHub application before allowing automated deployment.
- **Sensitive logging**: Mark secret-bearing tasks `no_log: true` and ensure Vault values are not printed during check mode or failure output.

### Technical Challenges

- **Cross-platform assumptions**: The cookbook advertises Ubuntu/CentOS but the test VM is Fedora 42. UFW, PostgreSQL initialization, Nginx layout, SELinux labels, and service names differ. Start with Fedora acceptance tests, then add explicit OS-family variables rather than silently broadening support.
- **Chef data bags to Ansible data model**: Dynamic enumeration of `nginx_sites` must become a typed list/map, preserving three site names, roots, SSL flags, and static content mappings. Validate that no stale site is left enabled when data is removed.
- **Imperative Redis workaround**: The Ruby block edits generated Redis configuration by removing replication directives. Determine why redisio emits them, model the desired configuration directly, and use an Ansible template or line-in-file task with a handler instead of an unbounded rewrite.
- **Database idempotency**: Existing Chef shell commands ignore failures and can conceal partial state. Design explicit checks, migration ownership, password rotation behavior, and PostgreSQL authentication rules before cutover.
- **Application lifecycle**: Installing requirements on every run and tracking `main` can cause unplanned upgrades. Introduce immutable revisions, dependency caching, service restart handlers, health checks, and rollback procedure.
- **Nginx layout and generated content**: Fedora does not inherently use Debian-style sites-enabled directories, although this cookbook creates them. Preserve the intended include behavior in `nginx.conf` and test all three HTTPS virtual hosts.
- **Testing gap**: The repository provides Vagrant provisioning but no visible Ansible/Molecule or equivalent acceptance suite. Build tests for idempotence, service health, ports, certificates, firewall rules, Redis authentication, database connectivity, and SSH safety.
- **Dependency ambiguity**: Berksfile declares Nginx and older RedisIO constraints, while the lock resolves RedisIO 8.0.0 and does not list Nginx. Reconcile the actual Chef lock/runtime behavior before treating it as a definitive baseline.

### Migration Order

1. **Foundation and test harness**: Create Ansible inventory, Fedora 42 Vagrant/libvirt test workflow, Vault structure, common variables, facts-based package/service mappings, and baseline validation.
2. **cache**: Migrate memcached/Redis installation and service management first, including secret handling and idempotent Redis configuration. This isolates stateful service behavior.
3. **fastapi-tutorial**: Migrate packages, PostgreSQL, database/user creation, application checkout, virtualenv, protected environment configuration, and a non-root systemd service. Validate independently before wiring it behind a proxy.
4. **nginx-multisite security baseline**: Implement Nginx, fail2ban, sysctl, SSH hardening, firewall, certificate paths, and secret deployment with safe handlers and rollback controls.
5. **nginx-multisite sites and TLS**: Convert the three site data records, static content, templates, symlinks, and certificate strategy; then perform end-to-end HTTP/HTTPS tests and proxy integration if the application is expected to be exposed through Nginx.
6. **Cutover and decommissioning**: Run Chef and Ansible in separate test VMs, compare effective configuration, perform a staged host migration, and retire Chef only after rollback and operational ownership are documented.

Estimated implementation effort is approximately 2–4 weeks for one engineer or 1–2 weeks for two engineers working with coordinated review, excluding production certificate issuance, external secret-manager integration, and application redesign.

### Assumptions

- The supplied tree is complete for the relevant Chef repository; no additional cookbooks, roles, environments, or CI pipelines were available for review.
- The three local cookbooks are the complete migration scope and their default recipes are all executed by the policy run list.
- Fedora 42 is the primary target because it is the explicit Vagrant box; Ubuntu/CentOS support is not assumed to be required in the first delivery.
- `nginx-multisite` template contents and the custom resource may contain additional behavior not fully reviewed; template parity testing is required before cutover.
- The three `nginx_sites` records are intended to remain the managed virtual hosts and their document roots are safe to manage.
- Self-signed certificates are development-only, despite the current cookbook generating them automatically.
- The Redis and PostgreSQL passwords are examples or development credentials, but they must be treated as compromised until confirmed and rotated.
- The encrypted data-bag key and site token are valid only for the current Chef workflow; their production sensitivity and rotation status are unknown.
- The external FastAPI repository, its `requirements.txt`, application health endpoint, and desired release process were not inspected; application owners must define supported revisions and health checks.
- The FastAPI service currently runs on port 8000 and Nginx is not visibly configured to proxy to it in the reviewed recipe code; the desired relationship between the application and three sites requires confirmation.
- PostgreSQL data persistence, backup, replication, and schema migration ownership are not defined by the repository and must be designed separately.
- No cloud provider, production inventory, DNS automation, centralized logging, monitoring, or secret manager is specified.
- The `x2a-rules` document may impose migration conventions that were not incorporated into the source configuration review and must be approved by the migration lead.
- Team coordination should assign separate owners for platform/common Ansible foundations, cache services, application/database deployment, Nginx/security, secrets, and test/operations; all owners should agree on variable names, Vault boundaries, acceptance tests, and a single cutover/rollback runbook.
