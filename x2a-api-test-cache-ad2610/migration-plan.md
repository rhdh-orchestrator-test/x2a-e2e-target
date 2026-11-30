# MIGRATION FROM CHEF TO ANSIBLE

This repository is a small Chef Solo/local-mode environment with three local cookbooks, three external cookbook dependencies, a Fedora 42 Vagrant/libvirt test target, and data bags for Nginx site configuration and one encrypted token. The migration is moderate in operational risk rather than repository size: the Chef recipes are compact, but they combine package/service management, application deployment, PostgreSQL initialization, Redis authentication, firewall and SSH hardening, generated TLS certificates, Nginx virtual hosts, and secret handling. A focused implementation and validation effort should take approximately 2–4 weeks for one engineer, or 1–2 weeks with parallel platform, application, and security workstreams, followed by a staging/production validation period.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **nginx-multisite**:
    - Description: Nginx reverse-proxy/web hosting configuration for multiple SSL-enabled cluster-local sites, including web roots, virtual hosts, self-signed certificates, firewall rules, fail2ban, sysctl settings, and SSH hardening.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef
    - Key Features: Includes separate security, Nginx, SSL, and site recipes; manages `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`; creates Nginx site links; generates development certificates; writes an encrypted data-bag token to `/etc/nginx/secrets/site_token`.

- **cache**:
    - Description: Installs and configures Memcached and Redis caching services, including a password-protected Redis instance and service/log directory setup.
    - Path: `cookbooks/cache`
    - Technology: Chef
    - Key Features: Uses the `memcached` and `redisio` cookbooks; configures Redis on port 6379; sets a Redis password; enables Redis; applies a Ruby-based workaround to generated Redis configuration for Fedora compatibility.

- **fastapi-tutorial**:
    - Description: Deploys a FastAPI tutorial application from GitHub with Python, a virtual environment, PostgreSQL, application database credentials, and a systemd-managed Uvicorn service.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef
    - Key Features: Targets `/opt/fastapi-tutorial`; checks out the `main` branch; installs Python and PostgreSQL packages; initializes PostgreSQL on Fedora/RHEL; creates `fastapi`/`fastapi_db`; writes a `.env` file; exposes Uvicorn on the configured port 8000.

**CRITICAL PATH VERIFICATION:**
All module paths above were present in the supplied repository tree and their primary entrypoints were reviewed. No Puppet modules, Salt states, or PowerShell modules were found.

### Infrastructure Files

- `Berksfile`: Declares the three local cookbooks and external `nginx` (~> 12.0), `memcached` (~> 6.0), and `redisio` (~> 7.2.4) sources. It is replaced by Ansible collection/role requirements and explicit role variables.
- `Policyfile.rb`: Defines the Chef policy name and local cookbook run list. Its run order becomes an Ansible playbook or site role dependency order.
- `Policyfile.lock.json`: Records resolved versions: local cookbooks at 1.0.0, Memcached 6.1.0, Redisio 8.0.0, and Selinux 6.2.4. Preserve this as migration input, but independently validate Ansible package/module compatibility.
- `solo.rb`: Defines Chef Solo paths, data-bag location, cache, logging, and the encrypted data-bag secret path. These paths become Ansible inventory, group variables, Vault inputs, and controller-side secret handling.
- `solo.json`: Supplies the run list and Nginx/security defaults, including certificate paths, fail2ban/UFW enablement, and SSH restrictions. Convert these into role defaults and environment-specific variables.
- `Vagrantfile`: Defines a Fedora 42 base box, hostname `chef-nginx`, private IP `192.168.121.10`, HTTP/HTTPS forwarded ports, and a libvirt VM with 2 GiB RAM and 2 CPUs.
- `vagrant-provision.sh`: Installs Chef 18.8.54/Berkshelf and executes Chef local mode. Replace with an Ansible provisioner or `ansible_local`/controller workflow; retain Vagrant only as a development validation harness if needed.
- `data_bags/nginx_sites/*.json`: Defines the three site IDs, document roots, and SSL-enabled flags. Convert to structured Ansible variables, preferably per-site YAML data.
- `data_bags/nginx_secrets/site.json` and `test/fixtures/encrypted_data_bag_secret`: Chef encrypted secret material. Do not copy these directly into Git-managed Ansible variables; rotate and move the token to Ansible Vault or an external secret manager.
- `cookbooks/nginx-multisite/templates/` and static site files: Nginx, security, fail2ban, sysctl, and virtual-host configuration sources plus per-site `index.html` content. Convert ERB to Jinja2 templates and use `copy`/`template` tasks.

