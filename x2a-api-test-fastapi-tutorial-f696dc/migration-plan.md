# MIGRATION FROM CHEF TO ANSIBLE

This repository is a small Chef Solo/Policyfile deployment with three local cookbooks and a Vagrant/libvirt test environment. The migration scope is moderate rather than large: the inventory is small, but the nginx cookbook combines virtual-host generation, self-signed certificates, firewall hardening, Fail2ban, sysctl settings, encrypted data bags, and static content. The FastAPI cookbook also provisions PostgreSQL, application code, a Python virtual environment, and a systemd service. A focused implementation can be completed in approximately 2–4 weeks, including validation and security remediation; production hardening, certificate integration, and acceptance testing may extend this to 4–6 weeks.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **nginx-multisite**:
  - Description: Nginx multi-site web server configuration for three SSL-enabled subdomains, with static site content, security hardening, firewall setup, Fail2ban, SSH restrictions, sysctl settings, and development self-signed certificates.
  - Path: `cookbooks/nginx-multisite`
  - Technology: Chef
  - Key Features: Nginx service management, templated `nginx.conf` and per-site configurations, `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local` virtual hosts, `/etc/nginx/sites-enabled` links, encrypted site token deployment, UFW rules, Fail2ban, SSH hardening, and generated RSA certificates.

- **cache**:
  - Description: Caching service setup that installs and enables Memcached and Redis, configures Redis authentication and its runtime directory, and creates Redis log storage.
  - Path: `cookbooks/cache`
  - Technology: Chef
  - Key Features: Memcached dependency, RedisIO dependency, Redis password configuration, `/run/redis` PID directory handling for Fedora, Redis log directory, and a post-configuration workaround that removes selected replication-related directives.

- **fastapi-tutorial**:
  - Description: FastAPI tutorial application deployment with Python 3, PostgreSQL, application checkout from Git, a virtual environment, database/user creation, environment configuration, and a systemd service listening on port 8000.
  - Path: `cookbooks/fastapi-tutorial`
  - Technology: Chef
  - Key Features: Fedora/RHEL and non-RHEL package branches, PostgreSQL initialization, repository revision `main`, pip requirements installation, local `fastapi` database/user, generated `.env`, and `uvicorn` service management.

**CRITICAL PATH VERIFICATION:**

All module paths above were present in the supplied repository tree, and each cookbook's `recipes/default.rb` entrypoint was reviewed. No Puppet modules, Salt states, or PowerShell modules were found in the supplied tree.

### Infrastructure Files

- `Berksfile`: Chef Supermarket and local cookbook dependency declarations. It lists local cookbooks plus `nginx` `~> 12.0`, `memcached` `~> 6.0`, and `redisio` `~> 7.2.4`; one `ssl_certificate` declaration is commented out.
- `Policyfile.rb`: Chef policy definition and local cookbook run list. It currently runs `nginx-multisite`, `cache`, and `fastapi-tutorial`.
- `Policyfile.lock.json`: Resolved dependency snapshot. It records local cookbooks, `memcached` 6.1.0, `redisio` 8.0.0, and transitive `selinux` 6.2.4.
- `solo.rb`: Chef Solo paths, including cookbooks, data bags, and the encrypted data bag secret at `test/fixtures/encrypted_data_bag_secret`.
- `solo.json`: Chef run list and security/SSL attribute overrides, including Fail2ban/UFW enablement and SSH restrictions.
- `Vagrantfile`: Fedora 42 base box, hostname, private IP `192.168.121.10`, HTTP/HTTPS forwarded ports, 2 GB RAM, 2 CPUs, libvirt provider, rsync of the repository, and shell provisioning.
- `vagrant-provision.sh`: Vagrant bootstrap/provisioning script; it should be reviewed during implementation testing because it is the operational entrypoint for the local environment.
- `data_bags/nginx_sites/*.json`: Three site definitions containing hostname, document root, and SSL enablement.
- `data_bags/nginx_secrets/site.json`: Chef encrypted-data-bag representation of the Nginx site token.
- `test/fixtures/encrypted_data_bag_secret`: Secret key used by Chef Solo to decrypt the Nginx token; it must not be copied into Ansible source control.
- `cookbooks/nginx-multisite/templates/`: Nginx, security, Fail2ban, sysctl, and site configuration templates that should become Ansible templates.
- `cookbooks/nginx-multisite/files/default/`: Static `index.html` files for the three sites, which should become Ansible-managed files or application artifacts.

### Target Details

