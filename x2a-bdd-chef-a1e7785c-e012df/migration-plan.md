# MIGRATION FROM CHEF TO ANSIBLE

This repository is a small Chef Solo/local-mode environment with three local cookbooks, supporting data bags, and a Vagrant/libvirt test VM. The migration scope is moderate rather than large: the cookbook count is low, but the implementation combines web serving, host hardening, TLS generation, Redis/Memcached, PostgreSQL, and application deployment. A realistic initial migration is approximately 2–4 weeks for one engineer familiar with Ansible, including validation and security remediation; production hardening, certificate integration, and application ownership decisions may extend that schedule.

The target should be an Ansible project with separate roles for `nginx-multisite`, `cache`, and `fastapi-tutorial`, shared variables encrypted with Ansible Vault, and an environment inventory that replaces the current Chef Solo/Vagrant assumptions.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **nginx-multisite**:
    - Description: Nginx installation and multi-site configuration for the `test.cluster.local`, `ci.cluster.local`, and `status.cluster.local` development sites, including static content, SSL configuration, and host security controls.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef
    - Key Features: Nginx service management, generated per-site virtual hosts, `sites-available`/`sites-enabled` links, self-signed RSA certificates, Fail2ban, UFW default-deny rules, SSH hardening, sysctl settings, and an encrypted data-bag token written under `/etc/nginx/secrets`.
    - Migration shape: An Ansible role using `package`, `template`, `copy`, `file`, `service`, ` ufw`/firewall tasks as appropriate, `community.general` modules where needed, handlers for Nginx/Fail2ban/sshd, and a loop over site variables rather than Chef data-bag enumeration.

- **cache**:
    - Description: Installs and configures Memcached and Redis, including a Redis listener on port 6379, authentication, runtime directory handling, logging, and service enablement.
    - Path: `cookbooks/cache`
    - Technology: Chef
    - Key Features: External `memcached` and `redisio` cookbook use, Redis password configuration, `/run/redis` PID directory selection, Redis log directory creation, and a post-generation configuration rewrite to remove replication-related directives.
    - Migration shape: An Ansible role using distribution-aware package/service names, `ansible.builtin.template` for Redis configuration, explicit ownership and permissions, and an idempotent configuration model that eliminates the current Ruby `gsub` workaround.

- **fastapi-tutorial**:
    - Description: Installs PostgreSQL and Python tooling, checks out the FastAPI tutorial application, creates a virtual environment, installs requirements, creates a PostgreSQL database/user, and runs Uvicorn through systemd.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef
    - Key Features: Fedora/RHEL versus non-RHEL package branching, PostgreSQL initialization, Git checkout of `https://github.com/dibanez/fastapi_tutorial.git` at `main`, Python virtualenv, database bootstrap, generated `.env`, and a root-owned `fastapi-tutorial.service` listening on port 8000.
    - Migration shape: An Ansible role or application deployment role using `dnf`/`apt`, `community.postgresql.postgresql_db` and `postgresql_user`, `ansible.builtin.git`, `pip`, `template`, and `systemd` handlers. Pin the application revision and dependency set before production use.

**CRITICAL PATH VERIFICATION:**
Only the three cookbook paths above were found in the supplied repository tree. No Puppet modules, Salt states, or PowerShell modules were identified. The entrypoints reviewed were `recipes/default.rb` for each cookbook, with the central Nginx recipes and Chef metadata also reviewed.

### Infrastructure Files

