# MIGRATION FROM CHEF TO ANSIBLE

This repository is a small Chef Solo/local-mode environment with three local cookbooks, a Vagrant/libvirt Fedora test VM, Chef data bags, and external Supermarket cookbook dependencies. The target migration is moderate in implementation risk rather than breadth: the cookbook count is low, but the deployment combines Nginx virtual hosts and certificates, host security hardening, Redis/Memcached, PostgreSQL, and a FastAPI service. A realistic first implementation is approximately 2–4 weeks for one experienced Ansible engineer, including role development, secret redesign, Fedora validation, and parity testing; production hardening and operational handover may add 1–2 weeks.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **nginx-multisite**:
    - Description: Nginx reverse-proxy/web hosting configuration for three data-driven sites, with per-site document roots, site configuration, HTTPS, and host security controls.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef
    - Key Features: Nginx service management; `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local` virtual hosts; generated site content; self-signed RSA certificates; Fail2Ban; UFW rules; sysctl hardening; disabling SSH root login and password authentication; encrypted data-bag token written to `/etc/nginx/secrets/site_token`.
    - Ansible shape: A role with package/service tasks, Jinja2 templates, handlers, site data variables, certificate tasks, firewall/SSH hardening, and controlled deployment of static files.

- **cache**:
    - Description: Installs and configures Memcached and Redis caching services, including a Redis server on port 6379 with authentication and a Redis log directory.
    - Path: `cookbooks/cache`
    - Technology: Chef
    - Key Features: Includes external `memcached` and `redisio` cookbooks; Redis password configuration; `/run/redis` PID directory; SELinux-related compatibility; Redis enablement; post-generation configuration cleanup implemented through a Ruby block.
    - Ansible shape: A cache role using distribution packages or explicit service configuration, `ansible.posix.seboolean`/SELinux handling where required, service handlers, and a vault-protected Redis password. Replace the non-idempotent configuration-edit workaround with a managed template or validated configuration fragment.

- **fastapi-tutorial**:
    - Description: Installs a Python/PostgreSQL runtime, checks out the FastAPI tutorial application, creates a virtual environment, initializes PostgreSQL, creates an application database/user, and runs Uvicorn as a systemd service.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef
    - Key Features: Fedora/RHEL versus non-Fedora package branches; repository `https://github.com/dibanez/fastapi_tutorial.git` at `main`; `/opt/fastapi-tutorial`; Python virtual environment and requirements installation; PostgreSQL initialization; `fastapi` database/user; port 8000; systemd service running as root.
    - Ansible shape: An application role plus PostgreSQL tasks (or separate database role), with `ansible.builtin.git`, package modules, `community.postgresql`, `ansible.builtin.pip`, a systemd unit template, and explicit application secrets.

### Infrastructure Files

- `Berksfile`: Declares the Chef Supermarket source, local cookbooks, and external `nginx ~> 12.0`, `memcached ~> 6.0`, and `redisio ~> 7.2.4` dependencies. Replace cookbook resolution with `requirements.yml` collections/roles and pinned package/application versions.
- `Policyfile.rb`: Defines the `chef-examples` policy and local cookbook run list. Use it as the source for the initial Ansible playbook ordering, not as a runtime dependency mechanism.
- `Policyfile.lock.json`: Locks local cookbook versions at 1.0.0 and resolves `memcached 6.1.0`, `redisio 8.0.0`, and `selinux 6.2.4`. Preserve these versions as migration reference points and test equivalent Fedora behavior.
- `solo.rb`: Defines Chef Solo paths, the data-bag location, and the encrypted data-bag secret path. Replace with Ansible inventory, `group_vars`, `host_vars`, and Vault configuration; do not carry the secret path into the target repository.
- `solo.json`: Chef run list and security/Nginx attributes. Convert to playbook variables and role defaults, with sensitive values in Ansible Vault.
- `data_bags/nginx_sites/*.json`: Site inventory and document roots for the three virtual hosts. Convert to structured variables, preserving per-site SSL and document-root fields.
- `data_bags/nginx_secrets/site.json`: Encrypted Chef data bag containing the Nginx site token. Decrypt only as part of controlled migration and reissue/rotate the token into Ansible Vault or an external secret manager.
- `test/fixtures/encrypted_data_bag_secret`: Chef data-bag key fixture. Treat as compromised test material if it has ever been used outside isolated testing; do not migrate it as an Ansible secret.
- `cookbooks/nginx-multisite/templates/`: Nginx, security, virtual-host, Fail2Ban, and sysctl templates. Port to Jinja2 after reviewing directives for Fedora 42 and current Nginx syntax.
- `cookbooks/nginx-multisite/files/default/`: Static `index.html` content for the three sites. Move to role `files/` or, preferably, a separately managed application/content artifact.
- `Vagrantfile`: Fedora 42 base box, libvirt provider, 2 GiB RAM/2 CPUs, private IP `192.168.121.10`, HTTP/HTTPS forwarded ports, and rsync of the repository. Adapt provisioning to `ansible_local` or host-run Ansible while retaining the VM as the first acceptance target.
- `vagrant-provision.sh`: Installs Chef 18.8.54 and Berkshelf, vendors dependencies, and runs Chef locally. Replace with Ansible installation/invocation and an idempotent test bootstrap.
- `x2a-rules/1b3acd54-fb48-4864-8ad7-76f46bf48cf0.md`: Repository migration-rule documentation; review separately if it contains organizational conversion constraints before implementation.

