# MIGRATION FROM CHEF TO ANSIBLE

This repository is a small Chef Solo/local-mode environment with three local cookbooks, a Fedora-based Vagrant test machine, and a run list that configures a web tier, caching services, and a FastAPI/PostgreSQL application. The functional scope is moderate rather than large, but the migration is security-sensitive because credentials are present in source/configuration and the current implementation generates self-signed TLS certificates and modifies host firewall/SSH settings. A realistic initial migration is approximately 2–4 weeks for one engineer, including Ansible implementation, secret remediation, Fedora validation, and service-level testing; production hardening and operational rollout may add 1–2 weeks.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

**CRITICAL PATH VERIFICATION:**
Only paths present in the supplied repository tree are included below. Each local cookbook is listed separately.

- **nginx-multisite**:
    - Description: Installs and operates Nginx for three data-bag-driven virtual hosts (`ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`), including site content, SSL setup, security headers/configuration, Fail2ban, UFW, sysctl settings, and SSH hardening.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef cookbook
    - Key Features: Nginx service management, generated virtual-host links, three SSL-enabled sites, self-signed certificates for development, encrypted data-bag token deployment, Fail2ban, UFW rules for SSH/HTTP/HTTPS, and disabling root/password SSH authentication.

- **cache**:
    - Description: Installs/configures Memcached and Redis as host caching services, enables Redis, creates its log directory, and applies a post-configuration workaround to remove selected replication/output-buffer directives.
    - Path: `cookbooks/cache`
    - Technology: Chef cookbook
    - Key Features: Memcached inclusion, Redis password configuration, `/run/redis` PID directory selection, Redis log directory, service enablement, and an imperative `ruby_block` configuration rewrite.

- **fastapi-tutorial**:
    - Description: Installs Python and PostgreSQL prerequisites, checks out the FastAPI tutorial application, creates a Python virtual environment, installs its requirements, provisions a local PostgreSQL database/user, writes application environment configuration, and runs Uvicorn through systemd on port 8000.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef cookbook
    - Key Features: Fedora/RHEL and non-Fedora package branches, PostgreSQL initialization, Git checkout from `https://github.com/dibanez/fastapi_tutorial.git` at `main`, Python venv, database bootstrap, systemd unit, and automatic service startup.

### Infrastructure Files

- `Berksfile`: Chef dependency source and local cookbook declarations. It requests external `nginx` `~> 12.0`, `memcached` `~> 6.0`, and `redisio` `~> 7.2.4`; the `ssl_certificate` dependency is commented out. Translate only dependencies actually used by the application and validate whether Nginx/Redis modules are needed rather than reproducing Chef dependencies mechanically.
- `Policyfile.rb`: Defines policy `chef-examples`, the three local cookbooks, and the run list (`nginx-multisite`, `cache`, `fastapi-tutorial`). This becomes the high-level Ansible playbook/role orchestration.
- `Policyfile.lock.json`: Resolved versions include local cookbooks `1.0.0`, `memcached 6.1.0`, `redisio 8.0.0`, and `selinux 6.2.4`. It records that `cache` depends on Memcached and Redis and Redis depends on SELinux. Treat these as source-state evidence, not necessarily target package/module versions.
- `solo.rb`: Chef Solo paths, data-bag location, encrypted data-bag secret path, and logging settings. Replace with Ansible inventory, `group_vars`, role paths, and Ansible Vault integration.
- `solo.json`: Chef run list and global security/SSL path attributes. These values should become explicit inventory/group variables with safer defaults.
- `Vagrantfile`: Fedora 42 base box `jtarpley/fedora42_base`, hostname `chef-nginx`, private IP `192.168.121.10`, forwarded ports 8080/8443, and libvirt provider settings (2 GB RAM, 2 CPUs). It syncs the repository to `/chef-repo` and invokes the shell provisioner.
- `vagrant-provision.sh`: Installs Ruby/build prerequisites, pins Chef 18.8.54, installs Berkshelf, vendors cookbooks, and runs Chef local mode as root. Replace with an Ansible provisioner or an explicit `ansible_local`/host-run workflow.
- `data_bags/nginx_sites/*.json`: Per-site inputs containing hostname, document root, and SSL enablement for all three sites. These should become structured Ansible variables, preferably separated into non-secret site definitions.
- `data_bags/nginx_secrets/site.json`: Encrypted Chef data-bag record containing the Nginx site token. Preserve the value only through a controlled secret migration, not by copying the Chef ciphertext into Ansible.
- `test/fixtures/encrypted_data_bag_secret`: Chef data-bag decryption material used by the local/test setup. It must be treated as sensitive and rotated or invalidated if exposed.
- `x2a-rules/cbe565f4-d17b-4932-aa15-59b3e2a74e47.md`: Repository rule/documentation artifact; review its operational requirements before deleting or replacing the Chef workflow.

