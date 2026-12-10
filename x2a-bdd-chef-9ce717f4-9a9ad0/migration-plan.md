# MIGRATION FROM CHEF TO ANSIBLE

This repository is a small Chef Solo/local-mode environment with three first-party cookbooks, external Supermarket cookbook dependencies, Vagrant/libvirt validation, and Chef encrypted data bags. The migration is moderate in risk rather than broad in scope: the inventory is small, but the nginx cookbook combines firewall hardening, SSH changes, self-signed certificate generation, data-driven virtual hosts, and encrypted secret delivery. The FastAPI cookbook also contains database credentials and an application service definition that should be redesigned rather than translated literally. A focused implementation can be completed in approximately 2–4 weeks, including Ansible implementation, secret migration, Fedora validation, and parallel run testing; production hardening and operational handover may add 1–2 weeks.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **nginx-multisite**:
    - Description: Installs and runs nginx for three data-driven virtual hosts (`ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`), creates document roots and static index pages, configures nginx/security templates, generates development self-signed certificates, and applies host security controls.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef
    - Key Features: nginx service management, site-enabled/site-available links, SSL certificate and private-key paths, Fail2ban, UFW default-deny rules, sysctl hardening, root-login and SSH password-authentication disablement, encrypted nginx site token.
    - Migration complexity: High relative to the repository because multiple recipes, templates, data bags, service notifications, and security side effects must be coordinated.

- **cache**:
    - Description: Configures Redis on port 6379 with authentication and enables Memcached and Redis services through external Chef cookbooks. It also creates the Redis log directory and removes selected generated replication configuration lines as a compatibility workaround.
    - Path: `cookbooks/cache`
    - Technology: Chef
    - Key Features: Memcached dependency, RedisIO dependency, Redis password, `/run/redis` PID directory, log directory, post-generation configuration cleanup, service enablement.
    - Migration complexity: Moderate; Ansible can manage packages, configuration, and services directly, but the RedisIO behavior and the Ruby file-edit workaround require explicit replacement and idempotence testing.

- **fastapi-tutorial**:
    - Description: Installs Python and PostgreSQL prerequisites, clones the FastAPI tutorial repository, creates a Python virtual environment, installs its requirements, initializes PostgreSQL where required, creates a database/user, writes an application `.env` file, and runs Uvicorn under systemd on port 8000.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef
    - Key Features: Fedora/RHEL versus non-Fedora package branching, Git revision `main`, PostgreSQL initialization and service management, database provisioning, virtualenv, systemd unit, restart behavior.
    - Migration complexity: Moderate to high because database state, application dependency reproducibility, credentials, and service ownership need remediation during migration.

### Infrastructure Files

- `Berksfile`: Defines local cookbook sources and external Supermarket dependencies: nginx `~> 12.0`, memcached `~> 6.0`, and redisio `~> 7.2.4`.
- `Policyfile.rb`: Defines the `chef-examples` policy and run list for all three local cookbooks.
- `Policyfile.lock.json`: Locks local cookbook versions and external versions, including memcached 6.1.0, redisio 8.0.0, and selinux 6.2.4. Preserve this as migration input, not as an Ansible runtime dependency.
- `solo.rb`: Configures Chef Solo paths, data bags, encrypted data-bag secret location, and logging. Its secret path must not be carried into the target repository as a plaintext operational dependency.
- `solo.json`: Supplies the run list and nginx/security attributes, including SSL directories and SSH/UFW/Fail2ban settings.
- `data_bags/nginx_sites/*.json`: Defines the three virtual hosts, document roots, and SSL enablement. Convert to validated Ansible variables, preferably group/host or role defaults/vars rather than arbitrary data-bag iteration.
- `data_bags/nginx_secrets/site.json`: Chef encrypted data bag containing the nginx site token. Decrypt/re-key it into Ansible Vault or an enterprise secret manager; do not copy the encrypted blob and Chef key blindly.
- `test/fixtures/encrypted_data_bag_secret`: Chef encrypted-data-bag key fixture. Treat as sensitive test material, rotate any associated token, and exclude it from the Ansible deployment artifact.
- `Vagrantfile`: Fedora 42 base box, hostname `chef-nginx`, private IP `192.168.121.10`, ports 80/443 forwarded to 8080/8443, 2 GB RAM/2 CPUs, and libvirt provider. It is the principal local validation harness.
- `vagrant-provision.sh`: Installs Chef 18.8.54 and Berkshelf, vendors dependencies, and runs Chef local mode. Replace with Ansible installation/invocation or a documented control-node workflow.
- `x2a-rules/8c13bfd3-9aae-4106-b9d8-3f92f1866747.md`: Repository-specific migration rule/documentation input; review and incorporate its constraints into implementation governance.

