# MIGRATION FROM CHEF TO ANSIBLE

This is a small Chef Solo repository with three local cookbooks, a Vagrant/libvirt Fedora test target, and a dependency set that installs nginx, caching services, PostgreSQL, and a FastAPI example application. The migration is moderate rather than large: the cookbook count is low, but the nginx cookbook spans TLS, virtual hosts, firewalling, SSH hardening, fail2ban, and encrypted data bags. A focused implementation can take approximately 2–4 engineering weeks, including Ansible implementation, secret redesign, Fedora validation, and service-level testing; production hardening and operational rollout should be estimated separately.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

**CRITICAL PATH VERIFICATION:**
Only paths present in the supplied repository tree are included below. The three entries are local Chef cookbooks, not external cookbook dependencies.

- **nginx-multisite**:
    - Description: Installs and enables nginx, renders the global and security configuration, creates three site configurations from nginx data bags, serves per-site static index content, generates development self-signed certificates, and applies host security controls.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef cookbook
    - Key Features: Three SSL-enabled sites (`ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`), nginx templates, `/etc/nginx/sites-available` and `sites-enabled` links, fail2ban, UFW default-deny rules, SSH hardening, sysctl settings, and an encrypted nginx site token.

- **cache**:
    - Description: Installs memcached and Redis through external Chef cookbooks, configures a Redis server on port 6379, enables the service, and creates its log directory.
    - Path: `cookbooks/cache`
    - Technology: Chef cookbook
    - Key Features: Memcached inclusion, Redis configuration, Redis authentication, `/run/redis` PID directory handling for Fedora/SELinux, service enablement, and a Ruby-based post-processing workaround for generated Redis configuration.

- **fastapi-tutorial**:
    - Description: Installs Python and PostgreSQL prerequisites, clones the FastAPI tutorial application, creates a virtual environment, installs its requirements, provisions a PostgreSQL database/user, writes application environment settings, and runs the app as a systemd service on port 8000.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef cookbook
    - Key Features: Fedora/RHEL versus non-Fedora package branching, PostgreSQL initialization, Git checkout of `https://github.com/dibanez/fastapi_tutorial.git` at `main`, Python venv, database bootstrap, `.env` generation, and Uvicorn systemd service.

### Infrastructure Files

- `Berksfile`: Chef Supermarket source, local cookbook paths, and external constraints for nginx, memcached, and redisio. Convert its dependency intent into Ansible collections/roles and pinned package requirements.
- `Policyfile.rb`: Chef policy named `chef-examples`; defines the three local cookbooks and the active run list.
- `Policyfile.lock.json`: Resolved lock information. It records local cookbook version `1.0.0`, memcached `6.1.0`, redisio `8.0.0`, and selinux `6.2.4`; use it as a migration inventory rather than assuming all locked cookbooks are actively run.
- `solo.rb`: Chef Solo paths for cookbooks, data bags, encrypted data-bag secret, cache, and logging. Replace with Ansible inventory, `ansible.cfg`, role paths, and Vault configuration.
- `solo.json`: Chef run list and security/SSL attributes. These become group/host variables, role defaults, and Vault-backed values.
- `Vagrantfile`: Fedora 42 base box, hostname `chef-nginx`, private IP `192.168.121.10`, forwarded ports 8080/8443, 2 GB RAM, 2 CPUs, libvirt provider, and rsync of the repository to `/chef-repo`.
- `vagrant-provision.sh`: Installs build tools, Ruby, Chef 18.8.54, Berkshelf, vendors dependencies, and runs Chef local mode. Replace with an Ansible provisioner or `ansible_local`/host-based Ansible workflow.
- `data_bags/nginx_sites/*.json`: Three site definitions containing document roots and SSL enablement. Convert to structured Ansible variables, preferably one item per virtual host.
- `data_bags/nginx_secrets/site.json`: Chef encrypted data-bag item containing the nginx site token. Decrypt and rotate it into Ansible Vault; do not copy ciphertext or the test key into the target repository without validating the key-management model.
- `test/fixtures/encrypted_data_bag_secret`: A fixture-looking Chef data-bag key. Treat it as sensitive until proven otherwise and rotate any value that has been exposed.
- `x2a-rules/2fc2cb7a-7cb7-4516-bd96-5dbbc863c921.md`: Repository rule/documentation artifact; review for migration-specific constraints before implementation.

### Target Details

