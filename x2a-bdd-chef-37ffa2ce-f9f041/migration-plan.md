# MIGRATION FROM CHEF TO ANSIBLE

This repository is a small Chef Solo/local-mode deployment with three first-party cookbooks, a Vagrant/libvirt Fedora test environment, and a shared Nginx/FastAPI/cache stack. The migration scope is moderate rather than large: approximately 1–2 weeks for an experienced Ansible engineer to produce an equivalent implementation, plus 1–2 weeks for testing, security remediation, and team acceptance. The highest-risk areas are secret handling, database credentials, generated TLS material, firewall/SSH hardening, and preserving the current data-bag-driven multi-site behavior.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **nginx-multisite**:
    - Description: Nginx web-server and multi-site configuration for three SSL-enabled virtual hosts, with static site content, local certificates, firewall hardening, Fail2ban, sysctl settings, and SSH hardening.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef cookbook
    - Key Features: Nginx service lifecycle, templated `nginx.conf` and virtual hosts, `/etc/nginx/sites-enabled` links, encrypted data-bag token deployment, self-signed certificates, UFW rules, Fail2ban, root-login/password-auth restrictions, and Hiera-like data-bag iteration.
    - Migration notes: Convert recipes into an Nginx role plus security tasks and templates. Replace data bags with validated host/site variables and Ansible Vault. Preserve idempotence for certificates, links, directories, and service reload handlers.

- **cache**:
    - Description: Local caching layer that installs and enables Memcached and Redis, configures a Redis server on port 6379, creates its log directory, and applies a post-generation Redis configuration workaround.
    - Path: `cookbooks/cache`
    - Technology: Chef cookbook
    - Key Features: Inclusion of external Memcached and Redis cookbooks, Redis authentication, Fedora-compatible PID directory `/run/redis`, log directory ownership, configuration cleanup, and Redis enablement.
    - Migration notes: Use Ansible package/service modules and a supported Redis configuration template rather than reproducing the Ruby `ruby_block` workaround where possible. Explicitly decide whether Memcached is required in production and whether Redis authentication should be rotated before migration.

- **fastapi-tutorial**:
    - Description: FastAPI tutorial application host that installs Python and PostgreSQL, clones an application from GitHub, builds a virtual environment, installs requirements, creates a PostgreSQL database/user, and runs Uvicorn through systemd on port 8000.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef cookbook
    - Key Features: Fedora/RHEL versus Debian package branching, PostgreSQL initialization, Git checkout of `https://github.com/dibanez/fastapi_tutorial.git` at `main`, Python virtual environment, `.env` generation, systemd unit, and automatic service startup.
    - Migration notes: Use Ansible `package`, `git`, `ansible.builtin.pip`, `community.postgresql`, `template`, and `systemd` modules. Pin the application revision and Python dependencies for repeatable deployments; avoid running the application as root.

**CRITICAL PATH VERIFICATION:**
The three cookbook paths above are present in the supplied repository tree. Each contains `recipes/default.rb`, and each primary entrypoint and relevant central recipes were reviewed. No Puppet modules, Chef cookbooks outside `cookbooks/`, PowerShell modules, or Salt states were identified.

### Infrastructure Files

- `Berksfile`: Chef dependency source and local cookbook declarations. It declares local `nginx-multisite`, `cache`, and `fastapi-tutorial` cookbooks plus external `nginx ~> 12.0`, `memcached ~> 6.0`, and `redisio ~> 7.2.4`; the Ansible project should replace this resolution model with `collections/requirements.yml`, role dependencies, and pinned package/application versions.
- `Policyfile.rb`: Defines policy `chef-examples`, local cookbook paths, and the three-cookbook run list. Translate the run list into an Ansible site playbook and explicit role ordering.
- `Policyfile.lock.json`: Locks local cookbook versions at 1.0.0, Memcached 6.1.0, Redisio 8.0.0, and SELinux 6.2.4. It is the most reliable record of resolved Chef dependencies; note that its Redisio version differs from the Berksfile constraint and that the declared Nginx cookbook is not present in the lock's resolved dependency set.
- `solo.rb`: Chef Solo/local-mode paths and the encrypted data-bag secret path. Replace with Ansible inventory, group variables, Vault configuration, and controller-side secret handling.
- `solo.json`: Runtime run list, TLS directories, and security settings. Convert these into inventory/group variables, role defaults, and vaulted overrides.
- `Vagrantfile`: Defines the Fedora 42 base box, hostname `chef-nginx`, private IP `192.168.121.10`, HTTP/HTTPS forwarded ports, 2 GB RAM, 2 CPUs, libvirt provider, and rsync of the repository to `/chef-repo`. Retain or update this as the local Ansible acceptance environment.
- `vagrant-provision.sh`: Installs Chef 18.8.54 and Berkshelf, vendors dependencies, and invokes Chef local mode. Replace with Ansible installation/bootstrap and `ansible-playbook` execution; remove Chef license and Ruby build dependencies.
- `data_bags/nginx_sites/*.json`: Three site definitions (`ci.cluster.local`, `status.cluster.local`, `test.cluster.local`) with document roots and SSL enabled. Convert to structured site variables.
- `data_bags/nginx_secrets/site.json`: Encrypted Nginx site token. Decrypt only through the approved secret workflow and migrate to Ansible Vault or an external secret manager.
- `test/fixtures/encrypted_data_bag_secret`: Chef encrypted-data-bag key material used by the test setup. Treat as sensitive and rotate rather than copying into the Ansible repository.
- `cookbooks/nginx-multisite/templates/`: Nginx, virtual-host, security, Fail2ban, and sysctl templates. Port to Jinja2 templates after validating Fedora 42 paths and directives.
- `cookbooks/nginx-multisite/files/default/`: Static `index.html` content for the three sites. Move into an Ansible role `files/` tree or replace it with application artifacts.
- `x2a-rules/065ab6e6-442b-48c6-8276-b6995379dcaa.md`: Repository-specific migration/rule documentation; review with the owning team before finalizing role conventions.

