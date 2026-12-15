---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys the `fastapi-tutorial` FastAPI application from the `main` branch of `https://github.com/dibanez/fastapi_tutorial.git` into `/opt/fastapi-tutorial`. It installs Python, Git, PostgreSQL dependencies, and application requirements; creates a Python virtual environment and PostgreSQL database; writes `/opt/fastapi-tutorial/.env`; and manages the `fastapi-tutorial` systemd service on port `8000`. The PostgreSQL credential is currently hardcoded in the Chef recipe and must be supplied through Ansible Vault, an AAP credential, or an approved external secret manager during migration.

## Service Type and Instances

**Service Type**: Application Server with a PostgreSQL database dependency

The cookbook supports Ubuntu `>= 18.04` and CentOS `>= 7.0`. Package installation uses separate Fedora/RHEL-family and non-Fedora/RHEL branches.

**Configured Instances**:

- **fastapi-tutorial**: FastAPI application server
  - Location/Path: `/opt/fastapi-tutorial`
  - Repository: `https://github.com/dibanez/fastapi_tutorial.git`
  - Revision: `main`
  - Virtual environment: `/opt/fastapi-tutorial/venv`
  - Service user: `root`
  - Working directory: `/opt/fastapi-tutorial`
  - Port/Socket: `0.0.0.0:8000`
  - Application command: `/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000`
  - Systemd unit: `/etc/systemd/system/fastapi-tutorial.service`
  - Restart policy: `Restart=always`
  - Dependency ordering: `network.target` and `postgresql.service`

- **postgresql**: PostgreSQL service supporting the FastAPI application
  - Database: `fastapi_db`
  - Database owner: `fastapi`
  - Database user: `fastapi`
  - Location/Path: Platform-specific PostgreSQL data directory
  - Port/Socket: PostgreSQL platform-default port; no explicit port or socket path is configured
  - Host: `localhost`
  - Privileges: `fastapi` receives all privileges on `fastapi_db`

No collection attributes or `.each` loops occur in the reachable execution flow.

## File Structure

Only files used by the selected cookbook's reachable execution flow are listed below.

**Recipes:**
```text
cookbooks/fastapi-tutorial/recipes/default.rb
```

**Providers:**
```text
```

No custom resources or provider files are used.

**Templates:**
```text
```

No Chef templates are rendered. Configuration files are created with inline `file` resources.

**Attributes:**
```text
cookbooks/fastapi-tutorial/attributes/default.rb
```

**Files:**
```text
```

No static files are deployed with `cookbook_file` or `remote_file`.

The following repository data bags are explicitly excluded because they are not referenced by the selected cookbook's reachable execution flow:

```text
data_bags/nginx_secrets/site.json
data_bags/nginx_sites/ci.cluster.local.json
data_bags/nginx_sites/status.cluster.local.json
data_bags/nginx_sites/test.cluster.local.json
```

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Installs platform-dependent system packages.
   - On Fedora/RHEL-family systems, installs:
     - `python3`
     - `python3-pip`
     - `git`
     - `postgresql-server`
     - `postgresql-contrib`
     - `libpq-devel`
   - On other supported platforms, installs:
     - `python3`
     - `python3-pip`
     - `python3-venv`
     - `git`
     - `postgresql`
     - `postgresql-contrib`
     - `libpq-dev`
   - Runs `execute[initialize_postgresql]` on Fedora/RHEL-family systems with `postgresql-setup --initdb` when `/var/lib/pgsql/data/PG_VERSION` does not exist. The guard condition should be verified against the source recipe.
   - Creates `/opt/fastapi-tutorial` with `directory[node['fastapi_tutorial']['app_path']]`.
   - Synchronizes `https://github.com/dibanez/fastapi_tutorial.git` at revision `main` into `/opt/fastapi-tutorial` using `git[node['fastapi_tutorial']['app_path']]`.
   - Creates `/opt/fastapi-tutorial/venv` with `execute[create_venv]` using:
     ```bash
     python3 -m venv /opt/fastapi-tutorial/venv
     ```
   - Installs Python dependencies with `execute[install_dependencies]` from:
     ```text
     /opt/fastapi-tutorial/requirements.txt
     ```
     using:
     ```bash
     /opt/fastapi-tutorial/venv/bin/pip install -r /opt/fastapi-tutorial/requirements.txt
     ```
   - Enables and starts `service[postgresql]`.
   - Runs `execute[create_db_user]` as the PostgreSQL administrative operating-system user to create:
     - PostgreSQL role `fastapi`
     - Database `fastapi_db`
     - Owner `fastapi`
     - All privileges on `fastapi_db` for `fastapi`
   - The PostgreSQL role credential must be supplied through the protected variable `postgresql_fastapi_password`. The original shell implementation ignores command failures; the migration should use idempotent PostgreSQL modules instead.
   - Creates `/opt/fastapi-tutorial/.env` with `file[#{node['fastapi_tutorial']['app_path']}/.env]`. The file contains the non-secret application settings:
     ```dotenv
     PROJECT_NAME="FastAPI Tutorial"
     API_VERSION=1.0.0
     ```
     It also contains a `DATABASE_URL` built from the protected PostgreSQL credential and the known connection details: user `fastapi`, host `localhost`, and database `fastapi_db`.
   - Creates `/etc/systemd/system/fastapi-tutorial.service` with `file[/etc/systemd/system/#{service_name}.service]`.
   - The systemd unit runs:
     ```text
     /opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000
     ```
     with working directory `/opt/fastapi-tutorial`, service user `root`, and `Restart=always`. The stated ownership, modes, unit ordering, and full unit contents should be verified against the source recipe before implementation.
   - Immediately notifies `execute[systemd_reload]` when the systemd unit changes.
   - Runs `execute[systemd_reload]` with:
     ```bash
     systemctl daemon-reload
     ```
   - Enables and starts `service[service_name]`, resolved as `fastapi-tutorial`.
   - Iterations: None. No `.each` loops or repeated named instances are present.

