---
source-path: site-modules/profile_app_stack
---

# Migration Plan: profile_app_stack

**TLDR**: `profile_app_stack` deploys the `test-app` Python application from `file:///tmp/test-app-repo` at revision `master` under `/opt/test-app`, using runtime user and group `appuser`. It creates a Python virtual environment, installs application dependencies, renders environment and systemd configuration, initializes and migrates a local PostgreSQL database, installs backup and health-check jobs, and configures production-only Prometheus resources. The resolved application listens on port `8000`, uses PostgreSQL at `localhost:5432`, runs two synchronous workers, and uses Redis and HAProxy through surrounding profiles.

## Service Type and Instances

**Service Type**: Python application service with PostgreSQL integration, systemd supervision, scheduled backups, health checks, and optional Prometheus monitoring.

**Configured Instances**:

- **`test-app`**: Python application instance
  - Location/Path: `/opt/test-app`
  - Port/Socket: `8000`
  - Runtime user/group: `appuser` / `appuser`
  - Repository: `file:///tmp/test-app-repo`
  - Revision: `master`
  - Database: `testdb` at `localhost:5432`
  - Database user: `testuser`
  - Worker count/class: `2` / `sync`
  - Maximum requests: `1000`
  - Graceful timeout: `30`
  - Log level: `info`
  - Log directory: `/var/log/test-app`
  - Python interpreter: `python3`
  - Python package override list: empty
  - Service unit: `/etc/systemd/system/test-app.service`

- **Local PostgreSQL instance**: enabled because `db_host == 'localhost'`
  - Database name: `testdb`
  - Port: `5432`
  - Database user: `testuser`
  - Password: supplied by `profile_app_stack::db_password`; secret value omitted and must be stored in Vault or an external secret manager

- **Prometheus node exporter**: virtual package and service resources are declared in all environments; concrete resources are realized only when the Puppet `environment` fact is `production`.

- **Prometheus Pushgateway**: virtual package and cron resources are declared in all environments; concrete resources are realized only when the Puppet `environment` fact is `production`.

## File Structure

```text
### Manifests

- site-modules/role/manifests/app_server.pp
- site-modules/profile/manifests/base/base.pp
- site-modules/profile/manifests/loadbalancer/haproxy.pp
- site-modules/profile/manifests/app/stack.pp
- site-modules/profile/manifests/cache/redis.pp
- site-modules/profile_app_stack/manifests/init.pp
- site-modules/profile_app_stack/manifests/python.pp
- site-modules/profile_app_stack/manifests/database.pp
- site-modules/profile_app_stack/manifests/app.pp
- site-modules/profile_app_stack/manifests/service.pp
- site-modules/profile_app_stack/manifests/monitoring.pp
- site-modules/profile_postgresql/manifests/init.pp
- site-modules/profile_postgresql/manifests/repo.pp
- site-modules/profile_postgresql/manifests/install.pp
- site-modules/profile_postgresql/manifests/service.pp
- migration-dependencies/apt/manifests/init.pp
- migration-dependencies/apt/manifests/update.pp
- migration-dependencies/apt/manifests/setting.pp
- migration-dependencies/apt/manifests/keyring.pp
- migration-dependencies/apt/manifests/key.pp
- migration-dependencies/apt/manifests/source.pp
- migration-dependencies/apt/manifests/pin.pp

### Templates

- site-modules/profile_app_stack/templates/logrotate.conf.erb
- site-modules/profile_app_stack/templates/app.env.erb
- site-modules/profile_app_stack/templates/app.service.epp

### Data

- data/common.yaml
- data/environment/production.yaml
- data/environment/staging.yaml
- site-modules/profile_app_stack/data/common.yaml
- site-modules/profile_app_stack/data/environment/production.yaml
- site-modules/profile_app_stack/data/environment/staging.yaml
```

## Module Explanation

The module performs operations in this order:

1. **`role::app_server`** (`site-modules/role/manifests/app_server.pp`):
   - Includes `profile::base::base`, `profile::loadbalancer::haproxy`, `profile::app::stack`, and `profile::cache::redis`.

