# MIGRATION FROM PUPPET TO ANSIBLE

This repository is a Puppet 7/8 control repository migrating five locally developed Puppet modules, site composition classes, Hiera data, and Forge dependencies to Ansible. The estate covers common host utilities, a Python application stack, HAProxy load balancing, PostgreSQL installation, and Redis configuration/discovery. The migration is moderate-to-high complexity: approximately 6–10 weeks for one experienced platform engineer with application and network validation support, or 3–5 weeks with parallel workstreams and existing Ansible standards. The principal risks are secret handling, Hiera precedence translation, application deployment ordering, HAProxy topology data, and Redis/PuppetDB discovery semantics.

## Module Migration Plan

This repository contains Puppet modules and site classes that need individual migration planning:

### MODULE INVENTORY

- **base_utils**:
    - Description: Common host utility module that manages `/etc/motd`, installs configurable utility packages, and provides custom Puppet types/functions, facts, plans, and a Bolt service-check task.
    - Path: `site-modules/base_utils`
    - Technology: Puppet
    - Key Features: Hiera-driven MOTD management, package installation, OS-specific data, custom `ensure_value` and port/log-level types, health-check task, rolling-restart/health-check plans

- **profile_app_stack**:
    - Description: Full Python application deployment profile. It creates the application runtime, checks out a Git repository, creates a virtual environment, installs requirements, renders an environment file, runs Alembic migrations, installs a health check, and manages a systemd service and monitoring/logging support.
    - Path: `site-modules/profile_app_stack`
    - Technology: Puppet
    - Key Features: Git/VCS deployment, Python virtualenv and pip installation, PostgreSQL URL generation, systemd service, `.env` rendering, database migrations, health checks, log rotation, strict Python → database → application → service → monitoring ordering

- **profile_haproxy**:
    - Description: HAProxy load-balancer profile with package installation, configuration rendering, multiple backend maps, health checks, custom error pages, optional service discovery, firewall handling, statistics endpoint, logging, and optional stick tables.
    - Path: `site-modules/profile_haproxy`
    - Technology: Puppet
    - Key Features: Deep-merged Hiera backend definitions, generated per-backend fragments, HAProxy stats authentication, TLS parameters, custom 408/503 pages, optional discovery and firewall integration

- **profile_postgresql**:
    - Description: PostgreSQL installation profile that configures the repository, installs versioned packages, and manages the PostgreSQL service.
    - Path: `site-modules/profile_postgresql`
    - Technology: Puppet
    - Key Features: PostgreSQL 15 default, PGDG/repository management, Debian/Ubuntu-oriented data, ordered repository → package → service deployment

- **profile_redis_cluster**:
    - Description: Redis profile intended for clustered/node-aware deployment. It installs Redis, renders Redis persistence, memory, networking, and password settings, and queries PuppetDB for Redis-role nodes.
    - Path: `site-modules/profile_redis_cluster`
    - Technology: Puppet
    - Key Features: PuppetDB-based node discovery, password authentication, AOF/RDB persistence, memory eviction policy, configurable port and memory, Redis configuration template

- **profile (site class library)**:
    - Description: Site-level Puppet classes for base hosts, application stacks, Redis, and HAProxy. The directory contains `profile::base::base`, `profile::app::stack`, `profile::cache::redis`, and `profile::loadbalancer::haproxy` composition classes.
    - Path: `site-modules/profile`
    - Technology: Puppet
    - Key Features: Role/profile composition layer; migrate as Ansible role dependencies, playbook host groups, or a site-wide orchestration layer

- **role (site class library)**:
    - Description: Node role classes selecting the application server, application stack, HAProxy, and Redis cluster configurations.
    - Path: `site-modules/role`
    - Technology: Puppet
    - Key Features: `role::app_server`, `role::app_stack`, `role::haproxy`, and `role::redis_cluster`; map to inventory groups and role-based playbooks

- **puppetdb_query_stub (supporting Puppet code)**:
    - Description: A custom Puppet function stub for PuppetDB queries, used to support dynamic Redis node discovery.
    - Path: `site-modules/puppetdb_query_stub`
    - Technology: Puppet
    - Key Features: PuppetDB query integration; requires an explicit Ansible inventory/service-discovery replacement

### Infrastructure Files