- **Operating System**: Fedora 42 is explicitly specified by the Vagrant box (`jtarpley/fedora42_base`). Cookbook metadata also claims Ubuntu 18.04+ and CentOS 7+, and the FastAPI recipe has a Fedora/RHEL branch. The first Ansible target should therefore be Fedora 42, with any Ubuntu/RHEL portability treated as a separate validation target rather than assumed.
- **Virtual Machine Technology**: libvirt via Vagrant, with 2 CPUs and 2048 MB memory. The private test address is `192.168.121.10`.
- **Cloud Platform**: Not specified. No AWS, Azure, or GCP configuration is present.

## Migration Approach

Create an Ansible project with inventories for the Vagrant test host and future environments, then split the current cookbook behavior into roles. A practical structure is `nginx_multisite`, `cache`, and `fastapi_tutorial`, with shared variables in group/host vars and secrets in Ansible Vault or an approved external secret manager. Preserve the current dependency-aware order: base packages and security prerequisites, cache/database services, Nginx and sites, then application deployment and service validation. Replace Chef data bags with versioned non-secret site data and vaulted secret variables.

### Key Dependencies to Address

- **Memcached 6.1.0 / Chef `memcached` cookbook**: Replace with Ansible package/service tasks and explicit Memcached configuration; define bind address, ports, and resource limits rather than relying on cookbook defaults.
- **RedisIO 8.0.0 / Chef `redisio` cookbook**: Replace with distribution packages or a vetted Redis role. Explicitly model authentication, `/run/redis`, service enablement, logging, and the current configuration workaround. Confirm Redis version and whether replication directives should be removed or corrected instead of preserving the workaround.
- **SELinux cookbook 6.2.4**: Replace with Ansible SELinux tasks/modules and Fedora-compatible file contexts, especially for Nginx, Redis, certificates, and web roots. Verify that the current Redis and Nginx paths work in enforcing mode.
- **Nginx cookbook 12.0 declaration**: Replace with `ansible.builtin.dnf`, service, template, file, and link tasks or a reviewed Nginx role. Resolve the discrepancy that `Berksfile` declares Nginx while the locked Policyfile does not show an `nginx` cookbook lock; the local cookbook directly installs the package.
- **OpenSSL and CA certificates**: Use Fedora packages and `community.crypto` where appropriate. Do not generate production certificates in the same path as development certificates; integrate the organization’s ACME/PKI process.
- **PostgreSQL packages and initialization**: Use Fedora PostgreSQL packages and `community.postgresql` for database/user/database privileges. Replace shell `psql` commands and make initialization/version handling explicit.
- **Python 3, pip, virtualenv, Git, and Uvicorn**: Use package, git, pip/venv, template, and systemd tasks. Pin the application revision and Python dependency versions for repeatable deployments.
- **Fail2ban and UFW**: Install and configure through Ansible. Validate the firewall implementation on Fedora, where firewalld is commonly the native firewall and UFW behavior may differ from Ubuntu.
- **Chef encrypted data bags**: Convert the Nginx token to an Ansible Vault variable or external secret lookup. Rotate the token if the fixture key or plaintext has been exposed.

### Security Considerations

- **Hardcoded Redis credential**: `cookbooks/cache/recipes/default.rb` contains `redis_secure_password_123`. Move it to Ansible Vault/external secret storage, rotate it, and ensure Redis is bound only to intended interfaces.
- **Hardcoded PostgreSQL credential**: `fastapi-tutorial` embeds `fastapi_password` in SQL commands and the generated `.env`. Treat it as compromised, rotate it, vault it, and generate the application environment file with restrictive mode such as `0600`.
- **Application service privilege**: The FastAPI systemd unit runs Uvicorn as `root`. Create a dedicated unprivileged application user/group, set ownership of the application tree, and use systemd hardening options where compatible.
- **Encrypted Nginx token**: `data_bags/nginx_secrets/site.json` stores an encrypted token, while `solo.rb` points to a test fixture decryption key. Do not migrate the fixture key; use Vault/secret-manager lookups and restrict `/etc/nginx/secrets/site_token` to root with mode `0600`.
- **TLS certificates and private keys**: The current recipe generates 365-day, 2048-bit self-signed certificates for all three sites and places keys under `/etc/ssl/private`. Keep self-signed certificates only for development; use managed certificates, renewal, correct ownership, and restrictive key permissions in production.
- **Nginx and SSH hardening**: Preserve the configured security headers/settings and SSH disabling of root login and password authentication, but test access via approved keys before applying changes to avoid lockout.
- **Firewall and exposure**: Current rules allow SSH, HTTP, and HTTPS and enable a default deny policy. Document required management source ranges and verify that port 8000 is not externally exposed unless intended.
- **Command idempotence**: The Chef implementation uses shell commands and `|| true` for database creation and `sed` for SSH changes. Replace these with Ansible modules, validation handlers, and explicit changed-state behavior.
- **Secrets in generated files and logs**: Avoid displaying credentials in task output, command arguments, CI logs, or diffs. Use `no_log` selectively for secret operations and scan the repository/history before migration.