2. **`profile::base::base`** (`site-modules/profile/manifests/base/base.pp`):
   - Conditionally includes `base_utils` when `manage_utils` is enabled.
   - On Linux, conditionally manages `chrony` and `chronyd` when `manage_ntp` is enabled.
   - On Linux, conditionally manages `rsyslog` and `rsyslog` service when `manage_syslog` is enabled.
   - Uses `facts['kernel']` to identify Linux systems.
   - Exact resource attributes must be recovered from the original manifest.

3. **`profile::loadbalancer::haproxy`** (`site-modules/profile/manifests/loadbalancer/haproxy.pp`):
   - Includes `profile_haproxy`.
   - Uses `fact('environment')` for environment-specific behavior.
   - The included class implementation was not analyzed and must be recovered separately.

4. **`profile::app::stack`** (`site-modules/profile/manifests/app/stack.pp`):
   - Includes `profile_app_stack`.

5. **`profile::cache::redis`** (`site-modules/profile/manifests/cache/redis.pp`):
   - Includes `profile_redis_cluster`.
   - The included class implementation was not analyzed.

6. **`profile_app_stack`** (`site-modules/profile_app_stack/manifests/init.pp`):
   - Includes, in order:
     - `profile_app_stack::python`
     - `profile_app_stack::database`
     - `profile_app_stack::app`
     - `profile_app_stack::service`
     - `profile_app_stack::monitoring`
   - Ordering:
     - `profile_app_stack::python -> profile_app_stack::database`
     - `profile_app_stack::database -> profile_app_stack::app`
     - `profile_app_stack::app ~> profile_app_stack::service`
     - `profile_app_stack::service -> profile_app_stack::monitoring`
   - Application changes notify the service class. Ansible must reproduce this with handlers.

7. **`profile_app_stack::python`** (`site-modules/profile_app_stack/manifests/python.pp`):
   - Installs packages derived from `python_packages`; expanded package names were not exposed and must be recovered from the original data.
   - Creates group `appuser`.
   - Creates user `appuser`.
   - Creates the resolved log directory `/var/log/test-app`; owner, group, mode, and exact resource attributes must be recovered.
   - Renders `site-modules/profile_app_stack/templates/logrotate.conf.erb` to `/etc/logrotate.d/test-app`.
   - Logrotate template loop count: one render.

8. **`profile_app_stack::database`** (`site-modules/profile_app_stack/manifests/database.pp`):
   - Evaluates `db_host`.
   - Because `db_host` is `localhost`, includes `profile_postgresql`.
   - Creates database user, database, and grants through `create_db_user`, `create_database`, and `grant_db_privileges`.
   - Configures `/usr/local/bin/db-backup.sh`.
   - Configures `database_backup`.
   - Exact commands, idempotence checks, environment, ownership, modes, schedule, and user must be recovered from the original manifest.

9. **`profile_postgresql`** (`site-modules/profile_postgresql/manifests/init.pp`):
   - Includes `profile_postgresql::repo`, `profile_postgresql::install`, and `profile_postgresql::service`.
   - Orders repository configuration before package installation and service management.

10. **`profile_postgresql::repo`** (`site-modules/profile_postgresql/manifests/repo.pp`):
    - Includes `apt`.
    - Configures `apt::source 'pgdg'`.
    - May create `apt::key`, `apt::keyring`, `apt::setting`, and `apt::pin` resources.
    - May run `apt_update` when update frequency and `apt_update_last_success` require it.
    - Repository URL, release, signing keys, proxy values, and file attributes must be recovered from the original data.

11. **`apt` dependency** (`migration-dependencies/apt/manifests/init.pp`):
    - Handles operating-system family, update frequency, timeout, retries, source-list purging, preference purging, apt configuration purging, proxy, authentication, and pin configuration.
    - Includes `apt::update`, `apt::setting`, `apt::keyring`, `apt::key`, `apt::source`, and `apt::pin`.
    - Manages `sources.list`, `sources.list.d`, `preferences`, `preferences.d`, and `apt.conf.d`.
    - Creates `/etc/apt/auth.conf` when authentication management is enabled.
    - Installs `gnupg` for Debian or Ubuntu when apt pin management requires it.