- `Puppetfile`: Root Forge dependency lock-like declaration. It installs stdlib 9.7.0, concat 9.0.2, firewall 8.1.3, vcsrepo 6.1.0, puppet-redis 11.0.0, puppet-systemd 7.1.0, inifile 6.1.1, and apt 9.4.0 through r10k. Replace with `collections/requirements.yml`, role requirements, and pinned OS/package dependencies.
- `environment.conf`: Sets the Puppet module path to `site-modules:modules:$basemodulepath`. Replace with Ansible project/role layout and collection search paths.
- `hiera.yaml`: Hiera v5 hierarchy: per-node, OS family, environment, then common. Translate explicitly into inventory variables, `group_vars`, `host_vars`, environment inventories, and role defaults/vars.
- `data/common.yaml`: Global defaults for NTP, SSH hardening, logging, HAProxy, the application, and Redis. It includes test credentials and should not remain a plaintext variable source.
- `data/environment/production.yaml`, `data/environment/staging.yaml`: Environment-specific global overrides to be mapped to separate inventories or `group_vars`.
- `site-modules/*/hiera.yaml` and module `data/`: Module-level defaults and environment/OS/node/topology overrides. Preserve precedence and document intentional overrides during conversion.
- `manifests/site.pp`: Current entrypoint. It creates a test Git repository and Python application files under `/tmp/test-app-repo`, includes `role::app_server`, and orders the application profile after the test repository.
- `Vagrantfile`: Ubuntu 24.04 test VM using Vagrant/libvirt, private IP `192.168.121.10`, HTTP/HTTPS forwarded ports, 2 GB RAM, and 2 CPUs. Replace Puppet provisioning with an Ansible provisioner or use it only as a compatibility test harness.
- `vagrant-provision.sh`: Shell-based Puppet installation/provisioning entrypoint; inspect during implementation to preserve test setup, but replace Puppet agent execution with `ansible-playbook`.
- `test/Containerfile`: Rocky Linux 9 UBI-init test image installing Puppet 8, HAProxy, r10k, and Forge modules. Convert to an Ansible Molecule/container image or equivalent CI fixture.
- `test/run.sh`: Test runner supporting the current container-based validation; adapt to Molecule, ansible-lint, check mode, and service/config smoke tests.

### Target Details

- **Operating System**: The repository targets multiple families. Module metadata supports Red Hat 8/9, Debian 11/12, and Ubuntu 22.04/24.04; PostgreSQL data specifically supports Debian/Ubuntu 24.04/12. The explicit Vagrant target is Ubuntu 24.04 and the container target is Rocky Linux 9. Ansible must use OS-family conditionals and validate package/service names on both Debian-family and Red Hat-family hosts.
- **Virtual Machine Technology**: Vagrant with the libvirt provider is explicitly used. The container test target uses Rocky Linux UBI with systemd.
- **Cloud Platform**: Not specified. Backend IPs, DNS names, and Puppet trusted certificate names imply managed infrastructure, but no AWS, Azure, or GCP integration is present.

## Migration Approach

### Key Dependencies to Address

- **Puppet Forge modules** (`puppetlabs-stdlib`, `puppetlabs-concat`, `puppetlabs-firewall`, `puppetlabs-vcsrepo`, `puppet-redis`, `puppet-systemd`, `puppetlabs-inifile`, `puppetlabs-apt`): Replace with Ansible builtin modules, `ansible.posix`, `community.general`, `community.postgresql`, `community.redis` where suitable, and purpose-built roles. Pin collection versions in `collections/requirements.yml`.
- **Git/VCS deployment** (`puppetlabs-vcsrepo`): Use `ansible.builtin.git`, with explicit ownership, revision, update policy, and deployment credentials.
- **HAProxy configuration** (`concat`, templates, firewall): Use `ansible.builtin.template`, `copy`, handlers, and `ansible.posix.firewalld`/`ufw` according to the target OS. Preserve generated backend fragments or consolidate them into a validated template.
- **APT/PGDG repository management** (`puppetlabs-apt`): Use `ansible.builtin.apt_repository`, signed key handling, package pinning, and Red Hat equivalents if PostgreSQL is deployed on both OS families.
- **Redis Puppet resource/provider** (`puppet-redis`): Implement explicit package, config, service, persistence, and firewall tasks. Confirm whether the intended deployment is Redis replication, Sentinel, or cluster; the current profile exposes node discovery but the reviewed entrypoint does not establish cluster orchestration.
- **PuppetDB discovery** (`puppetdb_query_stub`): Replace with authoritative Ansible inventory, dynamic inventory, service discovery, or a precomputed backend/node variable. Do not query configuration management state implicitly at runtime.
- **Puppet plans/tasks/custom types**: Convert the base utility task and plans into Ansible ad hoc/runbook operations, roles, or Ansible Runner workflows. Custom validation types become `assert` tasks and variable schema validation.
- **Systemd and application lifecycle**: Use `ansible.builtin.systemd_service` handlers and an explicit deployment strategy. Preserve the current ordering and decide whether migrations should run once per deployment rather than once per host.