### Target Details

- **Operating System**: Fedora 42 is explicitly used by Vagrant (`jtarpley/fedora42_base`). Cookbook metadata also claims Ubuntu >=18.04 and CentOS >=7 support, and the FastAPI recipe contains Fedora/RHEL branching. The first Ansible implementation should target Fedora 42/RHEL-family behavior, with Debian support treated as a separate validation requirement.
- **Virtual Machine Technology**: libvirt via Vagrant, with 2 vCPUs, 2 GB RAM, a private network, and forwarded ports 8080/8443. Production virtualization is not specified.
- **Cloud Platform**: Not specified. No AWS, Azure, or GCP-specific configuration is present.

## Migration Approach

### Key Dependencies to Address

- **Memcached cookbook 6.1.0 / `memcached ~> 6.0`**: Replace with Fedora package installation, service management, and an explicit Memcached configuration template or defaults. Validate listener exposure and memory limits.
- **Redisio cookbook 8.0.0 / Berksfile constraint `~> 7.2.4`**: Replace with an Ansible Redis role or native package/template tasks. Resolve the version mismatch before migration and preserve `/run/redis`, authentication, logging, and service enablement behavior.
- **SELinux cookbook 6.2.4**: Use Ansible SELinux modules and Fedora policy packages. Define required file contexts/ports for Nginx, Redis, PostgreSQL, and the application rather than disabling SELinux.
- **Nginx package and templates**: Install the Fedora Nginx package and port the four relevant template types. Confirm that Fedora's package layout and included configuration files match the current `sites-available/sites-enabled` convention.
- **PostgreSQL server/client development packages**: Use Fedora package names (`postgresql-server`, `postgresql-contrib`, `libpq-devel`) and `community.postgresql` for initialization, database, role, and grants. Make initialization idempotent.
- **Python 3, pip, venv, Git, and Uvicorn**: Use package/virtual-environment tasks and a pinned Git revision. Prefer an application dependency lock file and a non-root service account.
- **UFW and Fail2ban**: UFW may not be the best native firewall abstraction on Fedora. Prefer `firewalld` unless compatibility requires UFW; port the Fail2ban jail and verify the firewall backend.
- **Chef data bags and run list**: Convert the three site records and runtime attributes into inventory/group variables, with secrets stored in Vault or a secrets manager.

### Security Considerations

- **Hardcoded Redis credential**: `redis_secure_password_123` is embedded in `cookbooks/cache/recipes/default.rb`. Treat it as compromised, rotate it, and store the replacement in Ansible Vault or an external secret manager. Do not preserve it in role defaults.
- **Hardcoded PostgreSQL credentials**: The FastAPI recipe creates user `fastapi` with password `fastapi_password` and writes it into `.env` and the database URL. Rotate it, vault it, restrict `.env` to mode 0600, and consider peer/certificate authentication or a managed secret source.
- **Root application execution**: The systemd unit runs Uvicorn as `root`. Create a dedicated service account, restrict application directories, and grant only required database/network permissions.
- **Encrypted data-bag material**: `nginx_secrets/site.json` contains an encrypted token and `test/fixtures/encrypted_data_bag_secret` is a key fixture. Do not migrate the Chef key blindly; rotate/re-encrypt the token using Ansible Vault or an enterprise secret manager, and audit repository history.
- **TLS certificates and private keys**: Self-signed RSA certificates are generated for all three sites and private keys are placed under `/etc/ssl/private`. Keep keys mode 0640 or stricter, use correct group membership, and replace development certificates with an approved CA/ACME process for production.
- **SSH hardening**: Root login is disabled and password authentication is disabled. Apply through validated `sshd_config` drop-ins, test existing break-glass access, and restart only after configuration validation.
- **Firewall and exposure**: Current rules allow SSH, HTTP, and HTTPS while the FastAPI service listens on all interfaces at port 8000. Decide whether 8000 should be bound only to localhost or protected by Nginx/firewall rules.
- **Supply-chain controls**: The application is cloned from a public GitHub `main` branch and pip installs an unconstrained requirements file. Pin a commit and dependency hashes, validate repository ownership, and use an approved artifact mirror where required.
- **File and template permissions**: Preserve restrictive modes on Nginx secrets, keys, `.env`, and service configuration. Add `validate` checks for Nginx and systemd templates before handlers reload services.

