---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys one FastAPI application from the `main` branch of `https://github.com/dibanez/fastapi_tutorial.git` into `/opt/fastapi-tutorial`. It installs Python, Git, PostgreSQL dependencies, and the required Python packages; creates a virtual environment; manages PostgreSQL; creates the `fastapi` PostgreSQL user and `fastapi_db` database; writes an environment file containing the database connection; and manages a systemd service named `fastapi-tutorial` listening on `0.0.0.0:8000`. Explicit PostgreSQL initialization with `postgresql-setup --initdb` occurs only on Fedora/RHEL systems.

## Service Type and Instances

**Service Type**: Application Server with a PostgreSQL database dependency

**Configured Instances**:

- **fastapi-tutorial**: FastAPI application served by Uvicorn
  - Location/Path: `/opt/fastapi-tutorial`
  - Repository: `https://github.com/dibanez/fastapi_tutorial.git`
  - Revision: `main`
  - Virtual environment: `/opt/fastapi-tutorial/venv`
  - Systemd unit: `/etc/systemd/system/fastapi-tutorial.service`
  - Service user: `root`
  - Working directory: `/opt/fastapi-tutorial`
  - Startup command: `/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000`
  - Port/Socket: `0.0.0.0:8000`
  - Restart policy: `always`
  - Dependency: `postgresql.service`
  - Application module: `app.main:app`; the repository must provide the corresponding Python module, commonly `/opt/fastapi-tutorial/app/main.py`

- **fastapi_db**: PostgreSQL application database
  - Location/Path: Local PostgreSQL instance
  - Owner: `fastapi`
  - Privileges: `ALL`
  - Host: `localhost`
  - Common TCP port: `5432`

- **fastapi**: PostgreSQL application user
  - Location/Path: Local PostgreSQL instance
  - Password: `fastapi_password`
  - Database access: Owner and `ALL PRIVILEGES` on `fastapi_db`

No collection iteration or `.each` loop is present in the cookbook. The configured application and database objects are explicitly defined instances.

## File Structure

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

The cookbook writes `/opt/fastapi-tutorial/.env` and `/etc/systemd/system/fastapi-tutorial.service` with inline Chef `file` resources. It does not render ERB templates or deploy static files from a `files/` directory.

## Module Explanation

The cookbook performs operations in the following execution order:

1. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Selects platform-specific system packages.
   - On Fedora/RHEL, installs `python3`, `python3-pip`, `git`, `postgresql-server`, `postgresql-contrib`, and `libpq-devel`.
   - On Debian/Ubuntu and other non-Fedora/RHEL systems, installs `python3`, `python3-pip`, `python3-venv`, `git`, `postgresql`, `postgresql-contrib`, and `libpq-dev`.
   - On Fedora/RHEL only, runs `postgresql-setup --initdb` with `creates: /var/lib/pgsql/data/PG_VERSION`.
   - Creates `/opt/fastapi-tutorial` owned by `root:root` with mode `0755`.
   - Synchronizes `https://github.com/dibanez/fastapi_tutorial.git` at revision `main` into `/opt/fastapi-tutorial`.
   - Creates `/opt/fastapi-tutorial/venv` using `python3 -m venv`.
   - Installs `/opt/fastapi-tutorial/requirements.txt` into the virtual environment.
   - Enables and starts the `postgresql` service.
   - Creates the PostgreSQL user `fastapi` with password `fastapi_password`.
   - Creates the `fastapi_db` database owned by `fastapi`.
   - Grants `ALL PRIVILEGES` on `fastapi_db` to `fastapi`.
   - Writes `/opt/fastapi-tutorial/.env` with project metadata and the PostgreSQL connection string.
   - Writes `/etc/systemd/system/fastapi-tutorial.service`.
   - Immediately runs `systemctl daemon-reload` when the systemd unit changes.
   - Enables and starts the `fastapi-tutorial` service.

   **Resources and commands:**
   - `package` resources for the Fedora/RHEL and non-Fedora/RHEL package branches.
   - `execute[initialize_postgresql]` on Fedora/RHEL, guarded by `/var/lib/pgsql/data/PG_VERSION`.
   - `directory[node['fastapi_tutorial']['app_path']]`.
   - `git[node['fastapi_tutorial']['app_path']]`.
   - `execute[create_venv]`, guarded by `/opt/fastapi-tutorial/venv`.
   - `execute[install_dependencies]`, running `/opt/fastapi-tutorial/venv/bin/pip install -r /opt/fastapi-tutorial/requirements.txt` from `/opt/fastapi-tutorial`.
   - `service[postgresql]`.
   - `execute[create_db_user]`, containing PostgreSQL user, database, and grant commands.
   - `file[#{node['fastapi_tutorial']['app_path']}/.env]`.
   - `file[/etc/systemd/system/#{service_name}.service]`, resolving to `file[/etc/systemd/system/fastapi-tutorial.service]`.
   - `execute[systemd_reload]`, initially disabled and notified immediately by the systemd unit resource.
   - `service[service_name]`, resolving to `service[fastapi-tutorial]`.

   **Attributes used:**
   - `node['fastapi_tutorial']['app_path']`: `/opt/fastapi-tutorial`
   - `node['fastapi_tutorial']['repository']`: `https://github.com/dibanez/fastapi_tutorial.git`
   - `node['fastapi_tutorial']['revision']`: `main`
   - `node['fastapi_tutorial']['service_port']`: `8000`

   **Iterations:** No `.each` loops or collection iterations are present.

