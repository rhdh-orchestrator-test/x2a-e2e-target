# MIGRATION FROM CHEF TO ANSIBLE

This repository is a small Chef Solo/local-mode environment containing three local cookbooks: an Nginx multi-site/security stack, caching services, and a FastAPI/PostgreSQL application. The migration is moderate in breadth but has several security and idempotency risks that should be resolved rather than copied verbatim. A realistic delivery estimate is approximately 2–3 weeks for one engineer, or 1–2 weeks with parallel application, web, and platform work, including testing on the supplied Vagrant VM. Production hardening, certificate authority integration, and secret rotation may extend this timeline.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **nginx-multisite**:
    - Description: Nginx web-server configuration for three SSL-enabled virtual hosts (`ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`), static content deployment, host security controls, and self-signed development certificates.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef
    - Key Features: Nginx installation and service management, per-site configuration and symlinks, HTTP-to-HTTPS redirects, TLS 1.2/1.3 configuration, security headers, gzip, Fail2ban, UFW rules, SSH hardening, sysctl network hardening, and an encrypted data-bag token written to `/etc/nginx/secrets/site_token`.
    - Ansible target: A web role or collection of `nginx`, `community.general.ufw`, `ansible.posix.sysctl`, service, template, file, and certificate tasks. Site definitions should be represented as structured variables rather than data-bag iteration.

- **cache**:
    - Description: Installs and configures Memcached and Redis, including a Redis server on port 6379 with a configured password and a Fedora-compatible PID directory.
    - Path: `cookbooks/cache`
    - Technology: Chef
    - Key Features: Inclusion of the external Memcached and RedisIO cookbooks, Redis service enablement, log directory creation, SELinux-related dependency through RedisIO, and a Ruby post-processing workaround for generated Redis configuration.
    - Ansible target: A cache role using distribution-aware package/service tasks and dedicated Redis/Memcached configuration templates. Replace the Ruby configuration rewrite with an explicit supported Redis configuration model and handler-driven restart.

- **fastapi-tutorial**:
    - Description: Provisions a FastAPI tutorial application from GitHub, creates a Python virtual environment, installs application requirements, initializes and starts PostgreSQL, creates the application database/user, and runs Uvicorn under systemd on the configured port.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef
    - Key Features: Fedora/RHEL and Debian-family package branching, PostgreSQL initialization, Git checkout of `https://github.com/dibanez/fastapi_tutorial.git` at `main`, Python virtualenv, generated `.env`, and a root-owned `fastapi-tutorial.service` listening on port 8000.
    - Ansible target: An application role using `ansible.builtin.package`, `ansible.builtin.git`, Python/pip modules, `community.postgresql` database modules, `ansible.builtin.template`, and `ansible.builtin.systemd`. Use a versioned Git revision and a non-root service account in the target design.

**CRITICAL PATH VERIFICATION:**
The three module paths above were present in the supplied repository tree and their primary `recipes/default.rb` and metadata files were reviewed. No Puppet modules, Chef cookbooks outside `cookbooks/`, PowerShell modules, or Salt states were identified.

### Infrastructure Files

- `Berksfile`: Chef Supermarket and local cookbook dependency declarations. It declares local `nginx-multisite`, `cache`, and `fastapi-tutorial`, plus external `nginx` 12.x, `memcached` 6.x, and `redisio` 7.2.x constraints; the commented SSL cookbook is not active. Replace with Ansible collection/role requirements and remove Chef dependency resolution after parity testing.
- `Policyfile.rb`: Chef policy definition and local cookbook run list. It runs all three local cookbooks and is the clearest source of intended orchestration order.
- `Policyfile.lock.json`: Resolved Chef dependency graph. It records local cookbook version 1.0.0, Memcached 6.1.0, RedisIO 8.0.0, and SELinux 6.2.4. The lock differs from the Berksfile RedisIO constraint, so the effective locked versions must be confirmed before migration.
- `solo.rb`: Chef Solo/local-mode paths, cache location, data-bag location, encrypted data-bag secret path, and logging settings. These map to Ansible inventory/group variables, Vault configuration, and execution configuration.
- `solo.json`: Chef run list and default settings, including SSL paths and security flags. These become Ansible defaults or environment-specific variables.
- `Vagrantfile`: Fedora 42 base box, hostname `chef-nginx`, private IP `192.168.121.10`, forwarded ports 80/443 to host 8080/8443, 2 GB RAM, 2 CPUs, and libvirt provider configuration.
- `vagrant-provision.sh`: Installs build tools and Ruby, pins Chef 18.8.54, installs Berkshelf, vendors cookbooks, and runs Chef local mode as root. Replace with an Ansible provisioner or an explicit `ansible-playbook` invocation; retain only the VM setup needed for testing.
- `data_bags/nginx_sites/*.json`: Three site records containing site IDs, document roots under `/var/www`, and SSL enabled flags. Convert to `group_vars`/`host_vars` or a role variable list.
- `data_bags/nginx_secrets/site.json`: Chef encrypted data-bag record containing the Nginx site token. Do not carry the encrypted blob or its test secret into the new repository; rotate the token and store it in Ansible Vault or an enterprise secret manager.
- `test/fixtures/encrypted_data_bag_secret`: Chef data-bag decryption fixture. Treat as compromised/test-only material and exclude from the Ansible deployment artifact.
- `x2a-rules/7112122e-c05e-4a4b-bc4c-9d0217c1c21c.md`: Auxiliary rule/documentation file; review its operational intent before excluding it from the migration. It is not part of the Chef run list.

