# MIGRATION FROM CHEF TO ANSIBLE

This repository is a small Chef Solo/local-mode environment containing three local cookbooks and a Vagrant/libvirt test VM. The migration scope is moderate rather than large: the cookbook count is low, but the nginx cookbook delegates important behavior to additional recipes/templates, while the cache and FastAPI cookbooks contain hardcoded credentials and imperative shell workarounds that must be redesigned rather than mechanically translated. A focused team could complete an initial Ansible implementation in approximately 2–4 weeks, including validation on the Fedora VM; production hardening, certificate ownership decisions, and application service testing may extend this to 4–6 weeks.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **nginx-multisite**:
    - Description: Nginx reverse proxy/web server configuration for three SSL-enabled sites (`ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`), with security controls, site content, and certificate path configuration.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef
    - Key Features: Composed `security`, `nginx`, `ssl`, and `sites` recipes; nginx and security templates; fail2ban and UFW settings; SSH hardening; per-site document roots and SSL flags; static test pages.

- **cache**:
    - Description: Installs and configures Memcached and Redis as local caching services, including Redis authentication, runtime directory handling, log directory creation, and service enablement.
    - Path: `cookbooks/cache`
    - Technology: Chef
    - Key Features: External `memcached` and `redisio` cookbook integration; Redis on port 6379; Redis password; `/run/redis` PID directory; SELinux-related compatibility; an imperative configuration cleanup workaround.

- **fastapi-tutorial**:
    - Description: Provisions a Python FastAPI tutorial application from a Git repository, creates a virtual environment, installs requirements, initializes PostgreSQL, creates an application database/user, writes environment configuration, and runs Uvicorn under systemd.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef
    - Key Features: Fedora/RHEL versus Debian-family package branching; PostgreSQL initialization and service management; Git checkout controlled by cookbook attributes; Python venv; systemd unit; application port and database URL configuration.

**CRITICAL PATH VERIFICATION:**
The three cookbook paths above are present in the supplied repository tree and were confirmed by reading their `metadata.rb` and default recipes. The nginx default recipe includes additional recipe files under `cookbooks/nginx-multisite/recipes/`; these are part of the nginx cookbook migration, not separate cookbooks.

### Infrastructure Files

- `Berksfile`: Chef Supermarket and local cookbook dependency declarations. It references local `nginx-multisite`, `cache`, and `fastapi-tutorial`, plus external `nginx`, `memcached`, and `redisio` cookbooks; the commented `ssl_certificate` dependency should not be assumed to be active.
- `Policyfile.rb`: Chef policy definition and active run list for the three local cookbooks.
- `Policyfile.lock.json`: Resolved dependency graph and versions. It records `memcached` 6.1.0, `redisio` 8.0.0, and `selinux` 6.2.4, alongside local cookbook version 1.0.0 locks.
- `solo.rb`: Chef Solo/local-mode paths, including cookbook/data-bag locations and the encrypted data-bag secret path.
- `solo.json`: Run list and nginx/security attributes used by Chef local mode.
- `Vagrantfile`: Fedora 42 base VM, hostname `chef-nginx`, private IP `192.168.121.10`, forwarded ports 80/443, 2 GB RAM, 2 CPUs, and libvirt provider settings.
- `vagrant-provision.sh`: Installs build/Ruby prerequisites, pins Chef to `18.8.54`, installs Berkshelf, vendors dependencies, and runs Chef local mode as root.
- `data_bags/nginx_sites/*.json`: Site IDs, document roots, and SSL-enabled flags for the three virtual hosts.
- `data_bags/nginx_secrets/site.json`: Encrypted Chef data-bag token record, using AES-256-CBC metadata.
- `test/fixtures/encrypted_data_bag_secret`: Repository fixture used by `solo.rb` to decrypt Chef data bags; it must be treated as sensitive even though it is a test fixture.
- `cookbooks/nginx-multisite/templates/` and `files/`: Nginx/security configuration templates and static site test content to be replaced by Ansible templates/copy tasks.

### Target Details

- **Operating System**: Fedora 42 is explicitly selected by Vagrant (`jtarpley/fedora42_base`). The cookbooks also claim support for Ubuntu >=18.04 and CentOS >=7 and contain Fedora/RHEL package branching. The migration should define Fedora 42 as the acceptance target, then deliberately decide whether RHEL-compatible support is required. Package names, firewalld/UFW behavior, SELinux policy, PostgreSQL initialization, and service names require platform-specific validation.
- **Virtual Machine Technology**: Vagrant with the libvirt provider; 2 CPUs, 2048 MB memory, private networking, rsync-mounted repository, and forwarded HTTP/HTTPS ports.
- **Cloud Platform**: Not specified. No cloud provider integration is present.

