# MIGRATION FROM CHEF TO ANSIBLE

This repository is a small Chef Solo/local-mode environment with three local cookbooks executed together: an Nginx multi-site/security stack, a Redis and memcached cache stack, and a FastAPI tutorial application backed by PostgreSQL. The migration is moderate in scope rather than large in volume: the implementation is compact, but it includes cross-cutting service ordering, OS-specific behavior, generated TLS material, encrypted Chef data bags, firewall/SSH hardening, and application credentials. A focused team should be able to build and validate an initial Ansible equivalent in approximately 2–3 weeks, with another 1–2 weeks for security review, repeatability testing, and cutover documentation.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **nginx-multisite**:
    - Description: Nginx web server configuration for three SSL-enabled static sites, including site directories, sample index content, virtual hosts, TLS certificates, security headers, rate limits, and host hardening.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef
    - Key Features: Nginx installation and service management; `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local` site data; HTTP-to-HTTPS redirects; self-signed RSA certificates; Fail2ban; UFW rules; SSH hardening; sysctl hardening; custom Nginx templates and a custom line-editing resource.

- **cache**:
    - Description: Memcached and Redis cache-service provisioning, including an authenticated Redis instance listening on port 6379 and Redis log-directory setup.
    - Path: `cookbooks/cache`
    - Technology: Chef
    - Key Features: Inclusion of external `memcached` and `redisio` cookbooks; Redis password configuration; `/run/redis` PID path for Fedora; Redis configuration cleanup workaround; Redis enablement.

- **fastapi-tutorial**:
    - Description: Deployment of a FastAPI tutorial application from Git, with Python tooling, PostgreSQL initialization, application database/user creation, a virtual environment, environment configuration, and a systemd service.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef
    - Key Features: Fedora/RHEL versus non-Fedora package selection; repository checkout at `main`; Python virtualenv and requirements installation; PostgreSQL service; `fastapi` database and user; Uvicorn on port 8000; systemd service running as root.

**CRITICAL PATH VERIFICATION:**
All module paths above are present in the supplied repository tree. Each module's primary entrypoint is its verified `recipes/default.rb` file. No Puppet, Salt, or PowerShell modules were identified.

### Infrastructure Files

- `Berksfile`: Chef Supermarket source, local cookbook declarations, and external cookbook constraints for Nginx, memcached, and Redis.
- `Policyfile.rb`: Chef Policyfile named `chef-examples`; defines the three local cookbooks and their run list.
- `Policyfile.lock.json`: Resolved cookbook versions and dependency graph, including memcached 6.1.0, redisio 8.0.0, and selinux 6.2.4.
- `Vagrantfile`: Fedora 42 base box, libvirt provider, 2 GB RAM/2 CPUs, private IP `192.168.121.10`, forwarded HTTP/HTTPS ports, rsync repository mount, and shell provisioning.
- `vagrant-provision.sh`: Installs build/Ruby prerequisites, pins Chef to `chef-bin` 18.8.54, installs Berkshelf, vendors dependencies, and runs Chef local mode.
- `solo.rb`: Chef cache, cookbook, data bag, encrypted-data-bag-secret paths, and logging configuration.
- `solo.json`: Chef run list and global Nginx SSL/security attributes.
- `data_bags/nginx_sites/*.json`: Three site definitions and document roots; all sites request SSL.
- `data_bags/nginx_secrets/site.json`: Encrypted site token data bag item.
- `test/fixtures/encrypted_data_bag_secret`: Local development key material reference for decrypting the Chef data bag; must not be carried into production.
- `cookbooks/nginx-multisite/files/default/*`: Static sample `index.html` content copied into each site document root.
- `cookbooks/nginx-multisite/templates/default/*`: Nginx, virtual-host, Fail2ban, and kernel-hardening configuration sources.

### Target Details

- **Operating System**: Fedora 42 is explicitly selected by Vagrant (`jtarpley/fedora42_base`). Cookbook metadata also claims Ubuntu >=18.04 and CentOS >=7 support, but the tested path is Fedora and uses `dnf`, Fedora Nginx paths, `/run/redis`, and an `nginx` service account. The Ansible implementation should initially target Fedora 42/RHEL-family behavior and separately validate Debian-family support.
- **Virtual Machine Technology**: libvirt through Vagrant, with a 2-vCPU/2 GB development VM and rsync-mounted repository. Production virtualization is not specified.
- **Cloud Platform**: Not specified. No AWS, Azure, or GCP integration is present.

## Migration Approach

