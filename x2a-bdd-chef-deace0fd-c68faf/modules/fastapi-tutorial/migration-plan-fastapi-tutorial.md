---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys the FastAPI application from the `main` branch of `https://github.com/dibanez/fastapi_tutorial.git` to `/opt/fastapi-tutorial`. It installs Python, Git, PostgreSQL, and PostgreSQL development packages, creates a Python virtual environment, installs the repository requirements, initializes and starts PostgreSQL, creates the `fastapi_db` database and `fastapi` role, writes an environment file containing the database connection, and manages the `fastapi-tutorial` systemd service. The FastAPI application runs as `root` through Uvicorn on `0.0.0.0:8000`. The hardcoded PostgreSQL password must be migrated to Ansible Vault.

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
  - Systemd target: `multi-user.target`

- **fastapi_db**: PostgreSQL application database
  - Database owner: `fastapi`
  - PostgreSQL role: `fastapi`
  - Connection host: `localhost`
  - Port/Socket: PostgreSQL default port; the cookbook does not explicitly configure the port
  - Database URL: `postgresql://fastapi:fastapi_password@localhost/fastapi_db`

## File Structure

**MANDATORY: Preserve this section from the original plan.**

```text
cookbooks/fastapi-tutorial/
├── attributes/
│   └── default.rb
├── recipes/
│   └── default.rb
├── providers/
├── templates/
└── files/
```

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

No ERB templates are rendered. Configuration is written using inline Chef `file` resources.

**Attributes:**
```text
cookbooks/fastapi-tutorial/attributes/default.rb
```

**Files:**
```text
```

No static files from `files/default` or `files` are deployed.

## Attributes

Source: `cookbooks/fastapi-tutorial/attributes/default.rb`

| Attribute | Default value | Ansible equivalent |
|---|---|---|
| `node['fastapi_tutorial']['app_path']` | `/opt/fastapi-tutorial` | `fastapi_app_path` |
| `node['fastapi_tutorial']['repository']` | `https://github.com/dibanez/fastapi_tutorial.git` | `fastapi_repository` |
| `node['fastapi_tutorial']['revision']` | `main` | `fastapi_revision` |
| `node['fastapi_tutorial']['service_port']` | `8000` | `fastapi_service_port` |

These values should become Ansible role defaults or variables and should not be duplicated across tasks and templates.

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Selects platform-specific package names.
   - On Fedora/RHEL systems, installs:
     - `python3`
     - `python3-pip`
     - `git`
     - `postgresql-server`
     - `postgresql-contrib`
     - `libpq-devel`
   - On non-Fedora/RHEL systems, installs:
     - `python3`
     - `python3-pip`
     - `python3-venv`
     - `git`
     - `postgresql`
     - `postgresql-contrib`
     - `libpq-dev`
   - On Fedora/RHEL systems, runs `postgresql-setup --initdb` only when `/var/lib/pgsql/data/PG_VERSION` does not exist.
   - Creates `/opt/fastapi-tutorial` with owner `root`, group `root`, mode `0755`, and recursive creation enabled.
   - Synchronizes `https://github.com/dibanez/fastapi_tutorial.git` at revision `main` into `/opt/fastapi-tutorial`.
   - Creates `/opt/fastapi-tutorial/venv` with `python3 -m venv /opt/fastapi-tutorial/venv` when the virtual environment directory does not exist.
   - Installs `/opt/fastapi-tutorial/requirements.txt` into the virtual environment.
   - Enables and starts the `postgresql` service.
   - Creates the PostgreSQL role `fastapi` with password `fastapi_password`.
   - Creates the PostgreSQL database `fastapi_db` owned by `fastapi`.
   - Grants all privileges on `fastapi_db` to `fastapi`.
   - Writes `/opt/fastapi-tutorial/.env` with:
     - `PROJECT_NAME="FastAPI Tutorial"`
     - `API_VERSION=1.0.0`
     - `DATABASE_URL=postgresql://fastapi:fastapi_password@localhost/fastapi_db`
   - Creates `/etc/systemd/system/fastapi-tutorial.service` with:
     - Description `FastAPI Tutorial Service`
     - Dependency ordering after `network.target` and `postgresql.service`
     - `User=root`
     - Working directory `/opt/fastapi-tutorial`
     - `PATH=/opt/fastapi-tutorial/venv/bin`
     - Uvicorn application target `app.main:app`
     - Bind address `0.0.0.0`
     - Port `8000`
     - Restart policy `always`
     - Install target `multi-user.target`
   - Runs `systemctl daemon-reload` immediately when the systemd unit changes.
   - Enables and starts the `fastapi-tutorial` service.
   - Execution order requires the repository, virtual environment, dependencies, PostgreSQL service, database role, database, `.env` file, systemd unit, and systemd reload to be completed before the application service starts.
   - Iterations: No collection attributes or `.each` loops are present; no iteration expansion is required.

## Dependencies

**External cookbook dependencies**: None listed in `metadata.rb`.

**System package dependencies**:

Fedora/RHEL branch:

- `python3`
- `python3-pip`
- `git`
- `postgresql-server`
- `postgresql-contrib`
- `libpq-devel`

Non-Fedora/RHEL branch:

- `python3`
- `python3-pip`
- `python3-venv`
- `git`
- `postgresql`
- `postgresql-contrib`
- `libpq-dev`

**Application dependency source**: `/opt/fastapi-tutorial/requirements.txt`, obtained from the Git repository and installed into `/opt/fastapi-tutorial/venv`.

**Service dependencies**:

- `postgresql`
- `fastapi-tutorial`