### Technical Challenges

- **Chef resource semantics to Ansible idempotence**: `execute` commands, shell pipelines, `ruby_block`, and conditional `not_if` guards do not translate one-for-one. Replace them with declarative modules and carefully scoped `creates`, checks, handlers, and validation commands.
- **Data-bag-driven site discovery**: Chef dynamically enumerates all items in `nginx_sites`. Ansible must model the three known sites as structured variables and decide how future sites are added, validated, and removed.
- **Cross-distribution behavior**: The code claims Ubuntu/CentOS support but is tested through Fedora 42, and UFW plus package/service names may differ. Establish Fedora acceptance first, then add a Debian CI matrix if portability is a requirement.
- **Redis configuration workaround**: The Chef recipe edits generated Redis configuration to remove replication-related directives. Determine why Redisio emits them and replace the workaround with a stable explicit configuration, tested against the selected Redis package version.
- **PostgreSQL initialization and repeated database creation**: Current shell commands suppress errors with `|| true`. Use module-based role/database creation and define migration behavior for an already initialized server.
- **Certificate lifecycle**: Existing certificates are generated only when files do not exist and are not renewed. Define development versus production certificate ownership, renewal, reload, and backup procedures.
- **Ordering between services**: FastAPI depends on PostgreSQL and its virtual environment; Nginx currently serves sites independently. Encode role dependencies and service readiness checks in the playbook.
- **Testing parity**: Vagrant currently tests the complete Chef run. Build an Ansible Molecule or Vagrant acceptance test covering Nginx syntax, all three hostnames, TLS, firewall/SSH settings, Redis/Memcached, PostgreSQL, and the FastAPI health endpoint.

### Migration Order

1. **Foundation and test harness**: Preserve the Fedora 42/libvirt Vagrant target, create Ansible inventory/group variables, establish Vault handling, and add linting plus idempotence tests.
2. **cache**: Migrate Memcached and Redis first because it is comparatively isolated and exposes the credential/version decisions early.
3. **fastapi-tutorial**: Migrate packages, PostgreSQL, application checkout, virtual environment, database role, vaulted configuration, and systemd. Validate application startup before introducing reverse-proxy dependencies.
4. **nginx-multisite baseline**: Migrate Nginx installation, core templates, static content, virtual hosts, links, and service handlers.
5. **nginx security and TLS**: Add Fail2ban, firewall policy, sysctl, SSH hardening, certificates, and secret deployment only after the baseline is reachable and rollback access is confirmed.
6. **Cutover and decommissioning**: Run Chef and Ansible in a controlled comparison where feasible, verify service/configuration parity, rotate credentials/certificates, then remove Chef bootstrap and dependency artifacts from the operational path.

### Assumptions

- The supplied tree is complete and the three directories under `cookbooks/` are the only first-party Chef cookbooks requiring migration.
- No production inventory, cloud platform, DNS system, certificate authority, monitoring, backup, or deployment pipeline is included; these must be supplied by stakeholders.
- Fedora 42 is the primary target because it is the explicit Vagrant base box; Ubuntu and CentOS metadata are treated as compatibility claims, not validated targets.
- The external Nginx cookbook declared in `Berksfile` is not required by the reviewed local recipes; this must be confirmed before removing it.
- Policyfile lock contents are authoritative for resolved versions, including Redisio 8.0.0 despite the Berksfile's older constraint.
- The FastAPI repository is intended to remain the application source, but its `main` branch and unpinned requirements are not suitable as a production release contract without owner confirmation.
- The three `.cluster.local` names are development/test names; production hostnames and DNS records are unknown.
- The self-signed certificate behavior is for development only. Production TLS issuance, renewal, and trust requirements are not specified.
- The encrypted data-bag secret key fixture may be test-only, but repository history and deployment hosts must be checked for exposure before rotation decisions are finalized.
- Existing PostgreSQL data, Redis data, Memcached contents, Nginx logs, and application state migration/backup requirements are not documented.
- The desired production firewall is unknown; the plan recommends Fedora-native `firewalld` but requires security-owner approval before changing from UFW semantics.
- The current FastAPI service intentionally runs as root and listens on `0.0.0.0:8000`; changing this improves security but may require application/network integration changes.
- The implementation estimate assumes one engineer familiar with Ansible and one application/platform reviewer, with parallel security and application-owner review. A reasonable delivery target is 3–5 working days for the first roles, 3–5 days for testing/remediation, and an additional 2–5 days for production hardening, credential rotation, and cutover coordination.
- Team coordination should assign separate owners for platform roles (Nginx/firewall/SELinux), data services (Redis/Memcached/PostgreSQL), application packaging, and secrets/security. Require a reviewed variable contract, an acceptance checklist, rollback instructions, and a knowledge-transfer session before Chef is retired.
