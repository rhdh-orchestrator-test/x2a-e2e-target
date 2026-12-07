---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys one FastAPI application from the `main` branch of `https://github.com/dibanez/fastapi_tutorial.git` into `/opt/fastapi-tutorial`. It installs Python, Git, PostgreSQL, and PostgreSQL development packages; creates a Python virtual environment; installs application requirements; provisions the PostgreSQL role `fastapi` and database `fastapi_db`; writes an environment file; and manages the `fastapi-tutorial` systemd service on port `8000`. The application runs as `root` and depends on PostgreSQL.

## Service Type and Instances

**Service Type**: Application Server with PostgreSQL database dependency

**Configured Instances**:

- **fastapi-tutorial**: FastAPI application service
  - Location/Path: `/opt/fastapi-tutorial`
  - Repository: `https://github.com/dibanez/fastapi_tutorial.git`
  - Revision: `main`
  - Virtual environment: `/opt/fastapi-tutorial/venv`
  - Service unit: `/etc/systemd/system/fastapi-tutorial.service`
  - Service user: `root`
  - Working directory: `/opt/fastapi-tutorial`
  - Application command: `/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app`
  - Bind address: `0.0.0.0`
  - Port: `8000`
  - Restart policy: `always`
  - Systemd ordering dependency: `postgresql.service`

- **fastapi_db**: PostgreSQL application database
  - Database user: `fastapi`
  - Database host: `localhost`
  - Port: PostgreSQL package default; no explicit port is configured
  - Owner: `fastapi`
  - Privileges: `ALL` for `fastapi` on `fastapi_db`

There are no collection attributes or `.each` iterations in the reachable execution flow.

## File Structure

The following files are used by the selected cookbook's reachable execution flow.

**Recipes:**
```text
cookbooks/fastapi-tutorial/recipes/default.rb
```

**Providers:**
```text
```

**Templates:**
```text
```

**Attributes:**
```text
cookbooks/fastapi-tutorial/attributes/default.rb
```

**Files:**
```text
```

The cookbook does not render ERB templates or deploy static files with `cookbook_file` or `remote_file`. Repository data bag files are not referenced by the `fastapi-tutorial` recipe and are excluded from the used-file list.

## Module Explanation

The cookbook performs operations in this order:

1. **`default`** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Installs platform-specific packages.
   - On Fedora/RHEL, installs `python3`, `python3-pip`, `git`, `postgresql-server`, `postgresql-contrib`, and `libpq-devel`.
   - On Debian/Ubuntu and other platforms, installs `python3`, `python3-pip`, `python3-venv`, `git`, `postgresql`, `postgresql-contrib`, and `libpq-dev`.
   - On Fedora/RHEL, runs `postgresql-setup --initdb` through `execute[initialize_postgresql]` only when `/var/lib/pgsql/data/PG_VERSION` does not exist.
   - Creates `/opt/fastapi-tutorial` recursively with owner `root`, group `root`, and mode `0755`.
   - Synchronizes `https://github.com/dibanez/fastapi_tutorial.git` at revision `main` into `/opt/fastapi-tutorial`.
   - Creates `/opt/fastapi-tutorial/venv` with `python3 -m venv`, guarded by the existence of that directory.
   - Installs dependencies from `/opt/fastapi-tutorial/requirements.txt` using `/opt/fastapi-tutorial/venv/bin/pip` with `/opt/fastapi-tutorial` as the working directory.
   - Enables and starts `service[postgresql]`.
   - Creates the PostgreSQL role `fastapi`, database `fastapi_db`, and database ownership and privileges through `execute[create_db_user]`. The original shell commands tolerate already-existing objects; the migration should use PostgreSQL modules for idempotence.
   - Writes `/opt/fastapi-tutorial/.env` with owner `root`, group `root`, and mode `0644`. It contains `PROJECT_NAME`, `API_VERSION`, and a `DATABASE_URL` for the local `fastapi_db` database. The database credential must be supplied through an approved secret mechanism.
   - Writes `/etc/systemd/system/fastapi-tutorial.service` with owner `root`, group `root`, and mode `0644`.
   - Configures the service with `User=root`, working directory `/opt/fastapi-tutorial`, the virtual environment in `PATH`, Uvicorn on `0.0.0.0:8000`, `Restart=always`, and `After=network.target postgresql.service`.
   - Triggers `execute[systemd_reload]` immediately when the systemd unit changes. The command is `systemctl daemon-reload`.
   - Enables and starts `service[fastapi-tutorial]`.
   - Iterations: None.

