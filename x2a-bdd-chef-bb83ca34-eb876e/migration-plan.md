# MIGRATION FROM CHEF TO ANSIBLE

This repository is a small Chef local-mode/ Chef Solo-style environment containing three local cookbooks: a Redis and Memcached cache stack, a FastAPI tutorial application with PostgreSQL, and an Nginx multi-site reverse/web-serving configuration. The target migration is moderate in operational risk rather than in volume: the repository has few cookbooks, but it embeds firewall and SSH hardening, TLS material generation, encrypted data bags, database credentials, service definitions, and platform-specific Fedora/RHEL behavior. A focused implementation can be completed in approximately **2–4 weeks** (discovery and design, Ansible implementation, secure secret migration, and validation); production hardening and stakeholder acceptance may extend this to **4–6 weeks**.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

**CRITICAL PATH VERIFICATION:**
Only paths present in the supplied repository tree are listed below. Each entry is a separate local cookbook.

- **nginx-multisite**:
  - Description: Nginx installation and service management for three data-driven sites (`ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`), including static document roots, site configuration, SSL paths, a protected site token, and host security controls.
  - Path: `cookbooks/nginx-multisite`
  - Technology: Chef cookbook
  - Key Features: Nginx configuration templates, per-site virtual hosts, symlinked enabled sites, self-signed RSA certificates for development, Fail2ban, UFW default-deny firewall rules, sysctl hardening, root-login and SSH password-authentication disabling, encrypted data-bag access, and static test content.
  - Ansible shape: A role or role group for nginx, a separate hardening/firewall role, `template`/`file` tasks for virtual hosts, `service` handlers, and `ansible-vault`-protected site credentials.

- **cache**:
  - Description: Local cache-service cookbook that includes Memcached and configures a single Redis server on port 6379 with authentication, logging, service enablement, and a Redis configuration cleanup workaround.
  - Path: `cookbooks/cache`
  - Technology: Chef cookbook
  - Key Features: Memcached cookbook inclusion, Redisio integration, Redis password, `/run/redis` PID directory selection, `/var/log/redis` ownership, a Ruby-based post-configuration edit, and Redis service enablement.
  - Ansible shape: A cache role using distribution packages or explicitly selected Redis/Memcached roles, `service`, `file`, and `lineinfile`/`template` tasks; replace the imperative Ruby workaround with a managed configuration where possible.

- **fastapi-tutorial**:
  - Description: FastAPI tutorial application deployment from a Git repository at `/opt/fastapi-tutorial`, with Python tooling, PostgreSQL initialization, an application database/user, a virtual environment, environment configuration, and a systemd service listening on port 8000.
  - Path: `cookbooks/fastapi-tutorial`
  - Technology: Chef cookbook
  - Key Features: Fedora/RHEL versus other platform package selection, PostgreSQL initialization, Git sync to the `main` revision, Python virtual environment and requirements installation, database creation, generated `.env`, root-run Uvicorn service, and automatic restart behavior.
  - Ansible shape: An application role plus database tasks, `ansible.builtin.git`, package/service modules, `community.postgresql` modules, a systemd unit template, handlers, and vaulted database credentials.

### Infrastructure Files

- `Berksfile`: Chef dependency source and local cookbook declarations. It declares local cookbooks plus external `nginx` `~> 12.0`, `memcached` `~> 6.0`, and `redisio` `~> 7.2.4`; the external `ssl_certificate` entry is commented out. Replace this dependency resolution with Ansible collection/role requirements and pinned collection versions.
- `Policyfile.rb`: Chef policy named `chef-examples`, with the three local cookbooks and their run list. It is the authoritative intended local execution set, but does not itself declare the external cookbooks from `Berksfile`.
- `Policyfile.lock.json`: Captures local cookbook versions at `1.0.0`, Memcached `6.1.0`, Redisio `8.0.0`, and SELinux `6.2.4`, including Redisio’s SELinux dependency. Reconcile its versions with the Berksfile constraint (`redisio ~> 7.2.4`) before migration; the lock is evidence of the tested Chef dependency graph, not an Ansible dependency specification.
- `solo.rb`: Chef local-mode paths, including the encrypted data-bag secret at `test/fixtures/encrypted_data_bag_secret`, cookbook paths, cache path, and logging. Convert these into inventory, `group_vars`, role defaults, and vault layout.
- `solo.json`: Active run list and security/SSL defaults. Its Redis password is not here, but it contains the intended Nginx certificate directories and hardening flags.
- `Vagrantfile`: Fedora 42 base box, libvirt provider, 2 GB RAM, 2 CPUs, private IP `192.168.121.10`, and ports 80/443 forwarded to 8080/8443. Retain as a development harness or replace Chef provisioning with an Ansible provisioner.
- `vagrant-provision.sh`: Installs build tooling and Chef 18.8.54/Berkshelf, vendors dependencies, and runs Chef client local mode as root. Replace with Ansible installation/invocation or use the VM only as a test target.
- `data_bags/nginx_sites/*.json`: Three site definitions containing hostnames, document roots, and enabled SSL state. Convert to structured variables, preferably inventory/group variables or a site list in vaulted or reviewed configuration.
- `data_bags/nginx_secrets/site.json`: Encrypted site token data bag item. Migrate the plaintext-after-decryption value to Ansible Vault or an external secret manager; do not copy the data-bag ciphertext/key arrangement without a deliberate compatibility decision.
- `test/fixtures/encrypted_data_bag_secret`: Chef data-bag decryption fixture. Treat it as sensitive test material, rotate any related token, and exclude it from production migration artifacts.
- `x2a-rules/c568c3b6-d8b1-4b9e-9d54-810c4014e14c.md`: Repository rule/documentation artifact; review its requirements during implementation and preserve applicable operational controls in the Ansible project.

