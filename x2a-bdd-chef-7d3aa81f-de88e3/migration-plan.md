# MIGRATION FROM CHEF TO ANSIBLE

This repository is a small Chef Solo/local-mode environment with three local cookbooks and a Vagrant/libvirt test target. The migration scope is moderate rather than large: the configuration surface is limited, but it combines an Nginx multi-site front end, host hardening, self-signed TLS, Redis/Memcached, and a FastAPI/PostgreSQL application. A first production-capable Ansible implementation is estimated at **2–4 weeks** for one engineer, including validation and security review; a parallel team could complete the technical conversion in roughly 1–2 weeks but should reserve additional time for acceptance testing and secret/certificate decisions.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **nginx-multisite**:
    - Description: Nginx reverse-proxy/web-server configuration for three SSL-enabled virtual hosts (`ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`), including document roots, static index pages, Nginx configuration, firewall rules, Fail2ban, SSH hardening, sysctl settings, and development certificates.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef cookbook
    - Key Features: Four-recipe orchestration (`security`, `nginx`, `ssl`, and `sites`), data-bag-driven site definitions, Nginx templates, UFW default-deny rules, Fail2ban, disabled root SSH login/password authentication, and generated self-signed RSA certificates.

- **cache**:
    - Description: Installs and enables Memcached and Redis, configures a Redis server on port 6379, creates its log directory, and applies a compatibility workaround to the generated Redis configuration.
    - Path: `cookbooks/cache`
    - Technology: Chef cookbook
    - Key Features: Memcached inclusion, Redisio integration, Redis password authentication, Fedora-compatible PID directory, service enablement, and post-generation configuration cleanup.

- **fastapi-tutorial**:
    - Description: Installs a Python/FastAPI tutorial application from GitHub, initializes PostgreSQL, creates a database/user, builds a virtual environment, installs requirements, and runs Uvicorn as a systemd service on port 8000.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef cookbook
    - Key Features: Fedora/RHEL and Debian-family package branching, PostgreSQL initialization, Git-based deployment pinned to `main`, Python virtualenv, systemd unit generation, and application `.env` creation.

**CRITICAL PATH VERIFICATION:**
The three module paths above are present in the supplied repository tree, and their `recipes/default.rb` entrypoints were reviewed. No Puppet, Salt, PowerShell, or additional Chef cookbook entrypoint was identified.

### Infrastructure Files

- `Berksfile`: Chef dependency source and local cookbook declarations. It requests external `nginx`, `memcached`, and `redisio` cookbooks; the commented `ssl_certificate` dependency is not active. Ansible will replace cookbook resolution with collections, roles, package modules, and explicit service tasks.
- `Policyfile.rb`: Defines the `chef-examples` policy, local cookbook paths, and the three-cookbook run list. Its run list is the closest source-of-truth for the intended convergence order.
- `Policyfile.lock.json`: Locks local cookbook versions and external `memcached` 6.1.0, `redisio` 8.0.0, and `selinux` 6.2.4. Preserve this as migration evidence, but validate equivalent package/module versions independently.
- `solo.rb`: Defines Chef Solo paths, cache location, data-bag location, encrypted data-bag secret path, and logging. These become Ansible inventory, `group_vars`, vault, role paths, and logging/privilege conventions.
- `solo.json`: Supplies the run list and Nginx/security attributes, including certificate paths and hardening defaults. These should become reviewed Ansible variables rather than unencrypted JSON.
- `Vagrantfile`: Defines Fedora 42 (`jtarpley/fedora42_base`), hostname `chef-nginx`, private IP `192.168.121.10`, HTTP/HTTPS forwarded ports, 2 GB RAM, 2 CPUs, and the libvirt provider. It syncs the repository to `/chef-repo` and invokes the shell provisioner.
- `vagrant-provision.sh`: Installs build/Ruby prerequisites, pins Chef 18.8.54, installs Berkshelf, vendors dependencies, and runs Chef local mode as root. It should be replaced by an Ansible provisioner or an explicit `ansible_local`/controller workflow.
- `data_bags/nginx_sites/*.json`: Three site definitions, all with SSL enabled and distinct document roots. These should become structured, non-secret variables such as `nginx_sites`.
- `data_bags/nginx_secrets/site.json`: Encrypted Chef data-bag item containing an Nginx site token. It must not be copied into ordinary Ansible vars; migrate it into Ansible Vault or an approved external secret manager.
- `test/fixtures/encrypted_data_bag_secret`: Test/development Chef encryption key material. Treat it as sensitive and rotate/revoke any related real secret before migration.
- `x2a-rules/...md`: Repository-side rule/documentation artifact; review separately with the owning team to determine whether it expresses deployment policy that must be represented in Ansible. Its content was not needed to identify the infrastructure modules.

