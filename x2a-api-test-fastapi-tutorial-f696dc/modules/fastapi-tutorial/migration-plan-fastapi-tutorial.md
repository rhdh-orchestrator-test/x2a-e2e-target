---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys the FastAPI application from `https://github.com/dibanez/fastapi_tutorial.git` at revision `main` under `/opt/fastapi-tutorial`. It installs Python, Git, PostgreSQL, and application dependencies; creates a Python virtual environment; provisions PostgreSQL database `fastapi_db` and user `fastapi`; writes an environment file containing the database connection URL; and manages the `fastapi-tutorial` systemd service on port `8000`. The source plan identifies a hardcoded password of `fastapi_password`; the migration must replace it with an Ansible Vault or approved secret-provider variable.

## Service Type and Instances

**Service Type**: Application Server backed by PostgreSQL

**Configured Instances**:

- **fastapi-tutorial**: FastAPI application server
  - Application path: `/opt/fastapi-tutorial`
  - Repository: `https://github.com/dibanez/fastapi_tutorial.git`
  - Revision: `main`
  - Virtual environment: `/opt/fastapi-tutorial/venv`
  - Service name: `fastapi-tutorial`
  - Run command: `/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000`
  - Listen address: `0.0.0.0`
  - Port: `8000`
  - Service user: `root`
  - Working directory: `/opt/fastapi-tutorial`
  - Restart policy: `Restart=always`
  - Systemd dependency: `postgresql.service`

- **fastapi_db**: PostgreSQL application database
  - Owner: `fastapi`
  - Database user: `fastapi`
  - Connection host: `localhost`
  - Connection port: `5432`
  - Connection URL: `postgresql://fastapi:<fastapi_db_password>@localhost/fastapi_db`
  - Source-plan password value: `fastapi_password`; migrate this value to a protected secret variable

No collection attributes or `.each` iterations are present in the reachable recipe flow.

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

No ERB templates are rendered. Configuration is written by inline Chef `file` resources.

**Attributes:**
```text
cookbooks/fastapi-tutorial/attributes/default.rb
```

**Files:**
```text
```

No static files are deployed by `cookbook_file` or `remote_file`.

The repository data bags under `data_bags/nginx_secrets` and `data_bags/nginx_sites` are not referenced by the reachable execution flow and must not be included in the Ansible migration.

## Attributes

**Source file:**
```text
cookbooks/fastapi-tutorial/attributes/default.rb
```

| Chef attribute | Value | Ansible equivalent |
|---|---|---|
| `node['fastapi_tutorial']['app_path']` | `/opt/fastapi-tutorial` | `fastapi_app_path` |
| `node['fastapi_tutorial']['repository']` | `https://github.com/dibanez/fastapi_tutorial.git` | `fastapi_repository` |
| `node['fastapi_tutorial']['revision']` | `main` | `fastapi_revision` |
| `node['fastapi_tutorial']['service_port']` | `8000` | `fastapi_service_port` |

Recommended Ansible defaults:

```yaml
fastapi_app_path: /opt/fastapi-tutorial
fastapi_repository: https://github.com/dibanez/fastapi_tutorial.git
fastapi_revision: main
fastapi_service_port: 8000
fastapi_service_name: fastapi-tutorial
fastapi_db_name: fastapi_db
fastapi_db_user: fastapi
```

The database password must not be placed in role defaults. Store it in Ansible Vault or another approved secret backend, such as `fastapi_db_password`.

The supplied analysis does not include `metadata.rb`; therefore, no specific Ubuntu support claim is made here. The non-RHEL/Fedora package branch remains the expected branch for Debian-family systems.

## Module Explanation

The cookbook performs operations in this order:

1. **`default`** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Installs platform-specific operating-system packages.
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
   - On Fedora/RHEL systems, runs `postgresql-setup --initdb` with `/var/lib/pgsql/data/PG_VERSION` as the idempotence guard.
   - Creates `/opt/fastapi-tutorial` with owner `root`, group `root`, and mode `0755`.
   - Synchronizes `https://github.com/dibanez/fastapi_tutorial.git` at revision `main` into `/opt/fastapi-tutorial`.
   - Creates `/opt/fastapi-tutorial/venv` using `python3 -m venv`.
   - Installs `/opt/fastapi-tutorial/requirements.txt` into the virtual environment.
   - Enables and starts PostgreSQL.
   - Creates PostgreSQL user `fastapi`, database `fastapi_db`, and database privileges for `fastapi`.
   - Writes `/opt/fastapi-tutorial/.env`.
   - Writes `/etc/systemd/system/fastapi-tutorial.service`.
   - Reloads systemd when the unit file changes.
   - Enables and starts the `fastapi-tutorial` service.
   - No `.each` loops or collection iterations require expansion.

   **Resources and commands:**
   - `package` resources for the platform-specific package lists
   - `execute[initialize_postgresql]`
   - `directory[/opt/fastapi-tutorial]`
   - `git[/opt/fastapi-tutorial]`
   - `execute[create_venv]`
   - `execute[install_dependencies]`
   - `service[postgresql]`
   - `execute[create_db_user]`
   - `file[/opt/fastapi-tutorial/.env]`
   - `file[/etc/systemd/system/fastapi-tutorial.service]`
   - `execute[systemd_reload]`
   - `service[fastapi-tutorial]`

   **PostgreSQL source commands identified by the migration plan:**
   ```bash
   sudo -u postgres psql -c "CREATE USER fastapi WITH PASSWORD 'fastapi_password';" || true
   sudo -u postgres psql -c "CREATE DATABASE fastapi_db OWNER fastapi;" || true
   sudo -u postgres psql -c "GRANT ALL PRIVILEGES ON DATABASE fastapi_db TO fastapi;" || true
   ```

   Replace these shell commands with `community.postgresql` modules:
   - `community.postgresql.postgresql_user` for user `fastapi`
   - `community.postgresql.postgresql_db` for database `fastapi_db`
   - `community.postgresql.postgresql_privs` for database privileges

   **Environment file content identified by the migration plan:**
   ```dotenv
   PROJECT_NAME="FastAPI Tutorial"
   API_VERSION=1.0.0
   DATABASE_URL=postgresql://fastapi:<fastapi_db_password>@localhost/fastapi_db
   ```

   The source resource uses owner `root`, group `root`, and mode `0644`. The migration should preferably use mode `0600` because the file contains credentials; this is an intentional security-hardening deviation from the source behavior.

   **Systemd unit content:**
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

   The systemd unit uses owner `root`, group `root`, and mode `0644`. A unit-file change requires a systemd daemon reload and should restart the service so the updated configuration is active.

## Dependencies

**External cookbook dependencies**: None declared in the supplied plan.

**System package dependencies**:

**Fedora/RHEL:**
```text
python3
python3-pip
git
postgresql-server
postgresql-contrib
libpq-devel
```

**Non-Fedora/RHEL:**
```text
python3
python3-pip
python3-venv
git
postgresql
postgresql-contrib
libpq-dev
```

**Ansible collection dependencies:**
```text
community.postgresql
```

**Service dependencies:**
```text
postgresql
fastapi-tutorial
```

The FastAPI service declares:

```text
After=network.target postgresql.service
```

## Credentials

**Detection Summary**: 1 hardcoded database credential is identified in `cookbooks/fastapi-tutorial/recipes/default.rb`; the same credential is embedded in the generated `DATABASE_URL`.

**Source**:

- **Provider**: Hardcoded in the Chef recipe
- **URL**: None
- **Path**: None; the credential is embedded directly in commands and configuration content

### PostgreSQL database password

- **Variable(s)**:
  - Source-plan literal: `fastapi_password`
  - Migration variable: `fastapi_db_password`
  - Generated URL: `DATABASE_URL=postgresql://fastapi:<fastapi_db_password>@localhost/fastapi_db`
- **Source file(s)**:
  - `cookbooks/fastapi-tutorial/recipes/default.rb`
- **Current storage**: Hardcoded in the Chef recipe
- **Usage context**:
  - PostgreSQL user creation for `fastapi`
  - Application connection string in `/opt/fastapi-tutorial/.env`
- **Migration requirement**:
  - Store the value in Ansible Vault or an approved secret provider.
  - Do not expose it in task output or shared logs.
  - Prefer mode `0600` for `/opt/fastapi-tutorial/.env` instead of the source mode `0644`.

No Chef data bag, Chef Vault, CyberArk, Conjur, environment-variable secret lookup, TLS certificate, private key, API token, or external secret-manager reference is used by this cookbook.

## Checks for the Migration

**Files to verify**:

- `/opt/fastapi-tutorial/.env`
- `/opt/fastapi-tutorial/requirements.txt`
- `/opt/fastapi-tutorial/venv`
- `/etc/systemd/system/fastapi-tutorial.service`
- RHEL/Fedora PostgreSQL data directory: `/var/lib/pgsql/data`
- Distribution-managed PostgreSQL data directory on Debian-family systems, commonly `/var/lib/postgresql/...`

**Service endpoints to check**:

- `fastapi-tutorial`: `0.0.0.0:8000`
- PostgreSQL local TCP endpoint: `localhost:5432`
- PostgreSQL Unix socket: commonly `/var/run/postgresql/.s.PGSQL.5432`

**Templates rendered**: None.

**Inline configuration files written**:

- `/opt/fastapi-tutorial/.env` — rendered once by the Chef `file` resource
- `/etc/systemd/system/fastapi-tutorial.service` — rendered once by the Chef `file` resource

## Pre-flight checks

### FastAPI instance: `fastapi-tutorial`

```bash
python3 --version
git --version
test -d /opt/fastapi-tutorial
test -f /opt/fastapi-tutorial/requirements.txt
test -x /opt/fastapi-tutorial/venv/bin/python
test -x /opt/fastapi-tutorial/venv/bin/uvicorn
/opt/fastapi-tutorial/venv/bin/python --version
```

Validate the environment file without printing its password:

```bash
test -f /opt/fastapi-tutorial/.env
grep '^PROJECT_NAME=' /opt/fastapi-tutorial/.env
grep '^API_VERSION=' /opt/fastapi-tutorial/.env
grep '^DATABASE_URL=' /opt/fastapi-tutorial/.env
stat -c '%U:%G %a %n' /opt/fastapi-tutorial/.env
```

Expected migrated permissions:

```text
root:root 600 /opt/fastapi-tutorial/.env
```

Validate the systemd unit:

```bash
systemctl cat fastapi-tutorial
systemd-analyze verify /etc/systemd/system/fastapi-tutorial.service
systemctl is-enabled fastapi-tutorial
systemctl is-active fastapi-tutorial
grep '^After=' /etc/systemd/system/fastapi-tutorial.service
grep '^WorkingDirectory=' /etc/systemd/system/fastapi-tutorial.service
grep '^ExecStart=' /etc/systemd/system/fastapi-tutorial.service
grep '^Restart=' /etc/systemd/system/fastapi-tutorial.service
```

Expected values:

```text
After=network.target postgresql.service
WorkingDirectory=/opt/fastapi-tutorial
ExecStart=/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000
Restart=always
```

Validate the application endpoint and listener:

```bash
curl -I http://127.0.0.1:8000/
curl -sS http://127.0.0.1:8000/ | head
ss -ltnp | grep ':8000'
lsof -iTCP:8000 -sTCP:LISTEN
```

If the deployed application exposes a health endpoint:

```bash
curl -i http://127.0.0.1:8000/health
```

Check the application logs:

```bash
journalctl -u fastapi-tutorial --no-pager -n 100
journalctl -u fastapi-tutorial -f
```

### PostgreSQL instance: `postgresql`

```bash
systemctl status postgresql
systemctl is-enabled postgresql
systemctl is-active postgresql
```

On Fedora/RHEL, verify initialization:

```bash
test -f /var/lib/pgsql/data/PG_VERSION
```

Verify the database and owner:

```bash
sudo -u postgres psql -d postgres -c \
  "SELECT datname, pg_get_userbyid(datdba) AS owner FROM pg_database WHERE datname='fastapi_db';"
```

Verify the role:

```bash
sudo -u postgres psql -d postgres -c \
  "SELECT rolname FROM pg_roles WHERE rolname='fastapi';"
```

Verify database connectivity and privileges:

```bash
sudo -u postgres psql -d fastapi_db -c "SELECT current_database();"
sudo -u postgres psql -d fastapi_db -c \
  "SELECT has_database_privilege('fastapi', 'fastapi_db', 'CONNECT');"
```

The expected privilege result is `t`.

Verify the PostgreSQL endpoint:

```bash
ss -ltnp | grep ':5432'
test -S /var/run/postgresql/.s.PGSQL.5432 || true
journalctl -u postgresql --no-pager -n 100
```

PostgreSQL may use a Unix socket or a local TCP listener depending on the distribution configuration.