The Ansible implementation should expose the following Chef defaults in `defaults/main.yml`:

- `fastapi_tutorial_app_path`: `/opt/fastapi-tutorial`
- `fastapi_tutorial_repository`: `https://github.com/dibanez/fastapi_tutorial.git`
- `fastapi_tutorial_revision`: `main`
- `fastapi_tutorial_service_port`: `8000`

The PostgreSQL migration should use `community.postgresql.postgresql_user`, `community.postgresql.postgresql_db`, and, if required, `community.postgresql.postgresql_privs`, executing administrative tasks as the operating-system `postgres` account.

## Dependencies

**External cookbook dependencies**: None listed in the cookbook metadata.

**System package dependencies**:

Fedora/RHEL:

- `python3`
- `python3-pip`
- `git`
- `postgresql-server`
- `postgresql-contrib`
- `libpq-devel`

Debian/Ubuntu and other platforms:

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

- `/opt/fastapi-tutorial/requirements.txt`
- `/opt/fastapi-tutorial/venv/bin/uvicorn`

## Credentials

**Detection Summary**: One logical database credential was detected in one recipe source file. It is consumed by both PostgreSQL role creation and the application `DATABASE_URL`.

**Source**:
  - **Provider**: Internal hardcoded value in the Chef recipe; no external secret provider is referenced
  - **URL**: None
  - **Path**: `cookbooks/fastapi-tutorial/recipes/default.rb`

### FastAPI PostgreSQL Password

- **Variable(s)**:
  - No Chef attribute variable is used.
  - PostgreSQL role: `fastapi`
  - Database: `fastapi_db`
  - Environment variable: `DATABASE_URL`
- **Inputs**:
  - PostgreSQL role creation in `execute[create_db_user]`
  - Application environment file in `file[/opt/fastapi-tutorial/.env]`
  - Connection host: `localhost`
  - Database: `fastapi_db`
  - Database user: `fastapi`
- **Source file(s)**:
  - Definition and consumption: `cookbooks/fastapi-tutorial/recipes/default.rb`
  - The value is embedded in the PostgreSQL role-creation command.
  - The same value is embedded in the `DATABASE_URL` written to `/opt/fastapi-tutorial/.env`.
- **Current storage**: Hardcoded in Chef recipe source.
- **Migration storage**: Ansible Vault or an AAP secret credential.
- **Usage context**:
  - PostgreSQL role authentication.
  - FastAPI database connectivity through `DATABASE_URL`.
- **Secret origin**: Supplied externally through Ansible Vault or an AAP credential during migration; it must not be copied from the Chef source or committed to the role.
- **Protection**: Use `no_log: true` on tasks that may expose the credential. Consider mode `0600` for `.env`; retain `0644` only if required for semantic parity.

The repository data bag catalog contains `nginx_secrets/site`, `nginx_sites/ci.cluster.local`, `nginx_sites/status.cluster.local`, and `nginx_sites/test.cluster.local`. None is referenced by the reachable `fastapi-tutorial` execution flow and none should be used as the credential source.

## Checks for the Migration

**Files to verify**:

- `/opt/fastapi-tutorial`
- `/opt/fastapi-tutorial/requirements.txt`
- `/opt/fastapi-tutorial/venv`
- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service`
- Fedora/RHEL PostgreSQL initialization marker: `/var/lib/pgsql/data/PG_VERSION`
- Distribution-managed PostgreSQL data directory on Debian/Ubuntu

**Database objects to verify**:

- PostgreSQL role: `fastapi`
- PostgreSQL database: `fastapi_db`
- Database owner: `fastapi`
- `ALL` privileges for `fastapi` on `fastapi_db`

**Service endpoints to check**:

- FastAPI: `0.0.0.0:8000`
- PostgreSQL host: `localhost`
- PostgreSQL port: package default
- Unix socket: no explicit socket path

**Templates rendered**:

- Chef templates: none
- `/opt/fastapi-tutorial/.env`: one inline-content file resource
- `/etc/systemd/system/fastapi-tutorial.service`: one inline-content file resource

## Pre-flight checks:

```bash
# Platform
cat /etc/os-release

