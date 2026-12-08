# MIGRATION FROM CHEF TO ANSIBLE

This repository is a small Chef Solo/local-mode environment with three local cookbooks, three external cookbook dependencies, and a Vagrant/libvirt test host. The migration is moderate in operational risk rather than scale: the cookbook count is low, but the configuration combines an Nginx multi-site edge, host security controls, Redis and Memcached, PostgreSQL, and a FastAPI service. A realistic initial migration is approximately 2–4 weeks for one engineer, or 1–2 weeks with parallel application, platform, and security work, including validation and documentation. Production hardening, secret rotation, and replacement of development-only certificates should be treated as a separate acceptance phase.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **nginx-multisite**:
    - Description: Nginx installation and operation of three SSL-enabled virtual hosts (`ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`), with static site content, generated virtual-host configuration, local certificates, and host security controls.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef
    - Key Features: Nginx service management, `/etc/nginx/sites-available` and `sites-enabled` layout, encrypted data-bag token deployment, self-signed RSA certificates, Fail2ban, UFW, sysctl hardening, disabled root SSH login, and disabled SSH password authentication.
    - Ansible shape: A role with separate task files for packages/Nginx, sites, TLS, and security; Jinja2 templates; handlers for Nginx, Fail2ban, SSH, and sysctl; and data-driven virtual-host variables.

- **cache**:
    - Description: Caching layer that installs Memcached and Redis, configures a Redis server on port 6379, creates its log directory, removes selected generated replication settings, and enables the Redis service.
    - Path: `cookbooks/cache`
    - Technology: Chef
    - Key Features: External Memcached cookbook, external Redis cookbook, Redis authentication, Fedora-compatible PID directory, SELinux-related dependency, and service enablement.
    - Ansible shape: A cache role using `ansible.builtin.package`, distribution-aware service/configuration tasks, a managed Redis configuration template, and an explicit secret variable for the Redis password. Avoid reproducing the imperative post-edit hack unless it is confirmed necessary on the target Redis version.

- **fastapi-tutorial**:
    - Description: Installs Python and PostgreSQL prerequisites, clones the FastAPI tutorial application, creates a Python virtual environment, installs application requirements, initializes PostgreSQL where required, creates the application database/user, writes `.env`, and runs Uvicorn as a systemd service on port 8000.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef
    - Key Features: Fedora/RHEL and Debian-family package branches, Git checkout from `https://github.com/dibanez/fastapi_tutorial.git` at `main`, PostgreSQL initialization, database provisioning, systemd unit management, and application environment configuration.
    - Ansible shape: An application role with OS-specific variables, `ansible.builtin.git`, Python modules/virtualenv tasks, PostgreSQL modules, a systemd template, and handlers for daemon reload/restart. Pin the repository revision and Python dependencies before production use.

**CRITICAL PATH VERIFICATION:**
Only modules whose paths were present in the repository tree and whose primary recipe/metadata files were reviewed are listed above. The repository contains no Puppet manifests, Chef recipes beyond these cookbooks, PowerShell modules, or Salt states.

### Infrastructure Files

- `Berksfile`: Chef dependency source and constraints. It declares the three local cookbooks plus `nginx ~> 12.0`, `memcached ~> 6.0`, and `redisio ~> 7.2.4`; the commented `ssl_certificate` dependency is not active. Replace cookbook resolution with Ansible Galaxy collections/roles or first-party roles, while retaining the version inventory as migration evidence.
- `Policyfile.rb`: Defines policy `chef-examples` and the active run list for the three local cookbooks. Use it to establish the initial Ansible playbook orchestration and role order.
- `Policyfile.lock.json`: Locks local cookbook versions at 1.0.0 and resolves `memcached` 6.1.0, `redisio` 8.0.0, and `selinux` 6.2.4. Preserve these versions as the baseline for behavioral comparison; note that Redisio resolved to 8.0.0 despite the Berksfile constraint shown above, which requires investigation.
- `solo.rb`: Defines Chef cache, cookbook, data-bag, encrypted-data-bag-secret paths, logging, and local-mode execution. Its secret path must become an Ansible Vault/external secret lookup policy, not a checked-in equivalent.
- `solo.json`: Supplies the run list and security/TLS defaults. Convert these values into group/host variables, role defaults, and encrypted variables as appropriate.
- `Vagrantfile`: Defines Fedora 42 base box `jtarpley/fedora42_base`, hostname `chef-nginx`, private IP `192.168.121.10`, HTTP/HTTPS forwarded ports, 2 GiB RAM, 2 CPUs, libvirt provider, and an rsync-mounted repository. It is the principal local acceptance environment and should be adapted to run `ansible-playbook`.
- `vagrant-provision.sh`: Installs build tools and Chef 18.8.54/Berkshelf, vendors dependencies, and runs Chef local mode. Replace the Chef installation and provisioning flow with Ansible installation or an Ansible control host invocation; retain the Fedora package setup only if the target build requires it.
- `data_bags/nginx_sites/*.json`: Three site definitions provide document roots and enable SSL for all sites. Convert to structured `group_vars`/`host_vars` or role data, preferably one list of site objects.
- `data_bags/nginx_secrets/site.json`: Contains an encrypted site token using AES-256-CBC. Migrate the plaintext-after-decryption value through Ansible Vault or an external secret manager, and do not expose it in task output.
- `cookbooks/nginx-multisite/templates/` and `files/`: Nginx, security, Fail2ban, sysctl, and site templates plus static HTML fixtures. Convert ERB to Jinja2 and preserve the three static test pages as managed files or deployment artifacts.
- `test/fixtures/encrypted_data_bag_secret`: Chef key material used to decrypt the data bag. Treat it as sensitive migration input; do not copy it into the Ansible repository or commit it to a new branch.
- `x2a-rules/592fe049-3eac-429e-b68a-9241e300241a.md`: A migration-related rule/documentation artifact; review with the project owner before deciding whether it belongs in the new Ansible repository.

