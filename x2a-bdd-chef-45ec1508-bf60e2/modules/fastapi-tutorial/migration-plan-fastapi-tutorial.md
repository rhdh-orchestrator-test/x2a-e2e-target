---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys the FastAPI tutorial application from the `main` branch of `https://github.com/dibanez/fastapi_tutorial.git` into `/opt/fastapi-tutorial`. It installs Python, Git, PostgreSQL, and PostgreSQL development packages; creates a Python virtual environment; installs application dependencies; initializes and starts PostgreSQL; creates the `fastapi` PostgreSQL role and `fastapi_db` database; writes an application `.env` file; and creates, enables, and starts a systemd service named `fastapi-tutorial` listening on port `8000`. The cookbook configures one application instance and contains one hardcoded database password.

## Service Type and Instances

**Service Type**: Application Server / FastAPI web application with PostgreSQL as its database dependency.

**Configured Instances**:

- **fastapi-tutorial**: FastAPI tutorial application
  - Location/Path: `/opt/fastapi-tutorial`
  - Repository: `https://github.com/dibanez/fastapi_tutorial.git`
  - Revision: `main`
  - Python virtual environment: `/opt/fastapi-tutorial/venv`
  - Application entry point: `app.main:app`
  - Runtime: Uvicorn
  - Bind address: `0.0.0.0`
  - Port: `8000`
  - Systemd unit: `/etc/systemd/system/fastapi-tutorial.service`
  - Service user: `root`
  - Working directory: `/opt/fastapi-tutorial`
  - Database: PostgreSQL database `fastapi_db`
  - Database user: `fastapi`
  - Database host: `localhost`

The cookbook has no collection attribute and no `.each` iterations.

## File Structure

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

No ERB templates are rendered. The `.env` file and systemd unit are created with inline Chef `file` resources.

**Attributes:**
```text
cookbooks/fastapi-tutorial/attributes/default.rb
```

**Files:**
```text
```

No static files are deployed through `cookbook_file` or `remote_file`.

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Selects packages based on the platform family.
   - On Fedora/RHEL, installs `python3`, `python3-pip`, `git`, `postgresql-server`, `postgresql-contrib`, and `libpq-devel`.
   - On Fedora/RHEL, runs `postgresql-setup --initdb` when `/var/lib/pgsql/data/PG_VERSION` does not exist.
   - On non-Fedora/RHEL platforms, installs `python3`, `python3-pip`, `python3-venv`, `git`, `postgresql`, `postgresql-contrib`, and `libpq-dev`.
   - Creates `/opt/fastapi-tutorial` with owner `root`, group `root`, and mode `0755`.
   - Synchronizes `https://github.com/dibanez/fastapi_tutorial.git` at revision `main` into `/opt/fastapi-tutorial`.
   - Creates `/opt/fastapi-tutorial/venv` with:
     ```text
     python3 -m venv /opt/fastapi-tutorial/venv
     ```
     The command is guarded by the existence of the virtual-environment directory.
   - Installs dependencies from `/opt/fastapi-tutorial/requirements.txt` using:
     ```text
     /opt/fastapi-tutorial/venv/bin/pip install -r /opt/fastapi-tutorial/requirements.txt
     ```
     with `/opt/fastapi-tutorial` as the working directory.
   - Enables and starts the `postgresql` service.
   - Creates the PostgreSQL role `fastapi` with password `fastapi_password`.
   - Creates the PostgreSQL database `fastapi_db` owned by `fastapi`.
   - Grants all privileges on `fastapi_db` to `fastapi`.
   - Creates `/opt/fastapi-tutorial/.env` with owner `root`, group `root`, and mode `0644`, containing:
     ```dotenv
     PROJECT_NAME="FastAPI Tutorial"
     API_VERSION=1.0.0
     DATABASE_URL=postgresql://fastapi:fastapi_password@localhost/fastapi_db
     ```
   - Creates `/etc/systemd/system/fastapi-tutorial.service` with owner `root`, group `root`, and mode `0644`.
   - Configures the systemd unit to:
     - Use description `FastAPI Tutorial Service`.
     - Start after `network.target` and `postgresql.service`.
     - Run as `root`.
     - Use `/opt/fastapi-tutorial` as its working directory.
     - Set `PATH=/opt/fastapi-tutorial/venv/bin`.
     - Run `/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000`.
     - Restart automatically with `Restart=always`.
     - Start under the `multi-user.target`.
   - Immediately notifies `execute[systemd_reload]` when the systemd unit file changes.
   - Runs `systemctl daemon-reload` only when notified.
   - Enables and starts the `fastapi-tutorial` service.
   - No `.each` loops or collection iterations are present.

