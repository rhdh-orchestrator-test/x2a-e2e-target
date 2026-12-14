---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys the FastAPI tutorial application from the `main` branch of GitHub into `/opt/fastapi-tutorial`. It installs Python, Git, PostgreSQL, and PostgreSQL development packages; creates a Python virtual environment; installs dependencies from `requirements.txt`; creates the `fastapi` PostgreSQL user and `fastapi_db` database; writes an environment file using a vaulted database password; and manages the `fastapi-tutorial` systemd service. The application listens on TCP port `8000`. No Chef templates, custom resources, recipe iterations, external cookbook dependencies, or referenced data bags are present.

## Service Type and Instances

**Service Type**: Application Server with a PostgreSQL database dependency

**Configured Instances**:

- **fastapi-tutorial**: FastAPI application service
  - Application path: `/opt/fastapi-tutorial`
  - Repository: `https://github.com/dibanez/fastapi_tutorial.git`
  - Revision: `main`
  - Virtual environment: `/opt/fastapi-tutorial/venv`
  - Systemd unit: `/etc/systemd/system/fastapi-tutorial.service`
  - Service user: `root`
  - Working directory: `/opt/fastapi-tutorial`
  - Startup command: `/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000`
  - Listening address: `0.0.0.0`
  - Listening port: `8000`
  - Restart policy: `always`
  - Systemd dependency: `postgresql.service`

- **postgresql**: PostgreSQL database service
  - Database user: `fastapi`
  - Database: `fastapi_db`
  - Database owner: `fastapi`
  - Connection host: `localhost`
  - Connection port: `5432`
  - Application connection string shape: `postgresql://fastapi:<vaulted-password>@localhost/fastapi_db`

There are no collection attributes or `.each` loops in the reachable cookbook execution flow.

## File Structure

The following files are used by the selected cookbook's reachable execution flow.

**Recipes:**
```text
cookbooks/fastapi-tutorial/recipes/default.rb
```

**Providers:**
```text
```

No custom resources are used, so no provider files are used.

**Templates:**
```text
```

No `.erb` templates are rendered. Configuration is written using inline Chef `file` resources.

**Attributes:**
```text
cookbooks/fastapi-tutorial/attributes/default.rb
```

**Files:**
```text
```

No static files are deployed by `cookbook_file` or `remote_file`.

The following repository data bags are not referenced by the reachable `fastapi-tutorial` execution flow and must not be included in the Ansible role's active inputs:

- `nginx_secrets/site`
- `nginx_sites/ci.cluster.local`
- `nginx_sites/status.cluster.local`
- `nginx_sites/test.cluster.local`

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Determines whether the platform family is Fedora/RHEL or another supported platform.
   - On Fedora/RHEL, installs `python3`, `python3-pip`, `git`, `postgresql-server`, `postgresql-contrib`, and `libpq-devel`.
   - On other supported platforms, installs `python3`, `python3-pip`, `python3-venv`, `git`, `postgresql`, `postgresql-contrib`, and `libpq-dev`.
   - On Fedora/RHEL, runs `postgresql-setup --initdb` when `/var/lib/pgsql/data/PG_VERSION` does not exist.
   - Creates `/opt/fastapi-tutorial` with owner `root`, group `root`, mode `0755`, and recursive creation enabled.
   - Checks out `https://github.com/dibanez/fastapi_tutorial.git` at revision `main` into `/opt/fastapi-tutorial`.
   - Creates `/opt/fastapi-tutorial/venv` using `python3 -m venv /opt/fastapi-tutorial/venv` when the virtual environment does not exist.
   - Installs dependencies from `/opt/fastapi-tutorial/requirements.txt` using the virtual environment.
   - Enables and starts the `postgresql` service.
   - Creates the PostgreSQL role `fastapi`, database `fastapi_db`, and the required database privileges using the application database password supplied through the migration's vaulted secret variable.
   - Creates `/opt/fastapi-tutorial/.env` with:
     - `PROJECT_NAME="FastAPI Tutorial"`
     - `API_VERSION=1.0.0`
     - `DATABASE_URL` constructed from the PostgreSQL connection details and vaulted password.
   - Creates `/etc/systemd/system/fastapi-tutorial.service` with:
     - `Type=simple`
     - `User=root`
     - `WorkingDirectory=/opt/fastapi-tutorial`
     - `PATH=/opt/fastapi-tutorial/venv/bin`
     - Uvicorn entry point `app.main:app`
     - Host `0.0.0.0`
     - Port `8000`
     - `Restart=always`
     - Ordering after `network.target` and `postgresql.service`
   - Immediately runs `systemctl daemon-reload` when the systemd unit changes.
   - Enables and starts the `fastapi-tutorial` service.
   - No `.each` iterations require expansion.