### Target Details

- **Operating System**: Fedora 42 is explicitly used by the Vagrant box. The cookbooks also claim Ubuntu >=18.04 and CentOS >=7 support, but the actual tested path is Fedora/RHEL-family. Target Fedora 42 first; decide separately whether RHEL 9 compatibility is a formal requirement. Package names and service names must be validated per supported family.
- **Virtual Machine Technology**: Vagrant with the libvirt provider; 2 CPUs and 2048 MB memory. No production hypervisor is specified.
- **Cloud Platform**: Not specified. No AWS, Azure, or GCP integration is present.

## Migration Approach

### Key Dependencies to Address

- **Nginx (`~> 12.0` in Berksfile)**: The local cookbook installs the OS `nginx` package and does not visibly invoke the external cookbook. Implement with `ansible.builtin.package`, a managed Nginx configuration, and service handlers; confirm whether the external cookbook supplied any expected defaults before removal.
- **Memcached 6.1.0**: Replace the Chef cookbook with OS package/service management or a vetted Ansible role. Define listen address, memory, and firewall exposure explicitly rather than inheriting defaults.
- **Redisio 8.0.0**: Replace with a supported Ansible role or explicit Fedora Redis tasks. Preserve port and service behavior, but manage the complete config declaratively and test SELinux labels, `/run/redis`, persistence, and authentication.
- **Selinux 6.2.4**: Translate any required behavior into Fedora SELinux policy/package/file-context tasks. Do not assume the Chef cookbook's policy is equivalent to Ansible defaults.
- **PostgreSQL**: Use `community.postgresql` and `ansible.posix`/systemd tasks. Replace shell commands with idempotent database/user/database-privilege modules and decide authentication/`pg_hba.conf` policy.
- **Python, pip, Git, Uvicorn**: Use distribution packages, `ansible.builtin.git`, `ansible.builtin.pip` in the virtual environment, and a templated systemd unit. Pin the Git revision and Python dependencies for reproducible deployments; `main` is currently mutable.
- **OpenSSL/CA certificates**: Use Ansible crypto modules or `openssl` commands only where necessary. Development self-signed certificates should be clearly separated from production certificate issuance/storage.
- **Fail2Ban, UFW, SSH, sysctl**: Use package/service modules, templates, `community.general.ufw` where appropriate, `ansible.posix.sysctl`, and `ansible.builtin.lineinfile`/drop-in files. Validate that UFW is appropriate on Fedora and that firewalld is not the actual platform standard.

### Security Considerations

- **Hardcoded Redis credential**: `redis_secure_password_123` is embedded in `cookbooks/cache/recipes/default.rb`. Treat it as exposed, rotate it, store the replacement in Ansible Vault or an external secret manager, and avoid rendering it into world-readable files or logs.
- **Hardcoded PostgreSQL credentials**: The FastAPI cookbook embeds `fastapi_password` in SQL commands and the application `.env`, which is mode `0644`. Rotate the credential, use Vault, set restrictive ownership/mode, and use idempotent PostgreSQL modules.
- **Database URL exposure**: The `.env` contains a plaintext credential. Define a secret-backed environment file with mode `0600`, or use a systemd credential/secret-manager integration.
- **Chef encrypted data bag**: `data_bags/nginx_secrets/site.json` contains an encrypted token, while `solo.rb` references a repository fixture key. Migrate the logical secret only after validating its purpose; rotate it and use Ansible Vault/external secret storage. Never commit the fixture key or decrypted token.
- **TLS certificates and keys**: Certificates and private keys are generated under `/etc/ssl`; private keys are group-readable by `ssl-cert` with mode 0710 on the directory and 0640 on files. Preserve least privilege, validate Nginx access, and replace self-signed certificates with an approved CA/ACME process for production.
- **Network hardening**: The current policy denies inbound traffic by default and allows SSH/HTTP/HTTPS. Confirm SSH administration access before applying firewall changes and coordinate a rollback path to avoid lockout.
- **SSH hardening**: Root login and password authentication are disabled through `sed`. Implement validated SSH drop-ins and test key-based access before enforcement.
- **Application privilege**: FastAPI currently runs as `root`. Create a dedicated non-root service account, restrict filesystem permissions, and explicitly document any required bind capability or reverse-proxy arrangement.
- **TLS/site token**: The Nginx token is written with `0600`; retain this protection and ensure Ansible task output is suppressed with `no_log` for secret-bearing operations.

