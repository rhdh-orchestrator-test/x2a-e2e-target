# MIGRATION FROM CHEF TO ANSIBLE

This repository is a small Chef Solo/Policyfile demonstration environment containing three local cookbooks: an Nginx multi-site and security stack, caching services, and a FastAPI/PostgreSQL application. The migration is modest in module count but security-sensitive because it contains encrypted Chef data-bag material, plaintext application credentials, TLS key generation, firewall/SSH hardening, and service bootstrap logic. A realistic first implementation is approximately 2–4 weeks for one engineer familiar with Ansible, including design, conversion, Fedora validation, security remediation, and acceptance testing; allow 4–6 weeks if production-grade secret management, CI, and cross-platform support are required.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **nginx-multisite**:
    - Description: Nginx reverse-proxy/web-server configuration for three SSL-enabled local sites, with site directories, static landing pages, Nginx configuration, firewall rules, Fail2ban, sysctl hardening, SSH hardening, and a protected site token.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef cookbook
    - Key Features: Nginx service management; data-bag-driven virtual hosts for `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`; self-signed certificates for development; UFW default-deny rules; Fail2ban; root-login and password-authentication hardening; encrypted data-bag secret deployment.

- **cache**:
    - Description: Installs and configures Memcached and Redis, including a password-protected Redis instance, Redis runtime/log directories, and service enablement.
    - Path: `cookbooks/cache`
    - Technology: Chef cookbook
    - Key Features: External `memcached` and `redisio` cookbook usage; Redis listening port 6379; Redis authentication; `/run/redis` PID directory; Redis log directory; a Ruby post-processing workaround for generated Redis configuration.

- **fastapi-tutorial**:
    - Description: Installs a Python FastAPI tutorial application from GitHub, provisions PostgreSQL locally, creates its database/user, writes environment configuration, and runs the application with systemd on port 8000.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef cookbook
    - Key Features: Fedora/RHEL and Debian-family package branching; PostgreSQL initialization; Git checkout of `https://github.com/dibanez/fastapi_tutorial.git` at `main`; Python virtual environment and requirements installation; `fastapi` database/user; Uvicorn systemd service.

**CRITICAL PATH VERIFICATION:**
All module paths above were present in the supplied repository tree and their primary `recipes/default.rb` files were reviewed. No Puppet modules, Salt states, or PowerShell modules were identified.

### Infrastructure Files

- `Berksfile`: Chef Supermarket dependency declarations and local cookbook paths. It declares `nginx ~> 12.0`, `memcached ~> 6.0`, and `redisio ~> 7.2.4`; the latter entries are not all directly used by the local default recipes but are part of the intended dependency set.
- `Policyfile.rb`: Defines policy `chef-examples`, local cookbook sources, and the active run list: `nginx-multisite`, `cache`, and `fastapi-tutorial`.
- `Policyfile.lock.json`: Resolved dependency graph. It records local cookbook version `1.0.0`, `memcached 6.1.0`, `redisio 8.0.0`, and `selinux 6.2.4`; it is the best snapshot of the effective dependency versions and reveals drift from the Berksfile constraint for Redis.
- `solo.rb`: Chef Solo paths, including cookbooks, data bags, and the encrypted data-bag secret location.
- `solo.json`: Chef Solo run list and security/Nginx attributes.
- `data_bags/nginx_sites/*.json`: Site inventory, document roots, and SSL flags for the three virtual hosts.
- `data_bags/nginx_secrets/site.json`: Encrypted Chef data-bag item containing the Nginx site token.
- `test/fixtures/encrypted_data_bag_secret`: Local key material used to decrypt the Chef secret; it must not be copied into an Ansible repository or image.
- `Vagrantfile`: Fedora 42 base VM, libvirt provider, 2 GB RAM/2 CPUs, private IP `192.168.121.10`, forwarded HTTP/HTTPS ports, and rsync of the repository into `/chef-repo`.
- `vagrant-provision.sh`: Provisioning bootstrap script; inspect during implementation to reproduce only its required VM/bootstrap behavior in the Ansible test workflow.
- `templates/`, `files/`, and the custom `resources/lineinfile.rb` under `nginx-multisite`: Nginx, Fail2ban, sysctl, site, and static-content artifacts that should become Ansible templates/files and standard modules where possible.
- `x2a-rules/7f1167e4-65aa-46a7-a243-3ecd27f9b6a7.md`: Repository-specific migration rule/documentation input; review with the owning team before finalizing playbook conventions.

### Target Details

