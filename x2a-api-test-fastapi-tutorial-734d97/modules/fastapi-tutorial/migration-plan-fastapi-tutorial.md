---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys the `fastapi-tutorial` FastAPI application from `https://github.com/dibanez/fastapi_tutorial.git` at revision `main` into `/opt/fastapi-tutorial`. It installs Python, Git, PostgreSQL, and PostgreSQL development packages; creates a Python virtual environment; installs application dependencies; initializes and starts PostgreSQL; creates the `fastapi` PostgreSQL user and `fastapi_db` database; writes an application `.env` file containing a hardcoded database password; and creates and starts a systemd service listening on `0.0.0.0:8000`.

## Service Type and Instances

**Service Type**: Application Server backed by PostgreSQL

**Configured Instances**:

- **fastapi-tutorial**: FastAPI application server
  - Location/Path: `/opt/fastapi-tutorial`
  - Repository: `https://github.com/dibanez/fastapi_tutorial.git`
  - Revision: `main`
  - Virtual environment: `/opt/fastapi-tutorial/venv`
  - Systemd unit: `/etc/systemd/system/fastapi-tutorial.service`
  - Service user: `root`
  - Working directory: `/opt/fastapi-tutorial`
  - Startup command: `/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000`
  - Port: `8000`
  - Bind address: `0.0.0.0`
  - Restart policy: `always`
  - Dependency: `postgresql.service`

- **postgresql**: PostgreSQL database service for the FastAPI application
  - Location/Path: Platform-managed PostgreSQL data directory
  - Port/Socket: TCP port `5432` by default; no alternate port or application-specific socket is configured
  - Database user: `fastapi`
  - Database: `fastapi_db`
  - Database owner: `fastapi`
  - Dependency: Initialized before service startup on Fedora/RHEL systems

There are no collection attributes or `.each` iterations in the reachable execution flow.

## File Structure

**Recipes:**
```text
cookbooks/fastapi-tutorial/recipes/default.rb
```

**Providers:**
```text
```

No custom Chef resources are used, so no provider files are involved.

**Templates:**
```text
```

No ERB templates are used. Configuration is written using inline `file` resources.

**Attributes:**
```text
cookbooks/fastapi-tutorial/attributes/default.rb
```

**Files:**
```text
```

No static files are deployed with `cookbook_file` or `remote_file`.

**Data bags:**
```text
```

No data bags are referenced by the selected cookbook's reachable execution flow.

## Attributes

**Source file**: `cookbooks/fastapi-tutorial/attributes/default.rb`

| Attribute | Value |
|---|---|
| `node['fastapi_tutorial']['app_path']` | `/opt/fastapi-tutorial` |
| `node['fastapi_tutorial']['repository']` | `https://github.com/dibanez/fastapi_tutorial.git` |
| `node['fastapi_tutorial']['revision']` | `main` |
| `node['fastapi_tutorial']['service_port']` | `8000` |

## Module Explanation

The cookbook performs operations in this order:

1. **`default`** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Branches on `platform_family?('fedora', 'rhel')`.
   - On Fedora/RHEL, installs `python3`, `python3-pip`, `git`, `postgresql-server`, `postgresql-contrib`, and `libpq-devel`.
   - On non-Fedora/RHEL platforms, installs `python3`, `python3-pip`, `python3-venv`, `git`, `postgresql`, `postgresql-contrib`, and `libpq-dev`.
   - On Fedora/RHEL, runs `postgresql-setup --initdb` through `execute[initialize_postgresql]` when `/var/lib/pgsql/data/PG_VERSION` does not exist.
   - Creates `/opt/fastapi-tutorial` with owner `root`, group `root`, mode `0755`, and recursive creation enabled.
   - Synchronizes `https://github.com/dibanez/fastapi_tutorial.git` at revision `main` into `/opt/fastapi-tutorial`.
   - Creates the virtual environment with `execute[create_venv]`:
     ```bash
     python3 -m venv /opt/fastapi-tutorial/venv
     ```
     guarded by `/opt/fastapi-tutorial/venv`.
   - Installs dependencies with `execute[install_dependencies]`:
     ```bash
     /opt/fastapi-tutorial/venv/bin/pip install -r /opt/fastapi-tutorial/requirements.txt
     ```
     using `/opt/fastapi-tutorial` as the working directory.
   - Enables and starts `postgresql`.
   - Creates the PostgreSQL user `fastapi` with password `fastapi_password`.
   - Creates the `fastapi_db` database owned by `fastapi`.
   - Grants all privileges on `fastapi_db` to `fastapi`.
   - Writes `/opt/fastapi-tutorial/.env` with owner `root`, group `root`, and mode `0644`:
     ```dotenv
     PROJECT_NAME="FastAPI Tutorial"
     API_VERSION=1.0.0
     DATABASE_URL=postgresql://fastapi:fastapi_password@localhost/fastapi_db
     ```
   - Writes `/etc/systemd/system/fastapi-tutorial.service` with owner `root`, group `root`, and mode `0644`:
     ```ini
     [Unit]
     Description=FastAPI Tutorial Service
     After=network.target postgresql.service

     [Service]
     Type=simple
     User=root
     WorkingDirectory=/opt/fastapi-tutorial
     Environment="PATH=/opt/fastapi-tutorial/venv/bin"
     ExecStart=/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000
     Restart=always

     [Install]
     WantedBy=multi-user.target
     ```
   - Triggers `execute[systemd_reload]` with `systemctl daemon-reload` when the systemd unit changes.
   - Enables and starts the `fastapi-tutorial` service after the application directory, repository, virtual environment, dependencies, PostgreSQL service, database credentials, `.env` file, systemd unit, and daemon reload are available.
   - No `.each` loops or collection iterations are present.