### Target Details

- **Operating System**: Fedora 42 is explicitly used by Vagrant. Cookbook metadata also claims Ubuntu >=18.04 and CentOS >=7 support, but the reviewed implementation contains Fedora/RHEL-specific behavior and the current test target is Fedora. The first Ansible implementation should target Fedora 42/RHEL-family behavior, with Ubuntu support treated as a separate compatibility track.
- **Virtual Machine Technology**: libvirt through Vagrant, with a 2 CPU/2 GB development VM.
- **Cloud Platform**: Not specified. No AWS, Azure, or GCP integration is present.

## Migration Approach

Create three Ansible roles corresponding to the cookbooks (`nginx_multisite`, `cache`, and `fastapi_tutorial`) and one site-level playbook that preserves the Chef run-list ordering. Use handlers for Nginx/Fail2ban/Redis/systemd reloads, `ansible.builtin.package` for Fedora packages, templates for service/configuration files, `community.crypto` or externally managed certificates for TLS, and `ansible.posix` modules for firewall/sysctl/SELinux-related work. Replace Chef data bags with version-controlled non-secret variables plus Ansible Vault or an enterprise secret manager for credentials and tokens.

### Key Dependencies to Address

- **Memcached 6.1.0 / Chef `memcached` `~> 6.0`**: Replace with an Ansible cache role or native package/service/tasks. Preserve only the required daemon configuration and verify Fedora package/service names.
- **Redisio 8.0.0 / Chef constraint `~> 7.2.4`**: Use Fedora Redis packages and an Ansible role or native tasks. Reconcile the lockfile/version mismatch and explicitly model authentication, PID directory, logging, and the current configuration cleanup workaround.
- **SELinux 6.2.4**: Do not assume the Chef cookbook behavior is required. Determine required labels/booleans for Nginx, Redis, PostgreSQL, and application files, then use `ansible.posix.selinux`, `sefcontext`, and `restorecon` as appropriate.
- **Nginx 12.x cookbook dependency**: Replace with native Fedora Nginx package/tasks and templates or a vetted Ansible Nginx role. Validate module availability, include paths, and the current custom templates.
- **Python 3, pip, venv, Git, PostgreSQL server/contrib/development packages**: Use package tasks, `ansible.builtin.git`, `ansible.builtin.pip` or a venv-aware command, and `community.postgresql` for database/user creation. Avoid shell SQL with `|| true`.
- **OpenSSL and CA certificates**: Use `community.crypto` or an approved certificate issuance process. Self-signed certificates should remain limited to development.
- **Fail2ban, UFW, OpenSSH, sysctl**: Use package/service/template modules plus `community.general.ufw` where supported; verify UFW behavior on Fedora and consider firewalld as the native Fedora alternative.
- **Vagrant/libvirt test workflow**: Replace Chef installation and Berkshelf vending with an Ansible test entry point while retaining the existing network/port checks.

### Security Considerations

- **Hardcoded Redis credential**: `cookbooks/cache/recipes/default.rb` contains `redis_secure_password_123`. Move it immediately to Ansible Vault/secret manager, rotate it, and configure Redis without exposing it in task output.
- **Hardcoded PostgreSQL credential**: `fastapi-tutorial` creates user `fastapi` with password `fastapi_password` and writes it to a world-readable `.env` (`0644`). Rotate it, store it in Vault, restrict the environment file to the service account, and use idempotent PostgreSQL modules.
- **Application privilege**: The systemd unit runs Uvicorn as `root`. Create a dedicated non-root application user, restrict the application directory, and assess whether port 8000 should be bound only to localhost or protected behind Nginx.
- **TLS certificates and private keys**: The current SSL recipe generates 2048-bit self-signed certificates for every site and stores private keys under `/etc/ssl/private` with `root:ssl-cert` ownership. Use an approved CA/ACME workflow in production, ensure correct key permissions, and document renewal/reload behavior.
- **Encrypted data bag and secret fixture**: The Nginx token is encrypted with Chef data-bag metadata, and the decryption fixture is present under `test/fixtures`. Migrate the plaintext secret through a controlled process, rotate it if repository access was broad, and do not commit decrypted values or the old secret key to the Ansible repository.
- **SSH and firewall changes**: The cookbook disables root login and password authentication and enables UFW with default deny while allowing only SSH/HTTP/HTTPS. Apply these changes only after ensuring administrative key access and an out-of-band recovery path; on Fedora validate whether firewalld should be the supported implementation.
- **Nginx secret handling**: The token is written to `/etc/nginx/secrets/site_token` with mode 0600. Preserve this protection using `no_log`, restrictive file modes, and an explicit secret owner/group.
- **Supply-chain controls**: The application clones the mutable Git `main` branch and runs `pip install -r requirements.txt`. Pin a reviewed commit and dependency hashes where possible, and scan both Python and Ansible dependencies.

