---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys the FastAPI application from `https://github.com/dibanez/fastapi_tutorial.git` at revision `main` into `/opt/fastapi-tutorial`, creates a Python virtual environment, installs its dependencies, provisions PostgreSQL with database `fastapi_db` and user `fastapi`, writes a database connection string to `/opt/fastapi-tutorial/.env`, and runs the application as the `fastapi-tutorial` systemd service on port `8000`. It supports RHEL/Fedora and Debian/Ubuntu package families.

## Service Type and Instances

**Service Type**: Application Server with PostgreSQL database dependency

**Configured Instances**:

- **fastapi-tutorial**: FastAPI application server
  - Application Path: `/opt/fastapi-tutorial`
  - Git Repository: `https://github.com/dibanez/fastapi_tutorial.git`
  - Git Revision: `main`
  - Virtual Environment: `/opt/fastapi-tutorial/venv`
  - Application Command: `/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app`
  - Bind Address: `0.0.0.0`
  - Port: `8000`
  - Service Unit: `/etc/systemd/system/fastapi-tutorial.service`
  - Service User: `root`
  - Working Directory: `/opt/fastapi-tutorial`
  - Restart Policy: `Restart=always`

- **postgresql**: PostgreSQL database service
  - Database: `fastapi_db`
  - Database User: `fastapi`
  - Database Owner: `fastapi`
  - Host: `localhost`
  - Port: `5432`
  - Service Name: `postgresql`
  - PostgreSQL Data Directory on RHEL/Fedora: `/var/lib/pgsql/data`
  - Unix Socket: Distribution-managed PostgreSQL socket

There are no collection attributes or `.each` loops. No additional application, database, or site instances are configured.

## File Structure

Only files used by the cookbook are listed below. Inline environment and systemd configurations are created by `file` resources; there are no rendered ERB templates or deployed static files.

**Recipes:**
```text
recipes/default.rb
```

**Providers:**
```text
```

**Templates:**
```text
```

**Attributes:**
```text
attributes/default.rb
```

**Files:**
```text
```

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Selects the operating-system package set.
   - On RHEL/Fedora systems, installs `python3`, `python3-pip`, `git`, `postgresql-server`, `postgresql-contrib`, and `libpq-devel`.
   - On Debian/Ubuntu and other non-RHEL systems, installs `python3`, `python3-pip`, `python3-venv`, `git`, `postgresql`, `postgresql-contrib`, and `libpq-dev`.
   - On RHEL/Fedora systems, runs `postgresql-setup --initdb` through `execute[initialize_postgresql]` only when `/var/lib/pgsql/data/PG_VERSION` does not exist.
   - Creates `directory[/opt/fastapi-tutorial]` recursively with owner `root`, group `root`, and mode `0755`.
   - Synchronizes `git[/opt/fastapi-tutorial]` from `https://github.com/dibanez/fastapi_tutorial.git` at revision `main`.
   - Creates the virtual environment with `execute[create_venv]`:
     ```bash
     python3 -m venv /opt/fastapi-tutorial/venv
     ```
     This runs only when `/opt/fastapi-tutorial/venv` does not exist.
   - Installs Python dependencies with `execute[install_dependencies]`:
     ```bash
     /opt/fastapi-tutorial/venv/bin/pip install -r /opt/fastapi-tutorial/requirements.txt
     ```
     The working directory is `/opt/fastapi-tutorial`.
   - Enables and starts `service[postgresql]`.
   - Creates PostgreSQL user `fastapi`, database `fastapi_db`, and grants all privileges on `fastapi_db` to `fastapi`, executing PostgreSQL commands as the operating-system `postgres` user.
   - Writes `file[/opt/fastapi-tutorial/.env]` with owner `root`, group `root`, and mode `0644`:
     ```dotenv
     PROJECT_NAME="FastAPI Tutorial"
     API_VERSION=1.0.0
     DATABASE_URL=postgresql://fastapi:fastapi_password@localhost/fastapi_db
     ```
   - Writes `file[/etc/systemd/system/fastapi-tutorial.service]` with owner `root`, group `root`, and mode `0644`:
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
   - Triggers `execute[systemd_reload]` when the systemd unit changes:
     ```bash
     systemctl daemon-reload
     ```
   - Enables and starts `service[fastapi-tutorial]` only after the repository, virtual environment, Python dependencies, PostgreSQL service, database objects, `.env` file, systemd unit, and systemd daemon reload are complete.
   - Iterations: None. There are no `.each` loops or collection-based resource expansions.

## Dependencies

**External cookbook dependencies**: None listed in `metadata.rb`.

**Supported operating systems**:
- Ubuntu `>= 18.04`
- CentOS `>= 7.0`

**System package dependencies**:

RHEL/Fedora family:
- `python3`
- `python3-pip`
- `git`
- `postgresql-server`
- `postgresql-contrib`
- `libpq-devel`

Debian/Ubuntu family:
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

**Application dependencies**:
- Python packages listed in `/opt/fastapi-tutorial/requirements.txt`

## Credentials

**Detection Summary**: 1 database credential detected in `cookbooks/fastapi-tutorial/recipes/default.rb`. The credential is used in the PostgreSQL user-creation command and in the `.env` database URL.

**Source**:
- **Provider**: Hardcoded in the Chef recipe
- **URL**: None
- **Path**: None

### PostgreSQL `fastapi` Database Password

- **Variable(s)**: No Chef attribute variable is used; the literal password is `fastapi_password`.
- **Source file(s)**:
  - `cookbooks/fastapi-tutorial/recipes/default.rb`
