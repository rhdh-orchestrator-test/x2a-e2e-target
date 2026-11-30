---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys the FastAPI Tutorial application from `https://github.com/dibanez/fastapi_tutorial.git` at revision `main` under `/opt/fastapi-tutorial`. It installs Python, Git, PostgreSQL, and PostgreSQL development packages; initializes and starts PostgreSQL; creates the `fastapi` PostgreSQL role and `fastapi_db` database; creates a Python virtual environment; installs application requirements; writes a `.env` file containing the database connection string; and manages the `fastapi-tutorial` systemd service listening on TCP port `8000`.

## Service Type and Instances

**Service Type**: Application Server with a PostgreSQL database dependency

**Configured Instances**:

- **fastapi-tutorial**: FastAPI application served by Uvicorn
  - Location/Path: `/opt/fastapi-tutorial`
  - Repository: `https://github.com/dibanez/fastapi_tutorial.git`
  - Revision: `main`
  - Python virtual environment: `/opt/fastapi-tutorial/venv`
  - Systemd unit: `/etc/systemd/system/fastapi-tutorial.service`
  - Service user: `root`
  - Working directory: `/opt/fastapi-tutorial`
  - Startup command: `/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000`
  - Listen address: `0.0.0.0`
  - Port: `8000`
  - Restart policy: `always`
  - Dependencies: `network.target` and `postgresql.service`

- **postgresql**: Application database service
  - Location/Path: Platform-default PostgreSQL data directory; Fedora/RHEL initialization path is `/var/lib/pgsql/data`
  - Port/Socket: TCP `5432` and the platform-default PostgreSQL Unix socket
  - Key Config: Role `fastapi`, database `fastapi_db`, database owner `fastapi`
  - Service unit: `postgresql.service`

The cookbook has no collection attributes and no `.each` loops. There are no repeated application instances to expand.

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

No ERB templates are rendered. Configuration files are generated directly with Chef `file` resources.

**Attributes:**
```text
cookbooks/fastapi-tutorial/attributes/default.rb
```

**Files:**
```text
```

No static files are deployed by `cookbook_file` or `remote_file`.

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Evaluates `platform_family?('fedora', 'rhel')`.
   - On Fedora/RHEL, installs `python3`, `python3-pip`, `git`, `postgresql-server`, `postgresql-contrib`, and `libpq-devel`.
   - On other supported platforms, including Ubuntu, installs `python3`, `python3-pip`, `python3-venv`, `git`, `postgresql`, `postgresql-contrib`, and `libpq-dev`.
   - On Fedora/RHEL, runs `postgresql-setup --initdb` when `/var/lib/pgsql/data/PG_VERSION` does not exist.
   - Creates `/opt/fastapi-tutorial` with owner `root`, group `root`, and mode `0755`.
   - Synchronizes `https://github.com/dibanez/fastapi_tutorial.git` at revision `main` into `/opt/fastapi-tutorial`.
   - Creates `/opt/fastapi-tutorial/venv` with `python3 -m venv`, guarded by the directory’s existence.
   - Installs dependencies using `/opt/fastapi-tutorial/venv/bin/pip install -r /opt/fastapi-tutorial/requirements.txt`.
   - Enables and starts `postgresql.service`.
   - Creates the PostgreSQL role `fastapi` with password `fastapi_password`.
   - Creates the `fastapi_db` database owned by `fastapi` and grants `fastapi` all privileges on it.
   - Writes `/opt/fastapi-tutorial/.env` with owner `root`, group `root`, and mode `0644`.
   - Deploys `/etc/systemd/system/fastapi-tutorial.service` with owner `root`, group `root`, and mode `0644`.
   - Reloads systemd immediately when the service unit changes.
   - Enables and starts `fastapi-tutorial.service`.

   **Platform-specific package iterations:**
   - **Fedora/RHEL package set**: `python3`, `python3-pip`, `git`, `postgresql-server`, `postgresql-contrib`, `libpq-devel`
   - **Non-Fedora/RHEL package set**: `python3`, `python3-pip`, `python3-venv`, `git`, `postgresql`, `postgresql-contrib`, `libpq-dev`

   **PostgreSQL initialization:**
   - Resource: `execute[initialize_postgresql]`
   - Command: `postgresql-setup --initdb`
   - Guard: `/var/lib/pgsql/data/PG_VERSION`

   **Application directory:**
   - Resource: `directory[node['fastapi_tutorial']['app_path']]`
   - Resolved path: `/opt/fastapi-tutorial`

   **Repository synchronization:**
   - Resource: `git[node['fastapi_tutorial']['app_path']]`
   - Resolved path: `/opt/fastapi-tutorial`
   - Repository: `https://github.com/dibanez/fastapi_tutorial.git`
   - Revision: `main`
   - Action: `sync`

   **Virtual environment:**
   - Resource: `execute[create_venv]`
   - Command: `python3 -m venv /opt/fastapi-tutorial/venv`
   - Guard: `/opt/fastapi-tutorial/venv`

   **Python dependencies:**
   - Resource: `execute[install_dependencies]`
   - Command: `/opt/fastapi-tutorial/venv/bin/pip install -r /opt/fastapi-tutorial/requirements.txt`
   - Working directory: `/opt/fastapi-tutorial`

   **PostgreSQL service:**
   - Resource: `service[postgresql]`
   - Actions: `enable`, `start`

   **PostgreSQL objects:**
   - Resource: `execute[create_db_user]`
   - Role: `fastapi`
   - Password: `fastapi_password`
   - Database: `fastapi_db`
   - Owner: `fastapi`
   - Privileges: all privileges on `fastapi_db`

   **Environment file:**
   - Resource: `file[#{node['fastapi_tutorial']['app_path']}/.env]`
   - Resolved path: `/opt/fastapi-tutorial/.env`
   - Content:
     ```dotenv
     PROJECT_NAME="FastAPI Tutorial"
     API_VERSION=1.0.0
     DATABASE_URL=postgresql://fastapi:fastapi_password@localhost/fastapi_db
     ```

   **Systemd unit:**
   - Resource: `file[/etc/systemd/system/#{service_name}.service]`
   - Resolved path: `/etc/systemd/system/fastapi-tutorial.service`
   - Type: `simple`
   - User: `root`
   - Working directory: `/opt/fastapi-tutorial`
   - Environment PATH: `/opt/fastapi-tutorial/venv/bin`
   - Application: `app.main:app`
   - Bind address: `0.0.0.0`
   - Port: `8000`
   - Restart policy: `always`
   - Ordering: after `network.target` and `postgresql.service`
   - Install target: `multi-user.target`

   **Systemd reload:**
   - Resource: `execute[systemd_reload]`
   - Command: `systemctl daemon-reload`
   - Action: `nothing`
   - Trigger: immediate execution when the systemd unit file changes

   **FastAPI service:**
   - Resource: `service[service_name]`
   - Resolved service name: `fastapi-tutorial`
   - Actions: `enable`, `start`

