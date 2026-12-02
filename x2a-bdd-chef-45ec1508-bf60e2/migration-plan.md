# MIGRATION FROM CHEF TO ANSIBLE

This repository is a small Chef Infra local-mode/Vagrant deployment containing three local cookbooks: a Redis/memcached cache layer, a FastAPI tutorial application with PostgreSQL, and an nginx multi-site web/security layer. The migration is moderate rather than large in module count, but security-sensitive because it contains an encrypted data-bag workflow, plaintext database and Redis credentials, TLS key generation, firewall/SSH hardening, and root-run application service configuration. A practical delivery estimate is 2–4 weeks for one engineer familiar with Ansible, including validation and security remediation; allow 4–6 weeks if production certificate, secret-management, OS compatibility, and application ownership decisions are unresolved.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

**CRITICAL PATH VERIFICATION:**
Only modules whose paths are present in the repository tree and whose primary `recipes/default.rb` files were reviewed are listed.

- **cache**:
    - Description: Installs and configures memcached and Redis as local caching services, including Redis authentication, the Redis runtime directory, log directory, service enablement, and a post-generation configuration workaround.
    - Path: `cookbooks/cache`
    - Technology: Chef
    - Key Features: `memcached` and `redisio` cookbook integration; Redis on port 6379; password authentication; `/run/redis` PID path; direct cleanup of generated replication-related settings.
    - Ansible direction: Use `ansible.builtin.package`, `service`, `file`, and a managed Redis configuration or supported Redis role. Replace the Ruby block with an explicit, idempotent configuration/template strategy.

- **fastapi-tutorial**:
    - Description: Provisions a FastAPI tutorial application from Git, installs Python and PostgreSQL system dependencies, creates a virtual environment, initializes PostgreSQL where required, creates the application database/user, writes `.env`, and manages a systemd service.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef
    - Key Features: Fedora/RHEL versus non-Fedora package branching; repository `https://github.com/dibanez/fastapi_tutorial.git` at `main`; `/opt/fastapi-tutorial`; Python virtualenv; PostgreSQL; Uvicorn on port 8000; root-owned systemd service.
    - Ansible direction: Use package/service/git/command or database modules, `ansible.builtin.pip` in a virtualenv, a systemd unit template, handlers for daemon reload, and `community.postgresql` for database/user management. Pin the application revision and make database creation/password changes safely idempotent.

- **nginx-multisite**:
    - Description: Installs nginx and configures three data-bag-driven virtual hosts (`ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`) with static site roots, HTTP-to-HTTPS redirects, self-signed certificates, security headers, request limits, fail2ban, UFW, sysctl settings, and SSH hardening.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef
    - Key Features: Modular default recipe including `security`, `nginx`, `ssl`, and `sites`; nginx configuration/templates; per-site document roots and index files; TLS 1.2/1.3; HSTS and security headers; fail2ban; UFW default deny with SSH/HTTP/HTTPS allowances; encrypted site token deployment.
    - Ansible direction: Model sites as structured variables rather than data bags; use `ansible.builtin.template`, `file`, `package`, `service`, `systemd`, `community.general.ufw`, `ansible.posix.sysctl`, and `ansible.builtin.openssl_privatekey`/certificate modules or an approved certificate role. Preserve nginx validation and reload handlers.

### Infrastructure Files

- `Berksfile`: Chef Supermarket and local cookbook dependency source. It declares local `nginx-multisite`, `cache`, and `fastapi-tutorial`, plus external `nginx ~> 12.0`, `memcached ~> 6.0`, and `redisio ~> 7.2.4`. The Ansible project should replace this with `requirements.yml`, role collections, and documented OS package requirements.
- `Policyfile.rb`: Chef policy named `chef-examples`, with the three local cookbooks and their run list. Convert the run list into an Ansible playbook/role dependency graph.
- `Policyfile.lock.json`: Resolved Chef dependencies. It records `memcached 6.1.0`, `redisio 8.0.0`, and `selinux 6.2.4`; notably this differs from the Berksfile Redis constraint and must be treated as the effective legacy baseline during parity testing.
- `Vagrantfile`: Fedora 42 base box, hostname `chef-nginx`, private IP `192.168.121.10`, forwarded ports 8080→80 and 8443→443, libvirt provider with 2 GiB RAM/2 CPUs, rsync of the repository, and shell provisioning.
- `vagrant-provision.sh`: Installs build/Ruby tooling, pins Chef 18.8.54, installs Berkshelf, vendors dependencies, and runs Chef local mode as root using `solo.rb` and `solo.json`. Replace with Ansible installation/inventory provisioning or retain only as a temporary test harness.
- `solo.rb`: Defines Chef cache, cookbook, data-bag, and encrypted data-bag-secret paths. Its secret path must not be carried into Ansible plaintext configuration.
- `solo.json`: Defines the Chef run list and security/SSL attributes, including fail2ban, UFW, root-login, and password-authentication settings.
- `data_bags/nginx_sites/*.json`: Three site definitions with document roots and SSL enabled. Convert to group/host variables or a list consumed by an nginx role.
- `data_bags/nginx_secrets/site.json`: Chef encrypted data-bag record containing a site token. Decrypt only during controlled migration and move the value to Ansible Vault or an external secret manager.
- `test/fixtures/encrypted_data_bag_secret`: Chef encryption key fixture. Treat as sensitive legacy material; rotate any value protected by it and do not commit an equivalent Ansible Vault password.
- `x2a-rules/e2566316-13cc-4f6f-9be5-5262577cbf49.md`: Repository rule/documentation artifact; review its required handling before changing deployment structure.

