---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys the FastAPI tutorial application from `https://github.com/dibanez/fastapi_tutorial.git` at revision `main` under `/opt/fastapi-tutorial`. It installs Python, Git, PostgreSQL, and required development packages; creates a Python virtual environment; installs application requirements; initializes and starts PostgreSQL; creates the `fastapi_db` database and `fastapi` application user; writes an environment file; and manages the `fastapi-tutorial` systemd service on port `8000`. The cookbook has one configured application instance, no custom resources, no Chef templates, no loops, and no referenced data bags.

## Service Type and Instances

**Service Type**: Application Server

PostgreSQL is a managed database dependency for the FastAPI application.

**Configured Instances**:

- **`fastapi-tutorial`**: FastAPI application served by Uvicorn
  - Location/Path: `/opt/fastapi-tutorial`
  - Repository: `https://github.com/dibanez/fastapi_tutorial.git`
  - Revision: `main`
  - Virtual environment: `/opt/fastapi-tutorial/venv`
  - Dependency file: `/opt/fastapi-tutorial/requirements.txt`
  - Systemd unit: `/etc/systemd/system/fastapi-tutorial.service`
  - Service user: `root`
  - Working directory: `/opt/fastapi-tutorial`
  - Startup command: `/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000`
  - Listen address: `0.0.0.0`
  - Port: `8000`
  - Restart policy: `always`
  - Dependency: `postgresql.service`

- **`postgresql`**: PostgreSQL database service
  - Service name managed by Chef: `postgresql`
  - Database: `fastapi_db`
  - Database owner: `fastapi`
  - Access: The `fastapi` user receives all privileges on `fastapi_db`
  - Authentication: A hardcoded password is used by the Chef cookbook; the secret value is omitted from this plan

No collection attributes or `.each` loops exist in the reachable execution flow. There are no repeated instances to expand.

## File Structure

Only files used by the selected cookbook's reachable execution flow are listed below.

**Recipes:**

```text
cookbooks/fastapi-tutorial/recipes/default.rb
```

**Providers:**

```text
```

No custom resources are used.

**Templates:**

```text
```

No `.erb` templates are rendered. Configuration files are created using inline Chef `file` resources.

**Attributes:**

```text
cookbooks/fastapi-tutorial/attributes/default.rb
```

**Files:**

```text
```

No static files are deployed using `cookbook_file` or `remote_file`.

**Data bags:**

No data bags are referenced by the cookbook's reachable execution flow. The repository catalog contains `nginx_secrets/site` and `nginx_sites/*`, but those entries are unrelated to `fastapi-tutorial` and must not be migrated as dependencies of this module.

## Module Explanation

The cookbook performs operations in this order:

1. **`default`** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Installs platform-specific system packages.
   - Initializes PostgreSQL where required.
   - Creates the application directory.
   - Synchronizes the FastAPI tutorial repository.
   - Creates the Python virtual environment.
   - Installs Python dependencies.
   - Enables and starts PostgreSQL.
   - Creates the PostgreSQL user, database, and privileges.
   - Writes the application environment file.
   - Installs the systemd unit.
   - Reloads systemd when the unit changes.
   - Enables and starts the FastAPI service.
   - Iterations: None; no `.each` loops are present.

   **Package installation on Fedora/RHEL-family systems**:
   - Conditional branch: `if platform_family?('fedora', 'rhel')`
   - Packages:
     - `python3`
     - `python3-pip`
     - `git`
     - `postgresql-server`
     - `postgresql-contrib`
     - `libpq-devel`
   - The platform-specific package branch is present in the recipe. Supported-platform metadata should be confirmed separately because it was not included in the supplied structured analysis.

   **PostgreSQL initialization on Fedora/RHEL-family systems**:
   - Resource: `execute[initialize_postgresql]`
   - Command: `postgresql-setup --initdb`
   - Guard: skipped when `/var/lib/pgsql/data/PG_VERSION` exists
   - The initialization task runs before PostgreSQL starts.

   **Package installation on non-Fedora/RHEL systems**:
   - Conditional branch: `else`
   - Packages:
     - `python3`
     - `python3-pip`
     - `python3-venv`
     - `git`
     - `postgresql`
     - `postgresql-contrib`
     - `libpq-dev`
   - Use the appropriate Debian-family package manager during migration. The package branch is present in the recipe; supported-platform metadata requires confirmation.

   **Application directory**:
   - Resource: `directory[node['fastapi_tutorial']['app_path']]`
   - Resolved path: `/opt/fastapi-tutorial`
   - Reported source-level properties requiring confirmation: owner `root`, group `root`, mode `0755`, recursive creation

   **Repository synchronization**:
   - Resource: `git[node['fastapi_tutorial']['app_path']]`
   - Destination: `/opt/fastapi-tutorial`
   - Repository: `https://github.com/dibanez/fastapi_tutorial.git`
   - Revision: `main`
   - Action: `sync`
   - The repository is required before virtual-environment and dependency installation tasks.

   **Python virtual environment**:
   - Resource: `execute[create_venv]`
   - Command: `python3 -m venv /opt/fastapi-tutorial/venv`
   - Guard: skipped when `/opt/fastapi-tutorial/venv` exists

   **Python dependency installation**:
   - Resource: `execute[install_dependencies]`
   - Working directory: `/opt/fastapi-tutorial`
   - Command: `/opt/fastapi-tutorial/venv/bin/pip install -r /opt/fastapi-tutorial/requirements.txt`
   - The Chef resource runs on every convergence because no `creates`, checksum, or notification guard is defined.
   - The migration should preserve installation from `/opt/fastapi-tutorial/requirements.txt`, preferably using a requirements-aware Ansible module.

   **PostgreSQL service**:
   - Resource: `service[postgresql]`
   - Actions: `enable`, `start`
   - The target platform may require a versioned PostgreSQL service name; map that name while preserving the `postgresql` service behavior.

   **PostgreSQL user, database, and privileges**:
   - Resource: `execute[create_db_user]`
   - Action: `run`
   - Runs PostgreSQL commands as the `postgres` operating-system user.
   - Creates PostgreSQL user `fastapi` using a hardcoded password whose value is omitted.
   - Creates database `fastapi_db` owned by `fastapi`.
   - Grants all privileges on `fastapi_db` to `fastapi`.
   - Each command ends with `|| true`, so existing-user and existing-database failures are ignored.
   - Replace the shell implementation with:
     - `community.postgresql.postgresql_user`
     - `community.postgresql.postgresql_db`
     - `community.postgresql.postgresql_privs`
   - Supply the password through `fastapi_db_password`, sourced from Ansible Vault, an AAP credential, or an approved secret provider.
   - Do not expose the password in task output.

   **Application environment file**:
   - Resource: `file[#{node['fastapi_tutorial']['app_path']}/.env]`
   - Resolved path: `/opt/fastapi-tutorial/.env`
   - Reported source-level properties requiring confirmation: owner `root`, group `root`, mode `0644`
   - Configuration keys:
     - `PROJECT_NAME="FastAPI Tutorial"`
     - `API_VERSION=1.0.0`
     - `DATABASE_URL` using the `fastapi` user, local PostgreSQL, and `fastapi_db`
   - Generate the database URL with `fastapi_db_password`; do not place the secret value in source, examples, logs, or command output.
   - The migration may use `ansible.builtin.template` or `ansible.builtin.copy`.
   - Consider mode `0600` if permitted by the deployment security policy because the file contains database credentials.

   **Systemd unit**:
   - Resource: `file[/etc/systemd/system/#{service_name}.service]`
   - Resolved service name: `fastapi-tutorial`
   - Resolved path: `/etc/systemd/system/fastapi-tutorial.service`
   - Reported source-level properties requiring confirmation: owner `root`, group `root`, mode `0644`
   - Reported unit properties requiring source confirmation:
     - Description: `FastAPI Tutorial Service`
     - Ordering: `After=network.target postgresql.service`
     - Type: `simple`
     - User: `root`
     - Working directory: `/opt/fastapi-tutorial`
     - Environment path: `/opt/fastapi-tutorial/venv/bin`
     - Executable: `/opt/fastapi-tutorial/venv/bin/uvicorn`
     - Application: `app.main:app`
     - Bind address: `0.0.0.0`
     - Port: `8000`
     - Restart policy: `always`
     - Install target: `multi-user.target`
   - The file resource immediately notifies `execute[systemd_reload]`.

   **Systemd reload**:
   - Resource: `execute[systemd_reload]`
   - Command: `systemctl daemon-reload`
   - Default action: `nothing`
   - Trigger: Immediate notification from the systemd unit file resource

   **FastAPI service**:
   - Resource: `service[fastapi-tutorial]`
   - Actions: `enable`, `start`
   - The service starts after the unit is installed and systemd has been reloaded.