### Attributes

Defined in `cookbooks/fastapi-tutorial/attributes/default.rb`:

| Chef attribute | Default value | Ansible equivalent |
|---|---|---|
| `node['fastapi_tutorial']['app_path']` | `/opt/fastapi-tutorial` | `fastapi_tutorial_app_path` |
| `node['fastapi_tutorial']['repository']` | `https://github.com/dibanez/fastapi_tutorial.git` | `fastapi_tutorial_repository` |
| `node['fastapi_tutorial']['revision']` | `main` | `fastapi_tutorial_revision` |
| `node['fastapi_tutorial']['service_port']` | `8000` | `fastapi_tutorial_service_port` |

These values should become Ansible role defaults or variables rather than being hardcoded in individual tasks.

## Dependencies

**External cookbook dependencies**: None declared in the supplied metadata or execution tree.

**System package dependencies**:

- **Fedora/RHEL**: `python3`, `python3-pip`, `git`, `postgresql-server`, `postgresql-contrib`, `libpq-devel`
- **Non-Fedora/RHEL**: `python3`, `python3-pip`, `python3-venv`, `git`, `postgresql`, `postgresql-contrib`, `libpq-dev`

**Service dependencies**:

- `postgresql`
- `fastapi-tutorial`
- `network.target`

The FastAPI service starts after `network.target` and `postgresql.service`.

## Credentials

**Detection Summary**: 1 database credential detected in `cookbooks/fastapi-tutorial/recipes/default.rb`. The same credential is embedded in the generated `.env` database connection string.

**Source**:

- **Provider**: Hardcoded in the Chef recipe
- **URL**: None
- **Path**: None

### PostgreSQL application password

- **Variable(s)**: No Chef attribute variable is used; the literal password is `fastapi_password`.
- **Source file(s)**:
  - `cookbooks/fastapi-tutorial/recipes/default.rb`
- **Current storage**: Hardcoded in the `execute[create_db_user]` command and repeated in `/opt/fastapi-tutorial/.env`.
- **Usage context**:
  - Sets the password for PostgreSQL role `fastapi`.
  - Appears in `DATABASE_URL`:
    ```text
    postgresql://fastapi:fastapi_password@localhost/fastapi_db
    ```

