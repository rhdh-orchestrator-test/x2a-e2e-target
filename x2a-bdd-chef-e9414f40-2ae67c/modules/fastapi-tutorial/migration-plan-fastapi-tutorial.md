---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys the FastAPI tutorial application from `https://github.com/dibanez/fastapi_tutorial.git` at revision `main`. It installs Python, PostgreSQL, Git, and PostgreSQL development packages; creates a Python virtual environment; installs application dependencies; initializes PostgreSQL; creates the `fastapi_db` database and `fastapi` role; writes an application environment file; and manages the `fastapi-tutorial` systemd service listening on port `8000`. No external cookbooks, custom resources, templates, static files, data bags, or recipe iterations are used.

## Service Type and Instances

**Service Type**: Application Server backed by PostgreSQL

**Configured Instances**:

- **fastapi-tutorial**: FastAPI application service
  - Application path: `/opt/fastapi-tutorial`
  - Repository: `https://github.com/dibanez/fastapi_tutorial.git`
  - Revision: `main`
  - Virtual environment: `/opt/fastapi-tutorial/venv`
  - Systemd unit: `/etc/systemd/system/fastapi-tutorial.service`
  - Service user: `root`
  - Listen address: `0.0.0.0`
  - Port: `8000`
  - Start command: `/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000`
  - Restart policy: `always`
  - Dependency: `postgresql.service`

- **postgresql**: Local PostgreSQL database service
  - Database: `fastapi_db`
  - Database role/user: `fastapi`
  - Connection host: `localhost`
  - Connection socket: Distribution-managed local PostgreSQL socket
  - TCP port: Distribution-managed PostgreSQL port, typically `5432`
  - Database owner: `fastapi`
  - Application connection URL structure: `postgresql://fastapi:<database-password>@localhost/fastapi_db`

**Iterations**: None. The cookbook contains no `.each` loops or collection-based resource iterations.

## File Structure

Only files used by the selected cookbook's reachable execution flow are listed below.

**Recipes:**
```text
cookbooks/fastapi-tutorial/recipes/default.rb
```

**Providers:**
```text
None
```

**Templates:**
```text
None
```

**Attributes:**
```text
cookbooks/fastapi-tutorial/attributes/default.rb
```

**Files:**
```text
None
```

The following repository-level data bag files are not referenced by the reachable execution flow and must not be migrated as dependencies of this cookbook:

```text
data_bags/nginx_secrets/site.json
data_bags/nginx_sites/ci.cluster.local.json
data_bags/nginx_sites/status.cluster.local.json
data_bags/nginx_sites/test.cluster.local.json
```

## Module Explanation

The cookbook performs operations in this order:

1. **`default`** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Branches on `platform_family?('fedora', 'rhel')`.
   - On RHEL/Fedora, installs `python3`, `python3-pip`, `git`, `postgresql-server`, `postgresql-contrib`, and `libpq-devel`.
   - On non-RHEL/Fedora platforms, installs `python3`, `python3-pip`, `python3-venv`, `git`, `postgresql`, `postgresql-contrib`, and `libpq-dev`.
   - On RHEL/Fedora, runs `postgresql-setup --initdb` only when `/var/lib/pgsql/data/PG_VERSION` does not exist.
   - Creates `/opt/fastapi-tutorial` recursively with owner `root`, group `root`, and mode `0755`.
   - Synchronizes `https://github.com/dibanez/fastapi_tutorial.git` into `/opt/fastapi-tutorial` at revision `main`.
   - Creates `/opt/fastapi-tutorial/venv` with `python3 -m venv` when the virtual-environment directory does not exist.
   - Runs `/opt/fastapi-tutorial/venv/bin/pip install -r /opt/fastapi-tutorial/requirements.txt` with `/opt/fastapi-tutorial` as the working directory.
   - Enables and starts the `postgresql` service.
   - Creates the PostgreSQL role `fastapi`, database `fastapi_db`, and the required database privileges through PostgreSQL administrative commands. The original commands use `sudo -u postgres psql` and suppress command failures with `|| true`; the migration should use explicit PostgreSQL Ansible modules for idempotent and failure-transparent behavior.
   - Writes `/opt/fastapi-tutorial/.env` with owner `root`, group `root`, and mode `0644`. The file contains the non-secret values `PROJECT_NAME="FastAPI Tutorial"`, `API_VERSION=1.0.0`, host `localhost`, database `fastapi_db`, and user `fastapi`, with the database password supplied from Ansible Vault.
   - Writes `/etc/systemd/system/fastapi-tutorial.service` with owner `root`, group `root`, and mode `0644`.
   - The unit defines `Type=simple`, `User=root`, `WorkingDirectory=/opt/fastapi-tutorial`, `PATH=/opt/fastapi-tutorial/venv/bin`, the Uvicorn entry point `app.main:app`, bind address `0.0.0.0`, port `8000`, `Restart=always`, and ordering after `network.target postgresql.service`.
   - Triggers `execute[systemd_reload]` immediately when the systemd unit file changes. The equivalent Ansible implementation should notify a handler containing `daemon_reload: true`.
   - Enables and starts the dynamically named `fastapi-tutorial` service.
   - Iterations: None.

