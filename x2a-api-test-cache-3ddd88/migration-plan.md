# MIGRATION FROM CHEF TO ANSIBLE

The repository is a small Chef Solo/local-mode estate with three local cookbooks and a Vagrant/libvirt Fedora development target. The migration scope is moderate rather than large: the cookbook count is low, but `nginx-multisite` combines web serving, multi-site data-driven configuration, self-signed TLS, firewalling, SSH hardening, fail2ban, and sysctl settings; `cache` manages two stateful services; and `fastapi-tutorial` installs an application runtime and PostgreSQL. A small team should expect approximately 2–4 weeks for implementation, testing, security remediation, and operational handover, assuming the application repository and certificate requirements are available. Production-grade secret and certificate decisions could extend that timeline.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **nginx-multisite**:
  - Description: Installs and configures Nginx for three data-driven SSL-enabled virtual hosts (`ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`), publishes static index pages, and applies host security controls.
  - Path: `cookbooks/nginx-multisite`
  - Technology: Chef
  - Key Features: Nginx package/service management, generated per-site server blocks and symlinks, encrypted data-bag token deployment, self-signed RSA certificates, fail2ban, UFW default-deny rules, SSH hardening, sysctl configuration, and delayed service reloads.

- **cache**:
  - Description: Installs and configures Memcached and Redis, including a Redis listener on port 6379, a Redis password, logging, PID-directory handling, and service enablement.
  - Path: `cookbooks/cache`
  - Technology: Chef
  - Key Features: `memcached` cookbook inclusion, `redisio` cookbook inclusion, Redis authentication, `/run/redis` compatibility adjustment, Redis log directory, and a post-generation configuration cleanup workaround.

- **fastapi-tutorial**:
  - Description: Installs Python and PostgreSQL prerequisites, checks out a FastAPI tutorial application, creates a virtual environment, installs requirements, initializes PostgreSQL where needed, creates the application database/user, and runs Uvicorn through systemd.
  - Path: `cookbooks/fastapi-tutorial`
  - Technology: Chef
  - Key Features: Fedora/RHEL versus non-Fedora package branching, Git-based application deployment, Python virtualenv, PostgreSQL service/database setup, root-owned `.env`, and a `fastapi-tutorial` systemd unit listening on a configured port.

**CRITICAL PATH VERIFICATION:**
The three module paths above were present in the supplied repository tree and their primary `recipes/default.rb` entrypoints were reviewed. No Puppet modules, Salt states, or PowerShell modules were identified.

### Infrastructure Files

- `Berksfile`: Chef dependency source and constraints. It declares local cookbooks plus `nginx ~> 12.0`, `memcached ~> 6.0`, and `redisio ~> 7.2.4`; the commented `ssl_certificate` dependency is not active.
- `Policyfile.rb`: Defines policy `chef-examples`, local cookbook sources, and the run list of all three local cookbooks.
- `Policyfile.lock.json`: Resolved local cookbook versions and external dependencies. It records `memcached 6.1.0`, `redisio 8.0.0`, and `selinux 6.2.4`; this differs from the Berksfile's Redis constraint and should be reconciled before migration.
- `solo.rb`: Chef Solo paths, data-bag location, encrypted data-bag secret path, and logging configuration. The Ansible replacement should not preserve the repository-relative secret-file model.
- `solo.json`: Chef attributes and run list, including Nginx certificate paths and security flags.
- `Vagrantfile`: Fedora 42 base box, hostname `chef-nginx`, private IP `192.168.121.10`, HTTP/HTTPS forwarded ports, 2 GB RAM, 2 CPUs, libvirt provider, and rsync-mounted repository.
- `vagrant-provision.sh`: Installs Chef 18.8.54/Berkshelf and build tooling, vendors dependencies, then runs Chef in local mode. It is a development bootstrap reference, not an Ansible production deployment design.
- `data_bags/nginx_sites/*.json`: Three virtual-host definitions and document roots; all currently set `ssl_enabled: true`.
- `data_bags/nginx_secrets/site.json`: Encrypted site token data bag consumed by Nginx configuration. The associated `test/fixtures/encrypted_data_bag_secret` is a test/development secret reference and must not be treated as a production secret.
- `cookbooks/nginx-multisite/templates/` and `files/default/`: Nginx/security templates and static site content that should become Jinja templates and Ansible-managed files.

### Target Details

