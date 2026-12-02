---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys the FastAPI Tutorial application from the `main` branch of GitHub into `/opt/fastapi-tutorial`, creates a Python virtual environment, installs dependencies, configures a local PostgreSQL database and user, writes an environment file containing the database connection string, and manages the `fastapi-tutorial` systemd service. The application listens on `0.0.0.0:8000`. PostgreSQL packages and initialization differ between RHEL/Fedora and Debian/Ubuntu platforms.

## Service Type and Instances

**Service Type**: Application Server with PostgreSQL database dependency

**Configured Instances**:

- **fastapi-tutorial**: FastAPI application server
  - Location/Path: `/opt/fastapi-tutorial`
  - Repository: `https://github.com/dibanez/fastapi_tutorial.git`
  - Revision: `main`
  - Virtual environment: `/opt/fastapi-tutorial/venv`
  - Dependency file: `/opt/fastapi-tutorial/requirements.txt`
  - Environment file: `/opt/fastapi-tutorial/.env`
  - Systemd unit: `/etc/systemd/system/fastapi-tutorial.service`
  - Runtime user: `root`
  - Working directory: `/opt/fastapi-tutorial`
  - Start command: `/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000`
  - Listening address: `0.0.0.0`
  - Port: `8000`
  - Restart policy: `always`
  - Systemd ordering: after `network.target` and `postgresql.service`

- **PostgreSQL**: Local database service
  - Service name: `postgresql`
  - Database: `fastapi_db`
  - Database owner: `fastapi`
  - Database user: `fastapi`
  - Host: `localhost`
  - Port: PostgreSQL default local port, normally `5432`
  - Password: `fastapi_password`

The cookbook defines one application configuration and contains no collection attributes or `.each` iterations.

## File Structure

**MANDATORY: Preserve this section from the original plan.**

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

No ERB templates are rendered. Configuration files are created directly with Chef `file` resources.

**Attributes:**
```text
cookbooks/fastapi-tutorial/attributes/default.rb
```

**Files:**
```text
```

No static files are deployed using `cookbook_file` or `remote_file`.

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Selects platform-specific system packages.
   - On RHEL/Fedora, installs `python3`, `python3-pip`, `git`, `postgresql-server`, `postgresql-contrib`, and `libpq-devel`.
   - On Debian/Ubuntu and other non-RHEL platforms, installs `python3`, `python3-pip`, `python3-venv`, `git`, `postgresql`, `postgresql-contrib`, and `libpq-dev`.
   - On RHEL/Fedora, runs `postgresql-setup --initdb` only when `/var/lib/pgsql/data/PG_VERSION` does not exist.
   - Creates `/opt/fastapi-tutorial` with owner `root`, group `root`, and mode `0755`.
   - Synchronizes `https://github.com/dibanez/fastapi_tutorial.git` at revision `main` into `/opt/fastapi-tutorial`.
   - Creates the virtual environment with `python3 -m venv /opt/fastapi-tutorial/venv`, guarded by the existence of `/opt/fastapi-tutorial/venv`.
   - Installs dependencies using `/opt/fastapi-tutorial/venv/bin/pip install -r /opt/fastapi-tutorial/requirements.txt` from `/opt/fastapi-tutorial`.
   - Enables and starts the `postgresql` service.
   - Creates PostgreSQL role `fastapi` with password `fastapi_password`.
   - Creates database `fastapi_db` owned by `fastapi`.
   - Grants all privileges on `fastapi_db` to `fastapi`.
   - Uses `|| true` for the PostgreSQL creation commands, so existing objects do not fail the resource and the original implementation is not strongly idempotent.
   - Creates `/opt/fastapi-tutorial/.env` with owner `root`, group `root`, and mode `0644`.
   - Writes the following environment values:
     ```dotenv
     PROJECT_NAME="FastAPI Tutorial"
     API_VERSION=1.0.0
     DATABASE_URL=postgresql://fastapi:fastapi_password@localhost/fastapi_db
     ```
   - Creates `/etc/systemd/system/fastapi-tutorial.service` with owner `root`, group `root`, and mode `0644`.
   - Configures the service to run as `root` with working directory `/opt/fastapi-tutorial`.
   - Starts `/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000`.
   - Configures `PATH=/opt/fastapi-tutorial/venv/bin`, `Restart=always`, and ordering after `network.target` and `postgresql.service`.
   - Immediately notifies `execute[systemd_reload]` when the systemd unit changes.
   - Runs `systemctl daemon-reload` through `execute[systemd_reload]`, whose default action is `nothing`.
   - Enables and starts the `fastapi-tutorial` service.
   - Iterations: None; there are no `.each` loops or collection-based resources.

## Dependencies

**External cookbook dependencies**: None listed in the provided metadata.

**System package dependencies**:

- **RHEL/Fedora**:
  - `python3`
  - `python3-pip`
  - `git`
  - `postgresql-server`
  - `postgresql-contrib`
  - `libpq-devel`
- **Debian/Ubuntu and other non-RHEL platforms**:
  - `python3`
  - `python3-pip`
  - `python3-venv`
  - `git`
  - `postgresql`
  - `postgresql-contrib`
  - `libpq-dev`