12. **`apt::update`** (`migration-dependencies/apt/manifests/update.pp`):
    - Runs `apt_update` only when `_kick_apt` is true.
    - Supports `always`, integer seconds, `hourly`, `daily`, `weekly`, and default update-frequency behavior.
    - Uses `facts['apt_update_last_success']`.

13. **`apt::setting`** (`migration-dependencies/apt/manifests/setting.pp`):
    - Conditionally manages `conf-proxy` and `conf-update-stamp`.

14. **`apt::keyring`** (`migration-dependencies/apt/manifests/keyring.pp`):
    - Iterates over `$keyrings.each |$key, $data|`.
    - No keyring entries were supplied, so the resolved loop runs zero times; no concrete key names can be expanded.

15. **`apt::key`** (`migration-dependencies/apt/manifests/key.pp`):
    - Manages repository signing keys when configured.
    - Exact key resources and values must be recovered from the original manifest and data.

16. **`apt::source`** (`migration-dependencies/apt/manifests/source.pp`):
    - Creates repository source-list files and may create signing-key, keyring, preference, and pin resources.
    - The `pgdg` source is consumed by `profile_postgresql::repo`.

17. **`apt::pin`** (`migration-dependencies/apt/manifests/pin.pp`):
    - Generates apt preference or pin configuration for repository packages.
    - Its output is related to `apt::source 'pgdg'` and must be migrated together with repository configuration.
    - Exact pin names, packages, priorities, and file paths must be recovered from the original manifest.

18. **`profile_postgresql::install`** (`site-modules/profile_postgresql/manifests/install.pp`):
    - Installs packages from `profile_postgresql::package_names`.
    - Installs `libpq-dev`.
    - Exact package list and ensure attributes must be recovered where not exposed.

19. **`profile_postgresql::service`** (`site-modules/profile_postgresql/manifests/service.pp`):
    - Manages the resolved PostgreSQL service.
    - Service title, ensure, enablement, restart, and status attributes must be recovered from the original manifest.

20. **`profile_app_stack::app`** (`site-modules/profile_app_stack/manifests/app.pp`):
    - Creates `/opt/test-app`.
    - Checks out `file:///tmp/test-app-repo` at revision `master`.
    - Creates the application virtual environment using `python3`.
    - Installs requirements.
    - The `pip_packages` condition is false because the list is empty; the package loop runs zero times.
    - Renders `site-modules/profile_app_stack/templates/app.env.erb` to `/opt/test-app/.env`.
    - Creates `/usr/local/bin/app-healthcheck.sh`.
    - Runs database migrations.
    - Exact commands, refresh conditions, ownership, modes, and script content must be recovered from the original manifest.

21. **`profile_app_stack::service`** (`site-modules/profile_app_stack/manifests/service.pp`):
    - Renders `site-modules/profile_app_stack/templates/app.service.epp` to `/etc/systemd/system/test-app.service`.
    - Runs `systemd_daemon_reload`.
    - Manages service `test-app`.
    - Exact service ensure, enablement, restart, status, unit dependencies, and command attributes must be recovered.
    - Application changes notify a handler that reloads systemd and restarts or reloads `test-app` as appropriate.

22. **`profile_app_stack::monitoring`** (`site-modules/profile_app_stack/manifests/monitoring.pp`):
    - Declares virtual package `prometheus-node-exporter`.
    - Declares virtual service `prometheus-node-exporter`.
    - Declares virtual package `prometheus-pushgateway`.
    - Declares virtual cron `push_app_metrics`.
    - When `facts['environment'] == 'production'`, realizes all four resources.
    - In non-production environments, these concrete resources are not realized.
    - Always creates `app_health_check`; schedule, command, user, and environment must be recovered from the original manifest.

## Variables

**Variable Flow Summary**: 21 application keys are defined in `data/common.yaml`; 22 application-related keys are defined in module common data; production and staging module data provide environment overrides. Root control-repository common data has effective priority over module defaults in the supplied deployment. Additional non-application keys are defined in root common and environment data.

### Variable Definitions

#### `data/common.yaml` — root common data

