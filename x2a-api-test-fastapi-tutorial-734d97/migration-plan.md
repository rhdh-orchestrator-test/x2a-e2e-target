# MIGRATION FROM CHEF TO ANSIBLE

This repository is a small Chef local-mode/Vagrant environment containing three local cookbooks: an Nginx multi-site/security stack, caching services, and a FastAPI/PostgreSQL application. The migration is moderate in breadth but security-sensitive because it includes encrypted Chef data bags, a plaintext Redis password, a plaintext PostgreSQL password, generated private keys, firewall/SSH hardening, and service configuration. A focused team should be able to produce and validate an initial Ansible implementation in approximately 2–4 weeks, including testing and secret-rotation decisions; production hardening and operational handover may require an additional 1–2 weeks.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **nginx-multisite**:
    - Description: Nginx installation and configuration for three SSL-enabled static sites, with security headers, HTTP-to-HTTPS redirection, local site content, firewall and SSH hardening, fail2ban, sysctl settings, and development certificate generation.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef
    - Key Features: Nginx service management, data-bag-driven virtual hosts for `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`; `/etc/nginx/sites-available` and `sites-enabled` links; TLS 1.2/1.3 configuration; HSTS and other security headers; UFW rules; fail2ban; SSH root/password-login restrictions; encrypted site token deployment.

- **cache**:
    - Description: Caching service configuration that installs memcached and Redis, enables Redis, creates its log directory, and applies a Redis configuration workaround for Fedora/runtime behavior.
    - Path: `cookbooks/cache`
    - Technology: Chef
    - Key Features: External `memcached` and `redisio` cookbook integration; Redis on port 6379; Redis authentication; `/run/redis` PID directory; post-generation configuration cleanup; service enablement.

- **fastapi-tutorial**:
    - Description: Host setup and systemd deployment for a FastAPI tutorial application backed by PostgreSQL.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef
    - Key Features: Python 3, pip, venv, Git, PostgreSQL packages; PostgreSQL initialization on Fedora/RHEL; repository checkout at `/opt/fastapi-tutorial` on revision `main`; Python dependency installation; database/user creation; `.env` creation; Uvicorn systemd service on the configured application port (default 8000).

**CRITICAL PATH VERIFICATION:**

The three module paths above were present in the supplied repository tree and their primary `recipes/default.rb` entrypoints were reviewed. No Puppet modules, Salt states, or PowerShell modules were found in the supplied tree. The external Chef cookbooks listed below are dependencies, not local modules, and are intentionally not included in the module inventory.

### Infrastructure Files

- `Berksfile`: Chef Supermarket and local cookbook dependency declarations. It requests Nginx `~> 12.0`, memcached `~> 6.0`, and redisio `~> 7.2.4` (with an SSL cookbook commented out). Replace dependency resolution with Ansible Galaxy collections/roles or internal roles.
- `Policyfile.rb`: Defines the `chef-examples` policy, local cookbook sources, and the run list of all three cookbooks. Its run list is the primary source for the initial Ansible site orchestration.
- `Policyfile.lock.json`: Pinned local cookbook versions and resolved dependency versions. It records memcached 6.1.0, redisio 8.0.0, and selinux 6.2.4, exposing a version inconsistency with the Berksfile redisio constraint that must be resolved before migration validation.
- `solo.rb`: Chef Solo/local-mode paths, data-bag location, encrypted data-bag secret path, cache path, and logging configuration. Translate these paths into Ansible inventory, `group_vars`, Vault configuration, and role defaults.
- `solo.json`: Chef run list and global Nginx/security defaults, including certificate paths, fail2ban/UFW enablement, and SSH restrictions. These become inventory/group variables and role inputs.
- `Vagrantfile`: Fedora 42 base box, hostname `chef-nginx`, private IP `192.168.121.10`, HTTP/HTTPS port forwarding, 2 GB RAM, 2 CPUs, libvirt provider, and rsync of the repository to `/chef-repo`. It should be retained or replaced as the development acceptance environment for Ansible.
- `vagrant-provision.sh`: Installs Chef 18.8.54 and Berkshelf, vendors dependencies, and runs Chef local mode. Replace with Ansible installation/invocation, preferably from the host or a controlled provisioning mechanism rather than installing Chef.
- `data_bags/nginx_sites/*.json`: Site definitions and document roots for the three Nginx virtual hosts; migrate to structured Ansible variables.
- `data_bags/nginx_secrets/site.json` and `test/fixtures/encrypted_data_bag_secret`: Encrypted Chef data-bag material for the Nginx site token. Do not copy this format directly into Ansible; decrypt/rotate and store the replacement in Ansible Vault or an external secret manager.
- `cookbooks/nginx-multisite/templates/` and `files/`: Nginx, security, fail2ban, sysctl, and virtual-host templates plus static test/CI/status pages. Convert ERB templates to Jinja2 and package static content through the Nginx role.