## Dependencies

**External cookbook dependencies**: None declared in the supplied metadata.

**System package dependencies**:

- **Fedora/RHEL branch**:
  - `python3`
  - `python3-pip`
  - `git`
  - `postgresql-server`
  - `postgresql-contrib`
  - `libpq-devel`

- **Non-Fedora/RHEL branch**:
  - `python3`
  - `python3-pip`
  - `python3-venv`
  - `git`
  - `postgresql`
  - `postgresql-contrib`
  - `libpq-dev`

**Application dependency source**: `/opt/fastapi-tutorial/requirements.txt`

**Service dependencies**:

- `postgresql`
- `fastapi-tutorial`

**Service ordering**:

- `fastapi-tutorial.service` declares `After=network.target postgresql.service`.

## Credentials

**Detection Summary**: One database credential set is detected in one recipe file and one generated environment file. No data bags, Chef Vault items, CyberArk integrations, Conjur lookups, external secret-manager URLs, or environment-variable secret lookups were detected in the selected cookbook's reachable execution flow.

**Source**:

- **Provider**: Hardcoded in Chef source
- **URL**: None detected
- **Path**: None detected
- **Data bags**: None referenced by this cookbook
- **Migration source**: `fastapi_db_password` must be supplied by Ansible Vault, an AAP credential, or an approved secret provider

### PostgreSQL application credential

- **Variable(s)**:
  - Migration variable: `fastapi_db_password`
  - Chef attribute: none
  - PostgreSQL user: `fastapi`
  - Database: `fastapi_db`
  - Connection setting: `DATABASE_URL`
- **Inputs**:
  - `execute[create_db_user]` in `cookbooks/fastapi-tutorial/recipes/default.rb`
  - `file[#{node['fastapi_tutorial']['app_path']}/.env]` in `cookbooks/fastapi-tutorial/recipes/default.rb`
  - Original connection target: `localhost`
  - Original database user: `fastapi`
  - Original database name: `fastapi_db`
  - Original password: hardcoded literal, omitted
- **Source file(s)**:
  - `cookbooks/fastapi-tutorial/recipes/default.rb`: PostgreSQL user and database creation
  - `cookbooks/fastapi-tutorial/recipes/default.rb`: generated `DATABASE_URL` in `/opt/fastapi-tutorial/.env`
- **Current storage**: Hardcoded in the Chef recipe and duplicated in the generated `.env` file.
- **Secret origin**: Originally embedded in Chef source; after migration, supplied externally through `fastapi_db_password`.
- **Usage context**:
  - PostgreSQL authentication for the FastAPI application
  - Database ownership and privilege assignment
  - Runtime database connection through `/opt/fastapi-tutorial/.env`
- **Migration requirement**:
  - Define `fastapi_db_password` as an explicit Ansible secret variable.
  - Source it from Ansible Vault, an AAP credential, or an approved secret provider.
  - Pass the same variable to PostgreSQL user creation and `.env` generation.
  - Use `no_log: true` on tasks that consume or render the secret.
  - Do not reproduce the Chef password value.

No TLS certificate, private key, API key, token, SSH key, or other secret reference was detected.

## Checks for the Migration

**Files to verify**:

- `/opt/fastapi-tutorial`
- `/opt/fastapi-tutorial/requirements.txt`
- `/opt/fastapi-tutorial/venv`
- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service`
- `/var/lib/pgsql/data/PG_VERSION` on Fedora/RHEL systems
- PostgreSQL database storage location determined by the installed PostgreSQL package

**Service endpoints to check**:

- `fastapi-tutorial`: `0.0.0.0:8000`
- `postgresql`: local PostgreSQL connection on `localhost`
- PostgreSQL TCP port: not specified; use the installation default or local socket configuration
- PostgreSQL Unix socket: not explicitly specified; use the platform default

**Templates rendered**:

- Chef templates: none
- `/opt/fastapi-tutorial/.env`: rendered once by an inline Chef `file` resource
- `/etc/systemd/system/fastapi-tutorial.service`: rendered once by an inline Chef `file` resource
- Ansible migration template: a new systemd template may be created; it is not an existing Chef template

## Pre-flight checks:

```bash
# PostgreSQL instance: postgresql
systemctl status postgresql --no-pager
systemctl is-enabled postgresql
systemctl is-active postgresql