- **Operating System**: Fedora 42 is explicit in `Vagrantfile`. Cookbook compatibility also declares Ubuntu >=18.04 and CentOS >=7, while the application recipe has Fedora/RHEL-specific logic. Define and test a supported Ansible target baseline; Fedora 42 should be retained only if it is an intentional target, otherwise standardize on the organization’s supported RHEL-compatible release.
- **Virtual Machine Technology**: Vagrant with the libvirt provider; 2 CPUs, 2048 MB memory, private networking, forwarded ports, and rsync synchronization.
- **Cloud Platform**: Not specified. No AWS, Azure, or GCP integration is present.

## Migration Approach

### Key Dependencies to Address

- **Ansible core and supported collections**: Replace Chef resources with `ansible.builtin` modules (`package`, `service`, `template`, `copy`, `file`, `user`, `git`, `systemd`, `command`/`expect` only where unavoidable). Pin Ansible and collection versions in `requirements.yml` and CI.
- **Nginx**: Replace the external Chef `nginx` dependency and local templates with an Ansible role or maintained internal role. Preserve the three site definitions as structured group/host variables and use handlers for reloads.
- **Memcached 6.1.0**: Replace the Chef `memcached` cookbook with package/service tasks or a vetted role. Confirm the required bind address, memory, and firewall exposure because the reviewed recipe delegates most defaults to the dependency.
- **Redisio 8.0.0**: Replace `redisio`, including its SELinux dependency, with a supported Redis role or explicit package/configuration tasks. Reimplement authentication, `/run/redis`, logging, enablement, and the configuration-cleanup workaround only after determining why the generated directives are removed.
- **SELinux 6.2.4**: The lockfile shows this transitive dependency. On Fedora/RHEL, use Ansible SELinux modules, package policy, labels, and booleans rather than disabling SELinux; validate labels for Nginx, Redis, certificates, and application files.
- **PostgreSQL**: Replace shell-based initialization and SQL commands with PostgreSQL Ansible modules/role and idempotent database/user tasks. Ensure the required Python PostgreSQL driver is installed on the managed host or execution environment.
- **Python/FastAPI dependencies**: Replace `python3 -m venv` and pip shell commands with `ansible.builtin.pip` or a controlled deployment role. Pin the application revision and dependency lock data; the source repository and revision are defined in cookbook attributes not reviewed here and must be captured during implementation.
- **UFW/fail2ban/OpenSSL**: Use platform-appropriate firewall, fail2ban, crypto, and service tasks. UFW may not be the preferred firewall abstraction on Fedora; decide between firewalld/nftables and UFW rather than blindly porting commands.
- **Chef data bags**: Convert site JSON into group variables or host-specific variable files. Convert the encrypted token into Ansible Vault or an external secret manager, with CI/runtime injection of the vault password.

### Security Considerations

- **Hardcoded Redis credential**: `cache/recipes/default.rb` contains `redis_secure_password_123`. Move it immediately to Ansible Vault or an external secret manager, rotate it, and avoid exposing it in task output.
- **Hardcoded PostgreSQL credentials**: `fastapi-tutorial/recipes/default.rb` embeds `fastapi_password` in SQL and the application `.env`, with mode `0644`. Replace with a vaulted credential, use restrictive permissions (for example 0600), and rotate the current value.
- **Encrypted data-bag handling**: The Nginx token is encrypted in `data_bags/nginx_secrets/site.json`, but the configured secret path points to `test/fixtures/encrypted_data_bag_secret`. Establish a production secret source, remove test secrets from deployment inputs, and use `no_log` on secret-consuming tasks.
- **TLS certificates and private keys**: Certificates are generated as self-signed 2048-bit RSA certificates for one year and private keys are placed under `/etc/ssl/private`. Replace development certificates with an approved PKI/ACME process, define renewal, ownership, labels, and reload behavior, and never commit production private keys.
- **Network controls**: The current policy denies by default and permits SSH, HTTP, and HTTPS. Reproduce this explicitly using the selected Fedora firewall technology, restrict SSH source ranges where possible, and validate that Nginx/Redis/PostgreSQL are not unintentionally exposed.
- **SSH hardening**: Root login and password authentication are disabled through direct `sed` edits. Use a managed `sshd_config` fragment, validate syntax before restart, preserve emergency access, and coordinate key-based access before rollout.
- **Service privilege**: The FastAPI systemd unit runs as `root`; create a dedicated nonprivileged service account, restrict the application directory, and assess whether the Nginx token and application files need separate identities.
- **Supply chain**: Chef dependencies are sourced from Supermarket and the FastAPI code is cloned from Git. Pin immutable cookbook/application revisions, verify sources, scan dependencies, and replace unbounded `pip install -r` behavior with locked dependencies.