### Target Details

- **Operating System**: Fedora 42 is the explicit Vagrant target. The cookbooks also claim Ubuntu >=18.04 and CentOS >=7 support, but the implementation uses Fedora/RHEL package names and paths in important places. The initial Ansible role should target Fedora/RHEL-compatible systems, with Debian support treated as a later compatibility track.
- **Virtual Machine Technology**: Vagrant with the `libvirt` provider; 2 vCPUs and 2048 MB memory. No production hypervisor is specified.
- **Cloud Platform**: Not specified. The configuration is local VM-oriented and has no AWS, Azure, or GCP integration.

## Migration Approach

Create an Ansible project with a tested inventory for the Fedora VM and separate roles for `nginx_multisite`, `cache`, and `fastapi_tutorial`. Use a top-level playbook to establish the intended order: base/security prerequisites, cache services, PostgreSQL/application, and Nginx/sites (or keep the existing cookbook order where dependency testing requires it). Use handlers for Nginx/Fail2ban/SSH/systemd reloads, templates for configuration files, `ansible.builtin.package` and `service`, `community.crypto` for certificate workflows, `community.postgresql` for database objects, and `ansible.builtin.systemd` for the application unit.

Convert the three JSON site records into a list/map variable and retain the same three hostnames, roots, SSL flags, and static content. Replace Chef data bags with Ansible Vault-backed variables. Build Molecule or equivalent VM tests around HTTP/HTTPS reachability, service enablement, firewall behavior, PostgreSQL connectivity, Redis authentication, and idempotence. Keep development self-signed certificates clearly separated from production certificate provisioning.

### Key Dependencies to Address

- **Memcached cookbook 6.1.0 / `memcached ~> 6.0`**: Replace with Fedora package installation and an Ansible service task; validate listen address and firewall exposure rather than assuming cookbook defaults.
- **Redisio cookbook 8.0.0**: Replace with Fedora Redis packages and an explicit, templated Redis configuration. Preserve port 6379 and PID/log behavior only after confirming the Fedora package layout. Do not reproduce the current plaintext password.
- **Selinux cookbook 6.2.4**: Replace with Ansible SELinux-related tasks/modules and Fedora policy packages as required. Verify labels for Nginx content, certificates, Redis, and PostgreSQL instead of relying on the cookbook dependency transitively.
- **Nginx cookbook `~> 12.0` (declared in Berksfile but not present in the locked policy run/dependency graph)**: Replace with explicit Nginx package, configuration templates, virtual-host links, and service handlers. Resolve this declaration mismatch before cutover.
- **UFW and Fail2ban**: Install/configure the Fedora-compatible firewall and Fail2ban packages. UFW is explicitly used by the Chef recipe despite Fedora commonly using firewalld; choose one supported firewall implementation and test it rather than blindly porting shell commands.
- **OpenSSL/CA certificates**: Use `community.crypto` or controlled `openssl` tasks for development certificates. Production certificates should come from an approved CA/secret/certificate process.
- **PostgreSQL and Python runtime**: Replace package/execute resources with package, `community.postgresql`, `ansible.builtin.git`, `pip`/virtualenv, template, and systemd tasks. Pin the application revision and Python dependencies for reproducibility.
- **Chef ordering and idempotence behavior**: Chef `include_recipe`, notifications, `ruby_block`, and shell guards must become explicit Ansible task order, handlers, and idempotent modules. The Redis configuration rewrite requires particular attention.