## Dependencies

**External cookbook dependencies**: None declared in the supplied metadata.

**System package dependencies**:

- **RHEL/Fedora**:
  - `python3`
  - `python3-pip`
  - `git`
  - `postgresql-server`
  - `postgresql-contrib`
  - `libpq-devel`

- **Non-RHEL/Fedora**:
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

**Application dependency source**:

- `/opt/fastapi-tutorial/requirements.txt`, installed into `/opt/fastapi-tutorial/venv`

## Credentials

**Detection Summary**: 1 hardcoded database credential detected in `cookbooks/fastapi-tutorial/recipes/default.rb`, consumed by PostgreSQL initialization and the generated application environment file.

No Chef data bag, Chef Vault, HashiCorp Vault, CyberArk, Conjur, or environment-variable secret lookup is referenced by the selected cookbook's reachable execution flow.

**Source**:
  - **Provider**: Hardcoded in the Chef recipe
  - **URL**: None
  - **Path**: None
  - **Referenced data bags**: None

### PostgreSQL `fastapi` database password

- **Variable(s)**: No named Chef attribute or variable; the value is embedded directly in command and file content.
- **Inputs**:
  - PostgreSQL role name: `fastapi`
  - PostgreSQL database name: `fastapi_db`
  - PostgreSQL host: `localhost`
  - Application connection scheme: `postgresql`
  - Password: hardcoded literal in the recipe; omitted from this plan
- **Source file(s)**:
  - `cookbooks/fastapi-tutorial/recipes/default.rb:49` — consumed by the `CREATE USER` SQL command
  - `cookbooks/fastapi-tutorial/recipes/default.rb:61` — consumed in the `DATABASE_URL` value written to `/opt/fastapi-tutorial/.env`
- **Current storage**: Hardcoded in the Chef recipe
- **Usage context**:
  - Authenticates the PostgreSQL role
  - Connects the FastAPI application to `fastapi_db`
  - Is written to `.env`, which currently has mode `0644` and may be readable by all local users
- **Migration storage**: Store the password in Ansible Vault.
- **Migration usage**:
  - Use the vaulted value in the PostgreSQL user task.
  - Use the same vaulted value when rendering `DATABASE_URL`.
  - Avoid displaying the value in task output, command arguments, logs, or validation output.
  - Prefer mode `0600` for `.env`; if mode `0644` is retained for behavioral parity, document the exposure risk.
- **Secret origin**: Supplied by the existing Chef recipe and migrated to an operator-managed Ansible Vault value. No secret is generated locally by this cookbook.

## Checks for the Migration

**Files to verify**:

- `/opt/fastapi-tutorial`
- `/opt/fastapi-tutorial/requirements.txt`
- `/opt/fastapi-tutorial/venv`
- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service`
- `/var/lib/pgsql/data/` on RHEL/Fedora
- Distribution-managed PostgreSQL data directory on non-RHEL/Fedora platforms
- Distribution-managed PostgreSQL logs or journal output

**Service endpoints to check**:

- `fastapi-tutorial`: `0.0.0.0:8000`
- `postgresql`: local PostgreSQL socket
- `postgresql`: local TCP endpoint if enabled, typically port `5432`

**Templates rendered**:

None. The cookbook writes two inline `file` resources:

- `/opt/fastapi-tutorial/.env` — rendered once
- `/etc/systemd/system/fastapi-tutorial.service` — rendered once

## Pre-flight checks:

```bash
# Verify the PostgreSQL instance
systemctl status postgresql
systemctl is-enabled postgresql
systemctl is-active postgresql