Migration note: authoritative root defaults for the supplied full deployment. Secret values are supplied as plaintext test-data entries in this source and must not be copied; replace them with Vault or an external secret manager.

- `profile_app_stack::app_name`: `test-app` (type: string) → `app_stack_app_name`
- `profile_app_stack::app_repo`: `file:///tmp/test-app-repo` (type: string) → `app_stack_app_repo`
- `profile_app_stack::app_revision`: `master` (type: string) → `app_stack_app_revision`
- `profile_app_stack::app_port`: `8000` (type: integer) → `app_stack_app_port`
- `profile_app_stack::app_dir`: `/opt/test-app` (type: string) → `app_stack_app_dir`
- `profile_app_stack::app_user`: `appuser` (type: string) → `app_stack_app_user`
- `profile_app_stack::app_group`: `appuser` (type: string) → `app_stack_app_group`
- `profile_app_stack::db_host`: `localhost` (type: string) → `app_stack_db_host`
- `profile_app_stack::db_port`: `5432` (type: integer) → `app_stack_db_port`
- `profile_app_stack::db_name`: `testdb` (type: string) → `app_stack_db_name`
- `profile_app_stack::db_user`: `testuser` (type: string) → `app_stack_db_user`
- `profile_app_stack::db_password`: plaintext test-data secret; literal value omitted (type: string) → `app_stack_db_password`
- `profile_app_stack::worker_count`: `2` (type: integer) → `app_stack_worker_count`
- `profile_app_stack::worker_class`: `sync` (type: string) → `app_stack_worker_class`
- `profile_app_stack::max_requests`: `1000` (type: integer) → `app_stack_max_requests`
- `profile_app_stack::graceful_timeout`: `30` (type: integer) → `app_stack_graceful_timeout`
- `profile_app_stack::log_dir`: `/var/log/test-app` (type: string) → `app_stack_log_dir`
- `profile_app_stack::log_level`: `info` (type: string) → `app_stack_log_level`
- `profile_app_stack::secret_key`: plaintext test-data secret; literal value omitted (type: string) → `app_stack_secret_key`
- `profile_app_stack::python_version`: `python3` (type: string) → `app_stack_python_version`
- `profile_app_stack::pip_packages`: `[]` (type: array) → `app_stack_pip_packages`

#### `site-modules/profile_app_stack/data/common.yaml` — module defaults

Migration note: defaults used when no higher-priority control-repository value exists. This file contains 22 keys. It does not define `profile_app_stack::secret_key`.

- `profile_app_stack::app_name`: value not supplied (type: string) → `app_stack_app_name`
- `profile_app_stack::app_repo`: value not supplied (type: string) → `app_stack_app_repo`
- `profile_app_stack::app_revision`: value not supplied (type: string) → `app_stack_app_revision`
- `profile_app_stack::app_port`: value not supplied (type: integer) → `app_stack_app_port`
- `profile_app_stack::app_dir`: value not supplied (type: string) → `app_stack_app_dir`
- `profile_app_stack::app_user`: value not supplied (type: string) → `app_stack_app_user`
- `profile_app_stack::app_group`: value not supplied (type: string) → `app_stack_app_group`
- `profile_app_stack::python_version`: value not supplied (type: string) → `app_stack_python_version`
- `profile_app_stack::pip_packages`: value not supplied (type: array) → `app_stack_pip_packages`
- `profile_app_stack::db_host`: value not supplied (type: string) → `app_stack_db_host`
- `profile_app_stack::db_port`: value not supplied (type: integer) → `app_stack_db_port`
- `profile_app_stack::db_name`: value not supplied (type: string) → `app_stack_db_name`
- `profile_app_stack::db_user`: value not supplied (type: string) → `app_stack_db_user`
- `profile_app_stack::db_password`: encrypted EYAML value; literal omitted (type: string) → `app_stack_db_password`
- `profile_app_stack::worker_count`: value not supplied (type: integer) → `app_stack_worker_count`
- `profile_app_stack::worker_class`: value not supplied (type: string) → `app_stack_worker_class`
- `profile_app_stack::max_requests`: value not supplied (type: integer) → `app_stack_max_requests`
- `profile_app_stack::graceful_timeout`: value not supplied (type: integer) → `app_stack_graceful_timeout`
- `profile_app_stack::log_dir`: value not supplied (type: string) → `app_stack_log_dir`
- `profile_app_stack::log_level`: value not supplied (type: string) → `app_stack_log_level`
- `profile_app_stack::log_max_size`: value not supplied (type: string; unused by supplied manifests) → `app_stack_log_max_size`
- `profile_app_stack::log_rotate_count`: value not supplied (type: integer; unused by supplied manifests) → `app_stack_log_rotate_count`