### Security Considerations

- **Hardcoded credentials**: `cache` contains `redis_secure_password_123`; `fastapi-tutorial` embeds `fastapi_password` in PostgreSQL creation commands and the application `DATABASE_URL`. These are exposed source credentials and must be rotated, moved to Vault/external secret storage, and removed from history where appropriate.
- **Application secret file**: The FastAPI `.env` is created mode `0644` and includes database credentials. Change to restrictive permissions (for example `0600`), use a dedicated application user instead of root, and inject secrets securely.
- **Encrypted data bags**: `nginx_secrets/site.json` uses Chef encrypted-data-bag fields with AES-256-CBC, while the repository includes an encryption secret fixture. Re-encrypt or migrate the token into Ansible Vault/enterprise secret management; do not assume Chef’s key can be consumed directly by Ansible.
- **TLS certificates and private keys**: The Nginx role generates self-signed certificates for all three sites and places keys under `/etc/ssl/private`. This is suitable only for development. In production, use managed certificates, protect private keys, and validate ownership, mode, SELinux labels, and renewal.
- **Host hardening**: Preserve the intent to deny root SSH login, disable password authentication, enable a default-deny firewall, allow SSH/HTTP/HTTPS, configure sysctl, and run Fail2ban. Apply SSH changes with a recovery-safe process and test an administrative key before disabling password access.
- **Service exposure and privilege**: FastAPI binds to `0.0.0.0:8000` and runs as root in the generated systemd unit. Prefer a dedicated unprivileged user, bind only as needed, and expose the application directly only if required; normally proxy it through Nginx.
- **Repository and supply-chain risks**: The FastAPI repository tracks `main`, and pip requirements are fetched at convergence. Pin a reviewed commit and dependency hashes or an internal artifact source. Review all external cookbook/package versions and signatures before replacing them.
- **Per-module credential patterns**: `nginx-multisite` uses an encrypted data-bag token and private TLS keys; `cache` has a plaintext Redis password; `fastapi-tutorial` has plaintext database credentials in commands and `.env`; no cloud credentials or environment-secret integration is visible.

### Technical Challenges

- **Cross-platform assumptions**: Metadata claims Ubuntu/CentOS support, while the test VM is Fedora 42 and recipes use Fedora-specific behavior. Start with Fedora/RHEL acceptance tests and explicitly decide whether Debian-family support remains in scope.
- **Firewall mismatch**: UFW commands may not be the preferred Fedora control plane. Select firewalld or a validated UFW package strategy, document ownership, and test that SSH remains reachable.
- **Nginx site model and templates**: The source creates Debian-style `sites-available/sites-enabled` directories on Fedora and removes a default site. Reproduce the effective behavior, not the directory convention, and validate all three server blocks and static content.
- **Redis workaround**: The Chef `ruby_block` removes several generated directives after Redisio writes its configuration. Replace this fragile mutation with a supported explicit template/package configuration and test service startup and authentication.
- **Database/application convergence**: Current SQL uses `|| true`, which can mask partial failures and is not a reliable idempotence model. Use PostgreSQL modules with explicit database/user/state checks, a vaulted password, migrations if needed, and a pinned application revision.
- **Certificate lifecycle**: Existing certificates are generated only when files do not exist and are not renewed. Define development versus production lifecycle, hostname coverage, renewal, and rollback before cutover.
- **Testing and cutover parity**: The repository has Vagrant provisioning but no visible automated acceptance suite. Establish a disposable Fedora test run, idempotence checks, and a side-by-side comparison before removing Chef.
- **Dependency/documentation drift**: `Policyfile.lock.json` includes dependencies not reflected in the visible run list, and Berksfile declarations differ from the locked graph. Reconcile the effective Chef behavior before treating the lock as a complete inventory.