## Dependencies

**External cookbook dependencies**: None listed in `metadata.rb`.

**System package dependencies**:

Fedora/RHEL:
- `python3`
- `python3-pip`
- `git`
- `postgresql-server`
- `postgresql-contrib`
- `libpq-devel`

Non-Fedora/RHEL:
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
- `network.target`

The FastAPI systemd unit starts after `network.target` and `postgresql.service`.

## Credentials

**Detection Summary**: 2 credential references detected in 1 recipe file. The same hardcoded password is used in the PostgreSQL role creation command and the application database URL.

**Source**:
- **Provider**: Hardcoded in the Chef recipe
- **URL**: None
- **Path**: None

### PostgreSQL database password

- **Variable(s)**: No Chef attribute variable; literal value is `fastapi_password`
- **Source file(s)**:
  - `cookbooks/fastapi-tutorial/recipes/default.rb`
- **Current storage**: Hardcoded in an `execute` command and inline `.env` content
- **Usage context**:
  - PostgreSQL role creation:
    ```text
    CREATE USER fastapi WITH PASSWORD 'fastapi_password';
    ```
  - Application connection string:
    ```text
    DATABASE_URL=postgresql://fastapi:fastapi_password@localhost/fastapi_db
    ```
- **Migration handling**: Store the password in Ansible Vault, use the vaulted value for PostgreSQL role creation and `.env` rendering, and apply `no_log: true` to tasks that could expose it.

### Database connection string

- **Variable(s)**: `DATABASE_URL`
- **Source file(s)**:
  - `cookbooks/fastapi-tutorial/recipes/default.rb`
- **Current storage**: Inline plaintext content in `/opt/fastapi-tutorial/.env`
- **Usage context**: FastAPI connection to PostgreSQL
- **Value**: `postgresql://fastapi:fastapi_password@localhost/fastapi_db`
- **Migration handling**: Construct the connection string from vaulted credentials and consider mode `0600` for the rendered `.env` file if application requirements permit.

No Chef data bags, encrypted data bags, Chef Vault, CyberArk, Conjur, HashiCorp Vault, AWS Secrets Manager, environment-variable secret lookups, TLS certificate references, or API tokens were detected.

## Checks for the Migration

**Files to verify**:
- `cookbooks/fastapi-tutorial/recipes/default.rb`
- `cookbooks/fastapi-tutorial/attributes/default.rb`
- `/opt/fastapi-tutorial`
- `/opt/fastapi-tutorial/requirements.txt`
- `/opt/fastapi-tutorial/app/main.py`
- `/opt/fastapi-tutorial/venv`
- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service`
- `/var/lib/pgsql/data/PG_VERSION` on Fedora/RHEL
- PostgreSQL database `fastapi_db`
- PostgreSQL role `fastapi`

**Service endpoints to check**:
- FastAPI: `0.0.0.0:8000`
- PostgreSQL: `localhost:5432`
- PostgreSQL package-default Unix socket

**Templates rendered**:
- No templates are rendered.
- `/opt/fastapi-tutorial/.env`: inline Chef `file` resource, rendered once
- `/etc/systemd/system/fastapi-tutorial.service`: inline Chef `file` resource, rendered once

## Pre-flight checks

```bash
# Identify the target platform
cat /etc/os-release

# Verify required tools
python3 --version
python3 -m pip --version
git --version
psql --version

