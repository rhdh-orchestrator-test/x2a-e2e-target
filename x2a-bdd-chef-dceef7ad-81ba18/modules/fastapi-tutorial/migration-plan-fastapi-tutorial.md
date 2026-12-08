---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys the FastAPI application from `https://github.com/dibanez/fastapi_tutorial.git` at revision `main` into `/opt/fastapi-tutorial`. It installs Python, Git, PostgreSQL, and PostgreSQL development packages; creates a Python virtual environment; installs application dependencies; initializes and manages PostgreSQL; creates the `fastapi_db` database and `fastapi` role; writes an application `.env` file using a protected database password; and manages the `fastapi-tutorial` systemd service listening on TCP port `8000`. The cookbook contains one application instance, no collection iterations, no custom resources, no templates, and no reachable data bag references.

## Service Type and Instances

**Service Type**: Application Server

PostgreSQL is installed and managed as the FastAPI application's database dependency.

**Configured Instances**:

- **fastapi-tutorial**: FastAPI application served by Uvicorn
  - Location/Path: `/opt/fastapi-tutorial`
  - Repository: `https://github.com/dibanez/fastapi_tutorial.git`
  - Revision: `main`
  - Virtual environment: `/opt/fastapi-tutorial/venv`
  - Entry point: `app.main:app`
  - Process command: `/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000`
  - Port/Socket: TCP `8000`
  - Service user: `root`
  - Working directory: `/opt/fastapi-tutorial`
  - Database: `fastapi_db`
  - Database user: `fastapi`
  - Database host: `localhost`
  - Database service: `postgresql`
  - Systemd unit: `fastapi-tutorial.service`

There are no `.each` loops or collection attributes. Configured values are scalar values from `cookbooks/fastapi-tutorial/attributes/default.rb`.

## File Structure

```text
cookbooks/fastapi-tutorial/
├── attributes/
│   └── default.rb
└── recipes/
    └── default.rb

data_bags/
├── nginx_secrets/
│   └── site.json
└── nginx_sites/
    ├── ci.cluster.local.json
    ├── status.cluster.local.json
    └── test.cluster.local.json
```

The reachable execution flow uses only:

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

No `.erb` templates are rendered. Configuration files are created with inline Chef `file` resources.

**Attributes:**

```text
cookbooks/fastapi-tutorial/attributes/default.rb
```

**Files:**

```text
```

No static files are deployed through `cookbook_file` or `remote_file`.

The following data bag files are present in the repository catalog but are unrelated to this cookbook's reachable execution flow:

```text
data_bags/nginx_secrets/site.json
data_bags/nginx_sites/ci.cluster.local.json
data_bags/nginx_sites/status.cluster.local.json
data_bags/nginx_sites/test.cluster.local.json
```

## Module Explanation

The cookbook performs operations in this order:

1. **Default recipe** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Selects a platform-specific package branch.
   - On Fedora/RHEL, installs `python3`, `python3-pip`, `git`, `postgresql-server`, `postgresql-contrib`, and `libpq-devel`.
   - On Fedora/RHEL, runs `execute[initialize_postgresql]` with `postgresql-setup --initdb`, skipped when `/var/lib/pgsql/data/PG_VERSION` exists.
   - On other supported platforms, installs `python3`, `python3-pip`, `python3-venv`, `git`, `postgresql`, `postgresql-contrib`, and `libpq-dev`.
   - Creates `/opt/fastapi-tutorial` as a recursive `root:root` directory with mode `0755`.
   - Synchronizes `https://github.com/dibanez/fastapi_tutorial.git` at revision `main` into `/opt/fastapi-tutorial`.
   - Runs `execute[create_venv]`:
     ```bash
     python3 -m venv /opt/fastapi-tutorial/venv
     ```
     The command is guarded by the existence of `/opt/fastapi-tutorial/venv`.
   - Runs `execute[install_dependencies]`:
     ```bash
     /opt/fastapi-tutorial/venv/bin/pip install -r /opt/fastapi-tutorial/requirements.txt
     ```
     with `/opt/fastapi-tutorial` as the working directory.
   - Enables and starts `service[postgresql]`.
   - Runs `execute[create_db_user]` as the PostgreSQL operating-system user to create:
     - PostgreSQL role `fastapi`
     - Database `fastapi_db`
     - Ownership of `fastapi_db` by `fastapi`
     - All privileges on `fastapi_db` for `fastapi`
   - Uses the protected database password input `fastapi_db_password` for PostgreSQL authentication. The original Chef source embeds this value directly; the migration must store it in Ansible Vault, an AAP credential, or an approved external secret manager.
   - Creates `/opt/fastapi-tutorial/.env` with owner `root`, group `root`, and mode `0644`, containing:
     ```dotenv
     PROJECT_NAME="FastAPI Tutorial"
     API_VERSION=1.0.0
     DATABASE_URL=postgresql://fastapi:${fastapi_db_password}@localhost/fastapi_db
     ```
     The literal password must not be committed or written into ordinary migration documentation.
   - Creates `/etc/systemd/system/fastapi-tutorial.service` with owner `root`, group `root`, and mode `0644`, containing:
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
   - Defines `execute[systemd_reload]` with command `systemctl daemon-reload` and default action `nothing`; the resource runs immediately when the systemd unit changes.
   - Enables and starts `service[fastapi-tutorial]`.
   - Does not explicitly restart the FastAPI service when the unit changes; only systemd is reloaded.

   **Resources in execution order:**
   1. `package` — Fedora/RHEL package list
   2. `execute[initialize_postgresql]` — Fedora/RHEL conditional resource
   3. `package` — non-Fedora/RHEL package list
   4. `directory[/opt/fastapi-tutorial]`
   5. `git[/opt/fastapi-tutorial]`
   6. `execute[create_venv]`
   7. `execute[install_dependencies]`
   8. `service[postgresql]`
   9. `execute[create_db_user]`
   10. `file[/opt/fastapi-tutorial/.env]`
   11. `file[/etc/systemd/system/fastapi-tutorial.service]`
   12. `execute[systemd_reload]` — notification target with action `nothing`
   13. `service[fastapi-tutorial]`

   **Iterations:** None. There are no `.each` loops.

## Dependencies

**External cookbook dependencies**: None declared in the provided metadata.

**System package dependencies**:

- Fedora/RHEL:
  - `python3`
  - `python3-pip`
  - `git`
  - `postgresql-server`
  - `postgresql-contrib`
  - `libpq-devel`
- Other supported platforms:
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

- `/opt/fastapi-tutorial/requirements.txt`, obtained from the configured Git repository

## Credentials

**Detection Summary**: 1 hardcoded database credential detected in `cookbooks/fastapi-tutorial/recipes/default.rb` and consumed when creating the PostgreSQL role and writing `/opt/fastapi-tutorial/.env`.

No data bags, Chef Vault, Conjur, CyberArk, environment-variable secret lookup, or external secret-manager integration is used by the current cookbook execution flow. The unrelated `nginx_secrets` and `nginx_sites` data bags must not be used for this migration.

**Source**:
  - **Provider**: Hardcoded in Chef source
  - **URL**: None detected
  - **Path**: None; the value is embedded directly in PostgreSQL commands and the `.env` connection string

### PostgreSQL application database password

- **Variable(s)**:
  - No named Chef attribute variable is used.
  - Migration variable: `fastapi_db_password`
- **Inputs**:
  - PostgreSQL role: `fastapi`
  - Database: `fastapi_db`
  - Host: `localhost`
  - Original PostgreSQL access expression: `sudo -u postgres psql -c "CREATE USER fastapi WITH PASSWORD '<redacted>';"`
  - Original connection-string access expression: `DATABASE_URL=postgresql://fastapi:<redacted>@localhost/fastapi_db`
  - PostgreSQL execution identity: `sudo -u postgres`
- **Source file(s)**:
  - `cookbooks/fastapi-tutorial/recipes/default.rb` — creates the PostgreSQL role with the password.
  - `cookbooks/fastapi-tutorial/recipes/default.rb` — embeds the password in `DATABASE_URL`.
  - `cookbooks/fastapi-tutorial/attributes/default.rb` — does not define the password.
- **Current storage**: Hardcoded in Chef recipe source and written as plaintext into `/opt/fastapi-tutorial/.env`.
- **Usage context**: PostgreSQL authentication for the FastAPI application connection to `fastapi_db`.
- **Secret origin**: Supplied as a hardcoded source value in the current Chef implementation; it is not retrieved externally or generated locally.
- **Migration handling**: Store `fastapi_db_password` in Ansible Vault, an AAP credential, or an approved external secret manager. Supply the same protected value to the PostgreSQL role task and the `.env` deployment task. Do not commit the literal value to the Ansible repository. Generated files and service configuration do not require an operator to enter credentials at execution time when the protected input is available to Ansible.