### Security Considerations

- **Plaintext and test credentials**: `data/common.yaml` contains test HAProxy, database, Redis, and application secret values. It also contains a default Redis password in the module and `secret_key` defaults to `changeme`. Treat all exposed values as compromised test credentials, rotate them, and move production values to Ansible Vault or an external secret manager.
- **Encrypted-looking values**: Module data contains `ENC[PKCS7,...]` values for the application database password and HAProxy stats password. These are Puppet/Hiera-style ciphertext placeholders, not automatically consumable by Ansible. Identify the actual PKCS7 key/decryption workflow and re-encrypt secrets with Ansible Vault or the approved enterprise backend.
- **Application secrets per module**: `profile_app_stack` uses `db_password` and `secret_key`, writes an application `.env` with mode `0600`, and passes `DATABASE_URL` to migrations. Preserve least privilege, file modes, process visibility controls, and avoid command-line secret leakage.
- **HAProxy credentials and TLS**: `profile_haproxy` exposes a stats username/password and references certificate/key directories. Validate that private keys are deployed separately with restrictive ownership/mode, enable TLS intentionally, and protect or disable the stats endpoint. Confirm cipher and minimum TLS-version policy.
- **Redis exposure**: The reviewed Redis template binds to `0.0.0.0` and uses `requirepass`. Restrict bind addresses and firewall access, use ACLs/TLS where supported, protect configuration backups, and ensure passwords are not logged or rendered into world-readable files.
- **SSH and system hardening**: Global data disables root SSH login and sets client-alive interval, but the corresponding SSH profile is not visible in the reviewed module inventory. Confirm whether those variables are consumed; implement and test hardening explicitly rather than assuming they are active.
- **File permissions and service accounts**: Preserve root-owned configuration, HAProxy mode `0640`, application `.env` mode `0600`, dedicated app user/group, and non-root service execution. Add Ansible assertions for ownership and modes.
- **Supply chain**: Pin Ansible collections, repository revisions, package repositories, and application dependencies. Validate repository TLS/signing and avoid unverified remote scripts.

### Technical Challenges

- **Hiera precedence translation**: The source combines root and module Hiera files, per-node data, OS, environment, and deep hash merges. Build a variable precedence matrix before coding; map production/staging and node-specific HAProxy files to inventories and `host_vars`/`group_vars`.
- **Cross-platform behavior**: Metadata spans Ubuntu/Debian and Red Hat/Rocky. Package names, repository setup, firewall providers, service names, and paths must be tested on both families; do not assume the Ubuntu Vagrant test validates Rocky behavior.
- **HAProxy topology and reload safety**: Deep-merged backend maps generate multiple configuration fragments and service notifications. Add `haproxy -c` validation before reload, preserve atomic writes, and test backend health-check, stats, TLS, error-page, and stick-table behavior.
- **Application deployment idempotency**: The current `pip freeze | diff` check, Git `latest` behavior, and refresh-only migration semantics require careful redesign. Use a requirements lock strategy, release directories or a controlled checkout, notify handlers only on changes, and gate migrations with an explicit deployment flag/lock.
- **Redis semantics are incomplete**: The class queries PuppetDB but the reviewed init class only contains the install class; cluster formation, replication, or Sentinel behavior is not evident. Establish the intended architecture and acceptance tests before implementing an Ansible Redis role.
- **Implicit class composition**: `role` and `profile` classes, plus ordering arrows and containment, encode behavior not visible in one module entrypoint. Build a dependency graph and reproduce it in play ordering, role dependencies, handlers, and `serial`/rolling deployment controls.
- **Test divergence**: Vagrant uses Ubuntu 24.04 while CI/container testing uses Rocky Linux 9 and Puppet 8. Create Molecule scenarios for both OS families and include service/config validation rather than only syntax checks.
- **Repository/application boundary**: `site.pp` creates a local test repository before deploying the app. In production, the application source and infrastructure repository should be separate inputs; keep this fixture only in integration tests.

### Migration Order

