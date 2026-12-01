# MIGRATION FROM CHEF TO ANSIBLE

This is a small Chef Solo/local-mode repository containing three local cookbooks that provision a Fedora-based Vagrant VM: an Nginx multi-site web tier, Memcached/Redis caching, and a FastAPI tutorial application backed by PostgreSQL. The target Ansible implementation is modest in module count but has meaningful security and integration work because the source contains an encrypted data-bag secret, hardcoded database/cache credentials, generated development certificates, firewall/SSH hardening, service ordering, and a number of shell-based workarounds. A realistic migration is approximately **1–2 weeks for one engineer**, including inventory/role design, implementation, secret conversion, Fedora validation, and regression testing; allow **2–3 weeks** if production-grade TLS, application deployment, and team review are in scope.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

**CRITICAL PATH VERIFICATION:**
Only modules whose paths were present in the repository tree and reviewed are listed below.

- **nginx-multisite**:
    - Description: Nginx web tier serving three independently configured sites (`ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`) with static content, SSL-enabled virtual hosts, security headers/configuration, Fail2ban, UFW, SSH hardening, and sysctl settings.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef cookbook
    - Key Features: Nginx installation and service management, per-site templates and symlinks, encrypted site-token deployment, self-signed certificate generation for development, UFW default-deny rules, Fail2ban, disabled root SSH login and password authentication.
    - Ansible shape: A role split into `nginx`, `security`, and site/certificate tasks is preferable, with `group_vars` or structured variables replacing data-bag enumeration.

- **cache**:
    - Description: Caching services cookbook that installs and enables Memcached and Redis, configures a Redis server on port 6379, creates its log directory, and applies a configuration workaround for the generated Redis configuration.
    - Path: `cookbooks/cache`
    - Technology: Chef cookbook
    - Key Features: Memcached dependency, RedisIO dependency, Redis authentication, Fedora-specific PID directory `/run/redis`, Redis service enablement, and post-generation configuration cleanup.
    - Ansible shape: A cache role using package/service modules and a managed Redis configuration template; avoid reproducing the Ruby `ruby_block` hack unless the underlying RedisIO behavior is confirmed necessary.

- **fastapi-tutorial**:
    - Description: FastAPI tutorial application deployment that installs Python/PostgreSQL prerequisites, clones `https://github.com/dibanez/fastapi_tutorial.git` at `main`, creates a virtual environment, installs `requirements.txt`, initializes PostgreSQL where needed, creates the application database/user, writes `.env`, and runs Uvicorn through systemd on port 8000.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef cookbook
    - Key Features: Fedora/RHEL versus Debian-family package branching, PostgreSQL initialization, Git-based application deployment, Python virtualenv, systemd unit, and database bootstrap.
    - Ansible shape: Separate PostgreSQL/application roles or clearly separated task files, with `community.postgresql`, `ansible.builtin.git`, `pip`, `template`, and `systemd` modules.

### Infrastructure Files

- `Berksfile`: Chef Supermarket and local cookbook dependency sources. It declares local `nginx-multisite`, `cache`, and `fastapi-tutorial`, plus external `nginx ~> 12.0`, `memcached ~> 6.0`, and `redisio ~> 7.2.4`; the SSL cookbook line is commented out.
- `Policyfile.rb`: Defines policy `chef-examples`, its local cookbooks, and the three-cookbook run list.
- `Policyfile.lock.json`: Resolved Chef dependency snapshot. It records local cookbook version `1.0.0`, Memcached `6.1.0`, RedisIO `8.0.0`, and SELinux `6.2.4`. The lockfile should be treated as the source of versions during validation, but its resolved set does not visibly include the Berksfile's Nginx declaration.
- `solo.rb`: Chef Solo paths, data-bag location, encrypted data-bag secret path, cache path, and logging configuration.
- `solo.json`: Chef run list plus Nginx SSL paths and security defaults.
- `Vagrantfile`: Fedora 42 base box, hostname `chef-nginx`, private IP `192.168.121.10`, HTTP/HTTPS port forwarding, 2 GB RAM/2 CPUs, libvirt provider, and rsync of the repository into `/chef-repo`.
- `vagrant-provision.sh`: Installs build/Ruby prerequisites, pins Chef 18.8.54, installs Berkshelf, vendors dependencies, and runs Chef local mode as root.
- `data_bags/nginx_sites/*.json`: Three site definitions containing hostname, document root, and SSL enablement.
- `data_bags/nginx_secrets/site.json`: Encrypted site token consumed by the Nginx cookbook.
- `test/fixtures/encrypted_data_bag_secret`: Local encrypted data-bag key fixture; it must not be casually copied into Ansible inventory or Git history.
- `x2a-rules/b07cc3f5-799e-45f0-a782-d6ba37f9a261.md`: Repository-side rule/documentation artifact; review its intended automation constraints before implementation, but it is not a Chef module.