### Target Details

- **Operating System**: Fedora 42 is explicit in `Vagrantfile`. The cookbooks also claim Ubuntu >=18.04 and CentOS >=7 support, but the implementation contains Fedora-specific behavior (`dnf`, `/run/redis`, Fedora Nginx layout) and should initially target Fedora 42. Cross-platform support should be a separate validation objective, not assumed.
- **Virtual Machine Technology**: libvirt through Vagrant; the Vagrant VM is configured with 2 CPUs and 2048 MB memory.
- **Cloud Platform**: Not specified. No AWS, Azure, or GCP configuration was found.

## Migration Approach

### Key Dependencies to Address

- **Fedora 42 / dnf packages**: Use `ansible.builtin.dnf` for Nginx, OpenSSL, CA certificates, fail2ban, UFW (if retained), Python, Git, PostgreSQL, and Redis/memcached packages. Confirm Fedora package names and service names in the target image.
- **Chef `nginx` cookbook (~> 12.0)**: Replace with an internal Ansible `nginx_multisite` role and explicit `ansible.builtin.template`, `package`, `service`, `file`, and `copy` tasks. Do not depend on Chef cookbook behavior.
- **Chef `memcached` 6.1.0**: Replace with a small cache role or a vetted Ansible Galaxy role; define service enablement and configuration explicitly.
- **Chef `redisio` 8.0.0**: Replace with a Redis role or internal tasks. Preserve authentication, port, PID path, logging, and service behavior, but eliminate the Ruby `ruby_block` workaround by managing a complete known-good Redis configuration. Validate SELinux labels and Fedora service defaults.
- **Chef `selinux` 6.2.4**: Use Ansible SELinux modules and Fedora policy tools as needed. Confirm whether Redis/Nginx/custom paths require file contexts rather than relying on the old cookbook.
- **Git-hosted FastAPI application (`https://github.com/dibanez/fastapi_tutorial.git`, revision `main`)**: Use `ansible.builtin.git`, Python virtualenv/pip tasks, and a systemd unit template. Pin to an immutable commit or release for repeatable deployments.
- **PostgreSQL**: Use Fedora PostgreSQL package/initdb tasks and `community.postgresql` for idempotent database/user/grant management. The migration must explicitly address authentication and password handling.
- **Vagrant/libvirt**: Keep Vagrant as a development harness if useful, but replace the shell provisioner with an Ansible provisioner or host-side `ansible-playbook`. Test forwarded ports and host-name resolution separately.

### Security Considerations

- **Plaintext credentials in source**: The cache cookbook sets Redis password `redis_secure_password_123` directly in code. The FastAPI recipe sets PostgreSQL password `fastapi_password` in shell commands and writes it into `.env`. Remove both from source, rotate them, and provide them through Ansible Vault or an external secret manager with restrictive file permissions.
- **Encrypted Chef data bag**: `data_bags/nginx_secrets/site.json` contains an encrypted `site` token and `test/fixtures/encrypted_data_bag_secret` contains the test secret. Treat the existing material as potentially exposed test credentials; decide whether to rotate it, then store the replacement as an Ansible Vault variable or external secret. Do not commit decrypted values.
- **TLS/private keys**: The SSL recipe generates self-signed 2048-bit certificates and writes private keys under `/etc/ssl/private` with `root:ssl-cert` ownership and mode 0640. This is suitable only for development. Production migration should use managed CA-issued certificates, renewal, key backup/rotation, and correct SELinux contexts.
- **Nginx TLS policy**: Preserve TLS 1.2/1.3, HSTS, cipher policy, and security headers, but review the cipher list and HSTS scope before production rollout. Validate the generated Jinja2 configuration with `nginx -t` before reload.
- **SSH and firewall hardening**: The source disables root SSH login and password authentication, enables UFW with default deny, and allows SSH/HTTP/HTTPS. Apply these changes only after ensuring an alternate administrative account and tested SSH keys exist; use Ansible handlers and a controlled connectivity check to avoid lockout. Fedora firewall conventions may favor firewalld over UFW and should be decided explicitly.
- **Service privilege**: The FastAPI systemd service runs as `root`. Create a dedicated non-privileged application user, constrain filesystem access, and set systemd hardening options unless application requirements prove otherwise.
- **File permissions**: Preserve restrictive permissions for tokens, private keys, and `.env`; avoid the source's world-readable application `.env` mode 0644. Use `no_log: true` for secret-bearing tasks and avoid exposing credentials in command output.
- **Supply-chain controls**: Pin the FastAPI revision, Ansible collection versions, role versions, and OS package repositories where practical. Run dependency and image scanning before accepting the replacement.