# Python, Git, and package verification
python3 --version
python3 -m pip --version
git --version

# Debian/Ubuntu packages
dpkg -l python3 python3-pip python3-venv git postgresql postgresql-contrib libpq-dev

# Fedora/RHEL packages
rpm -q python3 python3-pip git postgresql-server postgresql-contrib libpq-devel

# fastapi-tutorial application instance
stat -c '%A %U:%G %n' /opt/fastapi-tutorial
git -C /opt/fastapi-tutorial status --short
git -C /opt/fastapi-tutorial branch --show-current
git -C /opt/fastapi-tutorial rev-parse HEAD
test -f /opt/fastapi-tutorial/requirements.txt
test -x /opt/fastapi-tutorial/venv/bin/python
test -x /opt/fastapi-tutorial/venv/bin/pip
/opt/fastapi-tutorial/venv/bin/python --version
/opt/fastapi-tutorial/venv/bin/pip list

# PostgreSQL service instance
systemctl status postgresql --no-pager
systemctl is-enabled postgresql
systemctl is-active postgresql
ps aux | grep '[p]ostgres'
sudo -u postgres pg_isready

# fastapi_db database instance
sudo -u postgres psql -tAc "SELECT rolname FROM pg_roles WHERE rolname = 'fastapi';"
sudo -u postgres psql -tAc "SELECT datname FROM pg_database WHERE datname = 'fastapi_db';"
sudo -u postgres psql -tAc \
  "SELECT pg_get_userbyid(datdba) FROM pg_database WHERE datname = 'fastapi_db';"
sudo -u postgres psql -d fastapi_db -c "\dp"
sudo -u postgres psql -d fastapi_db -c "\l+ fastapi_db"

# Environment file without exposing the database credential
stat -c '%A %U:%G %n' /opt/fastapi-tutorial/.env
grep -E '^(PROJECT_NAME|API_VERSION)=' /opt/fastapi-tutorial/.env
grep '^DATABASE_URL=' /opt/fastapi-tutorial/.env | \
  sed -E 's#(postgresql://[^:]+:)[^@]+@#\1REDACTED@#'

# Systemd unit for fastapi-tutorial
stat -c '%A %U:%G %n' /etc/systemd/system/fastapi-tutorial.service
systemd-analyze verify /etc/systemd/system/fastapi-tutorial.service
systemctl cat fastapi-tutorial.service
systemctl show fastapi-tutorial \
  --property=ExecStart,WorkingDirectory,User,Restart,Environment
systemctl is-enabled fastapi-tutorial
systemctl is-active fastapi-tutorial

# FastAPI endpoint
ps aux | grep '[u]vicorn'
ss -tlnp | grep ':8000'
lsof -iTCP:8000 -sTCP:LISTEN
curl -i http://127.0.0.1:8000/
curl -i http://127.0.0.1:8000/openapi.json
curl -i http://127.0.0.1:8000/docs

# Logs and restart policy
journalctl -u fastapi-tutorial --no-pager -n 100
journalctl -u postgresql --no-pager -n 100
systemctl show fastapi-tutorial --property=Restart
```

Expected results:

- `fastapi_db` exists and is owned by `fastapi`.
- PostgreSQL is enabled, active, and ready.
- `fastapi-tutorial` is enabled and active.
- The application listens on `0.0.0.0:8000`.
- The systemd unit uses `/opt/fastapi-tutorial/venv/bin/uvicorn`, working directory `/opt/fastapi-tutorial`, `User=root`, and `Restart=always`.
- The application returns an HTTP response rather than a connection refusal.
- The database credential is not printed during checks or exposed in shell history.
