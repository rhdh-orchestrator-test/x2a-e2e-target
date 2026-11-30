---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys the FastAPI application from `https://github.com/dibanez/fastapi_tutorial.git` at revision `main` into `/opt/fastapi-tutorial`. It installs Python, Git, PostgreSQL, and required development packages; creates a Python virtual environment; installs `requirements.txt`; initializes and starts PostgreSQL; creates the `fastapi` PostgreSQL user and `fastapi_db` database; writes the application `.env` file; and creates, enables, and starts the `fastapi-tutorial` systemd service. The FastAPI service runs Uvicorn on `0.0.0.0:8000`. The cookbook contains one recipe and no collection iterations.

## Service Type and Instances

**Service Type**: Application Server with a PostgreSQL database dependency

**Configured Instances**:

- **fastapi-tutorial**: FastAPI application launched by Uvicorn
  - Location/Path: `/opt/fastapi-tutorial`
  - Repository: `https://github.com/dibanez/fastapi_tutorial.git`
  - Git revision: `main`
  - Virtual environment: `/opt/fastapi-tutorial/venv`
  - Systemd unit: `/etc/systemd/system/fastapi-tutorial.service`
  - Service user: `root`
  - Working directory: `/opt/fastapi-tutorial`
  - Command: `/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000`
  - Listen address: `0.0.0.0`
  - Port/Socket: TCP `8000`
  - Restart policy: `always`
  - Systemd target: `multi-user.target`
  - Dependency ordering: starts after `network.target` and `postgresql.service`

- **postgresql**: Application database service
  - Location/Path: Platform-specific PostgreSQL data directory; Fedora/RHEL initialization uses `/var/lib/pgsql/data/`
  - Port/Socket: Platform default; no custom PostgreSQL port or socket is configured
  - Database: `fastapi_db`
  - Database user: `fastapi`
  - Service name: `postgresql`

The cookbook does not define a collection attribute and has no `.each` loops or resource iterations. No additional named instances require expansion.

## File Structure

**MANDATORY: Preserve this section from the original plan.**

**Recipes:**
```text
cookbooks/fastapi-tutorial/recipes/default.rb
```

**Providers:**
```text
```

No custom Chef resources or provider files are used.

**Templates:**
```text
```

No ERB templates are rendered. Both configuration files are created with inline content in the recipe.

**Attributes:**
```text
cookbooks/fastapi-tutorial/attributes/default.rb
```

**Files:**
```text
```

No static files are deployed with `cookbook_file` or `remote_file`.

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Selects platform-specific package names.
   - On Fedora/RHEL, installs:
     - `python3`
     - `python3-pip`
     - `git`
     - `postgresql-server`
     - `postgresql-contrib`
     - `libpq-devel`
   - On non-Fedora/RHEL platforms, installs:
     - `python3`
     - `python3-pip`
     - `python3-venv`
     - `git`
     - `postgresql`
     - `postgresql-contrib`
     - `libpq-dev`
   - On Fedora/RHEL, runs `postgresql-setup --initdb` only when `/var/lib/pgsql/data/PG_VERSION` does not exist.
   - Creates `/opt/fastapi-tutorial` with owner `root`, group `root`, mode `0755`, and recursive creation enabled.
   - Synchronizes `https://github.com/dibanez/fastapi_tutorial.git` at revision `main` into `/opt/fastapi-tutorial`.
   - Creates `/opt/fastapi-tutorial/venv` using `python3 -m venv /opt/fastapi-tutorial/venv`, guarded by the virtual environment path.
   - Installs Python dependencies from `/opt/fastapi-tutorial/requirements.txt` into `/opt/fastapi-tutorial/venv` using `/opt/fastapi-tutorial/venv/bin/pip`.
   - Enables and starts the `postgresql` service.
   - Creates the PostgreSQL user `fastapi` with password `fastapi_password`.
   - Creates the `fastapi_db` database owned by `fastapi`.
   - Grants all privileges on `fastapi_db` to `fastapi`.
   - Creates `/opt/fastapi-tutorial/.env` with owner `root`, group `root`, and mode `0644`.
   - Writes the following environment configuration:
     ```dotenv
     PROJECT_NAME="FastAPI Tutorial"
     API_VERSION=1.0.0
     DATABASE_URL=postgresql://fastapi:fastapi_password@localhost/fastapi_db
     ```
   - Creates `/etc/systemd/system/fastapi-tutorial.service` with owner and permissions defined by the source file resource.
   - Writes the following systemd unit:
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
   - Immediately notifies `execute[systemd_reload]` when the systemd unit file changes.
   - Runs `systemctl daemon-reload` only when notified.
   - Enables and starts the `fastapi-tutorial` service.
   - Iterations: None. There are no `.each` loops, collection attributes, or resource iterations.

## Dependencies

**External cookbook dependencies**: None declared in `metadata.rb`.

**System package dependencies**:

- Fedora/RHEL:
  - `python3`
  - `python3-pip`
  - `git`
  - `postgresql-server`
  - `postgresql-contrib`
  - `libpq-devel`
- Non-Fedora/RHEL:
  - `python3`
  - `python3-pip`
  - `python3-venv`
  - `git`
  - `postgresql`
  - `postgresql-contrib`
  - `libpq-dev`

**Application dependencies**:

- `/opt/fastapi-tutorial/requirements.txt`
- Python virtual environment at `/opt/fastapi-tutorial/venv`

**Service dependencies**:

- `postgresql`
- `fastapi-tutorial`
- The FastAPI systemd unit starts after `network.target` and `postgresql.service`.

## Credentials

**Detection Summary**: 1 credential detected across 1 file.

**Source**:

- **Provider**: Hardcoded in the Chef recipe
- **URL**: None
- **Path**: None

### PostgreSQL application password

- **Variable(s)**: No Chef attribute variable is used; the literal password is `fastapi_password`.
- **Source file(s)**:
  - `cookbooks/fastapi-tutorial/recipes/default.rb`
- **Current storage**: Hardcoded in the `execute[create_db_user]` command and repeated in the inline `.env` content.
- **Usage context**:
  - Creates PostgreSQL user `fastapi`.
  - Authenticates the application to database `fastapi_db`.
  - Appears in:
    ```text
    postgresql://fastapi:fastapi_password@localhost/fastapi_db
    ```
  - Is written to `/opt/fastapi-tutorial/.env`.

The Ansible migration should store this value in Ansible Vault or an external secrets provider rather than retaining it as plaintext in a playbook, role defaults, or committed `.env` content.

No data bags, encrypted data bags, Chef Vault, CyberArk, Conjur, environment-variable secret references, TLS certificates, private keys, API keys, or tokens were detected.

## Checks for the Migration

**Files to verify**:

- `cookbooks/fastapi-tutorial/recipes/default.rb`
- `cookbooks/fastapi-tutorial/attributes/default.rb`
- `/opt/fastapi-tutorial/requirements.txt`
- `/opt/fastapi-tutorial/venv`
- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service`
- `/var/lib/pgsql/data/` on Fedora/RHEL
- PostgreSQL database `fastapi_db`
- PostgreSQL user `fastapi`

**Service endpoints to check**:

- **fastapi-tutorial**: `0.0.0.0:8000`
- **postgresql**: Platform-default listener and socket; no custom port or socket is configured.

**Templates rendered**:

- No templates are rendered.
- `/opt/fastapi-tutorial/.env`: inline file content, rendered once.
- `/etc/systemd/system/fastapi-tutorial.service`: inline file content, rendered once.

## Pre-flight checks

```bash
# Confirm package and runtime prerequisites
python3 --version
git --version
/opt/fastapi-tutorial/venv/bin/python --version
/opt/fastapi-tutorial/venv/bin/pip --version
test -f /opt/fastapi-tutorial/requirements.txt

# Verify the fastapi-tutorial instance and repository
ls -ld /opt/fastapi-tutorial
ls -ld /opt/fastapi-tutorial/venv
git -C /opt/fastapi-tutorial status --short
git -C /opt/fastapi-tutorial branch --show-current
git -C /opt/fastapi-tutorial log -1 --oneline

# Verify the PostgreSQL instance
systemctl status postgresql
systemctl is-enabled postgresql
systemctl is-active postgresql

# Verify the PostgreSQL user and database
sudo -u postgres psql -tAc "SELECT 1 FROM pg_roles WHERE rolname='fastapi';"
sudo -u postgres psql -tAc "SELECT 1 FROM pg_database WHERE datname='fastapi_db';"
sudo -u postgres psql -d fastapi_db -c "SELECT current_database(), current_user;"

# Verify application database credentials
PGPASSWORD='fastapi_password' psql \
  -h localhost \
  -U fastapi \
  -d fastapi_db \
  -c "SELECT current_user, current_database();"

# Verify the application environment file
stat -c '%A %U:%G %n' /opt/fastapi-tutorial/.env
grep -E '^(PROJECT_NAME|API_VERSION|DATABASE_URL)=' /opt/fastapi-tutorial/.env

# Verify the fastapi-tutorial systemd instance
systemctl daemon-reload
systemctl cat fastapi-tutorial
systemctl status fastapi-tutorial
systemctl is-enabled fastapi-tutorial
systemctl is-active fastapi-tutorial
systemctl show fastapi-tutorial \
  --property=User,WorkingDirectory,ExecStart,Restart,Environment

# Verify the FastAPI endpoint
curl -i http://127.0.0.1:8000/
ps aux | grep '[u]vicorn'

# Verify the FastAPI listener
ss -ltnp | grep ':8000'
lsof -nP -iTCP:8000 -sTCP:LISTEN

# Verify the PostgreSQL listener
ss -ltnp | grep postgres

# Review service logs
journalctl -u postgresql --no-pager -n 50
journalctl -u fastapi-tutorial --no-pager -n 50
```

Expected results:

- The `main` revision of `https://github.com/dibanez/fastapi_tutorial.git` is checked out.
- PostgreSQL is enabled and active.
- PostgreSQL user `fastapi` and database `fastapi_db` exist.
- The application credentials successfully connect to `fastapi_db`.
- `/opt/fastapi-tutorial/.env` is owned by `root:root` with mode `0644`.
- The `fastapi-tutorial` service is enabled and active.
- Uvicorn listens on TCP port `8000` according to the `0.0.0.0` bind setting.
- The FastAPI endpoint returns an HTTP response.
- Logs contain no PostgreSQL startup failures, authentication failures, missing Python modules, Uvicorn import errors, permission errors, or port-binding failures.