## Migration Approach

### Key Dependencies to Address

- **Ansible Core and collections**: Establish a supported Ansible version and pin `ansible.posix` and any `community.general`/`community.postgresql` collections in `requirements.yml`. Use `ansible.builtin` modules wherever possible.
- **nginx cookbook 12.x**: Replace with explicit Ansible package/service/template tasks or an approved nginx role. Preserve the repository's local templates only after reviewing the omitted `nginx`, `ssl`, and `sites` recipe behavior. Do not assume the commented `ssl_certificate` cookbook is active.
- **memcached 6.1.0**: Replace with distribution packages and `ansible.builtin.service` plus a minimal, explicit configuration role, or a vetted Ansible role. Validate the Fedora package/service names and bind address.
- **redisio 8.0.0 and selinux 6.2.4**: Replace with Fedora Redis packages, explicit configuration, systemd management, and SELinux-aware file labeling. Reproduce only the required Redis settings rather than the Chef cookbook's generated layout. Preserve the `/run/redis` requirement if still needed.
- **PostgreSQL**: Replace Chef package and `postgresql-setup --initdb` logic with Fedora PostgreSQL package/service tasks and `community.postgresql.postgresql_user`/`postgresql_db` tasks. Make initialization idempotent and version-aware.
- **FastAPI source and Python dependencies**: Use `ansible.builtin.git`, `python`/`pip` modules or controlled commands, and a systemd template. Pin the application revision and Python requirements in the application supply chain; avoid unrestricted repeated `pip install` commands.
- **Chef data bags**: Convert site records into validated Ansible variables, group/host vars, or encrypted Ansible Vault data. The encrypted nginx token must be decrypted only during controlled migration and rotated if exposed.
- **Vagrant provisioning**: Replace the Chef shell provisioner with an Ansible provisioner or an explicit `ansible-playbook` invocation. Retain Vagrant only as a development/acceptance harness unless a different deployment platform is selected.

### Security Considerations

- **Hardcoded Redis credential**: `cookbooks/cache/recipes/default.rb` contains `redis_secure_password_123`. Move this to Ansible Vault or an external secret manager, rotate it, and render Redis configuration with restrictive permissions. Do not place it in plaintext defaults or command-line arguments.
- **Hardcoded PostgreSQL credentials**: The FastAPI recipe embeds `fastapi_password` in SQL commands and the `.env` database URL. Rotate the password, store it in Vault/external secrets, use idempotent PostgreSQL modules, and set `.env` permissions to a restrictive mode such as 0600. The current service runs as `root`; migrate to a dedicated unprivileged application account.
- **Command-line secret exposure**: Current `psql -c` commands can expose credentials in process/audit output and use `|| true`, masking failures. Replace them with module parameters, peer-authenticated administrative operations, and explicit failure handling.
- **TLS certificates and private keys**: Nginx is configured for SSL and uses `/etc/ssl/certs` and `/etc/ssl/private`; the provisioner warns that self-signed certificates are used, but the reviewed files do not show certificate material or issuance automation. Decide whether to use an internal CA, ACME, or externally supplied certificates. Vault private keys and deploy them with restrictive ownership/mode.
- **Encrypted data bags**: `data_bags/nginx_secrets/site.json` contains an encrypted token, and `test/fixtures/encrypted_data_bag_secret` is a decryption fixture. Treat both as credentials, audit repository history, rotate if necessary, and migrate the secret to Vault or another managed secret backend.
- **SSH and host firewall posture**: Existing attributes request disabling root SSH and password authentication and enabling fail2ban/UFW. On Fedora, UFW may not be the native firewall path; choose and test firewalld/nftables, preserve an out-of-band recovery path, and ensure fail2ban works with the actual log/journal format.
- **SELinux**: The lock includes `selinux` through Redis, and the recipe comments mention SELinux labeling. Keep SELinux enforcing where possible and add explicit contexts/booleans only where required; test nginx, Redis, PostgreSQL, and the application under enforcing mode.
- **Root-owned application**: The current application directory and systemd service use root. Create a dedicated service user, limit writable paths, and ensure Git checkout, venv, logs, and environment files have appropriate ownership.

### Technical Challenges