### Technical Challenges

- **Chef convergence semantics versus Ansible idempotence**: Shell commands with `|| true`, `sed`, `ruby_block`, and generated config cleanup do not map cleanly. Replace them with declarative modules and explicit validation; use `changed_when`/`failed_when` only when justified.
- **Platform mismatch**: The cookbook supports Ubuntu/CentOS but the test VM is Fedora 42. Package names, service names, firewall tooling, Nginx layout, SELinux behavior, and PostgreSQL initialization differ. Build a matrix test for the chosen supported OS set.
- **Data-driven virtual hosts**: The three data bags must become a stable variable schema, including document roots, site names, SSL state, certificate paths, and static content mapping. Test ordering, safe filenames, symlink behavior, and Nginx configuration validation.
- **Certificate lifecycle**: Self-signed generation is suitable for the stated development warning but not production. Select an ownership model for certificates and renewal before converting the TLS role.
- **Stateful service migration**: Redis and PostgreSQL require backup, persistence, permissions, authentication, and service-order planning. Ansible should not overwrite existing data during repeated runs; define upgrade and rollback procedures.
- **Application deployment gaps**: The reviewed entrypoint relies on attributes for repository, revision, application path, and port, while those values are not visible in the reviewed metadata. Confirm them, ensure the application contains `app.main:app`, and define health checks and restart behavior.
- **Chef dependency drift**: Berksfile and lockfile disagree on Redis version, and `nginx` is declared in Berksfile but not represented in the visible policy lock. Produce a final dependency inventory before implementation rather than assuming unused dependencies are required.
- **Testing and orchestration**: The current Vagrant workflow provisions one host and has commented host-file entries. Add Molecule or equivalent converge/verify tests, Nginx syntax checks, TLS checks, service health checks, and a controlled multi-site smoke test.

### Migration Order

1. **Foundation and security baseline**: Define supported OS, Ansible execution environment, inventories, Vault/external secret integration, linting, CI, firewall strategy, service accounts, and rollback procedures.
2. **cache**: Migrate Memcached and Redis with vaulted credentials and SELinux-aware service configuration. Validate persistence, authentication, ports, and data-preservation behavior before application cutover.
3. **fastapi-tutorial**: Migrate PostgreSQL, application checkout, virtualenv/dependencies, non-root systemd service, environment file, and health checks. Validate database migrations and application connectivity to Redis if applicable.
4. **nginx-multisite security baseline**: Port packages, sysctl, SSH hardening, fail2ban, firewall rules, ownership, and certificate directories with safe handlers and recovery testing.
5. **nginx-multisite sites and TLS**: Port the three site variables, static content, Jinja server blocks, certificates, secret token, and Nginx validation. Run parallel validation against Chef-managed and Ansible-managed VMs, then switch traffic.
6. **Decommission Chef**: Freeze Chef changes, archive lockfiles/runbooks, remove Chef bootstrap from the Vagrant path after acceptance, and document Ansible ownership and operational procedures.

### Assumptions

- The source technology is Chef, specifically Chef Solo/local mode, not Chef Infra Server.
- The three local cookbooks are the complete in-repository module inventory; external cookbooks are dependencies, not locally migratable modules.
- The Vagrant Fedora 42 VM is the authoritative development target, but production OS requirements are not specified.
- No cloud platform, inventory source, production topology, monitoring, backup system, DNS automation, or load balancer is represented.
- The application Git repository, revision, path, and service port are defined in `cookbooks/fastapi-tutorial/attributes/default.rb`; those values must be reviewed during implementation because they are required for a faithful migration.
- The actual Nginx template behavior, fail2ban policy, sysctl values, and Redis generated configuration were not exhaustively audited; they require focused verification during role implementation.
- The three site JSON records are the intended complete site set and all currently require SSL.
- Self-signed certificates are development-only, as indicated by the provisioning output; production certificate authority and renewal requirements remain undecided.
- Existing data in Redis/PostgreSQL may need preservation; migration must include backups and a cutover plan rather than treating the hosts as disposable.
- The visible encrypted data-bag fixture is not a production secret and should be rotated or replaced before Ansible deployment.
- A 2–4 week estimate assumes one experienced Ansible engineer, timely access to application owners and secrets infrastructure, and no major production data migration. Add time for compliance approval, PKI integration, HA requirements, or multi-OS support.
- Teams should assign owners for platform/security, stateful databases/caches, application deployment, and Nginx/traffic. Require peer review for Vault changes, firewall/SSH changes, and database credentials; retain Chef and Ansible convergence evidence during the parallel-run period.
