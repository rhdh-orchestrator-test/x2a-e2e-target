---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys a FastAPI application from `https://github.com/dibanez/fastapi_tutorial.git` at revision `main` into `/opt/fastapi-tutorial`, creates a Python virtual environment, installs dependencies, initializes and starts PostgreSQL, creates the `fastapi_db` database and `fastapi` role, writes `/opt/fastapi-tutorial/.env`, and manages the application through a systemd service intended to be named `fastapi-tutorial` on port `8000`. The service name, PostgreSQL initialization guard, detailed file properties, and some metadata should be confirmed against the complete recipe and metadata before migration.

## Service Type and Instances

**Service Type**: Application Server with PostgreSQL database dependency

**Configured Instances**:

- **fastapi-tutorial**: FastAPI application served by Uvicorn. The name and unit path are inferred from the migration plan and should be confirmed from the recipe’s `service_name` definition.
  - Location/Path: `/opt/fastapi-tutorial`
  - Repository: `https://github.com/dibanez/fastapi_tutorial.git`
  - Revision: `main`
  - Python virtual environment: `/opt/fastapi-tutorial/venv`
  - Systemd unit: `/etc/systemd/system/fastapi-tutorial.service` — inferred; verify `service_name`
  - Service user: `root` — confirm from the complete unit definition
  - Working directory: `/opt/fastapi-tutorial`
  - Executable: `/opt/fastapi-tutorial/venv/bin/uvicorn`
  - Application target: `app.main:app`
  - Listen address: `0.0.0.0`
  - Port: `8000`
  - Restart policy: `always`
  - Dependency: `postgresql.service`

- **postgresql**: Local PostgreSQL database service used by the FastAPI application.
  - Service name: `postgresql`
  - Database: `fastapi_db`
  - Database user: `fastapi`
  - Connection host: `localhost`
  - Connection port: `5432` by PostgreSQL default; no explicit port is configured
  - Privilege: `fastapi` owns `fastapi_db` and receives all privileges on it
  - RHEL/Fedora initialization marker: `/var/lib/pgsql/data/PG_VERSION` — migration assumption; confirm whether the recipe supplies this guard

No recipe iterations or configured instance collections are present.

## File Structure

Only files used by the selected cookbook’s reachable execution flow are listed below.

**Recipes:**
```text
cookbooks/fastapi-tutorial/recipes/default.rb
```

**Providers:**
```text
```

No custom resources are used, so no provider files are involved.

**Templates:**
```text
```

No ERB templates are rendered. Configuration is written using inline Chef `file` resources.

**Attributes:**
```text
cookbooks/fastapi-tutorial/attributes/default.rb
```

**Files:**
```text
```

No static files are deployed using `cookbook_file` or `remote_file`.

**Data bags:**
```text
```

No data bags are referenced by the reachable execution flow. Repository-level data bag catalog entries for `nginx_secrets` and `nginx_sites` are unrelated and must not be migrated as dependencies of `fastapi-tutorial`.

## Module Explanation

The cookbook has one reachable recipe and no `include_recipe` calls. Execution order follows the recipe order below.

1. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Evaluates the platform family and installs the appropriate operating-system packages.
   - On Fedora/RHEL-family systems, installs:
     - `python3`
     - `python3-pip`
     - `git`
     - `postgresql-server`
     - `postgresql-contrib`
     - `libpq-devel`
   - On non-Fedora/RHEL systems, including the declared Ubuntu target, installs:
     - `python3`
     - `python3-pip`
     - `python3-venv`
     - `git`
     - `postgresql`
     - `postgresql-contrib`
     - `libpq-dev`
   - On Fedora/RHEL-family systems, runs `execute[initialize_postgresql]` with `postgresql-setup --initdb`.
   - The use of `/var/lib/pgsql/data/PG_VERSION` as an idempotency marker is not confirmed by the supplied resource analysis and must be verified before migration.
   - Creates `/opt/fastapi-tutorial` recursively with owner `root`, group `root`, and mode `0755`.
   - Synchronizes `https://github.com/dibanez/fastapi_tutorial.git` at revision `main` into `/opt/fastapi-tutorial`.
   - Creates `/opt/fastapi-tutorial/venv` with `python3 -m venv`.
   - Installs dependencies from `/opt/fastapi-tutorial/requirements.txt` using `/opt/fastapi-tutorial/venv/bin/pip`.
   - Enables and starts `service[postgresql]`.
   - Runs `execute[create_db_user]` as the PostgreSQL operating-system user through `sudo -u postgres`.
   - Creates the PostgreSQL role `fastapi`, creates `fastapi_db` owned by `fastapi`, and grants all privileges on `fastapi_db` to `fastapi`.
   - The original shell commands suppress errors with `|| true`; the migration should replace them with PostgreSQL-specific Ansible modules and explicit idempotent handling.
   - Writes `/opt/fastapi-tutorial/.env` containing the application name, API version, and a `DATABASE_URL` for the local `fastapi_db` database. The password must be supplied through protected migration input and must not be embedded in the playbook or logs.
   - Creates `/etc/systemd/system/fastapi-tutorial.service`; the exact service name, ownership, mode, directives, and contents must be confirmed from the complete recipe because they are not all present in the supplied structured analysis.
   - The intended unit configuration runs Uvicorn with `app.main:app`, uses `/opt/fastapi-tutorial` as its working directory, binds to `0.0.0.0:8000`, runs as `root`, starts after `network.target` and `postgresql.service`, and uses `Restart=always`.
   - Runs `execute[systemd_reload]` with `systemctl daemon-reload`; the unit-file notification behavior should be confirmed from the complete recipe.
   - Enables and starts the intended `fastapi-tutorial.service`. Confirm the `service_name` value before treating this as the final systemd instance name.

The scalar attributes defined in `cookbooks/fastapi-tutorial/attributes/default.rb` are:

- `node['fastapi_tutorial']['app_path']`: `/opt/fastapi-tutorial`
- `node['fastapi_tutorial']['repository']`: `https://github.com/dibanez/fastapi_tutorial.git`
- `node['fastapi_tutorial']['revision']`: `main`
- `node['fastapi_tutorial']['service_port']`: `8000`

No `.each` loops or collection iterations exist.

## Dependencies

**External cookbook dependencies**: None listed in the supplied metadata; confirm against cookbook metadata.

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
- `fastapi-tutorial` — inferred from the intended `service_name`; verify before migration

**Declared operating-system support**: Ubuntu `>= 18.04` and CentOS `>= 7.0`, based on cookbook metadata claims that should be confirmed separately from the recipe analysis.

## Credentials

**Detection Summary**: 1 credential detected in 2 source locations.

**Source**:
  - **Provider**: Hardcoded in Chef source; migration source should be replaced with Ansible Vault or an AAP credential
  - **URL**: None detected
  - **Path**: None detected
  - **Origin**: The original value is embedded in Chef source. During migration, the replacement value must be supplied through protected external input. No credential should be generated locally unless the migration explicitly implements and stores a generated credential.

### PostgreSQL application password

- **Variable(s)**:
  - No named Chef attribute is used.
  - The value is embedded directly in the SQL executed by `execute[create_db_user]`.
  - The same value is embedded in the `DATABASE_URL` written by `file[/opt/fastapi-tutorial/.env]`.
- **Inputs**:
  - Database user: `fastapi`
  - Database name: `fastapi_db`
  - Database host: `localhost`
  - Database port: PostgreSQL default port; no explicit port is supplied
  - SQL execution identity: operating-system user `postgres`, invoked through `sudo -u postgres`
  - Application connection variable: `DATABASE_URL`
  - Password input: protected migration secret, not displayed or reproduced here
- **Source file(s)**:
  - `cookbooks/fastapi-tutorial/recipes/default.rb` — `execute[create_db_user]` creates the PostgreSQL role and database.
  - `cookbooks/fastapi-tutorial/recipes/default.rb` — `file[/opt/fastapi-tutorial/.env]` writes the database connection string.
- **Current storage**: Hardcoded in Chef source in two locations
- **Usage context**:
  - PostgreSQL authentication for the `fastapi` database user
  - Application database connection through `DATABASE_URL`
- **Migration handling**:
  - Store the password in Ansible Vault or an AAP credential.
  - Pass it to PostgreSQL modules with `no_log: true`.
  - Render `.env` with a protected mode, preferably `0600`, instead of the original reported `0644`.
  - Do not print the password, complete connection string, or complete `.env` file in task output or diagnostics.

## Checks for the Migration

**Files to verify**:

- `/opt/fastapi-tutorial`
- `/opt/fastapi-tutorial/requirements.txt`
- `/opt/fastapi-tutorial/venv`
- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service`
- `/var/lib/pgsql/data/PG_VERSION` on RHEL/Fedora systems, if the initialization guard is confirmed

**Service endpoints to check**:

- FastAPI: `0.0.0.0:8000`
- PostgreSQL: `localhost:5432`
- Unix socket: no explicit socket path configured

**Templates rendered**:

- None
- Inline configuration files:
  - `/opt/fastapi-tutorial/.env`
  - `/etc/systemd/system/fastapi-tutorial.service`

**Render counts**:

- `.env`: 1 inline file resource
- systemd unit: 1 inline file resource
- ERB templates: 0

**Restart and reload triggers**:

- A unit-file change is intended to trigger `systemctl daemon-reload`; confirm the original notification behavior.
- The Chef recipe enables and starts the FastAPI service but does not explicitly restart it after a unit-file change.
- PostgreSQL is enabled and started before database creation.

## Pre-flight checks:

```bash
# Confirm the intended service name before running service checks.
# The following commands assume service_name resolves to fastapi-tutorial.

# PostgreSQL instance
systemctl status postgresql
systemctl is-enabled postgresql
sudo -u postgres pg_isready -h localhost -p 5432
ss -tlnp | grep ':5432'

# PostgreSQL database and role
sudo -u postgres psql -d fastapi_db -c "SELECT version();"
sudo -u postgres psql -d fastapi_db -c "SELECT current_database();"
sudo -u postgres psql -d fastapi_db -c "SELECT current_user;"
sudo -u postgres psql -tAc "SELECT datname FROM pg_database WHERE datname='fastapi_db';"
sudo -u postgres psql -tAc "SELECT rolname FROM pg_roles WHERE rolname='fastapi';"
sudo -u postgres psql -tAc "SELECT pg_get_userbyid(datdba) FROM pg_database WHERE datname='fastapi_db';"

# Test the application role using a protected environment mechanism.
# Supply the password from the protected migration secret without placing it
# directly in shell history or output.
PGPASSWORD="$PROTECTED_DB_PASSWORD" \
psql -h localhost -U fastapi -d fastapi_db -c "SELECT 1;"

# FastAPI application files and virtual environment
ls -ld /opt/fastapi-tutorial
ls -l /opt/fastapi-tutorial/requirements.txt
ls -ld /opt/fastapi-tutorial/venv
test -x /opt/fastapi-tutorial/venv/bin/python
test -x /opt/fastapi-tutorial/venv/bin/pip
test -x /opt/fastapi-tutorial/venv/bin/uvicorn

# Python dependencies
/opt/fastapi-tutorial/venv/bin/pip check
/opt/fastapi-tutorial/venv/bin/python --version
/opt/fastapi-tutorial/venv/bin/uvicorn --version

# Environment file without printing its secret-bearing contents
ls -l /opt/fastapi-tutorial/.env
grep '^PROJECT_NAME=' /opt/fastapi-tutorial/.env
grep '^API_VERSION=' /opt/fastapi-tutorial/.env
grep '^DATABASE_URL=' /opt/fastapi-tutorial/.env

# Confirm DATABASE_URL metadata without exposing its credential value.
# Verify separately that it uses:
# user=fastapi, host=localhost, database=fastapi_db, port=5432 by default.

# FastAPI instance
systemctl status fastapi-tutorial
systemctl is-enabled fastapi-tutorial
systemctl cat fastapi-tutorial
systemctl show fastapi-tutorial \
  --property=ActiveState \
  --property=SubState \
  --property=User \
  --property=WorkingDirectory \
  --property=ExecStart
systemd-analyze verify /etc/systemd/system/fastapi-tutorial.service
ss -tlnp | grep ':8000'
curl -I http://127.0.0.1:8000/
curl -sS http://127.0.0.1:8000/ -o /tmp/fastapi-tutorial-response

# Expected FastAPI configuration:
# User: root
# Working directory: /opt/fastapi-tutorial
# Target: app.main:app
# Listen address: 0.0.0.0
# Port: 8000
# Restart policy: always

# Logs for the PostgreSQL instance
journalctl -u postgresql --no-pager -n 50

# Logs for the FastAPI instance
journalctl -u fastapi-tutorial --no-pager -n 50
journalctl -u fastapi-tutorial -p err --no-pager

# Review for PostgreSQL startup errors, authentication failures,
# missing Python modules, Uvicorn import errors, port-binding failures,
# and permission errors.

# The cookbook does not define a health or readiness endpoint.
# Do not assume /health or /ready exists.
```