- **Operating System**: Fedora 42 is explicitly used by Vagrant. Cookbook metadata supports Ubuntu >=18.04 and CentOS >=7, and recipes contain Fedora/RHEL branches. The first Ansible target should therefore be Fedora 42 or a confirmed RHEL-compatible image; package names, nginx user/group names, firewall tooling, SELinux behavior, PostgreSQL service names, and Redis paths must be validated. If a production target is not Fedora, confirm the supported OS before porting.
- **Virtual Machine Technology**: libvirt through Vagrant, with 2 CPUs and 2048 MB memory. No production virtualization platform is specified.
- **Cloud Platform**: Not specified. No AWS, Azure, or GCP integration is present.

## Migration Approach

### Key Dependencies to Address

- **nginx package / Chef nginx `~> 12.0` declaration**: The recipes install the OS `nginx` package directly and do not visibly include the external nginx recipe. Use `ansible.builtin.package` plus an nginx role or a local role with Jinja templates. Resolve the discrepancy between the Berksfile declaration and actual recipe usage before removing Chef.
- **memcached 6.1.0**: Replace the external cookbook with Ansible package/service tasks, configuration variables, and a platform-specific service implementation.
- **redisio 8.0.0**: Replace with an Ansible Redis role or controlled local role. Preserve port 6379, authentication, service enablement, `/run/redis`, SELinux labeling, and the intentional config workaround. Prefer a supported Redis configuration mechanism over text mutation.
- **selinux 6.2.4**: The lock indicates an indirect redisio dependency. Use Ansible SELinux modules and policy/package tasks where required; verify whether the target Fedora image already has the necessary policy.
- **PostgreSQL server and client development packages**: Map `postgresql-server`, `postgresql-contrib`, `libpq-devel` and Debian-family equivalents to OS variables. Use `community.postgresql` for roles, databases, and users rather than shelling out to `psql`.
- **Python, pip, venv, Git, Uvicorn application requirements**: Use package/module tasks, a virtualenv module, and a pinned application dependency strategy. The application repository currently tracks `main`, which is not reproducible.
- **OpenSSL and CA certificates**: Use package tasks and Ansible `community.crypto` or a separately managed certificate authority. Self-signed certificates should remain development-only.
- **fail2ban, UFW, SSH, sysctl**: Replace shell commands with suitable Ansible modules/roles where available, retaining explicit handlers and validation. UFW is potentially inappropriate on Fedora; firewalld/nftables may be the required target implementation.
- **Vagrant/libvirt**: Keep Vagrant only as a test harness if useful. Add an Ansible inventory and a repeatable Fedora convergence test; do not treat Vagrant networking as a production architecture.

### Security Considerations

- **Hardcoded Redis credential**: `cookbooks/cache/recipes/default.rb` contains `redis_secure_password_123`. Move it to Ansible Vault or an external secret manager, rotate it, and prevent it from appearing in logs, rendered files, or command arguments.
- **Hardcoded FastAPI database credential**: The recipe creates user `fastapi` with password `fastapi_password` and writes the same value to a world-readable (`0644`) `.env` file. Replace with a Vault secret, restrict the file to the service account, and use idempotent PostgreSQL modules with password handling that avoids shell exposure.
- **Encrypted nginx secret**: The encrypted data bag stores a token, and `solo.rb` points at a fixture key. Migrate the plaintext result only through a controlled secret-rotation process. Use `ansible-vault`, an enterprise secret manager, or injected CI credentials; never commit decrypted values.
- **TLS certificates and keys**: Self-signed RSA 2048 certificates are generated for development under `/etc/ssl/certs` and `/etc/ssl/private`. Define ownership and permissions explicitly in Ansible, replace with an approved CA/ACME process for non-development use, and plan renewal.
- **SSH hardening**: Root login and password authentication are disabled by default. Test out-of-band access, key-based access, and the exact sshd service name before applying this role to prevent lockout.
- **Firewall and network exposure**: UFW defaults to deny and allows SSH, HTTP, and HTTPS only. Reconcile this with Fedora's firewall stack and ensure PostgreSQL, Redis, memcached, and FastAPI remain bound and exposed only as intended. Avoid opening cache/database ports externally.
- **nginx and filesystem permissions**: Preserve root-owned secrets, private-key group permissions, nginx-owned document roots, and restrictive secret directory modes. Add `no_log` to secret-consuming tasks and scan Git history for exposed credentials.
- **Supply-chain controls**: The FastAPI checkout tracks `main`, and pip installs from a repository requirements file. Pin Git revisions and dependencies, use hashes where practical, and define trusted package sources.