For Ansible, store the value in Ansible Vault as `fastapi_db_password` and use it in both the PostgreSQL user task and the `.env` configuration. Do not commit the plaintext password.

No data bags, encrypted data bags, Chef Vault, CyberArk, Conjur, HashiCorp Vault, AWS Secrets Manager, environment-variable secret lookups, TLS certificates, private keys, or API tokens were detected.

## Checks for the Migration

**Files to verify**:

- `cookbooks/fastapi-tutorial/recipes/default.rb`
- `cookbooks/fastapi-tutorial/attributes/default.rb`
- `/opt/fastapi-tutorial`
- `/opt/fastapi-tutorial/requirements.txt`
- `/opt/fastapi-tutorial/venv`
- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service`
- `/var/lib/pgsql/data/PG_VERSION` on Fedora/RHEL
- PostgreSQL database `fastapi_db`
- PostgreSQL role `fastapi`

**Service endpoints to check**:

- FastAPI: `0.0.0.0:8000`
- PostgreSQL: local TCP port `5432`
- PostgreSQL Unix socket: platform default; no explicit socket path is configured

**Templates rendered**:

- None. Both `.env` and the systemd unit are created with direct Chef `file` resources.
- Template render count: `0`

**Generated configuration**:

- `/opt/fastapi-tutorial/.env` contains `PROJECT_NAME`, `API_VERSION`, and `DATABASE_URL`.
- `/etc/systemd/system/fastapi-tutorial.service` contains the Uvicorn command and port configuration.

## Pre-flight checks:

```bash
# Verify required tools
python3 --version
git --version

# Verify the application instance
ls -ld /opt/fastapi-tutorial
git -C /opt/fastapi-tutorial rev-parse --abbrev-ref HEAD
git -C /opt/fastapi-tutorial remote -v
test -f /opt/fastapi-tutorial/requirements.txt
test -x /opt/fastapi-tutorial/venv/bin/python
test -x /opt/fastapi-tutorial/venv/bin/pip
/opt/fastapi-tutorial/venv/bin/python --version

# Verify the FastAPI instance configuration
ls -l /opt/fastapi-tutorial/.env
grep -E '^(PROJECT_NAME|API_VERSION)=' /opt/fastapi-tutorial/.env
grep '^DATABASE_URL=' /opt/fastapi-tutorial/.env
ls -l /etc/systemd/system/fastapi-tutorial.service
systemd-analyze verify /etc/systemd/system/fastapi-tutorial.service
systemctl daemon-reload
systemctl is-enabled fastapi-tutorial
systemctl is-active fastapi-tutorial
systemctl status fastapi-tutorial
systemctl show fastapi-tutorial \
  --property=User,WorkingDirectory,ExecStart,Restart,After

# Verify the FastAPI process and endpoint
ps aux | grep '[u]vicorn'
ss -ltnp | grep ':8000'
lsof -iTCP:8000 -sTCP:LISTEN
curl -i http://127.0.0.1:8000/
journalctl -u fastapi-tutorial --no-pager -n 100

# Verify the PostgreSQL instance
systemctl status postgresql
systemctl is-enabled postgresql
systemctl is-active postgresql
ss -ltnp | grep ':5432'

# Fedora/RHEL initialization check
test -f /var/lib/pgsql/data/PG_VERSION

# Verify the PostgreSQL role
sudo -u postgres psql -tAc \
  "SELECT 1 FROM pg_roles WHERE rolname='fastapi';"

# Verify the PostgreSQL database
sudo -u postgres psql -tAc \
  "SELECT 1 FROM pg_database WHERE datname='fastapi_db';"

# Verify database ownership
sudo -u postgres psql -tAc \
  "SELECT pg_get_userbyid(datdba) FROM pg_database WHERE datname='fastapi_db';"

# Verify PostgreSQL application connectivity
PGPASSWORD='fastapi_password' \
psql -h localhost -U fastapi -d fastapi_db -c "SELECT version();"

PGPASSWORD='fastapi_password' \
psql -h localhost -U fastapi -d fastapi_db \
  -c "SELECT current_database(), current_user;"
```

Expected role and database existence checks return:

```text
1
```

The database owner check returns:

```text
fastapi
```

The FastAPI instance should remain active and listen on `0.0.0.0:8000`. The exact HTTP status returned by `/` depends on the application code in the Git repository. Avoid printing the plaintext database password to shared logs or terminal recordings.