- **Current storage**: Hardcoded plaintext in the recipe and embedded in `/opt/fastapi-tutorial/.env`.
- **Usage context**:
  - Creates PostgreSQL user `fastapi`.
  - Connects the FastAPI application to database `fastapi_db` on `localhost`.
  - Is stored in `DATABASE_URL` as `postgresql://fastapi:fastapi_password@localhost/fastapi_db`.

The Ansible migration should store this password in Ansible Vault or an AAP credential/secret integration. It must not remain in the playbook or an unencrypted variable file.

No Chef data bags, encrypted data bags, Chef Vault, CyberArk, Conjur, HashiCorp Vault, AWS Secrets Manager, environment-variable secret lookups, TLS certificates, private keys, API tokens, or other credentials were detected.

## Checks for the Migration

**Files to verify**:
- `/opt/fastapi-tutorial/requirements.txt`
- `/opt/fastapi-tutorial/venv`
- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service`
- `/var/lib/pgsql/data` on RHEL/Fedora systems
- The distribution-managed PostgreSQL data directory on Debian/Ubuntu systems

**Service endpoints to check**:
- `fastapi-tutorial`: `http://127.0.0.1:8000`
- `fastapi-tutorial`: TCP port `8000`
- `postgresql`: TCP port `5432`
- `postgresql`: database `fastapi_db`
- `postgresql`: user `fastapi`
- `postgresql`: distribution-managed Unix socket

**Templates rendered**:
- None; the cookbook uses inline `file` resources rather than ERB templates.
- `/opt/fastapi-tutorial/.env`: written once.
- `/etc/systemd/system/fastapi-tutorial.service`: written once.

## Pre-flight checks

```bash
# Verify required packages and tools
python3 --version
pip3 --version
git --version
psql --version

# Verify the RHEL/Fedora PostgreSQL initialization
if command -v rpm >/dev/null 2>&1; then
  test -f /var/lib/pgsql/data/PG_VERSION
fi

# Verify the named postgresql instance
systemctl status postgresql
systemctl is-enabled postgresql
systemctl is-active postgresql
ss -tlnp | grep ':5432'

# Verify PostgreSQL user, database, ownership, and connectivity
sudo -u postgres psql -d postgres -c "\du fastapi"
sudo -u postgres psql -d postgres -c "\l fastapi_db"
sudo -u postgres psql -d fastapi_db -c "SELECT current_database();"

PGPASSWORD='fastapi_password' psql \
  -h localhost \
  -U fastapi \
  -d fastapi_db \
  -c "SELECT current_user, current_database();"

# Verify the fastapi-tutorial application instance
ls -ld /opt/fastapi-tutorial
ls -l /opt/fastapi-tutorial/requirements.txt
ls -ld /opt/fastapi-tutorial/venv
test -x /opt/fastapi-tutorial/venv/bin/python
test -x /opt/fastapi-tutorial/venv/bin/pip
test -x /opt/fastapi-tutorial/venv/bin/uvicorn

# Verify Python dependencies
/opt/fastapi-tutorial/venv/bin/pip check
/opt/fastapi-tutorial/venv/bin/python --version
/opt/fastapi-tutorial/venv/bin/uvicorn --version

# Verify the environment file without exposing the password
stat -c '%U %G %a %n' /opt/fastapi-tutorial/.env
grep -E '^(PROJECT_NAME|API_VERSION)=' /opt/fastapi-tutorial/.env
grep '^DATABASE_URL=' /opt/fastapi-tutorial/.env | sed 's#://[^:]*:[^@]*@#://REDACTED:REDACTED@#'

# Expected ownership and permissions:
# root root 644 /opt/fastapi-tutorial/.env

# Verify the fastapi-tutorial systemd unit
systemctl daemon-reload
systemctl cat fastapi-tutorial
systemctl is-enabled fastapi-tutorial
systemctl is-active fastapi-tutorial
systemd-analyze verify /etc/systemd/system/fastapi-tutorial.service

grep -E '^(Description|After|Type|User|WorkingDirectory|Environment|ExecStart|Restart|WantedBy)=' \
  /etc/systemd/system/fastapi-tutorial.service

# Verify the fastapi-tutorial service endpoint
systemctl status fastapi-tutorial
ss -tlnp | grep ':8000'
curl -i http://127.0.0.1:8000/

# Optional FastAPI endpoints
curl -i http://127.0.0.1:8000/docs
curl -i http://127.0.0.1:8000/openapi.json

# Review fastapi-tutorial logs
journalctl -u fastapi-tutorial --no-pager -n 100
journalctl -u fastapi-tutorial -f

# Review postgresql logs
journalctl -u postgresql --no-pager -n 100
journalctl -u postgresql -f
```

Expected results:

- `postgresql` is enabled and active.
- PostgreSQL listens on port `5432`.
- User `fastapi` and database `fastapi_db` exist, with `fastapi_db` owned by `fastapi`.
- The `fastapi` credentials connect successfully to `fastapi_db`.
- `/opt/fastapi-tutorial/venv/bin/pip check` reports no broken requirements.
- `fastapi-tutorial` is enabled and active.
- The application listens on port `8000` and accepts HTTP connections.
- The systemd unit contains `User=root`, `WorkingDirectory=/opt/fastapi-tutorial`, the expected `uvicorn` command, and `Restart=always`.
- Logs contain no startup failures, import errors, missing dependencies, database connection errors, or permission problems.