Translate the three cookbooks into an Ansible collection or role set, preserving clear ownership boundaries while replacing Chef data bags and attributes with typed group variables/host variables and Ansible Vault. Use idempotent modules (`package`, `service`, `template`, `copy`, `file`, `firewalld`/platform-appropriate firewall modules, `sysctl`, `community.postgresql`, `ansible.posix`, and `community.crypto`) rather than shell commands wherever practical. Build a Fedora test inventory that reproduces the Vagrant address and validates the rendered Nginx configuration, services, ports, certificates, firewall, and application health.

### Key Dependencies to Address

- **Chef 18.8.54 / Berkshelf**: Remove Chef runtime and cookbook vendoring. Replace with `ansible-core` plus a pinned `requirements.yml` for required Galaxy collections.
- **nginx cookbook ~> 12.0**: Replace with an Ansible Nginx role or project role using native package/service/template tasks. Preserve the custom `nginx.conf`, security configuration, and per-site vhost behavior.
- **memcached cookbook 6.1.0**: Replace with package/service tasks and an explicit memcached configuration, including bind/listen policy and resource limits appropriate to the target OS.
- **redisio 8.0.0**: Replace with a Redis role or native tasks. Reproduce authentication, PID path, service enablement, log directory, and configuration cleanup only if still required by the target Redis package/version.
- **selinux 6.2.4**: Replace with `ansible.posix.selinux`, `seboolean`, `sefcontext`, and `restorecon` as needed. Validate labels for Nginx, Redis, certificates, and application files rather than disabling SELinux.
- **PostgreSQL packages and client**: Use Fedora package names (`postgresql-server`, `postgresql-contrib`, `libpq-devel`) and `community.postgresql` for database/user/grant creation. Make initialization conditional and idempotent.
- **FastAPI Git repository and Python requirements**: Use `ansible.builtin.git`, `ansible.builtin.pip` in a virtualenv, and a pinned application revision. Avoid installing mutable `main` in production without a release policy.
- **systemd**: Use a managed unit template and `systemd_service`; run `daemon-reload` only when the unit changes.
- **Vagrant/libvirt**: Retain as a development harness if useful, but replace the shell Chef provisioner with `ansible_local` or host-run Ansible and document the inventory/SSH method.

### Security Considerations

- **Hardcoded credentials**: `cache/recipes/default.rb` contains a Redis password, and `fastapi-tutorial/recipes/default.rb` contains the PostgreSQL password in both SQL and `.env` content. Rotate these values, move them to Ansible Vault or an external secret manager, and never render them into world-readable files. The current FastAPI `.env` mode is `0644`; target mode should normally be `0600` with an application-specific owner.
- **Chef encrypted secret**: `data_bags/nginx_secrets/site.json` contains an encrypted token using AES-256-CBC, while the decryption secret is referenced under `test/fixtures`. Extract/rotate the token through a controlled process and store the replacement in Ansible Vault or a secret manager. Do not commit the fixture key or decrypted token.
- **TLS**: The current workflow generates self-signed 2048-bit certificates for all three sites for development and stores private keys under `/etc/ssl/private` with group `ssl-cert`. Production should use a managed CA/ACME certificate process, explicit renewal, secure key permissions, and validated SELinux contexts. Preserve TLS 1.2/1.3 and review the legacy cipher list before carrying it forward.
- **Nginx protections**: Preserve security headers, HSTS, hidden-file rules, request limits, timeouts, server-token suppression, and HTTP-to-HTTPS redirects, but test CSP and HSTS behavior before production rollout. The configured 1 KB client body limit may break legitimate application traffic and should be an explicit business decision.
- **Firewall and SSH**: The source enables UFW, denies by default, and allows SSH/HTTP/HTTPS; it disables root SSH login and password authentication. Fedora normally uses firewalld rather than UFW, so implement and test equivalent firewalld zones/rules. Ensure console/key-based access is confirmed before disabling password authentication.
- **Fail2ban and logging**: Preserve SSH, Nginx authentication, request-limit, and bot-search jails, but verify Fedora log paths; the source uses `/var/log/auth.log`, which may not exist on Fedora. Prefer journald-aware configuration where appropriate.
- **Privilege boundaries**: The FastAPI service runs as `root`. Create a dedicated unprivileged service account, define ownership of the application tree, and assess whether PostgreSQL and port 8000 access require any exceptions.
- **Kernel settings**: Migrate the sysctl hardening selectively. Disabling IPv6 and ICMP echo may affect operational access, monitoring, or future networking; obtain an explicit platform decision before enforcing.