### Target Details

- **Operating System**: Fedora 42 is explicitly specified by the Vagrant box. The cookbook metadata also claims Ubuntu >=18.04 and CentOS >=7 support, while the implementation contains Fedora/RHEL-specific behavior. Initial Ansible acceptance testing should target Fedora 42; add explicit RHEL-family and Debian-family support only if required. The default RHEL 9 assumption is therefore not appropriate for the supplied test environment.
- **Virtual Machine Technology**: Vagrant using the libvirt provider, with a 2-vCPU/2-GB VM and rsync-mounted repository.
- **Cloud Platform**: Not specified. No AWS, Azure, GCP, or cloud-init configuration was found.

## Migration Approach

### Key Dependencies to Address

- **Nginx package and configuration**: Replace Chef package/template/service resources with Ansible package, template, validation (`nginx -t`), and handler tasks. Preserve the explicit include paths and three site records, but validate Fedora package layout.
- **Memcached 6.1.0**: Replace the Chef Memcached cookbook with distribution packages or a vetted Ansible role; define bind address, service state, and firewall policy explicitly.
- **RedisIO 8.0.0 / Redis**: Replace RedisIO with an approved Ansible role or native package/configuration tasks. Preserve port 6379 and required authentication only through Vault. Resolve the Berksfile/lockfile version mismatch before implementation.
- **SELinux 6.2.4**: Do not assume the Chef dependency's behavior is reproduced automatically. Decide whether SELinux remains enforcing, then add required contexts/booleans/ports using `ansible.posix.seboolean`, `community.general.sefcontext`, and restorecon-compatible tasks.
- **PostgreSQL**: Use distribution packages and `community.postgresql.postgresql_db`/`postgresql_user`; handle Fedora initialization and authentication policy explicitly. Ensure the `postgres` connection method works without shelling through `sudo`.
- **Python and application dependencies**: Use a pinned Python version/virtualenv and install from the application's requirements file. Pin the Git revision instead of tracking `main`, and add dependency integrity/availability checks.
- **Fail2ban and UFW**: Replace package/service and shell commands with native modules where available. Fedora commonly uses firewalld rather than UFW, so choose a platform-appropriate firewall implementation and test rule persistence.
- **OpenSSL certificates**: The current implementation creates 365-day self-signed certificates for development. Replace with an enterprise CA/ACME process for real environments, or explicitly retain self-signed certificates only in a development inventory.
- **Chef encrypted data bags**: Map the Nginx token to Ansible Vault or an external secret manager; do not attempt to use Chef's AES data-bag format as the target secret mechanism.

### Security Considerations

- **Hardcoded Redis credential**: `redis_secure_password_123` is embedded in `cookbooks/cache/recipes/default.rb`. Rotate it immediately and provide it through Vault. Ensure Redis is not exposed beyond the intended interface and consider TLS if it crosses trust boundaries.
- **Hardcoded PostgreSQL credentials**: The FastAPI recipe creates user `fastapi` with password `fastapi_password` and writes the same value into a world-readable (`0644`) `.env` file. Treat the credential as exposed, rotate it, use Vault, set restrictive file permissions, and avoid command-line password leakage.
- **Encrypted Nginx token**: `data_bags/nginx_secrets/site.json` contains an encrypted token, but the decryption fixture exists in the repository tree. Rotate the token and migrate only the secret value into protected Ansible storage. Use `no_log: true` for secret-consuming tasks.
- **Private keys and certificates**: Keys are generated under `/etc/ssl/private` with root/`ssl-cert` ownership and mode 0640. Preserve restrictive permissions, validate certificate/key pairing, and establish a certificate renewal plan.
- **TLS posture**: Nginx restricts protocols to TLS 1.2/1.3 and uses explicit cipher suites, HSTS, security headers, and HTTP-to-HTTPS redirects. Review the cipher policy against organizational standards before copying it; HSTS should be enabled only when all subdomains are safely HTTPS-capable.
- **Host hardening**: Root SSH login and password authentication are disabled; sysctl settings disable redirects/source routing/IPv6 and enable SYN cookies. Confirm operational compatibility, especially IPv6 requirements and the Fedora firewall stack.
- **Firewall and Fail2ban**: SSH, HTTP, and HTTPS are allowed while the default policy is deny. Verify that the chosen Ansible firewall implementation does not lock out the deployment connection, and update Fail2ban log paths because `/var/log/auth.log` is not universal on Fedora.
- **Application privilege**: The FastAPI systemd service currently runs as `root`. Create a dedicated least-privilege account, protect the application directory, and assess whether Git-sourced code is trusted.