## Dependencies

**External cookbook dependencies**: None are declared in the supplied metadata.

**System package dependencies**:

- **Fedora/RHEL**:
  - `python3`
  - `python3-pip`
  - `git`
  - `postgresql-server`
  - `postgresql-contrib`
  - `libpq-devel`

- **Debian/Ubuntu and other non-Fedora/RHEL systems**:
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

The FastAPI systemd unit declares:

```text
After=network.target postgresql.service
```

## Credentials

**Detection Summary**: 1 credential detected in 1 recipe file.

**Source**:
  - **Provider**: Hardcoded in the Chef recipe
  - **URL**: None
  - **Path**: None

### PostgreSQL application password

- **Variable(s)**: No Chef attribute variable is used; the literal password is `fastapi_password`.
- **Source file(s)**:
  - `cookbooks/fastapi-tutorial/recipes/default.rb`
- **Current storage**: Hardcoded in the PostgreSQL `execute` resource and repeated in the inline `.env` file.
- **Usage context**:
  - Creates PostgreSQL user `fastapi`:
    ```sql
    CREATE USER fastapi WITH PASSWORD 'fastapi_password';
    ```
  - Connects the application to PostgreSQL:
    ```text
    DATABASE_URL=postgresql://fastapi:fastapi_password@localhost/fastapi_db
    ```

The Ansible migration should store the password in Ansible Vault or an AAP credential/injected secret. It must not be committed in plaintext role, inventory, or variable files. Tasks that handle the password or `.env` content should use `no_log: true`.

No data bags, encrypted data bags, Chef Vault, CyberArk, Conjur, HashiCorp Vault, AWS Secrets Manager, environment-variable secret lookups, TLS certificates, private keys, or API tokens were detected.

## Checks for the Migration

**Files to verify**:

- `cookbooks/fastapi-tutorial/recipes/default.rb`
- `cookbooks/fastapi-tutorial/attributes/default.rb`
- `/opt/fastapi-tutorial`
- `/opt/fastapi-tutorial/requirements.txt`
- `/opt/fastapi-tutorial/app/main.py` or the repository’s verified module path for `app.main:app`
- `/opt/fastapi-tutorial/venv`
- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service`
- `/var/lib/pgsql/data/PG_VERSION` on Fedora/RHEL
- The distribution-managed PostgreSQL data directory on Debian/Ubuntu

**Service endpoints to check**:

- FastAPI: `0.0.0.0:8000`
- PostgreSQL: local Unix socket and/or local TCP endpoint, commonly `127.0.0.1:5432`

**Templates rendered**:

- None; 0 Chef templates rendered.
- `/opt/fastapi-tutorial/.env`: 1 inline file created
- `/etc/systemd/system/fastapi-tutorial.service`: 1 inline file created

## Pre-flight checks

```bash
# Verify the FastAPI application instance
systemctl status fastapi-tutorial
systemctl is-enabled fastapi-tutorial
systemctl is-active fastapi-tutorial
systemctl show fastapi-tutorial --property=ExecStart,User,WorkingDirectory,Environment,Restart
curl -i http://127.0.0.1:8000/
curl -i http://127.0.0.1:8000/docs
ss -tlnp | grep ':8000'
lsof -iTCP:8000 -sTCP:LISTEN