### Technical Challenges

- **Chef data bags to Ansible variables/secrets**: Site records and encrypted token data have different security classes. Split public site configuration from Vault-managed secrets and define a migration/import procedure.
- **Fedora versus Ubuntu assumptions**: Cookbook metadata advertises both families, while recipes use Fedora/RHEL package names and Fedora-specific Nginx path reasoning. Validate package names, service names, firewall framework, SELinux contexts, PostgreSQL initialization, and Nginx includes on the target OS.
- **Imperative Redis workaround**: The `ruby_block` edits `/etc/redis/6379.conf` by deleting directives. Replace it with a supported Redis configuration template/drop-in and document why each setting is needed; test upgrades and repeatability.
- **Nginx template behavior and dynamic site discovery**: Chef loops over all data-bag items and creates certificates, document roots, static files, virtual hosts, and links. Ansible must use deterministic site lists and handlers, avoid accidental deletion, and test all three hostnames and HTTPS paths.
- **Certificate lifecycle**: Current certificates are generated once and never renewed. Decide whether this is strictly a disposable Vagrant feature or implement ACME/enterprise certificate deployment and renewal before production migration.
- **Application deployment reliability**: The current recipe clones `main`, installs dependencies on every convergent run, uses shell SQL with `|| true`, and runs as root. Make checkout, dependency installation, database provisioning, migrations, and service restarts idempotent and observable.
- **Ordering and service readiness**: Cache, PostgreSQL, Nginx, and FastAPI have implicit dependencies. Define handlers and readiness checks, and decide whether FastAPI should wait for PostgreSQL and whether Nginx should proxy to port 8000.
- **Testing gap**: The repository has a Vagrant workflow but no visible Ansible test suite. Add Molecule or equivalent convergence tests for package/service state, ports, TLS files, SSH/firewall settings, database connectivity, and site content.

### Migration Order

1. **Foundation and test harness**: Establish Ansible inventory, Vault/secrets policy, Fedora 42 Vagrant provisioning, linting, and a baseline connectivity playbook. Preserve the existing IP/ports for comparison.
2. **cache**: Migrate Memcached/Redis first because it is relatively self-contained, while resolving the Redis version mismatch and removing the hardcoded password.
3. **fastapi-tutorial**: Migrate packages, PostgreSQL, application checkout, venv, database/user, environment file, and systemd unit. Introduce a dedicated service account and pinned application revision.
4. **nginx-multisite security baseline**: Implement packages, Nginx service, sysctl, SSH policy, and firewall with a safe lockout-prevention procedure.
5. **nginx-multisite sites and TLS**: Convert site data, templates, static content, token deployment, certificate handling, and reload handlers. Validate all three hostnames and development/production certificate strategies.
6. **Cutover and decommissioning**: Run Chef and Ansible in controlled comparison where possible, capture rendered configuration/service differences, rotate migrated secrets, then retire Berkshelf/Chef provisioning after rollback criteria are met.

### Assumptions

- The three directories under `cookbooks/` are the complete local cookbook inventory; no additional nested cookbooks or custom Chef resources need migration.
- The Policyfile run list is the intended deployment scope and the external `nginx` cookbook is referenced indirectly or historically; its actual recipe usage should be confirmed before implementation.
- `memcached`, `redisio`, and `selinux` lock entries represent the resolved Chef environment, but the target need is service behavior rather than exact cookbook version parity.
- Fedora 42/libvirt is the primary validation platform because it is explicit in `Vagrantfile`; Ubuntu/CentOS support claims have not been independently validated.
- The GitHub FastAPI repository, its `main` revision, requirements, and application module (`app.main:app`) are available and compatible with the target Python/PostgreSQL versions.
- The three JSON site records are intended to be public configuration; the Nginx token and encrypted-data-bag fixture are sensitive and require controlled handling.
- The self-signed certificates are for development only, despite the sites being SSL-enabled by default.
- No cloud platform, production inventory, DNS management, external certificate authority, monitoring, backup, or disaster-recovery configuration is represented in the reviewed files.
- The existing Chef templates may contain additional Nginx/security semantics not visible in the reviewed recipes; render and compare them during implementation rather than assuming the recipe summaries are complete.
- Database schema migrations, application deployment strategy, persistence requirements for Redis/PostgreSQL, and backup/restore requirements are not specified and require owner decisions before production cutover.
- Existing credentials may already be exposed through repository history or test fixtures; security owners must determine rotation scope before migration.
- Team coordination should assign separate owners for Ansible role implementation, secrets/security review, application/PostgreSQL validation, Fedora/network testing, and final operational acceptance. Changes should be reviewed through a shared checklist covering idempotence, least privilege, rollback, and rendered configuration parity.