### Technical Challenges

- **Data-bag-to-variable conversion**: Three site data bags and one encrypted token must become typed inventory/group variables and Vault data while retaining per-site document roots, certificate paths, and SSL flags. Build a conversion map and test rendered output for every hostname.
- **Chef ordering and idempotence differences**: Chef recipes rely on include order, notifications, shell guards, and a post-install Redis edit. Model explicit Ansible task ordering, handlers, and idempotent modules; avoid broad `shell`/`command` tasks where a module exists.
- **Fedora-specific service and security behavior**: Nginx paths, Redis PID handling, SELinux, firewall implementation, PostgreSQL initialization, and fail2ban packaging may differ from Ubuntu/CentOS assumptions. Validate on the exact Fedora 42 Vagrant box and document any supported OS boundary.
- **Nginx template correctness**: The virtual-host template combines conditional HTTP/HTTPS blocks and site-specific values. Render all three configurations, run `nginx -t`, verify symlinks, and confirm redirects, static content, logs, headers, and certificates.
- **Database convergence**: The current `psql` commands append `|| true`, masking failures and lacking idempotent checks. Use `community.postgresql` with explicit login/database parameters and migration tests that prove the user, database, ownership, and grants.
- **Application deployment reliability**: Installing requirements from a moving `main` branch and creating a virtualenv through an unguarded command can cause drift. Pin the revision, use a requirements lock strategy, notify systemd only when the unit changes, and add health checks for port 8000.
- **Incomplete source context**: The repository tree does not show tests for the Chef behavior or the full contents of all templates. The migration team must supplement this plan with observed runtime behavior and acceptance criteria rather than treating Chef execution as sufficient documentation.

### Migration Order

1. **Foundation and inventory**: Recreate the Fedora 42 Vagrant test target, define Ansible inventory/group variables, establish Vault/secret handling, and record current ports, services, paths, and expected site responses.
2. **cache**: Migrate memcached and Redis first as a bounded service role. Validate authentication, service startup, logs, PID paths, SELinux behavior, and idempotent re-runs.
3. **fastapi-tutorial**: Migrate packages, PostgreSQL, application checkout/venv, secret-backed `.env`, and a non-root systemd service. Validate database connectivity and application health before introducing Nginx dependencies.
4. **nginx-multisite security baseline**: Implement packages, directories, certificates/secret material, fail2ban, sysctl, firewall, and SSH hardening with lockout safeguards.
5. **nginx-multisite virtual hosts and content**: Convert templates/data bags/static files, enable the three sites, validate TLS and redirects, and optionally add reverse-proxying to FastAPI only if that behavior is later required—the current source defines static sites and does not configure an application upstream.
6. **Integration and cutover**: Run the complete playbook repeatedly, compare service/configuration state with the Chef environment, test reboot recovery, rotate credentials/certificates, and document rollback and ownership.

### Assumptions

- Chef is the source technology because the repository uses Ruby cookbooks, `metadata.rb`, recipes, Berksfile/Policyfile, Chef data bags, and Chef Solo configuration.
- The initial target is the Fedora 42 Vagrant/libvirt VM; Ubuntu and CentOS metadata support is not treated as validated implementation support.
- The three local directories containing `recipes/default.rb` are the complete local cookbook inventory shown by the supplied tree.
- `Policyfile.lock.json` represents the resolved dependency set used for the reference run, although its redisio 8.0.0 result conflicts with the Berksfile's `~> 7.2.4` declaration and requires confirmation.
- The `main` branch of the external FastAPI repository is currently intended, but it is not a stable deployment pin until the team selects a commit or release.
- All three `nginx_sites` entries are intended to have SSL enabled and static content served from their declared document roots.
- The self-signed certificates are development-only; production certificate ownership, issuance, renewal, and distribution are not specified.
- The encrypted data-bag token's plaintext value was not inspected and must not be inferred; secret rotation and destination secret manager remain decisions for the owning team.
- The source exposes development/test credentials and a test encrypted-data-bag secret; they are assumed unsafe for production and should be rotated before any real deployment.
- UFW is the source's requested firewall interface, but Fedora's preferred firewall stack and the organization's standard must be confirmed.
- No cloud provider, production inventory, DNS automation, load balancer, monitoring, backup, or CI/CD integration is specified.
- The current FastAPI service listens directly on port 8000 and is not connected to the Nginx virtual hosts in the reviewed recipes; any desired reverse proxy relationship is out of scope until confirmed.
- Acceptance requires functional equivalence plus improved secret handling, idempotence, non-root application execution, and repeatable dependency pinning rather than literal reproduction of insecure Chef behavior.