Ansible destination: `defaults/main.yml`.

#### `site-modules/profile_app_stack/data/environment/production.yaml`

Migration note: production overrides for isolated module behavior; root common values remain effective in the supplied full-deployment hierarchy.

- `profile_app_stack::app_revision`: `v2.4.1` (type: string) → `app_stack_app_revision`
- `profile_app_stack::worker_count`: `8` (type: integer) → `app_stack_worker_count`
- `profile_app_stack::max_requests`: `5000` (type: integer) → `app_stack_max_requests`
- `profile_app_stack::log_level`: `warning` (type: string) → `app_stack_log_level`
- `profile_app_stack::db_host`: `db-primary.prod.internal` (type: string) → `app_stack_db_host`
- `profile_app_stack::db_port`: `5432` (type: integer) → `app_stack_db_port`
- `profile_app_stack::secret_key`: encrypted secret; literal omitted (type: string) → `app_stack_secret_key`

Ansible destination: `group_vars/production.yml`.

#### `site-modules/profile_app_stack/data/environment/staging.yaml`

Migration note: staging overrides for isolated module behavior; root common values remain effective in the supplied full-deployment hierarchy.

- `profile_app_stack::app_revision`: `main` (type: string) → `app_stack_app_revision`
- `profile_app_stack::worker_count`: `1` (type: integer) → `app_stack_worker_count`
- `profile_app_stack::max_requests`: `100` (type: integer) → `app_stack_max_requests`
- `profile_app_stack::log_level`: `debug` (type: string) → `app_stack_log_level`
- `profile_app_stack::db_host`: `localhost` (type: string) → `app_stack_db_host`
- `profile_app_stack::secret_key`: non-production test secret; literal omitted (type: string) → `app_stack_secret_key`

Ansible destination: `group_vars/staging.yml`.

#### Additional root Hiera data

Migration note: these non-application keys are included in the migration input and must be mapped to the corresponding Ansible role or explicitly excluded after review. Exact values were not supplied in the analyzed summary; secret values are omitted.

- `ntp::servers`: value not supplied (type: array) → NTP role variables
- `ssh::client_alive_interval`: value not supplied (type: integer) → SSH role variables
- `ssh::permit_root_login`: value not supplied (type: boolean/string) → SSH role variables
- `syslog::server`: value not supplied (type: string) → syslog role variables
- `syslog::facility`: value not supplied (type: string) → syslog role variables
- `profile_haproxy::package_name`: value not supplied (type: string) → HAProxy role variables
- `profile_haproxy::stats_password`: secret value omitted (type: string) → HAProxy Vault variable
- `profile_haproxy::firewall_provider`: value not supplied (type: string) → firewall/HAProxy role variables
- `profile_haproxy::extra_packages`: value not supplied (type: array) → HAProxy role variables
- `profile_haproxy::ssl_enabled`: value not supplied (type: boolean) → HAProxy role variables
- `profile_haproxy::stick_table_enabled`: value not supplied (type: boolean) → HAProxy role variables
- `profile_postgresql::version`: value not supplied (type: string) → PostgreSQL role variables
- `profile_redis_cluster::redis_password`: secret value omitted (type: string) → Redis Vault variable
- `profile_redis_cluster::maxmemory_mb`: value not supplied (type: integer) → Redis role variables

Root environment files also contain NTP and syslog data. These must be mapped to environment-specific Ansible variables rather than omitted.

### Variable Migration Summary