**Application dependency source**: `/opt/fastapi-tutorial/requirements.txt` from `https://github.com/dibanez/fastapi_tutorial.git`, revision `main`.

**Service dependencies**:

- `postgresql`
- `fastapi-tutorial`
- `fastapi-tutorial.service` starts after `network.target` and `postgresql.service`

## Credentials

**Detection Summary**: 1 credential detected in 1 recipe file.

**Source**:
  - **Provider**: Hardcoded in the Chef recipe
  - **URL**: None
  - **Path**: None
  - **Storage location**: Inline PostgreSQL command and `/opt/fastapi-tutorial/.env`

### PostgreSQL Database Password

- **Variable(s)**:
  - PostgreSQL password: `fastapi_password`
  - Connection string: `DATABASE_URL=postgresql://fastapi:fastapi_password@localhost/fastapi_db`
- **Source file(s)**:
  - `cookbooks/fastapi-tutorial/recipes/default.rb`
- **Current storage**: Hardcoded in the recipe and environment file
- **Usage context**:
  - Creates PostgreSQL user `fastapi`
  - Connects the application to `fastapi_db`
  - Written to `/opt/fastapi-tutorial/.env`
- **Migration recommendation**:
  - Store the password in Ansible Vault or an external credential manager.
  - Use the vaulted value when creating the PostgreSQL user.
  - Render `DATABASE_URL` using the vaulted value.
  - Apply `no_log: true` to credential-bearing tasks.

No Chef data bags, encrypted data bags, Chef Vault calls, CyberArk integration, Conjur integration, environment-variable lookups, TLS certificate references, API keys, or additional secret namespaces were detected.

## Checks for the Migration

**Files to verify**:

- `/opt/fastapi-tutorial`
- `/opt/fastapi-tutorial/requirements.txt`
- `/opt/fastapi-tutorial/venv`
- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service`
- `/var/lib/pgsql/data` on RHEL/Fedora
- Distribution-managed PostgreSQL data path on Debian/Ubuntu

**Database objects to verify**:

- PostgreSQL role `fastapi`
- PostgreSQL database `fastapi_db`
- Database owner `fastapi`
- All privileges on `fastapi_db` for `fastapi`

**Service endpoints to check**:

- `fastapi-tutorial`: TCP `8000`, bound to `0.0.0.0`
- `postgresql`: TCP `5432` on `localhost`, when TCP listening is enabled
- PostgreSQL distribution-specific local Unix socket

**Templates rendered**: None. Both configuration files are created directly with Chef `file` resources.

**Configuration files created**:

- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service`

## Pre-flight checks

```bash
# Application instance: fastapi-tutorial
python3 --version
python3 -m pip --version
git --version

test -d /opt/fastapi-tutorial
stat -c '%U:%G %a %n' /opt/fastapi-tutorial
test -f /opt/fastapi-tutorial/requirements.txt
test -x /opt/fastapi-tutorial/venv/bin/python
test -x /opt/fastapi-tutorial/venv/bin/pip
test -x /opt/fastapi-tutorial/venv/bin/uvicorn

stat -c '%U:%G %a %n' /opt/fastapi-tutorial/.env
grep -E '^(PROJECT_NAME|API_VERSION|DATABASE_URL)=' /opt/fastapi-tutorial/.env

systemctl daemon-reload
systemctl status fastapi-tutorial
systemctl is-enabled fastapi-tutorial
systemctl is-active fastapi-tutorial
systemctl cat fastapi-tutorial

systemctl show fastapi-tutorial \
  --property=User,WorkingDirectory,ExecStart,Restart,After

ps aux | grep '[u]vicorn app.main:app'
ss -tlnp | grep ':8000'
curl -i http://127.0.0.1:8000/
journalctl -u fastapi-tutorial --no-pager -n 100

# PostgreSQL instance: postgresql
systemctl status postgresql
systemctl is-enabled postgresql
systemctl is-active postgresql

sudo -u postgres psql -tAc \
  "SELECT rolname FROM pg_roles WHERE rolname='fastapi';"

sudo -u postgres psql -tAc \
  "SELECT datname, pg_catalog.pg_get_userbyid(datdba) FROM pg_database WHERE datname='fastapi_db';"

PGPASSWORD='fastapi_password' psql \
  -h localhost \
  -U fastapi \
  -d fastapi_db \
  -c "SELECT current_database(), current_user;"

sudo -u postgres psql -tAc \
  "SELECT has_database_privilege('fastapi', 'fastapi_db', 'CONNECT');"

ss -tlnp | grep ':5432'
journalctl -u postgresql --no-pager -n 100

# RHEL/Fedora PostgreSQL initialization check
test -f /var/lib/pgsql/data/PG_VERSION

# Deployment and restart checks
systemctl restart fastapi-tutorial
systemctl is-active fastapi-tutorial
curl -i http://127.0.0.1:8000/
journalctl -u fastapi-tutorial --no-pager -n 100
```

The PostgreSQL role check should return `fastapi`. The database check should identify `fastapi_db | fastapi`, and the privilege check should return `t`. The FastAPI service should be active and listening on `0.0.0.0:8000`; PostgreSQL should normally listen on local port `5432` according to the target distribution configuration.