## Dependencies

**External cookbook dependencies**: None listed in `metadata.rb`.

**System package dependencies**:

- **Fedora/RHEL family**:
  - `python3`
  - `python3-pip`
  - `git`
  - `postgresql-server`
  - `postgresql-contrib`
  - `libpq-devel`
- **Other supported platforms**:
  - `python3`
  - `python3-pip`
  - `python3-venv`
  - `git`
  - `postgresql`
  - `postgresql-contrib`
  - `libpq-dev`

**Service dependencies**:

- `postgresql`
- `fastapi-tutorial`

**Application dependency installation**:

- Python packages listed in `/opt/fastapi-tutorial/requirements.txt`
- Individual package names and versions are not specified by the cookbook execution tree.

## Credentials

**Detection Summary**: 1 credential detected in 1 source file.

**Source**:
  - **Provider**: Hardcoded in the Chef source; no external provider is configured
  - **URL**: None
  - **Path**: None
  - **Referenced data bags**: None
  - **Chef Vault or encrypted data bag usage**: None detected
  - **CyberArk or Conjur usage**: None detected
  - **Environment-variable secret lookup**: None detected

### PostgreSQL database password

- **Variable(s)**:
  - No named Chef attribute is used.
  - Migration variable: `postgresql_fastapi_password`
- **Inputs**:
  - PostgreSQL role: `fastapi`
  - Database: `fastapi_db`
  - Host: `localhost`
  - Protected password input: `postgresql_fastapi_password`
  - Database URL consumer: `/opt/fastapi-tutorial/.env`
  - Original Chef consumption locations: `execute[create_db_user]` and `file[#{node['fastapi_tutorial']['app_path']}/.env]`
- **Source file(s)**:
  - `cookbooks/fastapi-tutorial/recipes/default.rb`
  - PostgreSQL role creation and database setup: `execute[create_db_user]`
  - Application database URL generation: `file[#{node['fastapi_tutorial']['app_path']}/.env]`
- **Current storage**: Hardcoded plaintext in the Chef recipe
- **Migration storage**: Ansible Vault, an AAP credential, or an approved external secret manager
- **Usage context**:
  - Sets the password for PostgreSQL role `fastapi`
  - Authenticates the FastAPI application to PostgreSQL
  - Supplies the credential used to generate the `DATABASE_URL` in `/opt/fastapi-tutorial/.env`
- **Secret origin**: Supplied by an approved protected secret store during migration; it is not generated locally.
- **Required handling**:
  - Use the protected variable consistently in `community.postgresql.postgresql_user` and the generated `.env` file.
  - Do not place the value in `defaults/main.yml`, unprotected variables, templates committed to source control, task output, shell history, or validation commands.
  - The credential must remain masked during checks and service validation.

## Checks for the Migration

**Files to verify**:

- `/opt/fastapi-tutorial`
- `/opt/fastapi-tutorial/venv`
- `/opt/fastapi-tutorial/requirements.txt`
- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service`
- `/var/lib/pgsql/data/PG_VERSION` on Fedora/RHEL-family systems

**Database objects to verify**:

- PostgreSQL role `fastapi`
- PostgreSQL database `fastapi_db`
- Owner of `fastapi_db`: `fastapi`
- All privileges granted to `fastapi` on `fastapi_db`

**Service endpoints to check**:

- `fastapi-tutorial`: `0.0.0.0:8000`
- `postgresql`: platform-default PostgreSQL port
- Unix sockets: no explicit socket path

**Templates rendered**:

- None

**Inline files created**:

- `/opt/fastapi-tutorial/.env`: one inline file resource
- `/etc/systemd/system/fastapi-tutorial.service`: one inline file resource

## Pre-flight checks

```bash
# FastAPI application service
systemctl status fastapi-tutorial
systemctl is-enabled fastapi-tutorial
systemctl is-active fastapi-tutorial

# FastAPI application files
ls -ld /opt/fastapi-tutorial
git -C /opt/fastapi-tutorial status --short
git -C /opt/fastapi-tutorial rev-parse --abbrev-ref HEAD
test -f /opt/fastapi-tutorial/requirements.txt
test -x /opt/fastapi-tutorial/venv/bin/python
test -x /opt/fastapi-tutorial/venv/bin/pip
test -x /opt/fastapi-tutorial/venv/bin/uvicorn
/opt/fastapi-tutorial/venv/bin/python --version
/opt/fastapi-tutorial/venv/bin/pip list

# PostgreSQL service
systemctl status postgresql
systemctl is-enabled postgresql
systemctl is-active postgresql

# PostgreSQL administrative connectivity
sudo -u postgres psql -c "SELECT version();"

# Verify the fastapi role
sudo -u postgres psql -tAc \
  "SELECT rolname FROM pg_roles WHERE rolname = 'fastapi';"

# Verify the fastapi_db database and owner
sudo -u postgres psql -tAc \
  "SELECT datname, pg_get_userbyid(datdba) FROM pg_database WHERE datname = 'fastapi_db';"

# Verify privileges
sudo -u postgres psql -d fastapi_db -c "\du fastapi"
sudo -u postgres psql -d fastapi_db -c "\l+ fastapi_db"

# Application-style connectivity.
# Inject the protected credential at runtime without placing it in the command.
PGPASSWORD="$POSTGRESQL_FASTAPI_PASSWORD" \
psql -h localhost -U fastapi -d fastapi_db -c "SELECT 1;"

# Verify application configuration without printing the credential
stat -c '%U:%G %a %n' /opt/fastapi-tutorial/.env
grep -E '^(PROJECT_NAME|API_VERSION)=' /opt/fastapi-tutorial/.env
grep '^DATABASE_URL=' /opt/fastapi-tutorial/.env | \
  sed -E 's#://([^:]+):[^@]+@#://\1:********@#'

# Validate the systemd unit
systemd-analyze verify /etc/systemd/system/fastapi-tutorial.service
grep -E '^(After|User|WorkingDirectory|Environment|ExecStart|Restart)=' \
  /etc/systemd/system/fastapi-tutorial.service
systemctl daemon-reload
systemctl show fastapi-tutorial \
  --property=LoadState,ActiveState,SubState,ExecStart

# Confirm FastAPI is listening on port 8000
ss -ltnp | grep ':8000'
lsof -iTCP:8000 -sTCP:LISTEN
curl -i http://127.0.0.1:8000/
curl -i http://127.0.0.1:8000/openapi.json

# Review service and process state
journalctl -u fastapi-tutorial --no-pager -n 100
journalctl -u postgresql --no-pager -n 100
ps -ef | grep '[u]vicorn app.main:app'
systemctl show fastapi-tutorial --property=NRestarts,ExecMainStatus,Result

# Fedora/RHEL-family initialization check
test -f /var/lib/pgsql/data/PG_VERSION
ls -l /var/lib/pgsql/data/PG_VERSION
```

The final two commands apply only to Fedora/RHEL-family systems. The expected non-secret `.env` settings are `PROJECT_NAME="FastAPI Tutorial"` and `API_VERSION=1.0.0`. The `DATABASE_URL` must target user `fastapi`, host `localhost`, and database `fastapi_db` while keeping its credential masked.