### Target Details

- **Operating System**: Fedora 42 is explicitly specified by the Vagrant box. The cookbooks also claim Ubuntu 18.04+ and CentOS 7+, and the application recipe has Fedora/RHEL versus Debian package branches. The first Ansible target should be Fedora 42 for parity; support for current RHEL-compatible and Debian-family systems should be a deliberate follow-up, not inferred automatically.
- **Virtual Machine Technology**: Vagrant using the libvirt provider; 2 vCPUs, 2048 MB memory, private networking, and forwarded ports 8080/8443.
- **Cloud Platform**: Not specified. No AWS, Azure, or GCP configuration is present.

## Migration Approach

### Key Dependencies to Address

- **Ansible engine and collections**: Replace Chef 18.8.54 and Berkshelf with a pinned Ansible version and an `ansible-galaxy` requirements file. Prefer built-in modules plus explicitly selected collections.
- **nginx cookbook 12.x**: Replace with a first-party Nginx role/tasks and Jinja2 templates. Do not assume the cookbook's defaults; reproduce only the repository's actual configuration and service behavior.
- **memcached 6.1.0**: Replace with package/service tasks and a minimal managed configuration. Validate package and service names on Fedora 42.
- **redisio 8.0.0 and selinux 6.2.4**: Replace with distribution packages or a maintained Redis role, plus explicit SELinux policy/file-context tasks. Confirm Redis config syntax and whether the Chef workaround is still needed.
- **PostgreSQL**: Replace `postgresql-server`/`postgresql` package setup and shell `psql` commands with `community.postgresql` modules and idempotent database/user tasks. Install and use the required Python PostgreSQL driver on the managed host.
- **Python/FastAPI dependencies**: Replace shell `pip install -r requirements.txt` with `ansible.builtin.pip` in the virtual environment. Pin the Git revision and ideally lock or verify the dependency set.
- **Git and systemd**: Replace Chef `git`, `file`, `execute`, and `service` resources with Ansible Git, file/template, command only where unavoidable, and systemd modules. Use handlers rather than unconditional restarts.
- **Security tooling**: Replace cookbook-managed UFW, Fail2ban, SSH, and sysctl commands with distribution-aware Ansible modules/templates. Fedora may use firewalld rather than UFW, so the desired firewall implementation must be explicitly approved.
- **TLS**: The current implementation generates self-signed certificates for development. For production, replace it with approved certificate files, ACME automation, or an enterprise PKI workflow.

### Security Considerations

- **Hardcoded Redis credential**: `cookbooks/cache/recipes/default.rb` contains `redis_secure_password_123`. Move it immediately to Ansible Vault or a secret manager, rotate it, and ensure `no_log: true` on tasks handling it.
- **Hardcoded PostgreSQL credentials**: The FastAPI recipe contains user `fastapi`, password `fastapi_password`, and writes the same password into a world-readable (`0644`) `.env` file. Rotate the password, use Vault/external secrets, restrict the file to the service account (or a controlled group), and avoid shell command interpolation.
- **Encrypted data-bag secret**: The Nginx token is encrypted in `data_bags/nginx_secrets/site.json`, but Chef's decryption key is referenced at `test/fixtures/encrypted_data_bag_secret`. Import only through a controlled secret-transfer process and never expose decrypted values in logs.
- **TLS private keys**: Keys are generated under `/etc/ssl/private` with root/`ssl-cert` ownership and mode 0640. Preserve restrictive permissions, use `no_log` for secret material, and replace self-signed certificates for any non-test environment.
- **SSH hardening**: Root login is disabled and password authentication is disabled. Test console/key access before applying these changes to avoid locking out operators; manage `sshd_config` with validation and a safe restart/reload strategy.
- **Firewall and Fail2ban**: Default-deny rules permit SSH, HTTP, and HTTPS. Confirm whether UFW is available on Fedora 42 and reconcile this with firewalld/SELinux policy. Validate that the SSH port and application access requirements are correct before enforcement.
- **Nginx token and site content**: The token is installed at `/etc/nginx/secrets/site_token` with mode 0600. Preserve this boundary and assess whether the token is actually consumed by Nginx/templates before carrying it forward.
- **Service privilege**: FastAPI currently runs as `root`. Create a dedicated least-privilege service account, define ownership of the application tree, and explicitly decide whether PostgreSQL local authentication and socket permissions meet the intended model.
- **Supply chain**: The application clones `main` and installs unconstrained repository requirements. Pin a commit, review dependencies, and use a controlled artifact/proxy process where applicable.

