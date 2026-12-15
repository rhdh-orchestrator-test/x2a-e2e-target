---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys one FastAPI application from the `main` branch of `https://github.com/dibanez/fastapi_tutorial.git` into `/opt/fastapi-tutorial`. It installs Python, Git, PostgreSQL client/development packages, and PostgreSQL server packages on RHEL-family systems; creates a Python virtual environment; installs application dependencies; creates a PostgreSQL database and user; generates an environment file containing the database connection string; and manages a systemd service named `fastapi-tutorial` listening on port `8000`. The database credential must be migrated from its original hardcoded source into Ansible Vault or an approved external secret provider.

## Service Type and Instances

**Service Type**: Application Server with a PostgreSQL database dependency

**Configured Instances**:

- **fastapi-tutorial**: FastAPI application service
  - Application path: `/opt/fastapi-tutorial`
  - Repository: `https://github.com/dibanez/fastapi_tutorial.git`
  - Revision: `main`
  - Virtual environment: `/opt/fastapi-tutorial/venv`
  - systemd unit: `/etc/systemd/system/fastapi-tutorial.service`
  - Service user: `root`
  - Working directory: `/opt/fastapi-tutorial`
  - Startup command: `/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000`
  - Listen address: `0.0.0.0`
  - Listen port: `8000`
  - Restart policy: `always`
  - Startup dependency: `network.target` and `postgresql.service`

- **fastapi_db**: PostgreSQL database used by the FastAPI application
  - Database user: `fastapi`
  - Database host: `localhost`
  - Database connection scheme: PostgreSQL
  - Database URL destination: `/opt/fastapi-tutorial/.env`
  - PostgreSQL service: `postgresql`
  - PostgreSQL port: Platform default; not explicitly configured

There are no collection attributes or `.each` loops in the reachable execution flow. No additional instance expansion is required.

## File Structure

Only files used by the selected cookbook's reachable execution flow are listed below.

**Recipes:**

```text
cookbooks/fastapi-tutorial/recipes/default.rb
```

**Providers:**

```text
```

No custom resources are used, so no provider files are executed.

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

No static files are deployed through `cookbook_file` or `remote_file`.

**Data bags:**

```text
```

No data bag is referenced by the selected cookbook's reachable execution flow. The repository-level data bag catalog is not used by this cookbook.

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Evaluates the platform family and installs the applicable system packages.
   - On Fedora/RHEL-family systems, installs `python3`, `python3-pip`, `git`, `postgresql-server`, `postgresql-contrib`, and `libpq-devel`.
   - On non-Fedora/non-RHEL systems, including supported Debian/Ubuntu platforms, installs `python3`, `python3-pip`, `python3-venv`, `git`, `postgresql`, `postgresql-contrib`, and `libpq-dev`.
   - On RHEL-family systems, runs `postgresql-setup --initdb` only when `/var/lib/pgsql/data/PG_VERSION` does not exist.
   - Creates `/opt/fastapi-tutorial` as a recursive `root:root` directory with mode `0755`.
   - Synchronizes `https://github.com/dibanez/fastapi_tutorial.git` at revision `main` into `/opt/fastapi-tutorial`.
   - Creates `/opt/fastapi-tutorial/venv` with `python3 -m venv`, skipping creation when the directory already exists.
   - Installs `/opt/fastapi-tutorial/requirements.txt` into `/opt/fastapi-tutorial/venv`.
   - Enables and starts the `postgresql` service.
   - Creates PostgreSQL user `fastapi`, database `fastapi_db`, and the required database privileges. The migrated implementation should use `community.postgresql.postgresql_user`, `community.postgresql.postgresql_db`, and `community.postgresql.postgresql_privs` for idempotency.
   - Generates `/opt/fastapi-tutorial/.env` containing `PROJECT_NAME`, `API_VERSION`, and a `DATABASE_URL` constructed from the protected database credential and the `localhost` PostgreSQL endpoint.
   - The original Chef file uses owner `root`, group `root`, and mode `0644` for `.env`; the Ansible migration should preferably use mode `0600` because the file contains a credential, unless exact Chef permissions are explicitly required.
   - Generates `/etc/systemd/system/fastapi-tutorial.service` with:
     - `Type=simple`
     - `User=root`
     - `WorkingDirectory=/opt/fastapi-tutorial`
     - `Environment="PATH=/opt/fastapi-tutorial/venv/bin"`
     - `ExecStart=/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000`
     - `Restart=always`
     - `After=network.target postgresql.service`
     - `WantedBy=multi-user.target`
   - Runs `systemctl daemon-reload` when the systemd unit changes.
   - Enables and starts the `fastapi-tutorial` systemd service.