### Technical Challenges

- **Chef data bags to Ansible data model**: The site loop depends on runtime enumeration of data bags and derives static file names from hostnames. Convert the three known sites into explicit variables and test template output, symlinks, document roots, and default-site removal.
- **Cross-platform behavior**: The cookbook claims Ubuntu and CentOS support but the test target is Fedora 42. Build OS-variable maps for package names, service names, nginx users, PostgreSQL initialization, and firewall implementation; validate both the intended primary OS and any retained secondary OS.
- **Non-idempotent shell/database operations**: The Chef recipe uses `CREATE ... || true`, a shell-generated `.env`, and a Ruby config-edit hack. Replace them with idempotent Ansible modules, handlers, and configuration templates; explicitly decide whether existing databases should be adopted or recreated.
- **Redis configuration workaround**: Removing replica-related directives may be version-specific. Capture the desired effective configuration, test redisio-generated behavior, and use a supported template/configuration path rather than blind regex edits.
- **TLS and service ordering**: nginx site templates reference certificates that are generated separately. Model task ordering and handlers so certificates exist before nginx reloads, while making renewal safe.
- **Application lifecycle gap**: The Chef code creates a systemd service but does not show deployment updates, migrations, health checks, or a dedicated non-root runtime user. Define the desired operating model before declaring feature parity.
- **Dependency drift and policy inconsistency**: Berksfile constraints list nginx, memcached, and redisio, while the lock resolves redisio 8.0.0 despite a `~> 7.2.4` Berksfile constraint and does not visibly lock nginx. Reconcile the lock and source behavior, then pin Ansible collection and OS package versions.
- **Testing and rollback**: There are no visible automated cookbook tests. Establish Molecule or equivalent Fedora tests, nginx config validation, TLS checks, service checks, database connectivity checks, and a rollback plan before production cutover.

### Migration Order

1. **Inventory and secret containment**: Freeze current Chef versions, resolve the policy/lock discrepancies, rotate hardcoded and fixture credentials, document the three sites, and confirm the target OS and access method.
2. **Base platform and security role**: Implement package prerequisites, users/groups, SELinux expectations, sysctl, SSH hardening, firewall policy, and fail2ban with safe validation and rollback.
3. **Cache services**: Migrate memcached and Redis, including authentication and service behavior. Validate local-only binding and SELinux before dependent application rollout.
4. **PostgreSQL and FastAPI application**: Provision PostgreSQL idempotently, create the database/user from Vault secrets, pin the application revision, build the venv, and deploy a least-privilege systemd unit with health checks.
5. **nginx-multisite**: Migrate global/security templates, certificates, secret file, static content, virtual hosts, and reload handlers. Validate all three hostnames and HTTP/HTTPS behavior.
6. **Cutover and decommission**: Run side-by-side or staged convergence, compare service/configuration behavior, switch traffic, monitor, retain a Chef rollback window, then remove Chef/Berkshelf provisioning and archive the lock artifacts.

### Assumptions

- The three directories under `cookbooks/` are the complete local cookbook inventory; no additional truncated repository content is assumed.
- The intended target is the Fedora Vagrant environment unless stakeholders identify a production OS; Fedora 42 may not be a supported long-term production baseline.
- The three nginx sites are development/example sites and their self-signed certificates are not acceptable for production.
- `test/fixtures/encrypted_data_bag_secret` is treated as potentially sensitive despite its fixture name.
- The encrypted data-bag token must be recovered and rotated through the existing authorized secret-management process; its plaintext value was not inspected or inferred.
- No cloud platform, production inventory, DNS automation, load balancer, certificate authority, monitoring, backup policy, or CI pipeline is defined by the reviewed files.
- The FastAPI repository, `requirements.txt`, application schema, and runtime health behavior were not reviewed; application-specific deployment requirements remain to be confirmed.
- The Chef `nginx` dependency declaration may be stale because the reviewed recipes install nginx directly; dependency ownership must be confirmed before implementation.
- The Policyfile lock is authoritative only for the captured Chef run and contains a version inconsistency with the Berksfile; dependency versions must be revalidated.
- Existing PostgreSQL data preservation, Redis persistence, memcached eviction expectations, and service endpoint exposure requirements are unknown.
- Team ownership should be assigned for platform/security, cache, database/application, nginx/TLS, and test/cutover workstreams, with a shared acceptance checklist and a recorded decision on secret management.