- **Common defaults**: 21 application variables in `data/common.yaml`.
- **Module defaults**: 22 variables in `site-modules/profile_app_stack/data/common.yaml`.
- **OS-specific variables**: none reported for the application stack.
- **Environment-specific variables**: seven production overrides and six staging overrides in module environment data, plus NTP and syslog values in root environment data.
- **Host-specific variables**: none reported.
- **Encrypted or sensitive variables**: module EYAML database password, module production application secret, root plaintext test database password and application secret, HAProxy statistics password, and Redis password. All must be replaced or stored in Vault/external secret management.
- **Additional role variables**: NTP, SSH, syslog, HAProxy, PostgreSQL, and Redis keys listed above.

### Cross-Level Overrides

- Application keys are defined in `data/common.yaml` and module common data.
- Environment overrides are defined in module production and staging data.
- Root control-repository values have higher effective priority than module defaults in the supplied deployment.
- Root environment files contain no application overrides affecting the resolved `test-app` values.
- Scalar application values use priority/first-value behavior; no hash or deep merge behavior was reported.

### Merge Strategy Notes

- Variables using `hash` merge: none reported for this application.
- Variables using `deep` merge: none reported for this application.
- Variables using `first` or priority behavior: application scalar values, with root control-repository data taking precedence.

## Credentials

Secret values are omitted. Store sensitive values in Ansible Vault or an external secret manager, and use `no_log: true` for provisioning and secret-rendering tasks.

### Application database credentials

- Purpose: authenticate the application and PostgreSQL provisioning commands.
- Supplied/retrieved value:
  - `profile_app_stack::db_password`
  - Puppet class parameter `$db_password`
  - Application data reference `profile_app_stack.db_password`
- Source locations:
  - Root `data/common.yaml`: plaintext test-data entry; do not copy.
  - Module common data: encrypted EYAML value.
- Consumers:
  - `profile_app_stack::database`
  - `exec 'create_db_user'`
  - `exec 'create_database'`
  - `exec 'grant_db_privileges'`
  - `/opt/test-app/.env`
  - `site-modules/profile_app_stack/templates/app.env.erb`
- Known non-secret connection details:
  - Host: `localhost`
  - Port: `5432`
  - Database: `testdb`
  - User: `testuser`
- Ansible variable: `app_stack_db_password`.
- Migration: retrieve from Vault/external secret management; do not retain the root test value.

### Application secret/signing key

- Purpose: application cryptographic signing or secret-key configuration.
- Supplied/retrieved value:
  - `profile_app_stack::secret_key`
  - Puppet class parameter `$secret_key`
  - Application data reference `profile_app_stack.secret_key`
- Source locations:
  - Root `data/common.yaml`: plaintext test-data entry; literal omitted.
  - Module production data: encrypted value.
  - Module staging data: non-production test secret; literal omitted.
- Consumer:
  - `/opt/test-app/.env`
  - `site-modules/profile_app_stack/templates/app.env.erb`
- Ansible variable: `app_stack_secret_key`.
- Migration: retrieve from Vault/external secret management and restrict `.env` permissions.

### HAProxy statistics password

- Purpose: HAProxy statistics authentication.
- Hiera key: `profile_haproxy::stats_password`.
- Source: root common data; literal omitted.
- Consumer: surrounding `profile_haproxy` implementation, which was not analyzed.
- Ansible migration: store in Vault and recover the exact HAProxy consumer configuration.

### Redis credentials and TLS references

The supplied scope only proves that `profile::cache::redis` includes `profile_redis_cluster`; the detailed Redis expressions are unverified because that class was not analyzed.

- Hiera key `profile_redis_cluster::redis_password`: sensitive supplied input; literal omitted; migrate to Vault.
- Hiera key `profile_redis_cluster::maxmemory_mb`: non-secret Redis configuration input.
- Unverified expressions requiring separate analysis:
  - `$redis::masterauth`, `$masterauth`, `redis.masterauth`
  - `$redis::requirepass`, `$requirepass`, `redis.requirepass`
  - `$redis::sentinel::auth_pass`, `$auth_pass`, `redis.sentinel.auth_pass`
  - `$redis::sentinel::requirepass`, `$sentinel_requirepass`, `redis.sentinel.requirepass`
  - `$redis::tls_key_file`, `$redis::instance::tls_key_file`, `$redis::sentinel::tls_key_file`, `tls_key_file`
  - `$redis::tls_cert_file`, `$redis::tls_ca_cert_file`, `$redis::tls_ca_cert_dir`
  - `$redis::sentinel::tls_cert_file`, `$redis::sentinel::tls_ca_cert_file`, `$redis::sentinel::tls_ca_cert_dir`
  - `tls_cert_file`, `tls_ca_cert_file`, `tls_ca_cert_dir`