- **Operating System**: Fedora 42 is explicitly used by Vagrant. The cookbooks also claim Ubuntu >=18.04 and CentOS >=7 support, and contain Fedora/RHEL-specific PostgreSQL and Redis handling. The initial Ansible target should be Fedora 42 (or the supported production Fedora/RHEL baseline), followed by a deliberate decision on Ubuntu support. Do not assume that Debian-only modules such as UFW are portable without testing; Fedora commonly uses firewalld.
- **Virtual Machine Technology**: libvirt via Vagrant. The VM has 2 CPUs, 2048 MB RAM, private address `192.168.121.10`, and host forwards for ports 80/443.
- **Cloud Platform**: Not specified. No AWS, Azure, or GCP configuration is present.

## Migration Approach

Create an Ansible project with separate roles such as `nginx_multisite`, `cache`, and `fastapi_tutorial`, plus a site-level orchestration playbook. Replace Chef attributes/data bags with group/host variables and encrypted Ansible Vault variables. Preserve the current three-site inventory as structured variables, but validate ownership, certificate source, firewall policy, and application deployment requirements before treating it as production configuration.

### Key Dependencies to Address

- **Nginx** (Chef `nginx ~> 12.0` declaration): Replace with `ansible.builtin.package`, `template`, `file`, `link`, and `service`; use an explicit Nginx role only if shared enterprise behavior is needed.
- **Memcached 6.1.0** (resolved in Policyfile): Replace with distribution packages and a dedicated Ansible service task/role. Confirm whether Memcached is required by the application because the reviewed cache recipe only includes the cookbook.
- **Redis/redisio 8.0.0** (Policyfile; Berksfile requests `~> 7.2.4`): Replace with an OS-supported Redis package and explicit configuration template, service, authentication, directories, and SELinux labels. Resolve the version mismatch before migration.
- **SELinux 6.2.4**: On Fedora/RHEL, use Ansible SELinux modules, package policy, file contexts, and `restorecon` as appropriate. Test Nginx, Redis, PostgreSQL, and custom paths under enforcing mode.
- **PostgreSQL**: Replace package installation, Fedora `postgresql-setup --initdb`, service control, database, and user creation with `community.postgresql` plus distribution-specific initialization tasks.
- **Python and application requirements**: Replace shell `pip install -r` with `ansible.builtin.pip` in the virtual environment where practical; pin the Git revision and Python dependencies for reproducibility instead of tracking `main`.
- **systemd**: Replace generated Chef service content with an Ansible-managed unit template, `systemd_service`, daemon reload, and handlers.
- **Chef data bags and encrypted secret**: Convert site records to YAML variables and migrate the site token to Ansible Vault or an approved external secret manager. Do not attempt to reuse the test fixture as an operational secret store.
- **UFW and Fail2ban**: Map UFW intent to the target OS firewall implementation. On Fedora, prefer firewalld unless the platform standard mandates UFW; retain Fail2ban with a validated jail template.

### Security Considerations

- **Plaintext Redis credential**: `redis_secure_password_123` is hardcoded in `cookbooks/cache/recipes/default.rb`. Treat it as compromised, rotate it, store the replacement in Vault/external secret management, and template Redis configuration with restrictive permissions.
- **Plaintext PostgreSQL credentials**: The FastAPI recipe creates user `fastapi` with password `fastapi_password` and writes the same value into a mode-0644 `.env` file and service configuration context. Rotate it, use Vault, set `.env` to least-privilege permissions, and avoid exposing credentials in command-line process listings or logs.
- **Encrypted Nginx token**: `data_bags/nginx_secrets/site.json` uses Chef encrypted data-bag format and `solo.rb` references a local decryption key. Convert the token to Ansible Vault or an external secret backend, remove the fixture key from distributable/test artifacts, and preserve root-only file permissions (`0600`).
- **TLS certificates**: Development self-signed certificates are generated for every enabled site for 365 days under `/etc/ssl/certs` and `/etc/ssl/private`. Decide whether production certificates come from an enterprise CA, ACME, or an external certificate store; never generate development keys for production. Ensure private-key ownership, SELinux contexts, renewal, and Nginx reload behavior.
- **SSH hardening**: Root login and password authentication are disabled. Implement with `ansible.posix.authorized_key`/`sshd` configuration management and a safe validation/reload sequence that guarantees an administrative key remains usable.
- **Firewall and network exposure**: The current policy denies by default and permits SSH/HTTP/HTTPS. Confirm whether port 8000, Redis 6379, PostgreSQL 5432, and Memcached must remain loopback-only; enforce that they are not externally reachable.
- **Nginx and system hardening**: Preserve security headers/configuration, Fail2ban, sysctl settings, and sensitive directory modes from the reviewed templates, then test them with configuration validation and security scanning.
- **Privilege reduction**: The FastAPI systemd service runs as `root`. Create a dedicated non-root application user, define ownership and writable paths, and document any exception.