### Target Details

- **Operating System**: Fedora 42 is the explicit Vagrant target (`jtarpley/fedora42_base`). Cookbook metadata also claims Ubuntu >=18.04 and CentOS >=7 support. The migration should initially target Fedora/RHEL-family behavior, then explicitly test Ubuntu if cross-platform support remains required. Package names, PostgreSQL initialization, Nginx paths, UFW availability, and service names require platform-specific validation.
- **Virtual Machine Technology**: libvirt via Vagrant, with an rsync-mounted repository. No production virtualization platform is specified.
- **Cloud Platform**: Not specified. The configuration is local VM-oriented and contains no AWS, Azure, or GCP integration.

## Migration Approach

### Key Dependencies to Address

- **Ansible core and collections**: Pin an approved Ansible version and use `ansible.posix` for firewall/SELinux-adjacent tasks and `community.postgresql` for database operations. Validate collection support on Fedora 42.
- **Nginx**: Replace the direct package installation and unused/declared Chef Nginx dependency with distribution package management and an Ansible Nginx role or a project-owned role. Preserve the existing templates only after testing their Fedora paths and directives.
- **Memcached 6.1.0 / Redisio 8.0.0 / SELinux 6.2.4**: Chef lock data records these versions. Decide whether Ansible should use OS packages or a supported role; pin package versions where reproducibility matters and account for SELinux contexts and service names. Do not assume the Berksfile Redisio constraint is current because it conflicts with the lock.
- **PostgreSQL**: Replace `postgresql-setup --initdb` and shell `psql` commands with idempotent package, service, database, and user tasks. Confirm PostgreSQL major version from the target distribution and application compatibility.
- **Python/Git/application dependencies**: Preserve the Git repository and `main` revision only if that floating revision is intentional. Prefer a commit or release pin, create the virtual environment explicitly, and install requirements with a controlled Python/pip policy.
- **Systemd**: Convert the inline FastAPI unit to a Jinja2 template and use handlers for daemon reload and service restart.
- **Vagrant/libvirt**: Keep the current Fedora test VM initially and change provisioning to `ansible_local` or an external Ansible run. Add host-name resolution for the three cluster-local names if browser or TLS testing requires it.

### Security Considerations

- **Hardcoded credentials**: `cookbooks/cache/recipes/default.rb` visibly contains the Redis password `redis_secure_password_123`; the FastAPI recipe visibly contains the database password `fastapi_password` in both SQL commands and the generated `DATABASE_URL`. Remove and rotate these values, place them in Ansible Vault or an external secret store, and avoid exposing them in command-line process listings.
- **Application secret file**: The FastAPI `.env` is created mode `0644` and the systemd service runs as `root`. Tighten the file to least privilege, run the application under a dedicated non-root account, and use systemd environment credentials or a protected file where appropriate.
- **Encrypted data bag**: The Nginx site token is encrypted with AES-256-CBC in `data_bags/nginx_secrets/site.json`, while the repository includes a fixture secret. Migrate the decrypted secret to Vault/secret-manager storage, rotate it, restrict `/etc/nginx/secrets/site_token` to `root:root` mode `0600`, and ensure CI logs never print it.
- **TLS**: The cookbook generates self-signed 2048-bit certificates for all three sites for development and stores private keys under `/etc/ssl/private` with `root:ssl-cert` ownership. Keep self-signed certificates only for the isolated lab; use an approved CA/ACME process for real environments, and validate key permissions and renewal behavior.
- **Host hardening**: UFW is configured default deny with SSH, HTTP, and HTTPS allowed; Fail2ban is enabled; sysctl and SSH settings disable root login and password authentication. Reimplement these with explicit Ansible variables and a carefully ordered firewall role so connectivity is not lost during remote execution. Confirm Fedora’s firewall stack (often firewalld) before retaining UFW.
- **Supply chain and execution**: The provisioning script downloads Chef gems and dependencies at runtime, and the application tracks Git `main`. Replace with pinned, reviewed artifacts and CI dependency scanning. Review the external cookbook versions and the SELinux dependency before decommissioning Chef.
- **Nginx exposure**: The FastAPI service binds to `0.0.0.0:8000`, while the shown Nginx site data does not establish an upstream proxy relationship. Confirm whether port 8000 should be firewalled and whether Nginx is intended to proxy the application.