## Dependencies

**External cookbook dependencies**: None are declared in `metadata.rb`.

**System package dependencies**:

RHEL-family systems:

- `python3`
- `python3-pip`
- `git`
- `postgresql-server`
- `postgresql-contrib`
- `libpq-devel`

Non-RHEL systems:

- `python3`
- `python3-pip`
- `python3-venv`
- `git`
- `postgresql`
- `postgresql-contrib`
- `libpq-dev`

**Python application dependency installation**:

- Requirements file: `/opt/fastapi-tutorial/requirements.txt`
- Virtual environment: `/opt/fastapi-tutorial/venv`

**Service dependencies**:

- `postgresql`
- `fastapi-tutorial`

**External repository dependency**:

- Repository: `https://github.com/dibanez/fastapi_tutorial.git`
- Revision: `main`

**Ansible collection dependencies**:

- `community.postgresql` for PostgreSQL user, database, and privilege management

## Credentials

**Detection Summary**: One database credential was detected in one recipe file and is also embedded in the generated application environment file. The original cookbook hardcodes the credential. No data bags, Chef Vault lookups, CyberArk integrations, Conjur lookups, or environment-variable secret lookups are used by the reachable cookbook flow.

**Source**:
  - **Provider**: Hardcoded in the original Chef recipe; migrate to Ansible Vault or an approved external secret provider
  - **URL**: None detected
  - **Path**: None detected; the credential is embedded in the Chef recipe and generated `DATABASE_URL`

### PostgreSQL application password

- **Variable(s)**:
  - No named Chef attribute is used for the password.
  - Ansible should define a protected variable for the PostgreSQL application password.
- **Inputs**:
  - PostgreSQL user: `fastapi`
  - PostgreSQL database: `fastapi_db`
  - PostgreSQL host: `localhost`
  - Database URL scheme: `postgresql`
  - Authentication password: supplied to Ansible from Vault or an approved external secret provider
  - Original access expressions:
    - Password used by `execute[create_db_user]` when creating the PostgreSQL user
    - Password embedded in the `DATABASE_URL` written by the `.env` file resource
- **Source file(s)**:
  - `cookbooks/fastapi-tutorial/recipes/default.rb:49` — consumed by `execute[create_db_user]`
  - `cookbooks/fastapi-tutorial/recipes/default.rb:61` — consumed when generating `/opt/fastapi-tutorial/.env`
- **Current storage**: Hardcoded in the Chef recipe; the generated `.env` is also a local stored copy.
- **Usage context**:
  - PostgreSQL user authentication
  - FastAPI application database connectivity
- **Migration storage and origin**:
  - The credential must be supplied externally through Ansible Vault or an approved secret provider.
  - The PostgreSQL user task consumes the protected value.
  - The `.env` file is generated locally during execution from the protected value; it is not an additional operator-supplied credential.
  - Do not expose the value in command-line arguments, logs, rendered reports, or task output.
  - Protect the generated `.env` with restrictive permissions, preferably `0600`.

The unrelated `nginx_secrets/site` encrypted data item is not referenced by this cookbook's reachable execution flow and must not be included in the migration.

## Checks for the Migration

**Files to verify**:

- `/opt/fastapi-tutorial`
- `/opt/fastapi-tutorial/requirements.txt`
- `/opt/fastapi-tutorial/venv`
- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service`
- `/var/lib/pgsql/data/PG_VERSION` on RHEL-family systems

**Database objects to verify**:

- PostgreSQL user: `fastapi`
- PostgreSQL database: `fastapi_db`
- Database owner: `fastapi`
- Database privileges granted to `fastapi`

**Service endpoints to check**:

- FastAPI: `0.0.0.0:8000`
- PostgreSQL application host: `localhost`
- PostgreSQL port: platform default

**Unix sockets**:

- No socket path is explicitly configured.
- PostgreSQL local socket behavior remains platform-managed.

**Templates rendered**:

- None

**Inline configuration files generated**:

- `/opt/fastapi-tutorial/.env`: generated once by the Chef `file` resource
- `/etc/systemd/system/fastapi-tutorial.service`: generated once by the Chef `file` resource

## Pre-flight checks:

```bash
# PostgreSQL instance: fastapi_db
systemctl status postgresql
systemctl is-enabled postgresql
sudo -u postgres psql -d postgres -c "\du fastapi"
sudo -u postgres psql -d postgres -c "\l fastapi_db"
sudo -u postgres psql -d fastapi_db -c "SELECT current_database(), current_user;"
systemctl show postgresql --property=ActiveState,SubState

# FastAPI instance: fastapi-tutorial
systemctl status fastapi-tutorial
systemctl is-enabled fastapi-tutorial
systemd-analyze verify /etc/systemd/system/fastapi-tutorial.service
systemctl show fastapi-tutorial \
  --property=ActiveState,SubState,User,WorkingDirectory,ExecStart,Restart

# Application files and repository
test -d /opt/fastapi-tutorial
test -f /opt/fastapi-tutorial/requirements.txt
test -x /opt/fastapi-tutorial/venv/bin/python
test -x /opt/fastapi-tutorial/venv/bin/pip
test -x /opt/fastapi-tutorial/venv/bin/uvicorn
git -C /opt/fastapi-tutorial rev-parse --abbrev-ref HEAD
git -C /opt/fastapi-tutorial log -1 --oneline
/opt/fastapi-tutorial/venv/bin/pip check

# Environment file metadata and non-secret settings
stat -c '%U:%G %a %n' /opt/fastapi-tutorial/.env
grep '^PROJECT_NAME=' /opt/fastapi-tutorial/.env
grep '^API_VERSION=' /opt/fastapi-tutorial/.env
grep '^DATABASE_URL=' /opt/fastapi-tutorial/.env
# Do not print the full .env file or expose its database credential.

# Database connectivity without printing the credential
PGPASSWORD="$FASTAPI_DB_PASSWORD" psql \
  -h localhost \
  -U fastapi \
  -d fastapi_db \
  -c "SELECT 1;"

# FastAPI endpoint and listener
curl -I http://127.0.0.1:8000/
curl -sS http://127.0.0.1:8000/
ss -tlnp | grep ':8000'

# Service logs
journalctl -u postgresql --no-pager -n 100
journalctl -u fastapi-tutorial --no-pager -n 100
systemctl show fastapi-tutorial --property=ActiveState,SubState

# RHEL-family initialization marker
test -f /var/lib/pgsql/data/PG_VERSION
```

Expected results:

- `postgresql` is enabled and active.
- `fastapi-tutorial` is enabled and active.
- The `fastapi` user and `fastapi_db` database exist, with `fastapi` as database owner.
- The application checkout corresponds to the configured `main` revision.
- The virtual environment contains `python`, `pip`, and `uvicorn`; `pip check` reports no broken requirements.
- The `.env` file contains the expected non-secret settings and points to the `fastapi` user, `localhost`, and `fastapi_db` without exposing its credential.
- The systemd unit passes validation and uses `/opt/fastapi-tutorial/venv/bin/uvicorn`, `app.main:app`, `0.0.0.0`, and port `8000`.
- The FastAPI instance accepts connections on port `8000`.
- Both named service instances report active and running states.
- On RHEL-family systems, `/var/lib/pgsql/data/PG_VERSION` exists and PostgreSQL has no initialization errors.