### Technical Challenges

- **Cross-distribution behavior**: The source mixes Fedora/RHEL and Ubuntu/CentOS claims, while UFW and package/service names differ. Establish a supported OS matrix and test Fedora first; use OS-family variables and conditional tasks only where necessary.
- **Chef ordering and idempotence differences**: Chef includes recipes and uses notifications; Ansible needs explicit role dependencies, handlers, and task ordering. Build and test handlers for Nginx, Fail2ban, Redis, PostgreSQL, and systemd.
- **Redis configuration workaround**: The Chef Ruby block removes several generated directives after `redisio` runs. Replace this fragile mutation with an authoritative Redis configuration template and verify the exact Redis version semantics.
- **Database bootstrap idempotence**: The current `psql ... || true` commands conceal errors and can leave partially configured users/databases. Use PostgreSQL modules with explicit state, privileges, authentication, and migration/backup requirements.
- **Dynamic site provisioning**: Three data-bag records drive document roots, links, certificates, and static files. Model this as a validated list/map and add assertions preventing unsafe paths or unapproved hostnames.
- **Application reproducibility**: The application tracks Git `main` and installs unpinned requirements during provisioning. Pin a release/commit, use a dependency lock strategy, and define deployment rollback behavior.
- **Certificate and secret lifecycle**: The source creates certificates but does not provide renewal or external secret lifecycle management. This is a design decision, not a direct syntax conversion.
- **Testing environment differences**: Vagrant/libvirt is a development harness, not evidence of a production platform. Add Molecule or equivalent role tests, syntax/lint checks, Nginx config tests, service health checks, and idempotence runs.

### Migration Order

1. **Foundation and test harness**: Establish the Ansible inventory, Fedora 42 Vagrant/libvirt test target, linting, Molecule/acceptance checks, Vault workflow, and OS support policy.
2. **cache**: Migrate Redis and Memcached with rotated credentials and explicit service/firewall/SELinux behavior. It is relatively isolated but exposes important secret and package-version issues.
3. **fastapi-tutorial**: Migrate PostgreSQL, application checkout, virtual environment, non-root systemd service, and database credentials after the platform foundation is stable.
4. **nginx-multisite security baseline**: Implement package/service, firewall, Fail2ban, sysctl, SSH hardening, and secret handling with a safe recovery path.
5. **nginx-multisite sites and TLS**: Convert the three site records, static content, templates, certificate strategy, and Nginx validation. Integrate with the application only after backend health and port policy are confirmed.
6. **Cutover and hardening**: Run side-by-side validation, compare rendered Nginx/Redis/systemd behavior, perform security scanning, document rollback, and retire Chef only after operational sign-off.

### Assumptions

- Chef is the sole source configuration technology; no Puppet, Salt, or PowerShell modules are present in the supplied tree.
- The three local cookbooks are the complete migration scope; external Chef cookbooks are dependencies, not additional local modules.
- Fedora 42/libvirt is the immediate validation target, although cookbook metadata claims Ubuntu and CentOS support.
- The supplied self-signed TLS behavior is for development; production certificate ownership and renewal are not specified.
- The encrypted data-bag decryption key is not assumed available for production migration, and all visible plaintext credentials are assumed unsafe and require rotation.
- The exact contents and intent of `vagrant-provision.sh`, the Nginx/Fail2ban/sysctl templates, and the custom line-in-file resource require implementation-time review; this plan does not assume their unreviewed details.
- The FastAPI repository, its requirements, database schema/migrations, health endpoint, and release process are external to this repository and must be confirmed with the application owner.
- The source does not specify production inventory, DNS, certificate authority, backup/restore policy, monitoring, logging, or a cloud platform.
- Redis replication is not configured despite several replication-related cleanup directives; confirm whether standalone Redis is intentional.
- Memcached is installed through the dependency graph, but its runtime configuration and consumers are not visible in the reviewed entrypoints.
- The Ansible implementation should preserve observable behavior where safe, but security remediation—credential rotation, non-root execution, pinned dependencies, and proper secret storage—may intentionally change behavior.
- Team coordination should assign separate owners for platform/OS and firewall, secrets/certificates, data services, application deployment, and Nginx/cutover; require peer review for all Vault, SSH, firewall, and TLS changes.