## Checks for the Migration

**Files to verify**:

- `/opt/fastapi-tutorial`
- `/opt/fastapi-tutorial/requirements.txt`
- `/opt/fastapi-tutorial/venv`
- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service`
- Fedora/RHEL PostgreSQL data directory: `/var/lib/pgsql/data/`
- Other supported platforms: platform-specific PostgreSQL data directory

**Database objects to verify**:

- PostgreSQL role `fastapi`
- PostgreSQL database `fastapi_db`
- Database owner `fastapi`
- All privileges on `fastapi_db` granted to `fastapi`

**Service endpoints to check**:

- `fastapi-tutorial`: TCP `0.0.0.0:8000`
- PostgreSQL: local service, normally TCP `localhost:5432` or the platform's local PostgreSQL socket

**Templates rendered**:

None. The cookbook creates two inline-content files, one render each:

- `/opt/fastapi-tutorial/.env` — 1 render
- `/etc/systemd/system/fastapi-tutorial.service` — 1 render

## Pre-flight checks:

```bash
# Package and executable checks
command -v python3
command -v git
command -v psql

# PostgreSQL service checks
systemctl status postgresql
systemctl is-enabled postgresql
systemctl is-active postgresql

# Application checkout checks
test -d /opt/fastapi-tutorial
test -f /opt/fastapi-tutorial/requirements.txt
git -C /opt/fastapi-tutorial rev-parse --abbrev-ref HEAD
git -C /opt/fastapi-tutorial remote -v

# Virtual environment and dependency checks
test -x /opt/fastapi-tutorial/venv/bin/python
test -x /opt/fastapi-tutorial/venv/bin/pip
test -x /opt/fastapi-tutorial/venv/bin/uvicorn
/opt/fastapi-tutorial/venv/bin/pip check
/opt/fastapi-tutorial/venv/bin/python --version

# PostgreSQL role and database checks
sudo -u postgres psql -tAc "SELECT rolname FROM pg_roles WHERE rolname = 'fastapi';"
sudo -u postgres psql -tAc "SELECT datname, pg_catalog.pg_get_userbyid(datdba) FROM pg_database WHERE datname = 'fastapi_db';"
sudo -u postgres psql -d fastapi_db -c "\dn+"
sudo -u postgres psql -d fastapi_db -c "SELECT has_database_privilege('fastapi', 'fastapi_db', 'CONNECT');"

# Database authentication check.
# FASTAPI_DB_PASSWORD must be supplied by the approved secret-management mechanism.
PGPASSWORD="$FASTAPI_DB_PASSWORD" \
  psql -h localhost -U fastapi -d fastapi_db -c "SELECT version();"

# PostgreSQL listening-state check
ss -ltnp | grep ':5432'

# Environment-file metadata and non-secret keys
stat -c '%U:%G %a %n' /opt/fastapi-tutorial/.env
grep -E '^(PROJECT_NAME|API_VERSION|DATABASE_URL)=' /opt/fastapi-tutorial/.env

# Systemd unit checks
systemctl cat fastapi-tutorial.service
grep -E '^(Description|After|User|WorkingDirectory|Environment|ExecStart|Restart|WantedBy)=' \
  /etc/systemd/system/fastapi-tutorial.service
systemd-analyze verify /etc/systemd/system/fastapi-tutorial.service
systemctl daemon-reload

# fastapi-tutorial instance checks
systemctl status fastapi-tutorial
systemctl is-enabled fastapi-tutorial
systemctl is-active fastapi-tutorial
ps -ef | grep '[u]vicorn app.main:app'
ss -ltnp | grep ':8000'
netstat -ltnp 2>/dev/null | grep ':8000'
curl -I http://127.0.0.1:8000/
curl -sS http://127.0.0.1:8000/
journalctl -u fastapi-tutorial --no-pager -n 100
journalctl -u fastapi-tutorial -p err --no-pager
```

Do not place the real database password in shell history, shared logs, terminal recordings, or ordinary configuration output. Retrieve it through the approved secret-management mechanism.

Expected results:

- PostgreSQL is enabled, active, and accepts authentication for role `fastapi` against database `fastapi_db`.
- The `fastapi-tutorial` service is enabled and active.
- Uvicorn runs from `/opt/fastapi-tutorial/venv/bin/uvicorn`.
- TCP port `8000` is listening on the configured `0.0.0.0` bind address.
- HTTP requests reach the FastAPI application without startup or database connection errors.