## Dependencies

**External cookbook dependencies**: None declared in the provided metadata.

**System package dependencies**:

**Fedora/RHEL:**
- `python3`
- `python3-pip`
- `git`
- `postgresql-server`
- `postgresql-contrib`
- `libpq-devel`
- RHEL initialization command: `postgresql-setup --initdb`

**Non-Fedora/RHEL:**
- `python3`
- `python3-pip`
- `python3-venv`
- `git`
- `postgresql`
- `postgresql-contrib`
- `libpq-dev`

**Application dependencies**:
- Python packages listed in `/opt/fastapi-tutorial/requirements.txt`

**Service dependencies**:
- `postgresql`
- `fastapi-tutorial`

## Credentials

**Detection Summary**: 1 credential detected across 2 source locations.

**Source**:
  - **Provider**: Hardcoded in the Chef recipe
  - **URL**: None detected
  - **Path**: None detected
  - **Data bag**: None referenced
  - **Vault**: None detected

### PostgreSQL application password

- **Variable/name**: `fastapi_password`
- **Source file(s)**:
  - `cookbooks/fastapi-tutorial/recipes/default.rb`
  - Generated file `/opt/fastapi-tutorial/.env`
- **Current storage**: Hardcoded in the Chef recipe and written to a plaintext environment file
- **Usage context**:
  - Creates the PostgreSQL `fastapi` user
  - Authenticates the FastAPI application through `DATABASE_URL`
- **Value in source**: `fastapi_password`

The password is used in:

```bash
CREATE USER fastapi WITH PASSWORD 'fastapi_password';
```

and:

```dotenv
DATABASE_URL=postgresql://fastapi:fastapi_password@localhost/fastapi_db
```

Store this value in Ansible Vault or another approved secret-management system during migration. Avoid placing it in role defaults, Git, task output, or an unprotected variable file. The current `.env` mode is `0644`, making the password readable by all local users; a more restrictive mode should be considered if application behavior permits.

No SSL/TLS certificates, private keys, API keys, tokens, or environment-variable secret lookups were detected.

## Checks for the Migration

**Files to verify**:

- `/opt/fastapi-tutorial`
- `/opt/fastapi-tutorial/requirements.txt`
- `/opt/fastapi-tutorial/venv`
- `/opt/fastapi-tutorial/venv/bin/python`
- `/opt/fastapi-tutorial/venv/bin/pip`
- `/opt/fastapi-tutorial/venv/bin/uvicorn`
- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service`
- `/var/lib/pgsql/data/PG_VERSION` on Fedora/RHEL systems

**Service endpoints to check**:

- `fastapi-tutorial`: `0.0.0.0:8000`
- `postgresql`: TCP port `5432` when TCP listening is enabled
- PostgreSQL Unix socket: platform default; no application-specific socket is configured

**Templates rendered**:

None. The cookbook uses inline `file` resources instead of templates.

**Template/render counts**:
- ERB templates rendered: `0`
- Inline environment files written: `1`
- Inline systemd unit files written: `1`

**Configuration content to verify**:

- `/opt/fastapi-tutorial/.env`
  - `PROJECT_NAME`
  - `API_VERSION`
  - `DATABASE_URL`
- `/etc/systemd/system/fastapi-tutorial.service`
  - `WorkingDirectory`
  - `Environment`
  - `ExecStart`
  - `Restart`
  - `After`

## Pre-flight checks

### Fedora/RHEL package and PostgreSQL initialization checks

```bash
rpm -q python3
rpm -q python3-pip
rpm -q git
rpm -q postgresql-server
rpm -q postgresql-contrib
rpm -q libpq-devel
test -f /var/lib/pgsql/data/PG_VERSION
```

### Ubuntu/Debian package checks

```bash
dpkg -s python3
dpkg -s python3-pip
dpkg -s python3-venv
dpkg -s git
dpkg -s postgresql
dpkg -s postgresql-contrib
dpkg -s libpq-dev
```

### FastAPI application instance: `fastapi-tutorial`

```bash
test -d /opt/fastapi-tutorial
test -f /opt/fastapi-tutorial/requirements.txt
test -d /opt/fastapi-tutorial/venv
test -x /opt/fastapi-tutorial/venv/bin/python
test -x /opt/fastapi-tutorial/venv/bin/pip
test -x /opt/fastapi-tutorial/venv/bin/uvicorn
/opt/fastapi-tutorial/venv/bin/pip check
/opt/fastapi-tutorial/venv/bin/python --version
/opt/fastapi-tutorial/venv/bin/pip show fastapi
/opt/fastapi-tutorial/venv/bin/pip show uvicorn
```

Validate the environment file:

```bash
grep '^PROJECT_NAME=' /opt/fastapi-tutorial/.env
grep '^API_VERSION=' /opt/fastapi-tutorial/.env
grep '^DATABASE_URL=postgresql://fastapi:.*@localhost/fastapi_db$' /opt/fastapi-tutorial/.env
stat -c '%U:%G %a %n' /opt/fastapi-tutorial/.env
```

Expected environment file permissions:

```text
root:root 644 /opt/fastapi-tutorial/.env
```

Validate the systemd instance:

```bash
test -f /etc/systemd/system/fastapi-tutorial.service
systemctl daemon-reload
systemctl cat fastapi-tutorial
systemctl is-enabled fastapi-tutorial
systemctl is-active fastapi-tutorial
systemctl show fastapi-tutorial --property=User,WorkingDirectory,ExecStart,Restart,After
stat -c '%U:%G %a %n' /etc/systemd/system/fastapi-tutorial.service
```

Expected unit file permissions:

```text
root:root 644 /etc/systemd/system/fastapi-tutorial.service
```

Validate the FastAPI listener and endpoint:

```bash
ss -tlnp | grep ':8000'
lsof -iTCP:8000 -sTCP:LISTEN
curl -I http://127.0.0.1:8000/
```

Expected listener:

```text
0.0.0.0:8000
```

If the checked-out application defines a health endpoint, also run:

```bash
curl -i http://127.0.0.1:8000/health
```

The cookbook does not define a specific health endpoint, so `/health` is optional.

Check the process and logs:

```bash
ps -ef | grep '[u]vicorn app.main:app'
journalctl -u fastapi-tutorial --no-pager -n 100
systemctl show fastapi-tutorial --property=Result,ExecMainStatus,ExecMainCode
```

### PostgreSQL instance: `postgresql`

```bash
systemctl status postgresql
systemctl is-enabled postgresql
systemctl is-active postgresql
```

Verify the `fastapi` database user:

```bash
sudo -u postgres psql -tAc "SELECT rolname FROM pg_roles WHERE rolname = 'fastapi';"
```

Expected output:

```text
fastapi
```

Verify the `fastapi_db` database:

```bash
sudo -u postgres psql -tAc "SELECT datname FROM pg_database WHERE datname = 'fastapi_db';"
```

Expected output:

```text
fastapi_db
```

Verify database ownership:

```bash
sudo -u postgres psql -tAc "SELECT datname, pg_get_userbyid(datdba) FROM pg_database WHERE datname = 'fastapi_db';"
```

Expected output should identify `fastapi_db` as owned by `fastapi`.

Verify application connectivity:

```bash
PGPASSWORD='fastapi_password' psql \
  -h localhost \
  -U fastapi \
  -d fastapi_db \
  -c "SELECT current_database(), current_user;"
```

Expected values:

```text
Database: fastapi_db
User: fastapi
```

Validate the PostgreSQL listener when TCP is enabled:

```bash
ss -tlnp | grep ':5432'
lsof -iTCP:5432 -sTCP:LISTEN
```

Check PostgreSQL logs and failures:

```bash
journalctl -u postgresql --no-pager -n 100
systemctl show postgresql --property=Result,ExecMainStatus,ExecMainCode
```

The cookbook does not configure a PostgreSQL listen address or alternate port; PostgreSQL connectivity must use the platform's default configuration.