- **Incomplete visibility into composed nginx behavior**: The default recipe calls `security`, `nginx`, `ssl`, and `sites`, while the metadata/templates/data bags define behavior across several files. Before implementation, map those recipes and their template variables into one Ansible role contract and validate all three virtual hosts.
- **Chef resource semantics are not one-to-one with Ansible**: `include_recipe`, Chef notifications, custom `lineinfile`, and the Redis `ruby_block` cleanup need idempotent tasks and handlers. Replace the cleanup hack with a managed Redis configuration template where feasible.
- **Fedora 42 compatibility**: The repository mixes Fedora 42 execution with Ubuntu/CentOS support claims. Confirm package names, PostgreSQL initialization commands, nginx service names, firewall implementation, SELinux labels, and Redis layout on the actual target.
- **Application source ambiguity**: The reviewed recipe uses `node['fastapi_tutorial']['repository']`, `revision`, `app_path`, and `service_port`, but their values are in an attribute file that was not required for the high-level inventory. Capture and validate these values before migration; ensure the selected revision contains `requirements.txt` and `app.main`.
- **Database/application ordering**: The FastAPI service depends on PostgreSQL and the database existing. Use handlers or explicit task ordering and service readiness checks; avoid the current unconditional SQL commands and masked errors.
- **Certificate lifecycle**: Site records only state that SSL is enabled. Certificate generation, SAN coverage, renewal, and key distribution are not evident. This is a potential schedule and production-readiness blocker.
- **Testing gap**: The repository provides Vagrant smoke-test content and forwarded ports but no visible automated ChefSpec/InSpec or application integration suite. Establish Ansible Molecule or Vagrant-based tests for idempotence, ports, services, TLS, authentication, and SELinux before cutover.
- **Dependency drift**: `Berksfile` asks for `redisio ~> 7.2.4`, while the lock resolves `redisio` 8.0.0. Treat the lock as the current effective resolution, document the discrepancy, and avoid carrying obsolete cookbook constraints into the Ansible design.

### Migration Order

1. **Foundation and inventory**: Define Fedora 42 inventory, Ansible collections, Vault boundaries, service account conventions, and Vagrant/Ansible execution. Capture the effective Chef attributes and the missing central recipe behavior.
2. **cache**: Migrate Memcached and Redis first as bounded service roles. Validate ports, authentication, persistence/configuration expectations, SELinux, and idempotence; rotate the Redis password during migration.
3. **PostgreSQL portion of fastapi-tutorial**: Install and initialize PostgreSQL, create the database/user securely, and establish database readiness checks.
4. **FastAPI application portion**: Deploy the pinned Git revision, venv and dependencies, secure environment file, dedicated user, and systemd unit. Validate application health and restart behavior.
5. **nginx-multisite security foundation**: Implement package/service, firewall, SSH hardening, fail2ban, SELinux, and certificate/key handling with rollback safeguards.
6. **nginx sites and cutover**: Translate all virtual-host templates, document roots, static test content, and SSL settings; test each hostname and forwarded port, then perform staged production cutover.
7. **Decommission Chef**: Once parallel validation is complete, remove Chef/Berkshelf provisioning and retain only historical lock/data migration documentation as appropriate.

### Assumptions

- The three directories under `cookbooks/` with `metadata.rb` are the complete local cookbook inventory.
- Chef local mode is the effective execution model; there is no Chef Server or external node classification shown.
- `Policyfile.lock.json` represents the currently resolved external dependency versions, even where `Berksfile` constraints differ.
- Fedora 42/libvirt is the primary migration test target; Ubuntu and CentOS support claims are not proof of tested compatibility.
- The values of FastAPI attributes and the detailed behavior of nginx sub-recipes/templates require a follow-up implementation review before code freeze.
- No cloud platform, external certificate authority, production DNS, load balancer, monitoring, backup, or deployment pipeline is represented in the reviewed repository.
- The three site data bags are configuration records, while the nginx secret data bag and fixture are sensitive material; exact production secret ownership and rotation policy must be confirmed.
- Existing self-signed certificates are suitable only for development smoke tests, not production.
- The application repository is reachable from target hosts and its referenced revision provides the expected FastAPI layout and requirements file.
- Redis and PostgreSQL data persistence/backup requirements are not specified and must be agreed before production migration.
- A temporary parallel-run or rollback window will be available, with service ports/DNS and certificate changes coordinated by the platform, security, and application teams.
- Recommended coordination: platform engineers own inventory, roles, and Vagrant validation; application owners verify FastAPI/database behavior; security owns secret rotation, SSH/firewall/SELinux review, and certificate policy; release operations owns staged cutover, rollback, and decommissioning of Chef.