### Target Details

- **Operating System**: Fedora 42 is explicitly selected by `Vagrantfile`. The cookbook metadata also claims Ubuntu >=18.04 and CentOS >=7 support, and the FastAPI recipe has Fedora/RHEL and non-Fedora branches. The first Ansible target should therefore be Fedora 42, with cross-platform support treated as a later requirement rather than assumed.
- **Virtual Machine Technology**: Vagrant using the libvirt provider; 2 vCPUs, 2048 MB RAM, private networking, and forwarded ports 8080/8443.
- **Cloud Platform**: Not specified. No AWS, Azure, or GCP configuration was found.

## Migration Approach

### Key Dependencies to Address

- **Nginx package/service**: Replace Chef package/template/service resources with `ansible.builtin.dnf`, `template`, `file`, `systemd`, and `notify` handlers. Confirm Fedora's Nginx include paths before retaining the Debian-style `sites-available`/`sites-enabled` layout.
- **Memcached 6.1.0**: Replace the Chef cookbook with Fedora package/service tasks and an explicit configuration template. Confirm required listen address and firewall exposure; the reviewed cookbook does not define those values.
- **RedisIO 8.0.0 and SELinux 6.2.4**: Replace with Fedora Redis packages/service tasks, SELinux policy/file-context tasks where required, and a managed Redis config. Validate the `/run/redis` PID path and authentication syntax against the chosen Redis version.
- **PostgreSQL**: Replace package installation, `postgresql-setup --initdb`, service management, and SQL shell commands with `community.postgresql.postgresql_db`, `postgresql_user`, and preferably `community.postgresql.postgresql_privs`. The required Python PostgreSQL driver must be installed for Ansible database modules.
- **FastAPI repository and Python dependencies**: Use `git`, `package`, `ansible.builtin.pip` inside a virtualenv, and a pinned application revision. `main` is mutable, so establish a release commit or tag for repeatable deployments.
- **Fail2ban/UFW/SSH/sysctl**: Use Fedora-compatible packages and configuration templates. UFW may not be the native/firewall tooling on Fedora; decide whether to retain UFW or migrate to firewalld/nftables and test the resulting policy.
- **Chef encrypted data bags**: Convert the encrypted site token to Ansible Vault or an approved external secret manager. Do not migrate Chef ciphertext and key material as an opaque operational dependency without a deliberate re-encryption process.
- **Vagrant provisioning**: Replace `vagrant-provision.sh` Chef installation/vendor steps with an Ansible provisioner or a documented `ansible-playbook` invocation, retaining Vagrant only as the development test harness.

### Security Considerations

- **Hardcoded credentials**: `cookbooks/cache/recipes/default.rb` visibly contains the Redis password `redis_secure_password_123`; the FastAPI recipe visibly contains PostgreSQL password `fastapi_password` in SQL and the `.env` database URL. Treat both as compromised examples: rotate them, move them to Vault/external secrets, and use restrictive file permissions.
- **Encrypted site token**: Nginx loads `data_bags/nginx_secrets/site.json` through Chef encrypted data bags and writes `/etc/nginx/secrets/site_token` with mode `0600`. Store the replacement token in Ansible Vault or a secret backend, use `no_log` on sensitive tasks, and preserve root ownership and mode.
- **Data-bag key**: `test/fixtures/encrypted_data_bag_secret` contains the local key fixture. Verify whether it is test-only, remove it from distributable production workflows, and rotate any real secret it may protect.
- **TLS certificates**: The source generates 365-day, 2048-bit self-signed certificates with private keys under `/etc/ssl/private`; this is suitable only for development and causes browser warnings. Production migration should use an enterprise certificate workflow or ACME, renewals, SAN validation, and Vault-protected private keys.
- **SSH and host firewall**: Preserve the intent to disable root login and password authentication, but validate access keys/console recovery before applying. Reconcile UFW commands with Fedora's native firewall stack and ensure SSH remains reachable during rollout.
- **Nginx and application permissions**: Preserve root-only secret access, avoid running FastAPI as `root`, and use a dedicated service account with a writable application/log directory. Review the current world-readable `.env` mode `0644` and tighten it.
- **Database exposure and idempotence**: The source uses shell SQL with `|| true`, which can conceal failures and leaves credentials in process/configuration text. Use idempotent database modules, local socket authentication where possible, and least-privilege grants.
- **Supply chain**: The application clones an external GitHub `main` branch and installs unconstrained `requirements.txt`. Pin the commit and dependency hashes or use an approved artifact repository.