### Technical Challenges

- **Platform mismatch in firewall tooling**: The source targets Fedora 42 but configures UFW. Confirm whether UFW is a deliberate requirement or migrate to firewalld while preserving the intended policy.
- **Nginx template behavior and Fedora layout**: The cookbook creates Debian-style sites directories on Fedora and links configurations manually. Validate package include paths, default server removal, SELinux labels, and reload behavior on the Fedora image.
- **Cross-module ordering**: Nginx depends on site data, certificates, static content, and the secret token; FastAPI depends on PostgreSQL and the Git checkout; cache depends on RedisIO-created service accounts. Use role dependencies, handlers, and explicit health checks rather than relying on Chef recipe order.
- **Redis configuration workaround**: The Ruby block deletes several Redis directives after RedisIO writes its config. Determine why the directives are incompatible with the target Redis version and implement a supported configuration instead of translating the file-edit hack directly.
- **Database repeatability**: Current SQL commands suppress errors with `|| true`, which can hide partial failures. Use PostgreSQL modules, explicit privileges, and migration/backup decisions.
- **Unpinned application source and dependencies**: The repository tracks Git `main` and installs the application’s requirements at deployment time. Pin a commit/tag and establish dependency hashes or a controlled package build for reproducibility.
- **Certificate lifecycle**: Self-signed certificate generation is idempotent only by file existence and has no renewal or trust distribution strategy. Define development versus production certificate ownership before role implementation.
- **Repository data model**: Chef data bags enumerate site configuration dynamically. Model the three current sites as structured Ansible variables and decide how future sites are added and validated.
- **Testing and cutover**: Reproduce the Vagrant/libvirt environment with Ansible first, then compare rendered Nginx configuration, open ports, service states, TLS behavior, Redis/PostgreSQL connectivity, and application health before retiring Chef.

### Migration Order

1. **Foundation and test harness**: Build the Ansible inventory for Fedora 42/libvirt, establish Vault/secret-manager conventions, and document required SSH access and variable schemas.
2. **cache**: Migrate Memcached and Redis service installation, authentication, directories, logging, and health checks. This is relatively isolated but must resolve the Redis workaround and secret rotation.
3. **fastapi-tutorial database and application**: Provision PostgreSQL, create the database/user securely, deploy a pinned application revision and virtual environment, and replace the root-running service with a dedicated account.
4. **nginx-multisite base and security**: Install Nginx, apply security templates, configure SELinux contexts, firewall policy, Fail2ban, sysctl, and SSH hardening with a tested rollback path.
5. **nginx sites and TLS**: Convert the three data bag entries, static content, virtual-host templates, secret token, and certificate workflow. Validate all three names and HTTP/HTTPS behavior.
6. **Integration, parallel run, and cutover**: Run Chef and Ansible-derived test environments in parallel, compare service/configuration outcomes, perform security review, and migrate operational ownership/documentation.

### Assumptions

- The supplied tree is complete for the relevant Chef implementation; no external roles, CI pipelines, production inventories, backups, DNS automation, or certificate authority configuration were provided.
- The primary target is Fedora 42 under Vagrant/libvirt, despite cookbook metadata listing Ubuntu and CentOS support.
- The three `nginx_sites` data bag entries are the complete intended site inventory.
- The static HTML files are representative deployment content and not a substitute for a separate application/content delivery process.
- The GitHub FastAPI repository is reachable from target hosts and its `requirements.txt` remains compatible with the selected Python version; this must be verified before cutover.
- `main` is not an acceptable production pin without explicit approval; a commit or release tag will be selected during migration.
- The Chef encrypted data bag token is still required by the Nginx deployment, but its business purpose and rotation procedure are not documented.
- The encrypted data bag secret under `test/fixtures` is test material and must not be promoted to production or committed to Ansible Vault.
- The current passwords are examples or test credentials, but they are visible in source and must be treated as exposed until rotated.
- Self-signed certificates are intended for development only; production TLS requirements, DNS ownership, certificate issuer, and renewal mechanism are not specified.
- UFW is intentionally required on Fedora, or the security team will approve an equivalent firewalld policy.
- No cloud provider, external secret manager, monitoring, backup, database replication, or high-availability requirement is specified.
- The migration estimate assumes one small platform team can test the Vagrant environment and obtain application/security owner decisions; production approvals and unknown operational requirements may extend the schedule.
- Team coordination should assign separate owners for Ansible project/inventory design, service roles, application/database migration, security/secrets, and validation. Require peer review for all firewall, SSH, TLS, and secret-handling changes, and capture a rollback procedure before production cutover.