The FastAPI unit declares `After=network.target postgresql.service`. It does not declare `Requires=postgresql.service` or `Wants=postgresql.service`.

## Credentials

**Detection Summary**: 1 credential detected in 1 file.

**Source**:

- **Provider**: Hardcoded in the Chef recipe
- **URL**: None
- **Path**: None

### PostgreSQL password

- **Variable(s)**: No named Chef attribute; literal password `fastapi_password`
- **Source file(s)**:
  - `cookbooks/fastapi-tutorial/recipes/default.rb`
- **Current storage**: Hardcoded plaintext in a PostgreSQL `execute` command and written to `/opt/fastapi-tutorial/.env`
- **Usage context**:
  - PostgreSQL role creation:
    ```sql
    CREATE USER fastapi WITH PASSWORD 'fastapi_password';
    ```
  - Application database connection:
    ```dotenv
    DATABASE_URL=postgresql://fastapi:fastapi_password@localhost/fastapi_db
    ```

The Ansible migration should store the password in Ansible Vault, for example as `fastapi_database_password`, and use that variable for both the PostgreSQL role task and the generated `.env` file. The `.env` file should preferably use mode `0600`; retaining `0644` would preserve compatibility but maintains a security risk.

No Chef data bags, encrypted data bags, Chef Vault, CyberArk, Conjur, Vault URLs, environment-variable secret lookups, API keys, tokens, certificates, `.pem` files, `.key` files, or `.crt` files were detected.

## Checks for the Migration

**Files to verify**:

- `cookbooks/fastapi-tutorial/attributes/default.rb`
- `cookbooks/fastapi-tutorial/recipes/default.rb`
- `/opt/fastapi-tutorial`
- `/opt/fastapi-tutorial/requirements.txt`
- `/opt/fastapi-tutorial/venv`
- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service`
- `/var/lib/pgsql/data/PG_VERSION` on Fedora/RHEL systems
- PostgreSQL database `fastapi_db`
- PostgreSQL role `fastapi`

**Service endpoints to check**:

- **fastapi-tutorial**: `0.0.0.0:8000`
- **fastapi_db**: PostgreSQL on `localhost` using the default PostgreSQL port; no explicit port is configured

**Templates rendered**: None. The cookbook uses inline file contents rather than ERB templates.

## Pre-flight checks

```bash
# Platform and package checks
if [ "$(rpm --eval '%{?fedora}%{?rhel}' 2>/dev/null)" != "" ]; then
  rpm -q python3 python3-pip git postgresql-server postgresql-contrib libpq-devel
  test -f /var/lib/pgsql/data/PG_VERSION
else
  dpkg -s python3 python3-pip python3-venv git postgresql postgresql-contrib libpq-dev
fi

# FastAPI instance: source, revision, virtual environment, and dependencies
test -d /opt/fastapi-tutorial
git -C /opt/fastapi-tutorial rev-parse --abbrev-ref HEAD
test "$(git -C /opt/fastapi-tutorial rev-parse --abbrev-ref HEAD)" = "main"
test -f /opt/fastapi-tutorial/requirements.txt
test -x /opt/fastapi-tutorial/venv/bin/python
test -x /opt/fastapi-tutorial/venv/bin/pip
test -x /opt/fastapi-tutorial/venv/bin/uvicorn
/opt/fastapi-tutorial/venv/bin/pip check
/opt/fastapi-tutorial/venv/bin/python --version

# FastAPI instance: environment file and ownership
test -f /opt/fastapi-tutorial/.env
grep -E '^(PROJECT_NAME|API_VERSION|DATABASE_URL)=' /opt/fastapi-tutorial/.env
stat -c '%U:%G %a %n' /opt/fastapi-tutorial /opt/fastapi-tutorial/.env
sed 's#://[^:]*:[^@]*@#://***:***@#' /opt/fastapi-tutorial/.env

# PostgreSQL instance: service
systemctl status postgresql
systemctl is-enabled postgresql
systemctl is-active postgresql

# PostgreSQL instance: role and database
sudo -u postgres psql -c "\du fastapi"
sudo -u postgres psql -c "\l fastapi_db"
sudo -u postgres psql -d fastapi_db -c "SELECT current_database(), current_user;"

# PostgreSQL instance: application connectivity
PGPASSWORD='fastapi_password' psql \
  -h localhost \
  -U fastapi \
  -d fastapi_db \
  -c "SELECT version();"

PGPASSWORD='fastapi_password' psql \
  -h localhost \
  -U fastapi \
  -d fastapi_db \
  -c "SELECT current_database(), current_user;"

# FastAPI systemd instance
systemctl cat fastapi-tutorial
systemctl is-enabled fastapi-tutorial
systemctl is-active fastapi-tutorial
systemd-analyze verify /etc/systemd/system/fastapi-tutorial.service
grep -E '^(After|User|WorkingDirectory|Environment|ExecStart|Restart|WantedBy)=' \
  /etc/systemd/system/fastapi-tutorial.service

# FastAPI endpoint and listening port
curl -i http://127.0.0.1:8000/
ss -tlnp | grep ':8000'
lsof -iTCP:8000 -sTCP:LISTEN
ps aux | grep '[u]vicorn'

# Service logs
journalctl -u fastapi-tutorial --no-pager -n 100
journalctl -u postgresql --no-pager -n 100

# Resource and ownership checks
ls -ld /opt/fastapi-tutorial
ls -ld /opt/fastapi-tutorial/venv
stat -c '%U:%G %a %n' /opt/fastapi-tutorial
stat -c '%U:%G %a %n' /opt/fastapi-tutorial/.env
stat -c '%U:%G %a %n' /etc/systemd/system/fastapi-tutorial.service
```