### Technical Challenges

- **Chef data-bag model to Ansible variables**: Three site records are dynamically enumerated by Chef. Define a typed list/map of sites in group variables and preserve each hostname, document root, SSL state, and static-content mapping.
- **Chef template semantics and handlers**: Nginx, security, Fail2ban, and sysctl templates need conversion and syntax validation. Use `nginx -t`, `fail2ban-client`, and service handlers before reloads.
- **Fedora versus cookbook portability**: The cookbook claims Ubuntu/CentOS support but the tested box is Fedora 42. Package names, service names, SELinux behavior, UFW availability, and Nginx include conventions require explicit Fedora testing.
- **Redis configuration workaround**: The Chef recipe edits generated Redis configuration with a Ruby block and removes replication-related directives. Determine why this is needed in RedisIO 8.0.0, then replace it with an intentional template or current package configuration rather than a blind text mutation.
- **Application readiness and ordering**: PostgreSQL initialization, database creation, virtualenv installation, systemd daemon reload, and application start have ordering dependencies. Add handlers and health checks; ensure the service does not start before the database and code are ready.
- **Current dependency inconsistency**: Berksfile constraints mention RedisIO `~> 7.2.4` and Nginx `~> 12.0`, while the lock resolves RedisIO `8.0.0` and does not visibly lock Nginx. Reconcile the effective Chef behavior before using it as the migration baseline.
- **Testing gap**: The repository shows a Vagrant fixture but no visible automated cookbook tests. Build an Ansible Molecule or Vagrant validation scenario covering idempotence, ports, virtual hosts, certificates, firewall, Redis/Memcached, PostgreSQL, and FastAPI health.

### Migration Order

1. **Foundation and target contract**: Freeze the Fedora 42 test baseline, inventory variables, site data model, secret ownership, firewall policy, and desired service accounts. Reconcile Berksfile/Policyfile discrepancies.
2. **Security baseline**: Implement SSH hardening, sysctl, firewall, Fail2ban, package prerequisites, and Ansible Vault integration in a safe staged mode with access recovery tested.
3. **Cache services**: Migrate Memcached and Redis because they are comparatively isolated, while resolving the Redis configuration workaround and rotating the visible password.
4. **PostgreSQL and FastAPI application**: Implement database/user provisioning, pinned code checkout, virtualenv, `.env` secret handling, dedicated systemd service user, and application health checks.
5. **Nginx and multi-site delivery**: Migrate the site map, static files, virtual-host templates, secret token, TLS workflow, and reload validation; then connect proxying/application behavior if required by the actual site templates.
6. **Integration, idempotence, and cutover**: Run the complete playbook repeatedly in Vagrant/libvirt, compare all three hostnames and forwarded ports, perform security review, and document rollback and operator procedures.

### Assumptions

- The intended first target is the Fedora 42 Vagrant/libvirt VM, not an already-existing production fleet.
- The three local directories containing `metadata.rb` and `recipes/default.rb` are the complete cookbook inventory.
- The Nginx templates and static files are part of the migration scope even though the plan does not reproduce their full contents.
- The site certificates are development certificates; production certificate ownership and renewal requirements are not specified.
- The encrypted data-bag token is required by the Nginx deployment, but its business purpose and rotation owner are unspecified.
- The fixture key is assumed to be non-production until proven otherwise; credential rotation is required if that assumption is false.
- The FastAPI repository, its `main` branch, and its `requirements.txt` are external inputs and were not audited here; compatibility and licensing need confirmation.
- The desired production topology is unclear: the source installs PostgreSQL, Redis, Memcached, FastAPI, and Nginx on one host. Ansible inventory should allow later separation by role/group.
- Nginx site definitions do not visibly specify upstream proxy behavior; migration should preserve the reviewed behavior rather than infer additional reverse-proxy requirements.
- UFW is explicitly configured by Chef, but Fedora's preferred firewall implementation may differ; the team must choose compatibility versus native firewalld/nftables.
- No cloud platform, CI pipeline, deployment approval process, monitoring, backup policy, or rollback procedure is specified.
- No automated Chef tests were identified in the reviewed tree; acceptance criteria and service health checks must be created during migration.
- Team coordination should assign owners for platform/security, secrets, application/runtime, and web delivery; review the Ansible role interfaces together before parallel implementation, and require a shared Vagrant/Molecule test plus security sign-off before cutover.
