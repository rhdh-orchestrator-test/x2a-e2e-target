---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys the FastAPI application from the `main` branch of `https://github.com/dibanez/fastapi_tutorial.git` to `/opt/fastapi-tutorial`. It installs Python, Git, and PostgreSQL packages, creates a Python virtual environment, installs application dependencies, initializes and starts PostgreSQL, creates the `fastapi` database user and `fastapi_db` database, writes an environment file containing a hardcoded database password, and manages a Uvicorn systemd service intended to listen on port `8000`.

## Service Type and Instances

**Service Type**: Application Server with a PostgreSQL database dependency

**Configured Instances**:

- **fastapi-tutorial**: FastAPI application served by Uvicorn
  - Location/Path: `/opt/fastapi-tutorial`
  - Repository: `https://github.com/dibanez/fastapi_tutorial.git`
  - Revision: `main`
  - Virtual environment: `/opt/fastapi-tutorial/venv`
  - Environment file: `/opt/fastapi-tutorial/.env`
  - Systemd unit: `/etc/systemd/system/fastapi-tutorial.service`
  - Service user: `root`
  - Working directory: `/opt/fastapi-tutorial`
  - Start command: `/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000`
  - Port: `8000`, bound to `0.0.0.0`
  - Restart policy: `always`
  - Dependency: `postgresql.service`
  - Note: The source analysis records an interpolated `service_name` but does not show its resolution. `fastapi-tutorial` and the corresponding unit path must be verified against the recipe source.

- **postgresql**: PostgreSQL database service
  - Service name: `postgresql`
  - Database user: `fastapi`
  - Database: `fastapi_db`
  - Database owner: `fastapi`
  - Port: Platform-default PostgreSQL port `5432`
  - Socket: Distribution-default local PostgreSQL socket
  - Initialization command on Fedora/RHEL: `postgresql-setup --initdb`

The cookbook contains no collection attribute and no `.each` iteration loop. No collection items require expansion.

## File Structure

```text
cookbooks/fastapi-tutorial/
├── attributes/
│   └── default.rb
├── recipes/
│   └── default.rb
├── files/
│   └── None
├── templates/
│   └── None
└── providers/
    └── None
```

The cookbook writes `/opt/fastapi-tutorial/.env` and `/etc/systemd/system/fastapi-tutorial.service` directly with Chef `file` resources. It does not render ERB templates or deploy static cookbook files.

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Detects whether the host belongs to the Fedora/RHEL platform family.
   - Installs platform-specific Python, Git, and PostgreSQL packages.
   - On Fedora/RHEL systems, runs `postgresql-setup --initdb`.
   - The supplied analysis does not document a `creates`, `only_if`, or file-existence guard for PostgreSQL initialization; the migration must not assume one.
   - Fedora/RHEL packages:
     - `python3`
     - `python3-pip`
     - `git`
     - `postgresql-server`
     - `postgresql-contrib`
     - `libpq-devel`
   - Non-Fedora/RHEL packages:
     - `python3`
     - `python3-pip`
     - `python3-venv`
     - `git`
     - `postgresql`
     - `postgresql-contrib`
     - `libpq-dev`
   - Creates `/opt/fastapi-tutorial` with owner `root`, group `root`, mode `0755`, and recursive creation enabled.
   - Synchronizes `https://github.com/dibanez/fastapi_tutorial.git` at revision `main` into `/opt/fastapi-tutorial`.
   - Creates the virtual environment with:
     ```bash
     python3 -m venv /opt/fastapi-tutorial/venv
     ```
     guarded by the existence of `/opt/fastapi-tutorial/venv`.
   - Installs dependencies with:
     ```bash
     /opt/fastapi-tutorial/venv/bin/pip install -r /opt/fastapi-tutorial/requirements.txt
     ```
     The supplied analysis does not document a Chef `cwd` property, so no working-directory claim should be treated as part of the original behavior.
   - Enables and starts the `postgresql` service.
   - Executes PostgreSQL setup as the `postgres` operating-system user:
     - Creates PostgreSQL role `fastapi`.
     - Sets its password to `fastapi_password`.
     - Creates database `fastapi_db` owned by `fastapi`.
     - Grants all privileges on `fastapi_db` to `fastapi`.
   - The original Chef command suppresses database errors with `|| true`; the migration should use idempotent PostgreSQL modules instead:
     - `community.postgresql.postgresql_user`
     - `community.postgresql.postgresql_db`
     - `community.postgresql.postgresql_privs`
   - Writes `/opt/fastapi-tutorial/.env` with mode `0644`:
     ```dotenv
     PROJECT_NAME="FastAPI Tutorial"
     API_VERSION=1.0.0
     DATABASE_URL=postgresql://fastapi:fastapi_password@localhost/fastapi_db
     ```
   - Writes `/etc/systemd/system/fastapi-tutorial.service` with mode `0644`:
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
   - Reloads systemd with `systemctl daemon-reload` when the unit file changes.
   - Enables and starts the `fastapi-tutorial` service after the application checkout, virtual environment, dependencies, PostgreSQL, database objects, environment file, systemd unit, and daemon reload are complete.
   - Resource sequence contains 13 resources according to the supplied execution-tree validation.
   - No `.each` loops are present.

The attributes file `cookbooks/fastapi-tutorial/attributes/default.rb` is listed in the analyzed file structure, but the supplied validation does not include its attribute entries or values. The referenced attributes are:

- `node['fastapi_tutorial']['app_path']`
- `node['fastapi_tutorial']['repository']`
- `node['fastapi_tutorial']['revision']`
- `node['fastapi_tutorial']['service_port']`

Their defaults and usage must be verified against the source before treating them as authoritative migration variables.

## Dependencies

**External cookbook dependencies**: None declared in the available metadata.

**System package dependencies**:

**Fedora/RHEL**:

- `python3`
- `python3-pip`
- `git`
- `postgresql-server`
- `postgresql-contrib`
- `libpq-devel`

**Non-Fedora/RHEL**:

- `python3`
- `python3-pip`
- `python3-venv`
- `git`
- `postgresql`
- `postgresql-contrib`
- `libpq-dev`

**Application dependency source**: `/opt/fastapi-tutorial/requirements.txt`, obtained from the configured Git repository and installed into `/opt/fastapi-tutorial/venv`.

**Service dependencies**:

- `postgresql`
- `fastapi-tutorial`
- `network.target`

The application unit declares `After=network.target postgresql.service`.

## Credentials

**Detection Summary**: 1 credential detected in 1 recipe file.

**Source**:

- **Provider**: Hardcoded in Chef recipe
- **URL**: None
- **Path**: None

### PostgreSQL `fastapi` database password

- **Variable(s)**:
  - PostgreSQL role: `fastapi`
  - Password: `fastapi_password`
  - Connection string: `postgresql://fastapi:fastapi_password@localhost/fastapi_db`
- **Source file(s)**:
  - `cookbooks/fastapi-tutorial/recipes/default.rb`
- **Current storage**: Hardcoded in the database-user creation command and repeated in the generated `.env` file.
- **Usage context**:
  - Authenticates the PostgreSQL user `fastapi`.
  - Connects the FastAPI application to the local `fastapi_db` database.
- **Generated file**: `/opt/fastapi-tutorial/.env`
- **Security concern**: The `.env` file is mode `0644`, making the connection string readable by all local users. Store the migrated password in Ansible Vault or an external secret provider, use `no_log: true` for secret-handling tasks, and consider mode `0600` as a documented security improvement.

No data bags, encrypted data bags, Chef Vault calls, CyberArk/Conjur integration, cloud secret references, API keys, tokens, or TLS certificate references were detected.

## Checks for the Migration

**Files to verify**:

- `cookbooks/fastapi-tutorial/recipes/default.rb`
- `cookbooks/fastapi-tutorial/attributes/default.rb`
- `/opt/fastapi-tutorial/requirements.txt`
- `/opt/fastapi-tutorial/venv`
- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service`
- `/var/lib/pgsql/data/PG_VERSION` on Fedora/RHEL
- Distribution-managed PostgreSQL data path on non-Fedora/RHEL systems

**Service endpoints to check**:

- `fastapi-tutorial`: TCP `8000`
- `postgresql`: local socket and TCP `localhost:5432`

**Templates rendered**:

- None
- `/opt/fastapi-tutorial/.env`: direct file write, once
- `/etc/systemd/system/fastapi-tutorial.service`: direct file write, once

## Pre-flight checks

```bash
# Confirm platform and required packages
python3 --version
python3 -m pip --version
git --version

# Fedora/RHEL package and PostgreSQL initialization checks
rpm -q python3 python3-pip git postgresql-server postgresql-contrib libpq-devel
test -f /var/lib/pgsql/data/PG_VERSION

# Non-Fedora/RHEL package checks
dpkg-query -W python3 python3-pip python3-venv git postgresql postgresql-contrib libpq-dev

# Verify the fastapi-tutorial application instance
test -d /opt/fastapi-tutorial
git -C /opt/fastapi-tutorial status --short
git -C /opt/fastapi-tutorial branch --show-current
test -f /opt/fastapi-tutorial/requirements.txt
test -x /opt/fastapi-tutorial/venv/bin/python
test -x /opt/fastapi-tutorial/venv/bin/pip
/opt/fastapi-tutorial/venv/bin/python --version
/opt/fastapi-tutorial/venv/bin/pip list
stat -c '%U:%G %a %n' /opt/fastapi-tutorial/.env
grep -E '^(PROJECT_NAME|API_VERSION|DATABASE_URL)=' /opt/fastapi-tutorial/.env

# Verify the PostgreSQL instance
systemctl status postgresql
systemctl is-enabled postgresql
systemctl is-active postgresql
ss -ltnp | grep ':5432'
sudo -u postgres psql -tAc "SELECT usename FROM pg_user WHERE usename = 'fastapi';"
sudo -u postgres psql -tAc "SELECT datname FROM pg_database WHERE datname = 'fastapi_db';"
sudo -u postgres psql -tAc "SELECT pg_get_userbyid(datdba) FROM pg_database WHERE datname = 'fastapi_db';"

# Verify PostgreSQL authentication without exposing credentials in shared logs
PGPASSWORD='fastapi_password' psql \
  -h localhost \
  -U fastapi \
  -d fastapi_db \
  -c "SELECT current_user, current_database();"

# Verify the fastapi-tutorial systemd instance
systemctl daemon-reload
systemctl cat fastapi-tutorial
systemctl is-enabled fastapi-tutorial
systemctl is-active fastapi-tutorial
systemd-analyze verify /etc/systemd/system/fastapi-tutorial.service
systemctl show fastapi-tutorial \
  --property=User,WorkingDirectory,ExecStart,Restart,After

# Verify the FastAPI endpoint and listening process
curl -I http://127.0.0.1:8000/
curl -sS http://127.0.0.1:8000/
ss -ltnp | grep ':8000'
ps aux | grep '[u]vicorn app.main:app'

# Review service logs
journalctl -u fastapi-tutorial --no-pager -n 100
journalctl -u postgresql --no-pager -n 100

# Verify idempotence by running the migration a second time:
# - Repository remains at revision main
# - Virtual environment is not recreated
# - PostgreSQL remains enabled and started
# - Role fastapi and database fastapi_db remain present
# - .env and the systemd unit change only when managed content changes
# - daemon-reload runs only when the unit changes
# - fastapi-tutorial remains enabled and started
```