# On platforms with versioned PostgreSQL units, identify and verify the
# platform-specific unit name.
systemctl list-unit-files | grep -E '^postgresql'

# Verify the PostgreSQL role and database
sudo -u postgres psql -d postgres -c "\du fastapi"
sudo -u postgres psql -d postgres -c "\l fastapi_db"
sudo -u postgres psql -d fastapi_db -c "SELECT current_database();"
sudo -u postgres psql -d fastapi_db -c "SELECT current_user;"

# Test the application role without placing a credential in shell history.
# Supply the password interactively or through a protected secret mechanism.
psql -h localhost -U fastapi -d fastapi_db -c "SELECT 1;"

# Verify the FastAPI application instance
systemctl status fastapi-tutorial.service
systemctl is-enabled fastapi-tutorial.service
systemctl is-active fastapi-tutorial.service

# Verify application files and virtual environment
ls -ld /opt/fastapi-tutorial
ls -l /opt/fastapi-tutorial/requirements.txt
ls -ld /opt/fastapi-tutorial/venv
test -x /opt/fastapi-tutorial/venv/bin/python
test -x /opt/fastapi-tutorial/venv/bin/pip
test -x /opt/fastapi-tutorial/venv/bin/uvicorn

# Verify repository origin and revision
git -C /opt/fastapi-tutorial remote -v
git -C /opt/fastapi-tutorial rev-parse --abbrev-ref HEAD
git -C /opt/fastapi-tutorial rev-parse HEAD

# Verify Python dependencies
/opt/fastapi-tutorial/venv/bin/pip check
/opt/fastapi-tutorial/venv/bin/python --version
/opt/fastapi-tutorial/venv/bin/uvicorn --version

# Verify the environment file without printing its complete contents
stat -c '%U %G %a %n' /opt/fastapi-tutorial/.env
grep -E '^(PROJECT_NAME|API_VERSION|DATABASE_URL)=' /opt/fastapi-tutorial/.env

# Confirm non-secret environment values and the expected connection structure.
# Do not print or log the database password.

# Verify the systemd unit
systemctl cat fastapi-tutorial.service
systemd-analyze verify /etc/systemd/system/fastapi-tutorial.service
systemctl show fastapi-tutorial.service \
  --property=User,WorkingDirectory,ExecStart,Restart,After

# Verify the FastAPI HTTP endpoint
curl -i http://127.0.0.1:8000/
curl -sS -o /dev/null -w 'HTTP status: %{http_code}\n' \
  http://127.0.0.1:8000/

# Verify listeners for both named service instances
ss -ltnp | grep ':8000'
ss -ltnp | grep ':5432'

# Review application and database logs
journalctl -u fastapi-tutorial.service -n 100 --no-pager
journalctl -u postgresql -n 100 --no-pager

# Verify systemd reload behavior after changing the unit
systemctl daemon-reload
systemctl restart fastapi-tutorial.service
systemctl is-active fastapi-tutorial.service
ss -ltnp | grep ':8000'
```

Verify the following application-service properties:

- `User=root`
- `WorkingDirectory=/opt/fastapi-tutorial`
- `PATH=/opt/fastapi-tutorial/venv/bin`
- Uvicorn executable under `/opt/fastapi-tutorial/venv/bin`
- `app.main:app`
- `--host 0.0.0.0`
- `--port 8000`
- `Restart=always`
- Dependency on `postgresql.service`

Verify the following PostgreSQL-service properties:

- The `postgresql` instance is enabled and active.
- Role `fastapi` exists.
- Database `fastapi_db` exists and is owned by `fastapi`.
- Local administrative connections succeed.
- The application role can connect without exposing its credential.
- PostgreSQL logs contain no authentication or initialization errors.

The application should return an HTTP response on port `8000`; the exact status code depends on the routes implemented by `app.main:app`.