- `Berksfile`: Chef Supermarket/local cookbook dependency declarations. It lists local cookbooks plus external `nginx`, `memcached`, and `redisio`; the commented `ssl_certificate` line is not an active dependency. Replace this resolution mechanism with Ansible collection requirements and role requirements, or remove it after migration.
- `Policyfile.rb`: Defines the Chef policy name and the three local cookbook run-list entries. Its run list is the authoritative migration scope, but it does not explicitly list the external dependencies resolved through cookbook metadata.
- `Policyfile.lock.json`: Locks local cookbook versions and external `memcached` 6.1.0, `redisio` 8.0.0, and `selinux` 6.2.4. Preserve this as a migration reference and validate equivalent package/module behavior rather than attempting a one-to-one cookbook port.
- `solo.rb`: Chef Solo configuration, including cookbook/data-bag paths and the encrypted data-bag secret path. Replace with Ansible inventory, `group_vars`, `host_vars`, and Vault configuration.
- `solo.json`: Chef run list and security/Nginx attributes. Convert these to role defaults and environment-specific variables; do not place passwords in plain YAML.
- `Vagrantfile`: Fedora 42 base box, hostname `chef-nginx`, private IP `192.168.121.10`, HTTP/HTTPS port forwarding, 2 GB RAM, 2 CPUs, and libvirt provider. This is the clearest target test environment specification and can be retained with an Ansible provisioner.
- `vagrant-provision.sh`: Installs Chef 18.8.54/Berkshelf and executes local mode. Replace with Ansible installation or an Ansible-capable control host/provisioning step; retain only the OS/bootstrap responsibilities.
- `data_bags/nginx_sites/*.json`: Per-site input data for the three cluster-local names, document roots, and SSL flags. Convert to structured, non-secret `group_vars` or a vaulted site variable file after reviewing the exact values.
- `data_bags/nginx_secrets/site.json`: Chef encrypted data-bag item containing the Nginx site token. The corresponding decryption key is referenced by `test/fixtures/encrypted_data_bag_secret`; rotate the token and migrate it to Ansible Vault or an external secret manager rather than copying ciphertext/key material into the new project.
- `cookbooks/nginx-multisite/templates/` and `files/`: Nginx, security, site, Fail2ban, and sysctl templates plus static HTML fixtures. Port templates to Jinja2 carefully, preserving only required directives and validating with `nginx -t`.
- `test/fixtures/encrypted_data_bag_secret`: Secret material used to decrypt the Chef data bag. Treat as compromised if it has been committed or shared; rotate all dependent credentials.
- `x2a-rules/11286917-e95a-40cf-a7e8-8f536e159012.md`: Repository rule/documentation input. Review during project kickoff to determine whether it imposes operational or migration requirements; it was not needed to identify the cookbook inventory.

### Target Details

- **Operating System**: Fedora 42 is the explicit Vagrant target (`jtarpley/fedora42_base`), using `dnf`, Fedora package behavior, `/run/redis`, and Fedora Nginx conventions. The cookbooks also claim Ubuntu >=18.04 and CentOS >=7 support, but that compatibility is not proven by the reviewed implementation. Make Fedora 42 the first acceptance target and explicitly decide whether RHEL 9-compatible support is required.
- **Virtual Machine Technology**: libvirt via Vagrant, with 2 vCPUs and 2048 MB RAM. The private test address is `192.168.121.10`; ports 80/443 are forwarded to host ports 8080/8443.
- **Cloud Platform**: Not specified. No AWS, Azure, or GCP integration was identified.

## Migration Approach

1. **Baseline and ownership**: Capture current package versions, rendered Nginx configs, firewall rules, service states, site roots, Redis behavior, and application health from the Vagrant VM. Assign owners for platform hardening, web infrastructure, caching, and the FastAPI application.
2. **Create Ansible structure**: Add an inventory for the Vagrant host, roles matching the three cookbooks, `requirements.yml` only for collections actually needed, Molecule or equivalent role tests, and Vault-backed environment variables.
3. **Migrate data model**: Convert Nginx site data into a typed list of site records. Separate public site configuration from secrets and certificate private keys. Define explicit defaults for Fedora and any supported RHEL/Ubuntu variants.
4. **Implement foundational services**: Migrate package repositories/packages, PostgreSQL, Redis, and Memcached with handlers and idempotent configuration. Use service-native configuration instead of shell text surgery wherever possible.
5. **Implement application and web layers**: Deploy the FastAPI application and systemd unit, then Nginx sites/static fixtures and certificate handling. Decide whether Nginx should proxy to port 8000; the reviewed Chef code creates the FastAPI listener but does not establish that integration.
6. **Migrate security controls**: Implement firewall policy, SSH settings, sysctl, Fail2ban, file permissions, and secret handling with explicit verification. Ensure the firewall module is appropriate for Fedora rather than assuming UFW is the preferred production control.
7. **Validate and cut over**: Run syntax/lint checks, idempotence tests, service checks, TLS checks, database connectivity tests, and negative security tests. Compare rendered behavior to the Chef baseline, then retire Chef only after rollback artifacts and operational documentation are ready.