### Technical Challenges

- **Chef resource semantics versus Ansible idempotency**: Several actions use shell commands with `|| true`, `sed`, and direct file rewrites. Reimplement them with declarative modules, explicit checks, and handlers rather than transliterating shell commands.
- **Cross-distribution behavior**: Metadata advertises Ubuntu and CentOS, but tested provisioning is Fedora 42 and UFW/auth log paths may differ. Establish a supported OS matrix and use OS-family variables or separate role task files.
- **Nginx site and certificate ordering**: Site templates reference certificates that are generated separately. Define task ordering and handlers so certificates exist before Nginx validation/reload, while avoiding unnecessary reloads.
- **Database initialization and repeatability**: PostgreSQL initialization and database creation currently rely on shell commands and ignored errors. Use idempotent database modules, explicit authentication, migrations/health checks, and a clear first-run strategy.
- **External application drift**: The application tracks the Git `main` branch and installs unpinned requirements. Pin revisions and dependencies or document that the migration preserves intentionally mutable behavior.
- **Redis configuration workaround**: The Ruby block deletes generated Redis directives after installation. Identify why those directives are incompatible, then express the desired configuration directly and test upgrades.
- **Data model conversion**: Chef data-bag enumeration must become a predictable Ansible list/map. Preserve the three exact hostnames and document how new sites are added.
- **Testing and cutover**: Build Molecule or equivalent role tests plus Vagrant smoke tests for ports 80/443/8000, PostgreSQL connectivity, Redis/Memcached health, TLS, firewall behavior, and repeat runs.

### Migration Order

1. **Foundation and secret remediation**: Create the Ansible project layout, Fedora 42 inventory, Vault integration, linting/testing conventions, and rotate all visible credentials and test certificates.
2. **cache**: Migrate Memcached and Redis first because it is relatively isolated and exposes the dependency/version and SELinux decisions early.
3. **fastapi-tutorial**: Migrate PostgreSQL, application checkout, virtualenv, environment file, and systemd service. Validate database credentials and service ownership before integrating the web tier.
4. **nginx-multisite**: Migrate Nginx, static site data, certificates, security headers, Fail2ban, firewall, SSH, and sysctl controls. Integrate application upstream behavior only if later requirements call for proxying; the current site templates serve static content.
5. **Integration and cutover**: Run the complete playbook repeatedly on a clean and previously configured VM, compare service behavior, perform security review, then replace Chef provisioning in Vagrant and any CI pipeline.

### Assumptions

- The intended source technology is Chef, specifically Chef Solo/local mode, based on `.rb` cookbooks, `metadata.rb`, Berksfile, Policyfile, data bags, and the Chef provisioning script.
- The three directories containing `recipes/default.rb` are the complete local cookbook inventory; external cookbooks are dependencies, not local migration modules.
- Fedora 42 is the authoritative development target because it is the explicitly selected Vagrant box, although cookbook metadata claims broader support.
- The supplied hostnames and private IP are development/test values, not necessarily production DNS or addressing.
- Self-signed certificates are development-only; production certificate issuance requirements were not supplied.
- The encrypted data-bag token cannot be decrypted from the reviewed files alone, and the test secret must not be treated as a production secret.
- No cloud provider, production inventory, deployment pipeline, monitoring integration, backup policy, or load-balancer topology is specified.
- The FastAPI repository and its `requirements.txt` were not inspected; application runtime requirements, migrations, health endpoints, and supported Python versions remain open items.
- The Redis and PostgreSQL passwords visible in source are assumed compromised and require rotation before any target deployment.
- The current `Policyfile.lock.json` is treated as the effective dependency resolution, but its RedisIO 8.0.0 result conflicts with the Berksfile's `~> 7.2.4` declaration and must be reconciled.
- The `nginx` dependency declared in Berksfile is not listed as a direct dependency in `nginx-multisite` metadata and the recipe installs/configures Nginx directly; the target should confirm whether any external cookbook behavior was expected.
- The commented host-file provisioning in Vagrant is not active; DNS or `/etc/hosts` management must be decided for Ansible tests.
- The migration will preserve functional intent, not Chef implementation quirks such as root-run application services, mutable Git `main`, ignored database errors, or post-generated Redis file surgery.
- Team coordination should assign separate owners for platform/OS and firewall hardening, cache services, application/database, and Nginx/TLS; require shared variable/schema review, security approval for secrets and SSH/firewall changes, and an integration owner responsible for end-to-end acceptance and cutover documentation.
