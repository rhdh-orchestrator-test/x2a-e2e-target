---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys one FastAPI application from `https://github.com/dibanez/fastapi_tutorial.git` at revision `main` into `/opt/fastapi-tutorial`. It installs Python, Git, PostgreSQL, and required development packages; creates a Python virtual environment; installs `requirements.txt`; creates the PostgreSQL role `fastapi` and database `fastapi_db`; writes an environment file; and manages the `fastapi-tutorial` systemd service on port `8000`. The database credential is hardcoded in the Chef recipe and must be migrated to the explicit Ansible secret variable `fastapi_tutorial_db_password`, stored in Ansible Vault or an approved AAP secret backend.

## Service Type and Instances

**Service Type**: Application Server with a PostgreSQL database dependency

**Configured Instances**:

- **fastapi-tutorial**: FastAPI application server
  - Location/Path: `/opt/fastapi-tutorial`
  - Repository: `https://github.com/dibanez/fastapi_tutorial.git`
  - Revision: `main`
  - Python virtual environment: `/opt/fastapi-tutorial/venv`
  - Systemd unit: `/etc/systemd/system/fastapi-tutorial.service`
  - Service user: `root`
  - Working directory: `/opt/fastapi-tutorial`
  - Start command: `/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000`
  - Listen address: `0.0.0.0`
  - Port: `8000`
  - Restart policy: `always`
  - Startup dependency: `postgresql.service`

- **fastapi_db**: PostgreSQL application database
  - Database user: `fastapi`
  - Database owner: `fastapi`
  - Host: `localhost`
  - Port: PostgreSQL default port, normally `5432`
  - Privileges: `ALL PRIVILEGES` granted to `fastapi`
  - Administrative execution identity: operating-system user `postgres`

The cookbook configures exactly one FastAPI systemd service and one PostgreSQL database/user pair. No collection iterations or `.each` loops exist in the reachable recipe execution flow.

## File Structure

Only files used by the selected cookbook's reachable execution flow are listed below.

**Recipes:**
```text
cookbooks/fastapi-tutorial/recipes/default.rb
```

**Providers:**
```text
```

No custom Chef resources are used.

**Templates:**
```text
```

No ERB templates are rendered. The environment file and systemd unit are created with inline Chef `file` resources.

**Attributes:**
```text
cookbooks/fastapi-tutorial/attributes/default.rb
```

**Files:**
```text
```

No static files are deployed using `cookbook_file` or `remote_file`.

The data-bag files shown in the repository catalog are not referenced by the selected cookbook's reachable execution flow and are out of scope for this migration.

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Selects platform-specific package names using `platform_family?`.
   - On Fedora/RHEL platforms, installs:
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
   - Initializes PostgreSQL on Fedora/RHEL platforms with `execute[initialize_postgresql]`:
     ```bash
     postgresql-setup --initdb
     ```
     The command is skipped when `/var/lib/pgsql/data/PG_VERSION` exists.
   - Creates `/opt/fastapi-tutorial` with owner `root`, group `root`, mode `0755`, and recursive creation enabled.
   - Synchronizes the Git repository to `/opt/fastapi-tutorial`:
     - Repository: `https://github.com/dibanez/fastapi_tutorial.git`
     - Revision: `main`
     - Action: `sync`
   - Creates the Python virtual environment with `execute[create_venv]`:
     ```bash
     python3 -m venv /opt/fastapi-tutorial/venv
     ```
     The command is skipped when `/opt/fastapi-tutorial/venv` exists.
   - Installs application dependencies with `execute[install_dependencies]`:
     ```bash
     /opt/fastapi-tutorial/venv/bin/pip install -r /opt/fastapi-tutorial/requirements.txt
     ```
     The working directory is `/opt/fastapi-tutorial`. This command is not guarded by a `creates` condition and runs during every Chef convergence.
   - Enables and starts `service[postgresql]`.
   - Creates PostgreSQL role `fastapi`, database `fastapi_db`, and the explicit database privilege grant. The migration should use `community.postgresql.postgresql_user`, `community.postgresql.postgresql_db`, and, if needed, `community.postgresql.postgresql_privs`, executed as the operating-system user `postgres`.
   - Creates `/opt/fastapi-tutorial/.env` with owner `root`, group `root`, and mode `0644`. The file contains:
     ```dotenv
     PROJECT_NAME="FastAPI Tutorial"
     API_VERSION=1.0.0
     DATABASE_URL=postgresql://fastapi:<managed-password>@localhost/fastapi_db
     ```
     The password must be supplied through `fastapi_tutorial_db_password` and must not be stored as a literal in the Ansible role.
   - Creates `/etc/systemd/system/fastapi-tutorial.service` with owner `root`, group `root`, and mode `0644`. The unit retains:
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
   - Reloads systemd with `execute[systemd_reload]`:
     ```bash
     systemctl daemon-reload
     ```
     The reload is triggered only when `/etc/systemd/system/fastapi-tutorial.service` changes.
   - Enables and starts `service[fastapi-tutorial]` after the unit exists, systemd has been reloaded, PostgreSQL is running, the repository is synchronized, the virtual environment exists, and dependencies are installed.
   - No `.each` loops require expansion.