### Key Dependencies to Address

- **Chef 18.8.54 and Berkshelf**: Remove from the runtime path. Replace cookbook resolution with Ansible collections and standard package modules.
- **`memcached` cookbook 6.1.0**: Replace with Fedora package/service tasks and a minimal explicit Memcached configuration; validate bind address and exposure.
- **`redisio` cookbook 8.0.0**: Replace with an Ansible Redis role or controlled templates/tasks. Preserve authentication, port, `/run/redis`, logging, SELinux labeling, and service enablement.
- **`selinux` cookbook 6.2.4**: Assess the policy behavior supplied transitively by `redisio`; use Fedora SELinux packages, `semanage`/`restorecon`, and Ansible SELinux modules as required rather than disabling SELinux.
- **Nginx package and configuration**: The active Policyfile lock does not lock the `nginx` cookbook named in Berksfile; the local cookbook installs the OS package directly. Pin/approve the Fedora package stream and validate module/config compatibility.
- **PostgreSQL server/client packages and Python dependencies**: Use Fedora package modules and PostgreSQL Ansible modules. Lock the Git revision and Python requirements to avoid deploying moving `main` branch content.
- **OpenSSL/CA certificates**: Replace development self-signed generation with an approved certificate source, such as an internal CA, ACME automation, or pre-provisioned certificates.
- **GitHub repository**: Requires network access and a stable revision. Establish proxy/authentication requirements and availability expectations for provisioning.

### Security Considerations

- **Hardcoded Redis credential**: `redis_secure_password_123` is embedded in `cookbooks/cache/recipes/default.rb`. Treat it as exposed, rotate it, and store the replacement in Ansible Vault or a secret manager. Avoid putting the password in command-line arguments or world-readable config files.
- **Hardcoded PostgreSQL credentials**: `fastapi` / `fastapi_password` and the same password in the generated `DATABASE_URL` are embedded in the recipe and `.env` content. Rotate them, create the user with a vaulted password, set restrictive `.env` permissions, and prefer systemd credentials or a secret provider.
- **Chef encrypted data bag**: `data_bags/nginx_secrets/site.json` contains an encrypted token, while `solo.rb` points to a local decryption secret. Migrate the plaintext secret value only through a controlled secret process, rotate it, and remove/secure repository copies and CI artifacts.
- **TLS private keys and certificates**: The current role generates self-signed 2048-bit RSA certificates for development under `/etc/ssl/private`, with group `ssl-cert`; they are not suitable for production trust. Use managed certificates, restrictive key permissions, renewal monitoring, and Vault/external secret storage where private keys are deployed.
- **Firewall and SSH hardening**: The cookbook defaults to deny inbound traffic and allows SSH/HTTP/HTTPS, disables root login, and disables password authentication. Reproduce these controls with a tested Fedora-compatible firewall implementation, ensure an administrative key/access path exists before disabling password login, and use atomic SSH configuration validation.
- **Fail2ban and sysctl**: Preserve only reviewed rules and kernel settings from the templates. Test Fail2ban jails to avoid locking out operators and apply sysctl changes through validated files and handlers.
- **Service privilege**: The FastAPI systemd service runs as `root` and the application directory is root-owned. Create a dedicated non-login service account, restrict directory ownership, and explicitly document any required bind privilege or file access.
- **Application exposure**: Uvicorn listens on `0.0.0.0:8000`; confirm whether that port must be firewalled from external networks and whether Nginx is intended to be the only public entry point.
- **Repository and package supply chain**: Replace the mutable `main` Git revision with a commit/tag, review Python requirements, and establish package/repository verification and update procedures.

### Technical Challenges