1. **Establish Ansible foundation and test matrix**: Create inventories for staging/production, role/collection pins, Vault integration, linting, Molecule scenarios, and variable precedence documentation.
2. **base_utils and host baseline**: Migrate packages, MOTD, assertions, service-check operations, and any confirmed SSH/logging/NTP baseline. This is low-risk and establishes conventions.
3. **profile_postgresql**: Implement repository/package/service management and validate PostgreSQL 15 availability, service startup, and local connectivity. Keep database credentials outside role defaults.
4. **profile_redis_cluster**: First resolve whether the target is standalone Redis, replication, Sentinel, or cluster. Then implement secure configuration and controlled rolling restart behavior.
5. **profile_haproxy**: Migrate topology variables, templates, firewall, stats, TLS, custom errors, and optional discovery. Validate configuration before every reload and test production-like backend maps.
6. **profile_app_stack**: Migrate the application user, Git checkout, virtualenv/dependencies, `.env`, systemd unit, health check, logging, and Alembic migration lifecycle. Integrate only after PostgreSQL and the service dependency contract are tested.
7. **Roles/site composition and cutover**: Map `role::*` classes to inventory groups/playbooks, run parallel Puppet/Ansible convergence in staging, compare rendered configs and service health, then perform a staged production cutover with rollback.

### Assumptions

- Puppet modules are the source of truth; no separate production inventory or external Puppet server configuration was provided.
- `site-modules/profile` and `site-modules/role` are site class libraries rather than complete standalone Puppet modules because they lack `manifests/init.pp` and metadata files.
- The five directories with metadata and main classes are treated as the primary migration modules; `puppetdb_query_stub` and the site class libraries are supporting migration units.
- The root and module Hiera files may contain illustrative/test data. Production values, real keys, and the PKCS7 decryption key were not provided.
- The `ENC[PKCS7,...]` strings are assumed to be encrypted placeholders; their actual decryption mechanism must be confirmed.
- PostgreSQL is intended to be version 15, but database creation, users, extensions, replication, backups, and schema ownership are not fully defined in the reviewed entrypoint.
- Redis “cluster” is a naming convention until its actual topology and failover requirements are confirmed.
- HAProxy discovery behavior and the source of dynamic backend data must be confirmed; static Hiera backend maps are currently visible.
- Cloud provider, DNS automation, certificate authority, monitoring platform, backup platform, and external secret manager are unspecified.
- The timeline assumes access to application, database, network, security, and operations owners for acceptance testing and credential rotation.
- Ansible will manage the target hosts directly and will not retain PuppetDB as a runtime dependency.
- Migration should preserve behavior, not reproduce Puppet implementation details; obsolete or unused variables should be removed after ownership is verified.
- A staged dual-run is feasible. If Puppet and Ansible cannot safely converge the same resources concurrently, use isolated staging hosts or a strict ownership handoff.


## Required Module Verification

The repository tree and reviewed Puppet entrypoints verify the following five required Puppet module directories. Each has its own `manifests/init.pp` and is listed separately above; paths below are exact existing directories, not inferred names.

| Module directory | Primary entrypoint | Verified entrypoint purpose |
|---|---|---|
| `site-modules/base_utils` | `site-modules/base_utils/manifests/init.pp` | Defines class `base_utils`; optionally manages `/etc/motd` from `base_utils/motd.erb` and installs the Hiera-provided utility package list. |
| `site-modules/profile_app_stack` | `site-modules/profile_app_stack/manifests/init.pp` | Defines the application-stack orchestrator; looks up application/database/service parameters, computes the database URL, contains Python/database/app/service/monitoring classes, and enforces their dependency chain. |
| `site-modules/profile_haproxy` | `site-modules/profile_haproxy/manifests/init.pp` | Defines the HAProxy profile; contains install/config/service/firewall classes and conditionally includes discovery, with ordering from installation through configuration/discovery to service. |
| `site-modules/profile_postgresql` | `site-modules/profile_postgresql/manifests/init.pp` | Defines the PostgreSQL profile; orders repository setup, installation, and service management. |
| `site-modules/profile_redis_cluster` | `site-modules/profile_redis_cluster/manifests/init.pp` | Defines the Redis profile; accepts port/password/memory settings, queries PuppetDB for Redis-role nodes, and contains the Redis installation class. |

No Chef `recipes/default.rb`, PowerShell `.psd1`, or BladeLogic `blexport.xml` modules are present in the supplied repository tree. The `site-modules/profile` and `site-modules/role` directories are valid Puppet site-class libraries but do not contain `manifests/init.pp`; they are therefore correctly treated as composition/supporting code rather than additional required module entries. `site-modules/puppetdb_query_stub` likewise has no `manifests/init.pp` and is documented as supporting Puppet code.