# Verify Fedora/RHEL PostgreSQL initialization
test -f /var/lib/pgsql/data/PG_VERSION

# Verify Fedora/RHEL packages
rpm -q python3 python3-pip git postgresql-server postgresql-contrib libpq-devel

# Verify Debian/Ubuntu packages
dpkg -l python3 python3-pip python3-venv git postgresql postgresql-contrib libpq-dev
```

### fastapi-tutorial instance

```bash
# Verify the application directory and ownership
ls -ld /opt/fastapi-tutorial
stat -c '%U:%G %a %n' /opt/fastapi-tutorial

# Verify repository state
git -C /opt/fastapi-tutorial status --short
git -C /opt/fastapi-tutorial branch --show-current
git -C /opt/fastapi-tutorial rev-parse --verify HEAD

# Verify application files
test -f /opt/fastapi-tutorial/requirements.txt
test -f /opt/fastapi-tutorial/app/main.py

# Verify the virtual environment and Uvicorn
test -x /opt/fastapi-tutorial/venv/bin/python
test -x /opt/fastapi-tutorial/venv/bin/pip
test -x /opt/fastapi-tutorial/venv/bin/uvicorn
/opt/fastapi-tutorial/venv/bin/pip list

# Verify PostgreSQL
systemctl status postgresql
systemctl is-enabled postgresql
systemctl is-active postgresql
sudo -u postgres psql -c "SELECT version();"

# Verify the application role and database
sudo -u postgres psql -tAc "SELECT rolname FROM pg_roles WHERE rolname='fastapi';"
sudo -u postgres psql -tAc "SELECT datname FROM pg_database WHERE datname='fastapi_db';"
sudo -u postgres psql -tAc \
  "SELECT pg_get_userbyid(datdba) FROM pg_database WHERE datname='fastapi_db';"

# Verify application credentials without exposing the password in output
PGPASSWORD='fastapi_password' \
psql -h localhost -U fastapi -d fastapi_db \
  -c "SELECT current_database(), current_user;"

# Verify the environment file
test -f /opt/fastapi-tutorial/.env
stat -c '%U:%G %a %n' /opt/fastapi-tutorial/.env
grep -E '^(PROJECT_NAME|API_VERSION)=' /opt/fastapi-tutorial/.env
grep '^DATABASE_URL=' /opt/fastapi-tutorial/.env | \
  sed -E 's#(://[^:]+:)[^@]+@#\1REDACTED@#'

# Verify the systemd unit
test -f /etc/systemd/system/fastapi-tutorial.service
systemd-analyze verify /etc/systemd/system/fastapi-tutorial.service
systemctl cat fastapi-tutorial
systemctl is-enabled fastapi-tutorial
systemctl is-active fastapi-tutorial

# Verify the configured command and endpoint
grep -E '^(Description|After|Type|User|WorkingDirectory|Environment|ExecStart|Restart|WantedBy)=' \
  /etc/systemd/system/fastapi-tutorial.service
ps aux | grep '[u]vicorn app.main:app'
ss -tlnp | grep ':8000'
curl -I http://127.0.0.1:8000/
curl -sS http://127.0.0.1:8000/

# Review service logs and restart configuration
journalctl -u fastapi-tutorial --no-pager -n 100
systemctl show fastapi-tutorial -p Restart
systemctl show fastapi-tutorial -p After
```

Expected results:

- The repository is present at `/opt/fastapi-tutorial` on revision `main`.
- The virtual environment contains the application requirements and Uvicorn.
- PostgreSQL is enabled and active.
- Role `fastapi` and database `fastapi_db` exist.
- Database owner and authenticated user are both `fastapi`.
- `/opt/fastapi-tutorial/.env` contains `PROJECT_NAME`, `API_VERSION`, and `DATABASE_URL`.
- `fastapi-tutorial.service` is enabled and active.
- Uvicorn listens on `0.0.0.0:8000`.
- The systemd restart policy is `Restart=always`.
- The application responds at `http://127.0.0.1:8000/`.