- **Chef data bags to Ansible variables**: Chef dynamically enumerates data bags. Ansible needs an explicit site list and schema. Build a migration script or manually map the three known site records, then add validation for required fields and SSL state.
- **Fedora versus claimed multi-platform support**: The code has Fedora-specific comments and paths but metadata claims Ubuntu/CentOS. Start with Fedora 42, then create separate OS-family tasks only if cross-platform support is a real requirement.
- **Redis cookbook-generated configuration**: The current post-install Ruby block deletes replication directives generated by `redisio`. Reconstruct the intended final Redis configuration and test persistence, restart behavior, authentication, and SELinux labels rather than porting the hack.
- **Nginx template semantics**: Chef ERB variables and data-bag lookups must become Jinja2 variables. Validate every rendered site, symlink, certificate path, static root, and reload handler with `nginx -t`.
- **TLS lifecycle**: Self-signed certificate creation is intentionally development-oriented and only checks file existence. Production migration needs renewal, replacement, reload, trust distribution, and rollback design.
- **Database idempotence**: The Chef implementation uses `psql` commands with `|| true`, which can hide failures and duplicate-object problems. Use PostgreSQL modules and explicit ownership/privilege state, with migration handling for an existing database.
- **Application reproducibility**: A mutable Git branch and unpinned pip installation can produce different hosts on different days. Introduce immutable application and dependency versions before declaring parity.
- **No visible automated acceptance suite**: Add tests for idempotence, HTTP/HTTPS virtual hosts, certificate validity, Redis/Memcached reachability, PostgreSQL login, FastAPI health, firewall state, and SSH lockout safety.

### Migration Order

1. **Priority 1 – repository foundation and `cache`**: Establish inventory/Vault conventions, then migrate Memcached and Redis. This is bounded in scope and exposes package, service, SELinux, and secret-management patterns early.
2. **Priority 2 – `fastapi-tutorial`**: Migrate PostgreSQL, Python environment, systemd, and application deployment after credentials and version pinning are resolved. Validate database/application behavior independently of Nginx.
3. **Priority 3 – `nginx-multisite` security and sites**: Migrate firewall/SSH/sysctl/Fail2ban first in a safe access-preserving mode, then Nginx, static content, site records, and TLS. This is the highest operational-risk role because a bad firewall or SSH change can remove access and certificate behavior is currently development-only.
4. **Priority 4 – integration and cutover**: Decide and implement any Nginx-to-FastAPI reverse proxy relationship, run full-stack tests, compare with the Chef VM, document rollback, and remove Chef provisioning.

### Assumptions

- The supplied tree is complete and contains exactly three local Chef cookbooks; no additional recipes, templates, or external cookbook source is available locally.
- The Policyfile run list is the intended deployment scope, although the Berksfile and lock information contain dependency declarations that are not all represented as direct run-list entries.
- Fedora 42/libvirt is the primary migration test target because it is explicitly configured in `Vagrantfile`; production OS, topology, and support requirements are not provided.
- The three site data-bag records contain the expected document roots and SSL flags, but their exact values were not inspected in this high-level review and must be confirmed before implementation.
- The FastAPI repository is trusted and its `requirements.txt` is compatible with the target Python version; this must be verified and pinned.
- The application is expected to remain on port 8000, but whether Nginx proxies to it is ambiguous because the reviewed Nginx recipes do not show an upstream configuration.
- Self-signed certificates are for development only; production certificate authority, domain ownership, renewal, and secret distribution are not specified.
- The encrypted data-bag key and the hardcoded Redis/PostgreSQL credentials may have been exposed through repository history; credential rotation is therefore assumed mandatory.
- UFW is currently invoked even though Fedora commonly uses firewalld; the target firewall standard must be chosen with the operations/security team.
- No cloud provider, load balancer, external database, external cache, monitoring, logging, backup, or disaster-recovery configuration is defined in this repository.
- Existing hosts may already contain Chef-managed state. The migration must account for in-place adoption, service restarts, database preservation, and rollback rather than assuming clean machines.
- A team should review the final Ansible roles, Vault policy, OS support matrix, and runbook before production execution; the migration estimate excludes application functional changes and production certificate procurement.