## Dependencies

**External cookbook dependencies**: None declared in the analyzed metadata or execution flow.

**System package dependencies**:

Fedora/RHEL branch:

- `python3`
- `python3-pip`
- `git`
- `postgresql-server`
- `postgresql-contrib`
- `libpq-devel`

Other supported branch:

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

The `fastapi-tutorial` systemd unit declares ordering after `postgresql.service`.

## Credentials

**Detection Summary**: One hardcoded database credential was detected in two reachable source locations. No data bags, Chef Vault items, Conjur variables, CyberArk integrations, environment-variable secret lookups, or TLS certificate references are used by this cookbook.

**Source**:
  - **Provider**: None detected; the credential is hardcoded in Chef source.
  - **URL**: No secret-management URL detected.
  - **Path**: No secret-manager path detected.
  - **Data bags**: No data bags are referenced by the selected cookbook's reachable execution flow.

### PostgreSQL application password

- **Variable(s)**: Target Ansible variable `fastapi_db_password`; no named Chef attribute exists.
- **Inputs**:
  - PostgreSQL role name: `fastapi`
  - PostgreSQL database name: `fastapi_db`
  - PostgreSQL host: `localhost`
  - PostgreSQL connection scheme: `postgresql://`
  - PostgreSQL port: `5432`
  - Password input: hardcoded credential in the Chef recipe, migrated to Ansible Vault
  - Original access expressions: password embedded in the `sudo -u postgres psql` role-creation command and in the generated `.env` `DATABASE_URL`
- **Source file(s)**:
  - `cookbooks/fastapi-tutorial/recipes/default.rb`, lines 47–53: consumed by the PostgreSQL user creation command.
  - `cookbooks/fastapi-tutorial/recipes/default.rb`, lines 57–66: consumed by the generated `.env` `DATABASE_URL`.
- **Current storage**: Hardcoded in the Chef recipe and duplicated in generated configuration.
- **Target storage**: Ansible Vault variable `fastapi_db_password`.
- **Usage context**: PostgreSQL authentication for the FastAPI application and construction of `DATABASE_URL`.
- **Secret origin**: Supplied as a hardcoded source credential in the Chef implementation; supplied externally through Ansible Vault after migration. It is not generated locally.
- **Migration handling**: Use `community.postgresql.postgresql_user` with the vaulted value, construct `DATABASE_URL` from the vaulted value, and never place the credential in role defaults, ordinary variable files, committed templates, logs, or verification output.

## Checks for the Migration

**Files to verify**:

- `cookbooks/fastapi-tutorial/recipes/default.rb`
- `cookbooks/fastapi-tutorial/attributes/default.rb`
- `/opt/fastapi-tutorial`
- `/opt/fastapi-tutorial/requirements.txt`
- `/opt/fastapi-tutorial/venv`
- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service`
- Fedora/RHEL PostgreSQL data directory: `/var/lib/pgsql/data`
- Other-platform PostgreSQL data directory determined from the active PostgreSQL service configuration
- PostgreSQL log location determined from the target operating system's PostgreSQL service configuration

**Service endpoints to check**:

- FastAPI: `0.0.0.0:8000`
- PostgreSQL: `localhost:5432`, unless the target PostgreSQL configuration uses another port
- PostgreSQL Unix socket: platform-dependent; verify with `SHOW unix_socket_directories;`

**Templates rendered**:

- No Chef templates rendered: `0`
- `/opt/fastapi-tutorial/.env`: one inline Chef `file` resource render
- `/etc/systemd/system/fastapi-tutorial.service`: one inline Chef `file` resource render

## Pre-flight checks:

```bash
# Verify the application directory and repository checkout
ls -ld /opt/fastapi-tutorial
git -C /opt/fastapi-tutorial remote -v
git -C /opt/fastapi-tutorial rev-parse --abbrev-ref HEAD
git -C /opt/fastapi-tutorial rev-parse HEAD
test -f /opt/fastapi-tutorial/requirements.txt