### Target Details

- **Operating System**: Fedora 42 is explicitly used by Vagrant. The cookbooks also claim Ubuntu >=18.04 and CentOS >=7 support, but their actual branches and comments include Fedora/RHEL behavior, including `dnf`, `/run/redis`, SELinux-related dependency resolution, and `postgresql-setup`. The initial Ansible target should be Fedora 42; support for RHEL-compatible systems and Ubuntu should be a separate compatibility workstream.
- **Virtual Machine Technology**: libvirt through Vagrant, with a 2-vCPU/2-GiB development VM. No production virtualization platform is specified.
- **Cloud Platform**: Not specified. No cloud provider SDK, metadata endpoint, or cloud-specific provisioning was identified.

## Migration Approach

### Key Dependencies to Address

- **Chef `nginx` cookbook ~> 12.0**: Replace with Ansible `ansible.builtin.package`, `service`, `template`, `file`, and `lineinfile`/`blockinfile` tasks, or a vetted Nginx role. Reproduce package layout and ensure the main Nginx configuration includes the chosen virtual-host directory.
- **Chef `memcached` 6.1.0**: Replace with a supported Ansible role or explicit package/service tasks. Confirm Fedora package names, bind addresses, memory limits, and firewall exposure.
- **Chef `redisio` 8.0.0 (Berksfile constraint says ~>7.2.4)**: Replace with an explicit Redis role/tasks and a Jinja2 configuration template. Resolve the source/lock version discrepancy and preserve authentication, service enablement, PID path, and SELinux behavior.
- **Chef `selinux` 6.2.4**: Model SELinux state and file contexts explicitly with Ansible modules/commands where required. Test Nginx, Redis, certificate directories, and application paths under enforcing mode rather than disabling SELinux.
- **Python 3, pip, venv, Git, PostgreSQL, OpenSSL, CA certificates, fail2ban, UFW**: Map to Fedora package names and Ansible modules. PostgreSQL initialization and database/user creation should use idempotent PostgreSQL modules, not shell SQL with `|| true`.
- **FastAPI Git repository `https://github.com/dibanez/fastapi_tutorial.git`, revision `main`**: Use `ansible.builtin.git`; pin a commit for repeatable deployments and separately manage Python dependencies in the virtual environment.
- **Systemd and Uvicorn**: Use a Jinja2 systemd unit, `systemd_service`, daemon reload handlers, and explicit service ownership. Decide whether the service should continue running as root; a dedicated unprivileged application account is strongly preferred.
- **Vagrant/libvirt**: Use `ansible_local` or invoke Ansible from the host after the VM is available. Ensure inventory resolves `192.168.121.10` and that forwarded ports and local DNS/hosts entries are tested.

### Security Considerations

- **Hardcoded Redis credential**: `redis_secure_password_123` is embedded in `cookbooks/cache/recipes/default.rb`. Treat it as exposed, rotate it, and store the replacement in Ansible Vault or an external secret manager. Render Redis configuration with restrictive permissions and avoid logging the value.
- **Hardcoded PostgreSQL credentials**: The FastAPI recipe embeds `fastapi_password` in SQL and in the application `.env`. Rotate it and store database credentials in Vault. Use `community.postgresql.postgresql_user` and `postgresql_db` with `no_log: true` where appropriate.
- **Encrypted Chef data bag**: The Nginx token is represented by an AES-256-CBC encrypted data-bag value and a repository fixture secret. Decrypt only during migration in a controlled process, rotate the token, and use Ansible Vault/external secret storage. Do not publish the decrypted value.
- **TLS certificates and private keys**: Certificates are generated as self-signed RSA 2048 certificates for development under `/etc/ssl/certs` and `/etc/ssl/private`. Production Ansible must consume approved certificates, protect keys, validate ownership/modes, and define renewal/rotation. Self-signed certificates should remain limited to the test environment.
- **SSH hardening**: Root login and password authentication are disabled through edits to `sshd_config`. Implement validated `sshd_config` fragments with syntax checks and a safe handler; confirm an alternate administrative key/session before applying changes.
- **Firewall and fail2ban**: UFW is configured even though Fedora commonly uses firewalld. Select the supported firewall backend for the target OS, explicitly allow only required ports (22, 80, 443, and any intentionally local service ports), and test fail2ban jail behavior.
- **File and service privileges**: Preserve restrictive permissions for Nginx secrets and private keys. Review the current root-owned FastAPI deployment, world-readable `.env` mode 0644, and root-run Uvicorn service; migrate to least privilege.
- **Supply-chain controls**: The application tracks Git `main` and installs unconstrained `requirements.txt` contents. Pin the application commit and dependency hashes, use trusted package sources, and add CI scanning.