# PostgreSQL initialization marker on Fedora/RHEL
test -f /var/lib/pgsql/data/PG_VERSION

# PostgreSQL connectivity and database objects
sudo -u postgres psql -d postgres -c "SELECT version();"
sudo -u postgres psql -d postgres -c "SELECT usename FROM pg_user WHERE usename = 'fastapi';"
sudo -u postgres psql -d postgres -c "SELECT datname FROM pg_database WHERE datname = 'fastapi_db';"
sudo -u postgres psql -d fastapi_db -c "SELECT current_database();"
sudo -u postgres psql -d fastapi_db -c "SELECT current_user;"

# FastAPI instance: fastapi-tutorial
systemctl status fastapi-tutorial --no-pager
systemctl is-enabled fastapi-tutorial
systemctl is-active fastapi-tutorial

# Application files and virtual environment
ls -ld /opt/fastapi-tutorial
ls -l /opt/fastapi-tutorial/requirements.txt
ls -ld /opt/fastapi-tutorial/venv
test -x /opt/fastapi-tutorial/venv/bin/python
test -x /opt/fastapi-tutorial/venv/bin/pip
test -x /opt/fastapi-tutorial/venv/bin/uvicorn

# Repository revision
git -C /opt/fastapi-tutorial remote -v
git -C /opt/fastapi-tutorial rev-parse --abbrev-ref HEAD
git -C /opt/fastapi-tutorial rev-parse HEAD

# Environment file without displaying its secret value
stat -c '%U %G %a %n' /opt/fastapi-tutorial/.env
grep -q '^PROJECT_NAME=' /opt/fastapi-tutorial/.env
grep -q '^API_VERSION=' /opt/fastapi-tutorial/.env
grep -Eq '^DATABASE_URL=postgresql://fastapi:.*@localhost/fastapi_db$' /opt/fastapi-tutorial/.env

# Systemd unit
systemctl cat fastapi-tutorial
systemctl show fastapi-tutorial \
  --property=LoadState,ActiveState,SubState,User,WorkingDirectory,ExecMainStartTimestamp
systemd-analyze verify /etc/systemd/system/fastapi-tutorial.service

# FastAPI HTTP endpoint
curl -i http://127.0.0.1:8000/
curl -i http://127.0.0.1:8000/docs
curl -i http://127.0.0.1:8000/openapi.json

# FastAPI listening socket
ss -ltnp | grep ':8000'
lsof -iTCP:8000 -sTCP:LISTEN

# Logs and restart behavior
journalctl -u fastapi-tutorial --no-pager -n 100
journalctl -u postgresql --no-pager -n 100
systemctl show fastapi-tutorial --property=Restart,ExecMainStatus
```

Expected results:

- `postgresql` is enabled and active.
- PostgreSQL responds successfully.
- User `fastapi` and database `fastapi_db` exist.
- `fastapi-tutorial` is enabled and active.
- The application repository is present at revision `main`.
- The virtual environment contains Python, pip, and Uvicorn.
- The `.env` file contains `PROJECT_NAME`, `API_VERSION`, and `DATABASE_URL` without exposing the database password.
- The systemd unit loads without syntax errors.
- The service runs as `root` with working directory `/opt/fastapi-tutorial`.
- Uvicorn serves `app.main:app` on port `8000`.
- `/docs` and `/openapi.json` respond if the tutorial application uses FastAPI's default documentation routes.
- The FastAPI process listens on `0.0.0.0:8000` or an equivalent wildcard address.
- Logs contain no dependency-import, database-connection, permission, initialization, or startup errors.
- The FastAPI unit reports `Restart=always`.

Do not place the database password in shell history or print it while inspecting `/opt/fastapi-tutorial/.env`.