### Target Details

- **Operating System**: Fedora 42 is explicitly used by the Vagrant box. Cookbook metadata also claims Ubuntu >=18.04 and CentOS >=7, while the provisioning script uses `dnf`, and the implementation contains Fedora-specific nginx and PostgreSQL behavior. Establish Fedora 42 as the initial parity target; separately test any supported RHEL-family target. UFW and `/var/log/auth.log` assumptions may require adjustment on Fedora, where firewalld and journald are more typical.
- **Virtual Machine Technology**: Vagrant with the libvirt provider; 2 CPUs and 2048 MB memory.
- **Cloud Platform**: Not specified. No AWS, Azure, or GCP integration is present.

## Migration Approach

### Key Dependencies to Address

- **nginx cookbook ~> 12.0**: Replace with an Ansible nginx role or a repository-owned role/templates. Revalidate package names, module includes, site layout, nginx syntax, reload behavior, and Fedora defaults.
- **memcached 6.1.0**: Replace with OS packages and an Ansible service/configuration task set or a vetted role; preserve only required cache behavior.
- **redisio 8.0.0**: Replace with a supported Redis role or explicit package/configuration tasks. Resolve the legacy mismatch with the Berksfile's `~> 7.2.4` constraint and reproduce authentication and service paths deliberately.
- **selinux 6.2.4**: No local SELinux manifest was reviewed, but it is pulled transitively by redisio. Decide whether the target uses enforcing SELinux and add explicit `ansible.posix.seboolean`, `sefcontext`, and restorecon tasks where needed.
- **Chef data bags and encrypted data bags**: Convert site records to Ansible variables and the encrypted token to Ansible Vault or a centralized secret manager. Do not migrate the Chef encryption key as an application secret.
- **PostgreSQL**: Use distribution packages plus `community.postgresql.postgresql_db` and `postgresql_user`, with a secure password variable and appropriate Python PostgreSQL driver. Do not use shell SQL with `|| true` as the final implementation.
- **Python dependencies and Git repository**: Pin the application Git revision and use `ansible.builtin.pip` against the checked-out `requirements.txt`; decide whether outbound GitHub access is acceptable in deployment.
- **OpenSSL/certificates**: Development currently generates self-signed certificates for each hostname. Production should use supplied certificates, ACME, or an enterprise PKI with explicit renewal and private-key handling.

### Security Considerations

- **Hardcoded Redis credential**: `cookbooks/cache/recipes/default.rb` contains `redis_secure_password_123`. Move it to Vault/external secrets, rotate it, and avoid exposing it in task output.
- **Hardcoded PostgreSQL credentials**: The FastAPI recipe creates user `fastapi` with password `fastapi_password` and writes it into `.env` with mode `0644`. Treat it as compromised, rotate it, use Vault, set restrictive ownership/mode, and pass credentials to the application securely.
- **Encrypted data-bag token**: `data_bags/nginx_secrets/site.json` contains an encrypted token and `solo.rb` points to a fixture key. Verify whether the fixture is usable outside tests, rotate the token, and use `no_log: true` for secret-consuming Ansible tasks.
- **TLS private keys and certificates**: Keys are generated under `/etc/ssl/private` with `root:ssl-cert` and mode 0640. Preserve restrictive permissions, avoid self-signed certificates beyond development, and document certificate provenance and renewal.
- **SSH and firewall hardening**: The source disables root SSH login and password authentication, enables UFW with default deny, and allows only SSH/HTTP/HTTPS. Apply changes with safe validation and an out-of-band recovery path to avoid locking out operators.
- **nginx security controls**: Preserve TLS protocol/cipher policy, HSTS, security headers, hidden-file denial, request limits, timeout settings, and server-token suppression. Review CSP use of `unsafe-inline` and the very small `client_max_body_size` before claiming functional parity.
- **fail2ban portability**: The configured SSH log path is `/var/log/auth.log`; verify Fedora log source/filter behavior and ensure fail2ban starts only after its configuration is valid.
- **Privilege reduction**: The FastAPI systemd unit runs Uvicorn as root. Create a dedicated service account, restrict filesystem access, and document any required binding or deployment privileges.