# Verify the FastAPI application files and virtual environment
ls -ld /opt/fastapi-tutorial
ls -ld /opt/fastapi-tutorial/venv
test -f /opt/fastapi-tutorial/requirements.txt
test -f /opt/fastapi-tutorial/app/main.py
test -x /opt/fastapi-tutorial/venv/bin/python
test -x /opt/fastapi-tutorial/venv/bin/pip
test -x /opt/fastapi-tutorial/venv/bin/uvicorn
git -C /opt/fastapi-tutorial rev-parse --abbrev-ref HEAD
git -C /opt/fastapi-tutorial rev-parse HEAD
/opt/fastapi-tutorial/venv/bin/pip check
/opt/fastapi-tutorial/venv/bin/python --version
/opt/fastapi-tutorial/venv/bin/uvicorn --version

# Verify the PostgreSQL instance
systemctl status postgresql
systemctl is-enabled postgresql
systemctl is-active postgresql
sudo -u postgres psql -c "SELECT version();"
ss -tlnp | grep ':5432'

# On Fedora/RHEL, verify explicit initialization
test -f /var/lib/pgsql/data/PG_VERSION

# Verify the PostgreSQL user and database
sudo -u postgres psql -tAc "SELECT usename FROM pg_catalog.pg_user WHERE usename = 'fastapi';"
sudo -u postgres psql -tAc "SELECT datname FROM pg_database WHERE datname = 'fastapi_db';"
sudo -u postgres psql -tAc "SELECT datname, pg_get_userbyid(datdba) FROM pg_database WHERE datname = 'fastapi_db';"
PGPASSWORD='fastapi_password' psql -h 127.0.0.1 -U fastapi -d fastapi_db -c "SELECT current_database(), current_user;"

# Verify application configuration without exposing secrets unnecessarily
grep '^PROJECT_NAME=' /opt/fastapi-tutorial/.env
grep '^API_VERSION=' /opt/fastapi-tutorial/.env
test -f /opt/fastapi-tutorial/.env
stat -c '%U:%G %a %n' /opt/fastapi-tutorial/.env

# Verify the FastAPI systemd unit
systemd-analyze verify /etc/systemd/system/fastapi-tutorial.service
grep '^After=' /etc/systemd/system/fastapi-tutorial.service
grep '^WorkingDirectory=' /etc/systemd/system/fastapi-tutorial.service
grep '^ExecStart=' /etc/systemd/system/fastapi-tutorial.service
grep '^Restart=' /etc/systemd/system/fastapi-tutorial.service

# Verify logs and process state
journalctl -u fastapi-tutorial --no-pager -n 100
journalctl -u postgresql --no-pager -n 100
systemctl --failed
ps -ef | grep '[u]vicorn'
systemctl show fastapi-tutorial --property=MainPID
```

Expected results:

- `fastapi-tutorial` is enabled and active.
- The service runs as `root` from `/opt/fastapi-tutorial`.
- Uvicorn listens on `0.0.0.0:8000`.
- PostgreSQL is enabled and active under the platform-appropriate service name.
- The `fastapi` user and `fastapi_db` database exist.
- `fastapi_db` is owned by `fastapi`.
- The application credentials connect successfully to `fastapi_db`.
- `pip check` reports no broken requirements.
- The systemd unit contains:
  ```text
  After=network.target postgresql.service
  WorkingDirectory=/opt/fastapi-tutorial
  ExecStart=/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000
  Restart=always
  ```

On distributions with a versioned PostgreSQL unit, use the discovered platform-specific service name while preserving the intended PostgreSQL enablement and startup behavior.