### Technical Challenges

- **Cross-platform package and firewall differences**: Chef contains Fedora/RHEL and non-Fedora package branches, while security uses UFW and Debian-style Fail2ban logging. Start with Fedora 42 acceptance tests and create a separate Debian compatibility matrix rather than assuming parity.
- **Chef data-bag to Ansible data model conversion**: Three site records are dynamically enumerated and one secret is encrypted. Define a stable `nginx_sites` list and vaulted secret structure, including certificate paths and document roots, with schema validation.
- **Idempotency of current imperative commands**: PostgreSQL creation uses `|| true`, Redis uses a Ruby file-edit workaround, and SSH changes use `sed`. Replace these with state-aware Ansible modules and handlers; explicitly test repeated runs.
- **Certificate lifecycle**: Self-signed generation is only suitable for the Vagrant demonstration. Production certificate issuance, renewal, deployment, and Nginx reload need an agreed operational owner.
- **Service ordering and integration**: PostgreSQL must be initialized before database creation and the FastAPI service; Nginx must have certificates and vhosts before reload; Redis must have its service account before configuration. Use role dependencies, handlers, and health checks rather than relying on cookbook order.
- **Static content mapping**: Chef derives the source file from the first DNS label. Replace this implicit convention with explicit site-to-content mappings so additions cannot silently select the wrong file.
- **Application reproducibility**: The repository checkout tracks `main` and pip installs from an application-owned requirements file. Pin the Git revision and dependency set, define upgrade behavior, and add a deployment verification endpoint or systemd health check.
- **Network reachability**: The FastAPI service listens on all interfaces at port 8000 but is not represented in the firewall rules or Nginx proxy configuration. Confirm whether it should be directly reachable, proxied, or restricted to localhost.

### Migration Order

1. **Priority 1 – Baseline and Nginx site model**: Establish the Fedora inventory, Ansible Vault workflow, common package/service conventions, and migrate `nginx-multisite` site directories, static files, vhosts, and Nginx service. Validate the three hostnames and forwarded ports.
2. **Priority 2 – Security controls**: Migrate TLS handling, headers, Fail2ban, firewall, SSH, and sysctl settings after access/recovery procedures are documented. Resolve UFW versus firewalld and Fedora log-path differences before enabling enforcement.
3. **Priority 3 – Cache services**: Migrate memcached and Redis with vaulted credentials, SELinux validation, explicit bind/auth settings, and a repeatable Redis configuration. Confirm clients and persistence/replication expectations; the current source does not show application consumers.
4. **Priority 4 – PostgreSQL and FastAPI**: Migrate OS dependencies, PostgreSQL initialization, vaulted database credentials, Git checkout, virtualenv, systemd unit, and application smoke tests. Replace root execution and mutable `main` as part of this phase.
5. **Priority 5 – Cutover and decommissioning**: Run Chef and Ansible comparison tests in disposable VMs, perform repeated-run/idempotency checks, document rollback, then retire Berkshelf, Policyfile, Chef data-bag handling, and the Chef provisioner.

### Assumptions

- The intended initial target is the Fedora 42 Vagrant/libvirt VM; production OS, inventory, DNS, and certificate authority are not specified.
- The three local directories under `cookbooks/` are the complete application scope and each is a separately managed migration unit.
- The external cookbook behavior is represented only by the lockfile and local usage; no external cookbook source was audited, so Redis, memcached, Nginx, and SELinux defaults require validation during implementation.
- The encrypted Nginx token is operationally required, but its plaintext purpose and consumers are not visible in the reviewed files.
- The self-signed certificates are development-only; production certificate ownership and renewal are undecided.
- The sample `index.html` files are intended to remain as site content during migration.
- DNS/hosts entries for the cluster-local names are expected to be supplied outside this repository; the Vagrant `/etc/hosts` provisioning is commented out.
- No cloud provider, production secrets backend, monitoring platform, backup policy, Redis persistence requirement, or PostgreSQL backup/HA design is defined.
- The FastAPI repository, its `requirements.txt`, and application runtime behavior are external to this repository and must be assessed before production rollout.
- The current Chef run list order is treated as the desired deployment scope, not proof that all services are application dependencies.
- Timeline estimate assumes one Ansible engineer, one reviewer familiar with the Chef behavior, disposable Fedora test VMs, and timely access to secrets/certificate requirements: roughly 2–3 weeks for implementation and 1–2 weeks for validation and handover.