### Target Details

- **Operating System**: Fedora 42 is explicitly used by the Vagrant box. The cookbooks also declare Ubuntu >=18.04 and CentOS >=7 support, but their actual branching and comments emphasize Fedora/RHEL behavior. The first Ansible target should therefore be Fedora 42, with a deliberate follow-up decision for RHEL 9 compatibility rather than assuming package/service names are identical.
- **Virtual Machine Technology**: Vagrant with the libvirt provider; 2 vCPUs and 2 GB memory. The synced repository is mounted at `/chef-repo` and should be replaced by an Ansible test/control arrangement.
- **Cloud Platform**: Not specified. No AWS, Azure, or GCP configuration is present.

## Migration Approach

Create an Ansible project with separate roles or clearly separated playbook sections for `nginx_multisite`, `cache`, `fastapi_tutorial`, and host security. Use Fedora-specific variables for package names, service names, firewall implementation, SELinux labels, and nginx paths. Preserve the three-site data model, but validate it with `ansible.builtin.assert` and render nginx configuration from Jinja2 templates. Use handlers for nginx, Fail2ban, sysctl, SSH, PostgreSQL, and application restarts. Run Molecule or equivalent disposable Fedora tests plus Vagrant acceptance tests before removing Chef.

### Key Dependencies to Address

- **nginx cookbook 12.x**: Replace with `ansible.builtin.dnf`, nginx role/tasks, Jinja2 configuration templates, and service handlers. Confirm Fedora 42 package layout and nginx SELinux behavior.
- **memcached 6.1.0**: Replace with native package/service tasks and an explicit Memcached configuration policy; verify listen address and firewall exposure.
- **redisio 8.0.0**: Replace with native Redis package/configuration tasks or a maintained Ansible role. Reproduce authentication, `/run/redis`, logging, service enablement, and intended replication settings without the Ruby post-edit hack.
- **selinux 6.2.4**: Replace with Ansible SELinux modules and policy packages where needed. Label nginx content, certificates, Redis paths, and any nonstandard locations explicitly.
- **PostgreSQL platform packages**: Use Fedora package tasks and `community.postgresql` for users/databases/grants. Replace shell `psql` commands and `|| true` with idempotent database modules.
- **FastAPI Git repository and Python requirements**: Pin a reviewed commit instead of `main`, install with `ansible.builtin.pip` in the virtualenv, and decide whether deployment should use a packaged artifact/container instead of cloning source on every run.
- **Chef encrypted data bags**: Migrate the nginx token to Ansible Vault or an external secret manager with controlled retrieval and rotation.
- **Chef/Vagrant provisioning**: Replace Berkshelf, Chef gems, Chef license handling, and local-mode execution with an Ansible control-node/bootstrap process.

### Security Considerations

- **Hardcoded Redis credential**: `cookbooks/cache/recipes/default.rb` contains `redis_secure_password_123`. Remove it from source history where policy requires, rotate it, and store the replacement in Vault or an external secret manager.
- **Hardcoded PostgreSQL credential**: The FastAPI recipe creates user `fastapi` with password `fastapi_password` and writes it into `.env` and `DATABASE_URL`. Rotate it, use Vault-backed variables, set restrictive file permissions, and avoid running the application as root.
- **Encrypted nginx token**: `data_bags/nginx_secrets/site.json` contains an AES-256-CBC Chef encrypted token, with the key referenced by `solo.rb` and present under `test/fixtures`. Re-encrypt or replace it in the target secret system, rotate the token if the fixture/key has been exposed, and ensure Ansible logs never display it.
- **TLS certificates**: The cookbook creates 365-day, 2048-bit self-signed certificates for all three sites. Keep this only for development; use a managed CA/certificate process for any non-development environment, protect private keys, and define renewal/expiry monitoring.
- **Firewall and SSH hardening**: UFW is enabled with default deny and ports 22/80/443 allowed; root login and password authentication are disabled. Implement with Fedora-compatible `firewalld` or explicitly install/use UFW only if required. Validate administrative key access before applying SSH changes to avoid lockout.
- **File permissions and exposure**: Preserve 0700 for nginx secrets, 0600 for the site token, restricted private-key access, and tighter permissions for application `.env`. Review the current 0644 systemd unit and root-owned application deployment.
- **Privilege reduction**: The FastAPI systemd unit runs as root. Create a dedicated service account, restrict filesystem access, and set systemd hardening options while maintaining required bind/listen behavior.
- **Supply chain**: Pin the FastAPI revision and Python dependencies, validate cookbook lock inputs, and use trusted package repositories. Do not make external Supermarket artifacts an implicit Ansible dependency.