- TLS paths are references to separately deployed protected files, not secret values themselves.

## Custom Types and Providers

No custom types, providers, facts, or functions were detected.

## Dependencies

**External Puppet module dependencies**:

- `puppetlabs-stdlib` `9.7.0`
- `puppetlabs-concat` `9.0.2`
- `puppetlabs-firewall` `8.1.3`
- `puppetlabs-vcsrepo` `6.1.0`
- `puppet-redis` `11.0.0`
- `puppet-systemd` `7.1.0`
- `puppetlabs-inifile` `6.1.1`
- `puppetlabs-apt` `9.4.0`

**System package dependencies**:

- Packages represented by the resolved Python package list
- `libpq-dev`
- Packages represented by `profile_postgresql::package_names`
- `chrony` when Linux NTP management is enabled
- `rsyslog` when Linux syslog management is enabled
- `gnupg` when apt pin management is enabled on Debian or Ubuntu
- `prometheus-node-exporter` in production
- `prometheus-pushgateway` in production

**Service dependencies**:

- Python setup precedes database setup.
- Database setup precedes application deployment.
- PostgreSQL repository setup precedes PostgreSQL package installation.
- PostgreSQL package installation precedes PostgreSQL service management.
- Application changes notify systemd reload and application service restart/reload.
- Application service setup precedes monitoring.
- systemd daemon reload is required after the unit file changes.

## Puppet Facts Used

- `facts['kernel']`: determines whether Linux-specific chrony and rsyslog resources are created.
- `facts['os']['family']`: controls Debian-family apt handling.
- `facts['os']['name']`: controls Debian versus Ubuntu `gnupg` behavior.
- `facts['os']['distro']['codename']`: contributes to apt repository release construction.
- `facts['apt_update_last_success']`: determines whether `apt_update` executes.
- `facts['environment']`: controls production realization of Prometheus resources.
- `fact('environment')`: selects environment-specific HAProxy behavior.

## Template Conversion Notes

### `site-modules/profile_app_stack/templates/logrotate.conf.erb`

- Rendered once to `/etc/logrotate.d/test-app`.
- References four variables.
- Convert ERB interpolation to Jinja2.
- Preserve the resolved log directory `/var/log/test-app`, application name, rotation size, rotation count, compression, post-rotation behavior, ownership, and mode.
- Any unavailable template variable names or logic must be recovered from the original template.

### `site-modules/profile_app_stack/templates/app.env.erb`

- Rendered once to `/opt/test-app/.env`.
- References eight variables and contains four logic blocks.
- Known non-secret inputs:
  - Application name: `test-app`
  - Database host: `localhost`
  - Database port: `5432`
  - Database name: `testdb`
  - Database user: `testuser`
  - Log level: `info`
- Sensitive inputs are the database password and application secret; values must not be exposed.
- Convert all four Ruby logic blocks to explicit Jinja2 conditionals.
- Restrict the rendered file to the required application user/group and permissions.
- Use `no_log: true` where supported.

### `site-modules/profile_app_stack/templates/app.service.epp`

- Rendered once to `/etc/systemd/system/test-app.service`.
- References twelve variables and contains two logic blocks.
- Known values:
  - Application name: `test-app`
  - Application directory: `/opt/test-app`
  - Application user: `appuser`
  - Worker count: `2`
  - Worker class: `sync`
  - Maximum requests: `1000`
  - Graceful timeout: `30`
  - Application port: `8000`
  - Log level: `info`
- Preserve the exact `ExecStart`, environment-file reference, port binding, timeout, restart policy, worker arguments, and unit dependencies from the original EPP.
- Convert both logic blocks to Jinja2 conditionals.

## Checks for the Migration

**Files to verify**:

- `site-modules/role/manifests/app_server.pp`
- `site-modules/profile/manifests/base/base.pp`
- `site-modules/profile/manifests/loadbalancer/haproxy.pp`
- `site-modules/profile/manifests/app/stack.pp`
- `site-modules/profile/manifests/cache/redis.pp`
- `site-modules/profile_app_stack/manifests/init.pp`
- `site-modules/profile_app_stack/manifests/python.pp`
- `site-modules/profile_app_stack/manifests/database.pp`
- `site-modules/profile_app_stack/manifests/app.pp`
- `site-modules/profile_app_stack/manifests/service.pp`
- `site-modules/profile_app_stack/manifests/monitoring.pp`
- `site-modules/profile_postgresql/manifests/init.pp`
- `site-modules/profile_postgresql/manifests/repo.pp`
- `site-modules/profile_postgresql/manifests/install.pp`
- `site-modules/profile_postgresql/manifests/service.pp`
- `migration-dependencies/apt/manifests/init.pp`
- `migration-dependencies/apt/manifests/update.pp`
- `migration-dependencies/apt/manifests/setting.pp`
- `migration-dependencies/apt/manifests/keyring.pp`
- `migration-dependencies/apt/manifests/key.pp`
- `migration-dependencies/apt/manifests/source.pp`
- `migration-dependencies/apt/manifests/pin.pp`
- `data/common.yaml`
- `data/environment/production.yaml`
- `data/environment/staging.yaml`
- `site-modules/profile_app_stack/data/common.yaml`
- `site-modules/profile_app_stack/data/environment/production.yaml`
- `site-modules/profile_app_stack/data/environment/staging.yaml`
- `site-modules/profile_app_stack/templates/logrotate.conf.erb`
- `site-modules/profile_app_stack/templates/app.env.erb`
- `site-modules/profile_app_stack/templates/app.service.epp`

**Service endpoints to check**:

- `test-app`: `localhost:8000`
- PostgreSQL: `localhost:5432`
- Redis: endpoints from the separately analyzed Redis profile
- HAProxy: listener from the separately analyzed HAProxy profile
- Prometheus node exporter: service endpoint from the production monitoring configuration
- Pushgateway: service endpoint from the production monitoring configuration

**Templates rendered**:

- `site-modules/profile_app_stack/templates/logrotate.conf.erb`: one render
- `site-modules/profile_app_stack/templates/app.env.erb`: one render
- `site-modules/profile_app_stack/templates/app.service.epp`: one render

## Pre-flight checks

```bash
# Confirm operating system and package manager
test "$(uname -s)" = "Linux"
command -v apt-get

# Confirm the application repository is available
test -d /tmp/test-app-repo
git --git-dir=/tmp/test-app-repo rev-parse master

# Confirm runtime identity and application path
getent group appuser
getent passwd appuser
test -d /opt/test-app
stat /opt/test-app
test -d /var/log/test-app

# Confirm PostgreSQL availability for the named instance
pg_isready -h localhost -p 5432
systemctl status postgresql

# Confirm application database connectivity and migration prerequisites
# Use Vault-provided credentials without printing them
psql -h localhost -p 5432 -U testuser -d testdb -c 'SELECT 1'
# Validate database user creation, database creation, grants, and migrations

# Validate rendered application configuration
test -f /opt/test-app/.env
test -f /etc/systemd/system/test-app.service
systemd-analyze verify /etc/systemd/system/test-app.service

# Reload and verify the named application service
systemctl daemon-reload
systemctl status test-app

# Validate application endpoint and health check
curl --fail http://127.0.0.1:8000/
test -x /usr/local/bin/app-healthcheck.sh

# Validate logrotate configuration
logrotate --debug /etc/logrotate.conf

# Validate scheduled jobs
crontab -l
# Confirm database_backup and app_health_check schedules and commands
# Confirm push_app_metrics in production

# Production-only monitoring checks
systemctl status prometheus-node-exporter
dpkg-query -W prometheus-pushgateway
# Confirm push_app_metrics execution

# Confirm secret-bearing tasks and templates suppress output
# Verify Ansible no_log coverage for database provisioning and .env rendering
```