### Technical Challenges

- **Chef data bags to Ansible variables/secrets**: Site records and encrypted token handling are different models. Create a typed site variable schema and a documented secret migration/rotation procedure.
- **Idempotency of imperative workarounds**: The Redis Ruby block edits generated configuration with string substitutions, and PostgreSQL setup uses shell commands that ignore duplicate errors. Replace both with declarative templates/modules and explicit state checks.
- **Cross-distribution behavior**: Fedora 42 is the tested platform, while cookbook metadata advertises Ubuntu and CentOS. Package names, firewall implementation, Nginx layout, PostgreSQL initialization, service accounts, SELinux labels, and Redis paths require OS-specific variables and CI coverage.
- **Nginx configuration integration**: The cookbook creates `sites-available`/`sites-enabled` links, but the target Nginx configuration must include that directory. Validate the rendered configuration with `nginx -t` before reload and test all three hostnames over HTTP/HTTPS.
- **Certificate and hostname testing**: The domains are `*.cluster.local`, and the Vagrant host-entry provisioner is commented out. Add deterministic test DNS or `/etc/hosts` management and verify certificate/SNI behavior.
- **Application lifecycle**: Git checkout, virtualenv creation, dependency installation, systemd reload, and restart ordering must be represented with handlers and changed-state notifications. Add health checks for port 8000 and PostgreSQL readiness.
- **Firewall portability and service exposure**: Memcached, Redis, PostgreSQL, and FastAPI are installed locally but their intended network exposure is not fully documented. Default them to loopback or private interfaces and document any required access.
- **Version drift**: Berksfile and lock data disagree on the Redisio major/minor constraint, while the external Chef ecosystem is being replaced. Establish an Ansible dependency lock and test against the chosen OS versions.

### Migration Order

1. **Foundation and test harness**: Build the Ansible inventory, Fedora 42 Vagrant/libvirt test workflow, common package/service conventions, Vault integration, and baseline validation/linting.
2. **cache**: Migrate Memcached and Redis first because it is isolated and exposes credential/idempotency issues early. Validate service accounts, authentication, SELinux, and non-exposure to untrusted networks.
3. **fastapi-tutorial**: Migrate PostgreSQL, application checkout, virtualenv, secrets, systemd unit, and health checks. This establishes the application deployment pattern.
4. **nginx-multisite security baseline**: Migrate SSH hardening, firewall, fail2ban, sysctl, certificate directory permissions, and secret file handling in a controlled maintenance window.
5. **nginx-multisite sites and TLS**: Migrate Nginx installation, templates, three site definitions, static content, certificates, and reload handlers. Validate with `nginx -t`, curl, and browser/API checks.
6. **Integration and cutover**: Run Chef and Ansible comparison tests in isolated VMs, then stage Ansible-only provisioning. Cut over after service, security, rollback, and secret-rotation acceptance tests pass.

### Assumptions

- The intended primary target is the Fedora 42 Vagrant VM; no production inventory, environment separation, or cloud deployment details were provided.
- The three local directories under `cookbooks/` are the complete cookbook/module inventory.
- The external cookbook versions in `Policyfile.lock.json` represent the last resolved dependency state; the Redisio constraint mismatch requires owner confirmation.
- The FastAPI Git repository and its `main` branch are intended deployment inputs, but the application source and requirements were not included in this repository.
- The three Nginx sites are development/test sites and self-signed certificates are not suitable for production.
- `cluster.local` name resolution is expected to be supplied by local hosts/DNS; the Vagrant hosts-entry block is currently commented out.
- The encrypted data-bag token is required by the deployed Nginx configuration, but its semantic purpose and consuming application were not documented.
- The desired production firewall is unknown; UFW should not be assumed on Fedora without an explicit platform decision.
- Required external Ansible collections, supported Ansible version, inventory structure, CI pipeline, and secret backend have not been specified.
- PostgreSQL and Redis are intended to run on the same host as the FastAPI and Nginx services, based on the recipes; a split-tier architecture would change the playbook and network design.
- The current use of root for the FastAPI service and plaintext `.env` is legacy behavior to be reviewed, not a security requirement.
- No backup, monitoring, log shipping, certificate renewal, high availability, or rollback configuration was found in the reviewed source; these must be addressed separately if required operationally.
- Team coordination should assign separate owners for platform/OS compatibility, secrets and security, cache services, FastAPI application lifecycle, and Nginx/site validation, with shared acceptance tests and a documented Chef-to-Ansible cutover/rollback plan.