### Technical Challenges

- **Chef-to-Ansible idempotence differences**: The Chef recipes use shell commands, `|| true`, `sed`, and a Ruby file-edit hack. Reimplement desired state with modules/templates and convergence tests rather than translating commands literally.
- **Fedora versus cookbook assumptions**: The repository mixes Fedora execution with Ubuntu/CentOS metadata and UFW/site-layout assumptions. Confirm package names, Nginx paths, firewall backend, SELinux contexts, PostgreSQL initialization, and service names on the actual target image.
- **Dynamic data-bag iteration**: Chef discovers all data-bag items at runtime. Ansible should use a reviewed, deterministic site list and fail clearly on malformed site data; avoid implicit discovery that hides configuration drift.
- **Nginx template behavior**: ERB templates and notification ordering must be converted to Jinja2 and handlers. Validate syntax with `nginx -t` before reload and verify all three hostnames, certificate paths, static roots, and proxy/security directives.
- **Certificate lifecycle**: Current certificates are generated once for 365 days and are development-only. Decide ownership, renewal, SAN requirements, and deployment before production migration.
- **Database initialization and repeatability**: Shell `CREATE USER/DATABASE` commands suppress errors. Use idempotent PostgreSQL modules and test upgrades, password changes, and existing database states.
- **Application service readiness**: The current unit starts Uvicorn but does not show migrations, health checks, log policy, resource limits, or reverse-proxy integration. Define these operational requirements during acceptance.
- **Testing gap**: No explicit ChefSpec, Test Kitchen, or integration tests are shown. Build Molecule or Vagrant-based smoke tests covering package/service state, ports, Nginx syntax, TLS files, security controls, Redis/Memcached, PostgreSQL, and the FastAPI health endpoint.

### Migration Order

1. **Baseline and secrets**: Freeze the Chef lock state, document Fedora 42 behavior, inventory/rotate hardcoded credentials, and establish Ansible Vault or the approved external secret manager.
2. **Common platform and cache**: Implement package, service, SELinux, Redis, and Memcached roles. Validate Redis authentication and persistence before applications depend on them.
3. **FastAPI/PostgreSQL**: Implement the database and application role with a non-root service account, pinned source revision, protected `.env`, and idempotent database provisioning.
4. **Nginx core and static sites**: Implement Nginx installation, configuration templates, three site definitions, static content, and safe handlers. This is the central integration point.
5. **Security controls and TLS**: Apply SSH, firewall, Fail2ban, sysctl, and certificate management after console/network recovery procedures are tested. Integrate Nginx and application exposure only after syntax and connectivity checks pass.
6. **Vagrant cutover and parallel validation**: Replace the shell Chef provisioner with Ansible, run old and new provisioning against disposable Fedora VMs, compare service/configuration outcomes, then document rollback and promote through environments.

### Assumptions

- The desired first target is the Fedora 42 Vagrant image; no separate production OS or cloud inventory was supplied.
- The three local cookbooks are the complete in-scope configuration surface; external cookbooks are dependencies, not additional local modules.
- The `main` branch of the FastAPI repository is currently intended, but its exact revision and runtime requirements have not been frozen.
- The Nginx sites are static demonstration/test sites; no application upstream configuration beyond the separate FastAPI listener is visible in the reviewed files.
- The three site certificates are intentionally self-signed for development. Production certificate authority, renewal, and hostname ownership are not specified.
- The encrypted data-bag key is available to authorized migration personnel, but its lifecycle, rotation status, and environment separation are unknown.
- The Redis and PostgreSQL credentials shown in source are examples or existing development credentials; they must not be reused in production.
- It is unclear whether the Nginx site token is used by an included template or is legacy configuration; confirm usage before migrating it.
- It is unclear whether UFW is intentionally required on Fedora 42 or whether firewalld should be the target firewall implementation.
- Existing data persistence, backup/restore requirements, Redis durability, PostgreSQL data volume strategy, and upgrade policy are not specified.
- No inventory, production host groups, CI pipeline, Molecule tests, monitoring, logging destination, or rollback automation is present in the supplied tree.
- The Chef lock resolves Redisio 8.0.0 while the Berksfile requests `~> 7.2.4`; dependency-resolution intent must be clarified before using it as a strict compatibility baseline.
- The migration estimate assumes a small team with access to disposable test hosts and the required secrets; production compliance review and certificate/secret rotation may extend the schedule.
- Team coordination should assign separate owners for platform/cache, application/database, Nginx/edge, and security; require peer review for Vault data and firewall/SSH changes; and use a shared acceptance checklist to compare Chef and Ansible outcomes before decommissioning Chef.