### Migration Order

1. **Baseline and security contract**: Capture current Chef outputs, reconcile Policyfile/Berksfile behavior, rotate exposed credentials, and define Fedora inventory, SSH access, firewall ownership, and secret storage.
2. **cache**: Implement Memcached and Redis installation/configuration first because it is relatively self-contained, while resolving Redis password and SELinux requirements.
3. **fastapi-tutorial**: Implement PostgreSQL, the pinned application checkout, virtualenv, secure environment file, and unprivileged systemd service. Validate database creation and application health.
4. **nginx-multisite**: Port Nginx configuration, the three data-driven sites, static files, TLS, reverse-proxy behavior if required, and service handlers.
5. **security hardening and integration**: Apply SSH/sysctl/Fail2ban/firewall controls after recovery access is proven, then validate the complete stack and idempotence.
6. **Vagrant cutover and decommissioning**: Replace the Chef shell provisioner with Ansible, run parallel acceptance tests, document rollback, and remove Chef installation/data-bag handling only after sign-off.

A realistic sequence is one week for discovery/security decisions, one week for roles and templates, and one to two weeks for testing, remediation, documentation, and team handover. Timeline increases if production certificate issuance, multi-OS support, or external secret-manager integration is required.

### Assumptions

- The supplied tree is the complete relevant repository and contains exactly three local Chef cookbooks; no hidden roles, environments, Chef servers, or production inventories were provided.
- Chef local mode is the actual deployment model; no Chef Server search, roles, environments, or dynamic node attributes are in use.
- Fedora 42/libvirt is the primary migration test target; production OS and topology are not specified.
- The three `nginx_sites` data-bag entries are the complete intended site inventory, and all are expected to remain SSL-enabled.
- Static files under the cookbook are development/test content, not the authoritative production websites.
- The self-signed certificate behavior is for development only; production certificate source and renewal policy must be supplied by the owning team.
- The encrypted Nginx token is required by the application/configuration, but its semantic purpose and consumer are not documented.
- The Redis password and FastAPI database password are examples or compromised credentials, not values that may be retained.
- The desired public routing between Nginx and FastAPI is ambiguous: the reviewed Nginx recipe defines sites/static content but does not visibly configure an upstream to port 8000.
- The FastAPI repository, its branch `main`, requirements, application health endpoint, and deployment process are external to this repository and require owner confirmation.
- The `nginx` Berksfile dependency may be legacy or intended for indirect use; its effective role must be confirmed before migration.
- Debian/Ubuntu support may be a stated compatibility goal, but it is not included in the initial Fedora-focused estimate.
- No cloud platform, production load balancer, DNS automation, monitoring, backup, replication, or disaster-recovery requirements are specified.
- Secret rotation, certificate replacement, and firewall/SSH changes require an operational change window and a tested rollback path.


## Repository Verification Record

The supplied repository tree explicitly contains the following existing cookbook directories and Chef entrypoints. Each is represented as a separate entry in the MODULE INVENTORY above:

| Module inventory entry | Verified directory path | Verified primary entrypoint |
|---|---|---|
| `nginx-multisite` | `cookbooks/nginx-multisite` | `cookbooks/nginx-multisite/recipes/default.rb` |
| `cache` | `cookbooks/cache` | `cookbooks/cache/recipes/default.rb` |
| `fastapi-tutorial` | `cookbooks/fastapi-tutorial` | `cookbooks/fastapi-tutorial/recipes/default.rb` |

The repository tree contains no `manifests/init.pp` paths and no PowerShell `.psd1` module manifests, so no Puppet or PowerShell modules are omitted from the inventory. These three Chef cookbooks are the complete module inventory supported by the provided tree.