## Dependencies

**External cookbook dependencies**: None listed in the provided metadata or reachable execution flow.

**System package dependencies**:

Fedora/RHEL platforms:
```text
python3
python3-pip
git
postgresql-server
postgresql-contrib
libpq-devel
```

Non-Fedora/RHEL platforms:
```text
python3
python3-pip
python3-venv
git
postgresql
postgresql-contrib
libpq-dev
```

**Application dependency source**:
```text
/opt/fastapi-tutorial/requirements.txt
```

The requirements file is obtained from the Git repository and installed into `/opt/fastapi-tutorial/venv`.

**Service dependencies**:
```text
postgresql
fastapi-tutorial
```

The systemd unit declares:
```text
After=network.target postgresql.service
```

**Cookbook platform metadata**:
```text
Ubuntu >= 18.04
CentOS >= 7.0
```

The recipe selects the Fedora/RHEL package branch using platform-family detection and uses the non-Fedora/RHEL package branch for other platforms.

## Credentials

**Detection Summary**: 1 logical database credential detected across 2 source and consumption locations in `cookbooks/fastapi-tutorial/recipes/default.rb`.

**Source**:
  - **Provider**: Hardcoded in Chef source; no Vault, Chef Vault, CyberArk, Conjur, environment-variable lookup, or secret-manager lookup detected
  - **URL**: None detected
  - **Path**: None detected
  - **Data bag**: None referenced by this cookbook
  - **Original source**: Hardcoded credential locations in `cookbooks/fastapi-tutorial/recipes/default.rb`
  - **Migration storage**: Ansible Vault or an approved AAP credential/secret backend

The unrelated `nginx_secrets/site` data bag and `nginx_sites` items must not be used as credential sources for this migration.

### PostgreSQL application password

- **Variable(s)**:
  - Target Ansible secret variable: `fastapi_tutorial_db_password`
  - No Chef attribute variable is used.
- **Inputs**:
  - PostgreSQL role: `fastapi`
  - Database: `fastapi_db`
  - Host: `localhost`
  - Port: PostgreSQL default port, normally `5432`
  - Password: retrieved from Ansible Vault or an approved AAP secret backend
  - Database URL format: `postgresql://fastapi:<managed-password>@localhost/fastapi_db`
  - SQL execution identity: `sudo -u postgres` in the original Chef implementation
- **Source file(s)**:
  - `cookbooks/fastapi-tutorial/recipes/default.rb`, `execute[create_db_user]` SQL commands
  - `cookbooks/fastapi-tutorial/recipes/default.rb`, inline `.env` file content
- **Current storage**: Hardcoded in the Chef recipe source
- **Target storage**: Ansible Vault or an approved AAP credential/secret backend
- **Usage context**:
  - Creates or manages the PostgreSQL role `fastapi`
  - Authenticates the FastAPI application to PostgreSQL through `DATABASE_URL`
  - Supplies the same secret to the PostgreSQL user task and the generated environment file
- **Secret handling requirements**:
  - Do not reproduce the original literal value in the migration role, documentation, examples, command arguments, or logs.
  - Use `fastapi_tutorial_db_password` for both database-role management and `DATABASE_URL` generation.
  - Mark tasks using the secret with `no_log: true`.
  - Avoid exposing the value through command-line arguments, task output, or unredacted logs.
  - Consider changing `/opt/fastapi-tutorial/.env` to mode `0600`, subject to application requirements.

No TLS certificate, private key, API token, SSH key, environment-variable secret, or separate secret-manager endpoint was detected.

## Checks for the Migration

**Files to verify**:

- `/opt/fastapi-tutorial`
- `/opt/fastapi-tutorial/requirements.txt`
- `/opt/fastapi-tutorial/app/main.py`
- `/opt/fastapi-tutorial/venv`
- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service`
- PostgreSQL data directory, including `/var/lib/pgsql/data/PG_VERSION` on RHEL-style systems

**Database objects to verify**:

- PostgreSQL role: `fastapi`
- PostgreSQL database: `fastapi_db`
- Database owner: `fastapi`
- Database privileges: `ALL PRIVILEGES` for `fastapi`

**Service endpoints to check**:

- **fastapi-tutorial**:
  - HTTP endpoint: `http://127.0.0.1:8000/`
  - Bind address: `0.0.0.0`
  - Port: `8000`