### Technical Challenges

- **Cross-distribution behavior**: The source mixes Fedora 42 execution with Ubuntu/CentOS metadata and UFW/auth.log assumptions. Establish supported OS profiles and use Ansible facts/variables rather than copying Chef conditionals.
- **Chef idempotency quirks**: Redis uses a Ruby block that edits generated configuration lines, and PostgreSQL creation uses shell commands with `|| true`. Replace both with declarative modules/templates and explicit convergence checks.
- **Data-driven nginx conversion**: Three data bags drive repeated directories, files, certificates, and virtual hosts. Build a single validated site list and test generated nginx configuration for every item.
- **Certificate lifecycle**: Current certificates are development self-signed certificates generated only when files are absent. Define production issuance, renewal, SANs, ownership, and reload behavior before cutover.
- **Service ordering**: Cache, PostgreSQL, application, nginx, fail2ban, and firewall services have implicit ordering in Chef. Use role dependencies, handlers, and health checks; verify that the application is healthy before exposing it.
- **External application state**: The FastAPI repository tracks `main`, so a future code change can alter deployment without an infrastructure change. Pin a commit/tag and record the application release process.
- **Testing gap**: The repository shows Vagrant fixtures but no explicit automated cookbook tests. Add Molecule scenarios or equivalent Fedora-based convergence, syntax, security, and smoke tests.

### Migration Order

1. **Foundation and test harness**: Create Ansible inventory, collections/roles, Vault strategy, Fedora 42 Vagrant/Molecule scenario, and baseline facts/variables. Preserve the current IP/ports for comparison.
2. **cache**: Migrate memcached and Redis with secrets externalized; validate service state, authentication, persistence expectations, and SELinux behavior.
3. **fastapi-tutorial**: Migrate packages, PostgreSQL, application checkout/venv, secure environment configuration, and a non-root systemd service. Validate database connectivity and port 8000 health.
4. **nginx-multisite security and TLS**: Implement firewall/SSH/sysctl/fail2ban controls and certificate strategy with rollback safeguards.
5. **nginx-multisite sites**: Convert the three site records and static files, deploy virtual hosts, validate nginx syntax, redirects, headers, TLS, and content.
6. **Cutover and cleanup**: Run Chef and Ansible in parallel only in isolated environments, compare service/configuration outcomes, rotate all legacy credentials, then retire Chef artifacts and document ownership/runbooks.

Estimated effort: foundation and test harness 3–5 days; cache 2–3 days; FastAPI/PostgreSQL 3–5 days; nginx/security/TLS 5–8 days; integration, hardening, documentation, and cutover 4–7 days.

### Assumptions

- The intended initial target is the Fedora 42 Vagrant/libvirt environment, not an unspecified production cloud.
- The three local cookbook directories are the complete module inventory; external cookbooks are dependencies, not local modules.
- The locked Policyfile versions are the authoritative legacy dependency baseline, despite the Redis constraint difference in `Berksfile`.
- The three listed nginx site data bags are the complete current site set.
- The static files under the nginx cookbook are intended to be deployed as each site's `index.html`.
- The encrypted data-bag token is required by nginx, but its business purpose and expected format are not documented in the reviewed files.
- The Chef encrypted-data-bag fixture is test/development material; its security status must be confirmed before migration.
- Self-signed certificates are acceptable only for local development; production certificate requirements are not specified.
- PostgreSQL is local to the application host and the application database/user names are intentional; replication, backup, and schema migration requirements are not specified.
- Redis persistence, replication, and eviction requirements are not specified; the existing configuration workaround suggests compatibility concerns that require owner confirmation.
- The FastAPI service's root execution is not a required application constraint and may be replaced by a dedicated account.
- DNS or `/etc/hosts` management is outside the reviewed automation; the commented Vagrant host entries indicate name resolution may need a separate test step.
- No cloud provider, production inventory, monitoring, backup, CI pipeline, or rollback process is defined in the reviewed repository.
- Ansible collection versions, secret backend, production OS, certificate authority, and deployment ownership must be agreed before implementation.
- Team coordination should assign separate owners for platform/security, cache/database, application runtime, and nginx/TLS; require peer review for firewall, SSH, secret, and certificate changes; and use a shared acceptance checklist covering convergence, idempotence, service health, TLS, access control, and rollback.