### Technical Challenges

- **Chef data bags to Ansible data model**: The nginx recipes enumerate data bags dynamically and derive static file names from hostnames. Define a typed list/map of sites, preserve the three known sites, and add validation for document roots, hostnames, and certificate paths.
- **Fedora versus Ubuntu behavior**: The source supports multiple families but uses Fedora 42 in practice, while security tasks assume UFW and Debian-style nginx directories. Test package names, firewalld/UFW choice, nginx layout, SELinux contexts, and PostgreSQL service names on the chosen target.
- **Redis compatibility workaround**: The Chef Ruby block deletes selected Redis directives after RedisIO generates configuration. Determine why those directives are removed, identify the target Redis version's supported settings, and express the desired configuration declaratively.
- **Ordering and handlers**: Current recipes depend on package/service creation before configuration, certificate creation before nginx reload, and PostgreSQL before database commands. Model this with task ordering, notifications, and readiness checks rather than shell sequencing.
- **Non-idempotent database commands**: `CREATE USER` and `CREATE DATABASE` are wrapped in `|| true`, masking failures. Use database modules and explicit ownership/grants, then test repeated convergence.
- **Application reproducibility**: Cloning `main` and installing an unpinned requirements file can produce different deployments. Establish artifact/commit/version policy before migration acceptance.
- **Test harness replacement**: Vagrant currently provisions Chef and validates self-signed HTTPS through forwarded ports. Build equivalent Ansible provision and smoke tests, including hostname resolution and certificate expectations.
- **Potential source behavior gap**: `solo.json` includes nginx/security attributes while the recipes reference them directly; confirm attribute precedence and intended behavior during migration, especially if the current Chef run is not fully convergent.

### Migration Order

1. **Foundation and test harness**: Establish the Ansible project, Fedora 42 inventory, Vault/secret workflow, linting, Molecule or Vagrant tests, and common OS/service variables.
2. **cache**: Migrate Memcached and Redis package/service/configuration with rotated credentials. This isolates service and SELinux work before the web tier.
3. **fastapi-tutorial**: Migrate PostgreSQL, application checkout/virtualenv, database provisioning, and a non-root systemd service. Pin source and dependencies as part of this phase.
4. **nginx-multisite security baseline**: Implement firewall, SSH, sysctl, Fail2ban, SELinux, and key/certificate handling with an explicit rollback procedure.
5. **nginx-multisite sites and TLS**: Render the three virtual hosts, static content, links/layout, handlers, and HTTPS smoke tests; then run the full integrated stack.
6. **Cutover and decommissioning**: Run Chef and Ansible in controlled comparison, verify service state/configuration/secrets, switch ownership to Ansible, and retire Chef/Berkshelf/Vagrant Chef provisioning.

### Assumptions

- The three directories under `cookbooks/` are the complete first-party Chef cookbook inventory; no Puppet, Salt, PowerShell, or BladeLogic modules are present.
- The intended first target is the Fedora 42 Vagrant/libvirt environment, although metadata advertises Ubuntu and CentOS support.
- `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local` are development/test sites, and their self-signed certificates are not acceptable for production.
- The Chef encrypted-data-bag key fixture and visible hardcoded credentials may have been accessible to repository users; rotation is assumed necessary unless security owners prove otherwise.
- The nginx site token is required by a downstream consumer, but its format, rotation process, and runtime use are not documented in the reviewed files.
- The external cookbook lock is an inventory of historical behavior, not a requirement to reproduce exact Chef internals in Ansible.
- The FastAPI repository is trusted and its `requirements.txt` is authoritative, but the reviewed repository does not pin a commit or provide an application release process.
- No cloud load balancer, DNS automation, external certificate authority, production PostgreSQL topology, backup policy, monitoring, or logging integration is specified.
- The migration team must confirm whether UFW or Fedora `firewalld` is the supported firewall standard and whether SSH changes are managed centrally elsewhere.
- The current Vagrant forwarded ports and private IP are test values; production inventory, domains, certificates, secret backend, and deployment topology remain to be supplied.
- Team coordination should assign separate owners for platform/security, cache services, application/database, and nginx/TLS; require peer review for Vault and SSH/firewall changes; and use a shared acceptance checklist covering idempotence, service health, TLS, database connectivity, secret permissions, rollback, and repeated convergence.