- **fastapi_db**:
  - Host: `localhost`
  - Expected default port: `5432`
  - Unix socket: PostgreSQL platform-default local socket; no explicit socket path is configured

**Templates rendered**:

- ERB templates rendered: `0`
- `/opt/fastapi-tutorial/.env`: created once by an inline Chef `file` resource
- `/etc/systemd/system/fastapi-tutorial.service`: created once by an inline Chef `file` resource

## Pre-flight checks

```bash
# Verify Python and Git
python3 --version
git --version

# Verify the application instance directory
test -d /opt/fastapi-tutorial
stat -c '%U:%G %a %n' /opt/fastapi-tutorial

# Verify the repository and revision
git -C /opt/fastapi-tutorial rev-parse --is-inside-work-tree
git -C /opt/fastapi-tutorial rev-parse --abbrev-ref HEAD
test -f /opt/fastapi-tutorial/requirements.txt
test -f /opt/fastapi-tutorial/app/main.py

# Verify the virtual environment and application executables
test -x /opt/fastapi-tutorial/venv/bin/python
test -x /opt/fastapi-tutorial/venv/bin/pip
test -x /opt/fastapi-tutorial/venv/bin/uvicorn
/opt/fastapi-tutorial/venv/bin/pip check

# Verify the FastAPI instance unit
test -f /etc/systemd/system/fastapi-tutorial.service
systemd-analyze verify /etc/systemd/system/fastapi-tutorial.service
systemctl daemon-reload
systemctl is-enabled fastapi-tutorial.service
systemctl is-active fastapi-tutorial.service
systemctl status fastapi-tutorial.service
ss -ltnp | grep ':8000'
curl -i http://127.0.0.1:8000/
ps aux | grep '[u]vicorn app.main:app'

# Verify the PostgreSQL database instance
systemctl status postgresql
systemctl is-enabled postgresql
systemctl is-active postgresql
ss -ltnp | grep ':5432'

# Verify the PostgreSQL role and database
sudo -u postgres psql -tAc "SELECT 1 FROM pg_roles WHERE rolname='fastapi';"
sudo -u postgres psql -tAc "SELECT 1 FROM pg_database WHERE datname='fastapi_db';"
sudo -u postgres psql -tAc \
  "SELECT pg_get_userbyid(datdba) FROM pg_database WHERE datname='fastapi_db';"

# Verify application-role connectivity without exposing the credential.
# Supply the credential through the approved secret mechanism at execution time.
psql -h localhost -U fastapi -d fastapi_db -c "SELECT version();"
psql -h localhost -U fastapi -d fastapi_db -c "SELECT 1;"

# Verify the environment file without printing its credential
test -f /opt/fastapi-tutorial/.env
grep -E '^(PROJECT_NAME|API_VERSION)=' /opt/fastapi-tutorial/.env
sed -E 's#(postgresql://[^:]+:)[^@]+(@.*)#\1REDACTED\2#' \
  /opt/fastapi-tutorial/.env

# Verify expected non-secret environment values
grep -F 'PROJECT_NAME="FastAPI Tutorial"' /opt/fastapi-tutorial/.env
grep -F 'API_VERSION=1.0.0' /opt/fastapi-tutorial/.env

# Verify systemd settings
grep -E '^(Description|After|Type|User|WorkingDirectory|Environment|ExecStart|Restart|WantedBy)=' \
  /etc/systemd/system/fastapi-tutorial.service

# Review service logs
journalctl -u fastapi-tutorial.service --no-pager -n 100
journalctl -u postgresql --no-pager -n 100

# Verify service state and filesystem capacity
systemctl show fastapi-tutorial.service \
  --property=ExecMainPID,ActiveState,SubState,NRestarts,ExecMainStatus,Result
df -h /opt/fastapi-tutorial
ls -ld /opt/fastapi-tutorial
ls -l /opt/fastapi-tutorial/.env
ls -l /etc/systemd/system/fastapi-tutorial.service
```

Expected non-secret systemd settings include:

```text
After=network.target postgresql.service
Type=simple
User=root
WorkingDirectory=/opt/fastapi-tutorial
Environment="PATH=/opt/fastapi-tutorial/venv/bin"
ExecStart=/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000
Restart=always
WantedBy=multi-user.target
```

The migration is complete when:

- The `fastapi-tutorial` repository is present at `/opt/fastapi-tutorial` on revision `main`.
- The virtual environment and Uvicorn executable exist.
- PostgreSQL is enabled, started, and listening on its configured local endpoint.
- Role `fastapi` and database `fastapi_db` exist, with `fastapi` as database owner.
- The generated `DATABASE_URL` uses the managed secret without exposing it in output.
- `fastapi-tutorial.service` is enabled and active.
- Port `8000` is listening on the FastAPI instance.
- The FastAPI HTTP endpoint responds without a connection-refused error.