### Technical Challenges

- **Chef data bags to Ansible secrets**: The encrypted data-bag access pattern has no direct Ansible equivalent. Establish a vault ownership/key-rotation process, migrate only required values, and test secret retrieval in CI and on the VM.
- **Non-idempotent shell workarounds**: PostgreSQL creation uses `|| true`, and Redis configuration is edited by a Ruby block. Replace both with state-aware modules and explicit handlers; run repeated convergence tests to prove idempotence.
- **Fedora versus Ubuntu assumptions**: Metadata promises multiple distributions, but the active VM is Fedora and the security recipe assumes UFW and `sshd`. Define supported OS matrices and separate variables/tasks for package names, firewall implementation, PostgreSQL initialization, Nginx layout, and service names.
- **TLS and site behavior**: Three data-bag-driven sites, templates, static files, certificates, and enabled-site links must be migrated without changing routing or permissions. Validate each hostname, certificate path, document root, and reload behavior.
- **Dependency drift**: Berksfile constraints and the Policyfile lock disagree for Redisio, and some declared external cookbooks are not used directly by the reviewed recipes. Produce a dependency bill of materials and remove unused dependencies after functional verification.
- **Application deployment quality**: The current service runs as root and installs from an unpinned branch. Treat migration as an opportunity to define service identity, release pinning, health checks, rollback, and database migration behavior rather than performing a literal translation.
- **Firewall lockout risk**: Applying SSH hardening and default-deny rules remotely can cut off Ansible. Use a controlled maintenance path, validate syntax before reload, preserve an established session, and test in Vagrant first.

### Migration Order

1. **Foundation and test harness**: Create Ansible project structure, inventory, Fedora 42 Vagrant integration, pinned collections, linting, check-mode tests, and secret-handling conventions.
2. **cache**: Migrate Memcached and Redis service installation/configuration first; validate authentication, persistence/config paths, SELinux behavior, ownership, and repeatability.
3. **fastapi-tutorial**: Migrate PostgreSQL, application checkout, virtual environment, credentials, non-root service account, and systemd unit. Add application health and rollback checks.
4. **nginx-multisite site serving**: Migrate package/service configuration, site data, static content, templates, links, and reload handlers; validate all three sites before enabling external access.
5. **nginx-multisite security and TLS**: Apply firewall, Fail2ban, SSH/sysctl hardening, and certificate strategy after connectivity and site behavior are proven. Use production CA certificates only after the development self-signed flow is understood.
6. **Cutover and decommissioning**: Compare Chef and Ansible convergence results, rotate exposed credentials, run security scans, document operations, and remove Chef-specific provisioning only after rollback criteria are met.

### Assumptions

- The three local cookbooks are the complete migration scope; no additional cookbooks are hidden outside the supplied tree.
- The intended active run list is the three recipes recorded in `Policyfile.lock.json` and `solo.json`.
- Fedora 42 is the primary acceptance platform because it is the explicit Vagrant box; Ubuntu/CentOS support is a compatibility claim requiring verification, not a tested fact here.
- The external `nginx` cookbook declared in `Berksfile` is not required by the reviewed local recipes because Nginx is installed directly; its actual runtime relevance must be confirmed before removal.
- Memcached and Redis are intended to run on the same host, with Redis on port 6379 and authentication enabled; replication-related settings are not part of the stated design.
- The Redis password, FastAPI database password, and encrypted site token are examples or development credentials but must be treated as compromised because they are visible or recoverable in repository material; rotate them during migration.
- Self-signed certificates are acceptable only for the Vagrant/lab environment. Production certificate ownership, DNS, renewal, and CA integration are unspecified.
- The FastAPI Git repository, its `main` branch, application module path (`app.main:app`), and requirements file remain valid; application ownership and deployment release policy are not specified.
- No load balancer, external database, monitoring, backup, DNS, CI/CD, or cloud platform integration is represented in the reviewed files.
- The desired Ansible control node, inventory source, privilege escalation method, secret backend, and production topology are not specified and must be decided by the migration team.
- The existing Nginx templates and site configuration semantics require functional review; this plan does not infer template directives that were not opened.
- The repository’s test strategy is currently Vagrant-based provisioning rather than a formal automated convergence or integration suite; the Ansible effort should establish one before cutover.

**Coordination guidance:** Assign separate owners for platform foundations/secrets, cache services, application/PostgreSQL, and Nginx/security. Use a shared variable contract for hostnames, ports, credentials, certificate sources, and OS family. Require peer review for all vaulted-secret changes, run Molecule or equivalent integration checks on Fedora, and hold a cutover review covering credential rotation, firewall rollback, certificate issuance, and operational handover.