# Verify the Python virtual environment and dependencies
test -x /opt/fastapi-tutorial/venv/bin/python
test -x /opt/fastapi-tutorial/venv/bin/pip
/opt/fastapi-tutorial/venv/bin/python --version
/opt/fastapi-tutorial/venv/bin/pip check

# Verify PostgreSQL instance: postgresql
systemctl status postgresql --no-pager
systemctl is-enabled postgresql
systemctl is-active postgresql
sudo -u postgres psql -d postgres -c "SELECT version();"
sudo -u postgres psql -d postgres -c "SELECT current_database();"
sudo -u postgres psql -d postgres -c \
  "SELECT rolname FROM pg_roles WHERE rolname = 'fastapi';"
sudo -u postgres psql -d postgres -c \
  "SELECT datname, pg_get_userbyid(datdba) AS owner
   FROM pg_database
   WHERE datname = 'fastapi_db';"
sudo -u postgres psql -d postgres -c \
  "SELECT datname, datacl
   FROM pg_database
   WHERE datname = 'fastapi_db';"

# Verify application database connectivity without exposing the password
PGPASSWORD='<retrieve from Ansible Vault without printing>' \
psql -h localhost -U fastapi -d fastapi_db \
  -c "SELECT current_user, current_database();"

# Verify the environment file without printing its credential
stat -c '%U:%G %a %n' /opt/fastapi-tutorial/.env
grep -E '^(PROJECT_NAME|API_VERSION)=' /opt/fastapi-tutorial/.env
sed -E 's#(postgresql://[^:]+:)[^@]+(@.*)#\1REDACTED\2#' \
  /opt/fastapi-tutorial/.env

# Verify systemd instance: fastapi-tutorial
systemctl cat fastapi-tutorial
systemctl is-enabled fastapi-tutorial
systemctl is-active fastapi-tutorial
systemctl status fastapi-tutorial --no-pager
systemctl show fastapi-tutorial \
  --property=User,WorkingDirectory,ExecStart,Restart,After
systemd-analyze verify /etc/systemd/system/fastapi-tutorial.service

# Verify the FastAPI process and endpoint
ps aux | grep '[u]vicorn app.main:app'
ss -tlnp | grep ':8000'
lsof -iTCP:8000 -sTCP:LISTEN
curl -i http://127.0.0.1:8000/
journalctl -u fastapi-tutorial --no-pager -n 100

# Verify restart behavior for fastapi-tutorial
sudo systemctl restart fastapi-tutorial
systemctl is-active fastapi-tutorial
curl -i http://127.0.0.1:8000/
```

Expected results:

- `/opt/fastapi-tutorial` exists and is owned by `root:root`.
- The Git remote points to `https://github.com/dibanez/fastapi_tutorial.git`.
- The checkout corresponds to the `main` revision.
- `requirements.txt`, the virtual environment, and both inline-generated files exist.
- `pip check` reports no broken requirements.
- The `postgresql` instance is enabled, active, and accepts connections.
- The `fastapi` role and `fastapi_db` database exist, with `fastapi` as the database owner.
- The application user can connect to `fastapi_db` without exposing the credential.
- `.env` contains `PROJECT_NAME="FastAPI Tutorial"` and `API_VERSION=1.0.0`; its database URL identifies user `fastapi`, host `localhost`, and database `fastapi_db` after sanitization.
- The `fastapi-tutorial` instance is enabled and active.
- Its unit runs as `root`, uses `/opt/fastapi-tutorial`, invokes the virtual-environment Uvicorn binary with `app.main:app`, binds to `0.0.0.0:8000`, and has `Restart=always`.
- The unit passes `systemd-analyze verify`.
- TCP port `8000` is listening and the HTTP endpoint returns an application response.
- The service restarts successfully and returns to the active state without startup or database connection failures.