### Technical Challenges

- **Chef convergence versus Ansible idempotence**: Ruby blocks and shell commands edit generated Redis and SSH configuration. Replace them with complete templates or declarative modules and add repeated-run tests.
- **Fedora-specific behavior**: The repository mixes Fedora workarounds with Ubuntu/CentOS support claims. Validate package names, Nginx layout, systemd names, SELinux contexts, firewall implementation, PostgreSQL initialization, and Redis paths on Fedora 42 before expanding compatibility.
- **Data-driven site migration**: Chef enumerates data bags dynamically. Model the three known sites as an explicit list/map in inventory or group variables, and decide how future sites will be onboarded without code changes.
- **Certificate lifecycle**: Certificates are development-only self-signed artifacts. Define issuance, renewal, private-key distribution, and hostname/DNS ownership before production migration.
- **Ordering and service readiness**: PostgreSQL must be initialized before database creation; Redis must have its service account before directories are created; systemd must reload after unit changes; Nginx must reload after certificates/sites. Use handlers, dependencies, and readiness checks.
- **External application drift**: The FastAPI repository tracks `main` and installs its current requirements. Pin commits and dependency hashes, define upgrade ownership, and verify the application exposes `app.main:app` and port 8000.
- **Different target execution model**: Chef local mode vendors cookbooks inside the VM. Ansible will require an inventory, SSH/become strategy, collection requirements, and CI/linting. Establish these conventions before parallel role work.
- **Potential service topology gap**: The current configuration installs Nginx, FastAPI, PostgreSQL, Redis, and Memcached on one VM. Confirm whether the target is intentionally single-node or whether Ansible should separate application, database, cache, and edge roles/hosts.

### Migration Order

1. **Foundation and test harness**: Create `ansible.cfg`, inventory, `requirements.yml`, Vault workflow, Fedora 42 Vagrant/Ansible execution, linting, check-mode, and rollback documentation.
2. **nginx-multisite security baseline**: Migrate packages, SSH policy, sysctl, firewall, Fail2Ban, and Nginx service/configuration. Validate remote access before firewall/SSH enforcement.
3. **Nginx sites and content**: Convert the three data-bag records, templates, static files, secret file handling, and certificate process. This provides an externally testable milestone.
4. **cache**: Migrate Memcached and Redis with rotated credentials, SELinux validation, and service health checks. Keep this separate from the web cutover so cache failures are isolated.
5. **fastapi-tutorial**: Migrate PostgreSQL, application checkout, virtualenv, dependencies, database provisioning, non-root systemd service, and environment secrets. Add application smoke tests and dependency pinning.
6. **Integration and cutover**: Run repeated convergence, reboot, certificate, firewall, service-failure, and rollback tests; compare rendered configuration and endpoint behavior with Chef; then remove Chef bootstrap and retire the Chef data-bag key.

### Assumptions

- The three local cookbooks are the complete source modules; no additional cookbook files are hidden beyond the provided tree.
- Chef is the only source configuration technology; no Puppet, Salt, or PowerShell modules were identified.
- Fedora 42/libvirt is the primary validation environment, although cookbook metadata claims Ubuntu and CentOS support.
- The external cookbook versions in the lock file are the intended dependency baseline, but the external cookbooks themselves are not present in the repository and their full behavior has not been audited.
- The commented `ssl_certificate` dependency is not active and no external certificate authority integration is currently configured.
- The checked-in encrypted data-bag fixture is for testing; its key and token must not be treated as production secrets.
- Self-signed certificates are acceptable only for development. Production DNS, certificates, and renewal ownership are not specified.
- The FastAPI Git repository, application requirements, desired release revision, health endpoint, and production process requirements are not fully specified.
- The desired Ansible control node, inventory source, SSH credentials, privilege escalation policy, CI system, secret manager, and production cloud/hypervisor are not specified.
- It is unclear whether Memcached and Redis need external network access, persistence, replication, or high availability; defaults must not be promoted without an architecture decision.
- It is unclear whether UFW is installed/desired on all target hosts or whether Fedora firewalld should be the supported firewall implementation.
- PostgreSQL authentication, backup/restore, migration ownership, and database data retention requirements are not defined.
- The current single-node topology may be a tutorial/demo arrangement; production separation of edge, application, database, and cache hosts requires confirmation.
- The timeline estimate assumes access to a representative test VM, application owners, security review, and the ability to rotate all exposed development credentials.
