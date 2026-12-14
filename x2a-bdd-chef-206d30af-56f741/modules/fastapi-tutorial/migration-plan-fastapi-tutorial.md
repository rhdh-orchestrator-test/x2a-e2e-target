---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys a FastAPI application backed by PostgreSQL. It installs Python, Git, PostgreSQL, and PostgreSQL development packages; clones the FastAPI tutorial repository into `/opt/fastapi-tutorial` at revision `main`; creates a Python virtual environment; installs the repository requirements; creates the `fastapi` PostgreSQL role and `fastapi_db` database; writes an application `.env` file using a protected database password; and manages a systemd service resolved as `fastapi-tutorial` listening on port `8000`. The resolved service name and unit path are not independently verifiable from the supplied structured analysis and must be confirmed before migration.

## Service Type and Instances

**Service Type**: Application Server with PostgreSQL database dependency

**Configured Instances**:

- **`fastapi-tutorial`**: FastAPI application service; service name resolved from the plan but not independently verified by the supplied structured analysis
  - Location/Path: `/opt/fastapi-tutorial`
  - Port/Socket: `0.0.0.0:8000`
  - Repository: `https://github.com/dibanez/fastapi_tutorial.git`
  - Revision: `main`
  - Virtual environment: `/opt/fastapi-tutorial/venv`
  - Environment file: `/opt/fastapi-tutorial/.env`
  - Systemd unit: `/etc/systemd/system/fastapi-tutorial.service` — resolved path requires confirmation
  - Application command: `/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000`
  - Service user: `root` — verify against the underlying recipe
  - Working directory: `/opt/fastapi-tutorial` — verify against the underlying recipe
  - Restart policy: `always` — verify against the underlying recipe
  - Startup dependency: `network.target` and `postgresql.service` — verify against the underlying recipe

- **`postgresql`**: PostgreSQL database service supporting the FastAPI application
  - Location/Path: PostgreSQL installation and data directory are platform-dependent
  - Port/Socket: No explicit port is configured; the PostgreSQL default is used by the configured connection URL
  - Database role: `fastapi`
  - Database name: `fastapi_db`
  - Database owner: `fastapi`
  - Privilege: `fastapi` receives all privileges on `fastapi_db`
  - Connection host: `localhost`
  - Connection protocol: PostgreSQL TCP/local client connection as represented by the configured URL

There are no collection attributes or `.each` iterations in the reachable execution flow. No instance list requires loop expansion.

## File Structure

Only files used by the selected cookbook's reachable execution flow are listed below.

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

No static files from `files/` are deployed.

The data-bag files shown in the repository catalog are not referenced by this cookbook's reachable execution flow and must not be migrated as dependencies of `fastapi-tutorial`.

## Module Explanation

The cookbook performs operations in this order:

1. **`default`** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - On Fedora/RHEL-family systems, installs `python3`, `python3-pip`, `git`, `postgresql-server`, `postgresql-contrib`, and `libpq-devel`.
   - On non-Fedora/RHEL systems, installs `python3`, `python3-pip`, `python3-venv`, `git`, `postgresql`, `postgresql-contrib`, and `libpq-dev`.
   - On Fedora/RHEL-family systems, executes `postgresql-setup --initdb` when `/var/lib/pgsql/data/PG_VERSION` does not exist. The initialization guard should be confirmed against the underlying recipe.
   - Creates `/opt/fastapi-tutorial`. Owner, group, mode `0755`, and recursive creation are specified by the plan but should be confirmed against the underlying recipe.
   - Synchronizes `https://github.com/dibanez/fastapi_tutorial.git` into `/opt/fastapi-tutorial` at revision `main`.
   - Creates the Python virtual environment with `python3 -m venv /opt/fastapi-tutorial/venv`, guarded by `/opt/fastapi-tutorial/venv`.
   - Installs dependencies using `/opt/fastapi-tutorial/venv/bin/pip install -r /opt/fastapi-tutorial/requirements.txt` with `/opt/fastapi-tutorial` as the working directory. The working directory and resource properties should be confirmed against the underlying recipe.
   - Enables and starts the `postgresql` service.
   - Executes PostgreSQL commands as the `postgres` operating-system user to create the `fastapi` role, create the `fastapi_db` database owned by `fastapi`, and grant all privileges on `fastapi_db` to `fastapi`. The original commands suppress already-existing-object errors with `|| true`.
   - Writes `/opt/fastapi-tutorial/.env` with the non-secret settings `PROJECT_NAME="FastAPI Tutorial"` and `API_VERSION=1.0.0`, plus a protected `DATABASE_URL` containing the PostgreSQL credential. Ownership, group, and mode `0644` are specified by the plan but should be confirmed against the underlying recipe.
   - Writes the resolved systemd unit `/etc/systemd/system/fastapi-tutorial.service`. The service name and unit path require confirmation because the supplied structured analysis exposes `service[service_name]` and `/etc/systemd/system/#{service_name}.service` but does not define `service_name`.
   - The systemd command references the Python module `app.main:app`; the cookbook does not establish that a file named `/opt/fastapi-tutorial/app.main` exists.
   - Defines `execute[systemd_reload]` with `systemctl daemon-reload`, action `nothing`, and an immediate notification from the unit-file resource when that file changes.
   - Enables and starts the resolved `fastapi-tutorial` service. Confirm the service name before implementation.

No recipe iterations or custom resources are present.

## Dependencies

**External cookbook dependencies**: None are listed in `metadata.rb`.

**System package dependencies**:

- Fedora/RHEL-family:
  - `python3`
  - `python3-pip`
  - `git`
  - `postgresql-server`
  - `postgresql-contrib`
  - `libpq-devel`
- Non-Fedora/RHEL:
  - `python3`
  - `python3-pip`
  - `python3-venv`
  - `git`
  - `postgresql`
  - `postgresql-contrib`
  - `libpq-dev`

**Service dependencies**:

- `postgresql`
- Resolved FastAPI service name: `fastapi-tutorial`, pending confirmation from the underlying recipe

The planned FastAPI unit declares `After=network.target postgresql.service`; confirm this property against the underlying recipe.

## Credentials

**Detection Summary**: 1 hardcoded database credential detected in 1 recipe file and reused in the generated application environment configuration.

**Source**:

- **Provider**: Hardcoded in the Chef recipe
- **URL**: No external secret-management URL detected
- **Path**: No Vault, CyberArk, AWS Secrets Manager, Chef Vault, or encrypted data-bag path referenced
- **Referenced data bags**: None

The repository-level data-bag catalog contains `nginx_secrets/site` and several `nginx_sites` items, but none are referenced by the reachable `fastapi-tutorial` execution flow.

### PostgreSQL database password

- **Variable(s)**:
  - No named Chef attribute or local variable is used.
  - The value is embedded directly in the SQL command that creates the `fastapi` role.
  - The same value is embedded in the generated `DATABASE_URL`.
  - Target migration variable: `fastapi_db_password`
- **Inputs**:
  - Database role: `fastapi`
  - Database name: `fastapi_db`
  - Database host: `localhost`
  - Original SQL access expression: `CREATE USER fastapi WITH PASSWORD '<hardcoded recipe value>'`
  - Original environment access expression: `DATABASE_URL=postgresql://fastapi:<same credential>@localhost/fastapi_db`
  - PostgreSQL client: `psql` executed as the `postgres` operating-system user
- **Source file(s)**:
  - `cookbooks/fastapi-tutorial/recipes/default.rb`: PostgreSQL role and database creation
  - `cookbooks/fastapi-tutorial/recipes/default.rb`: generated `.env` content and application database connection
- **Current storage**: Hardcoded plaintext in the Chef recipe and generated `.env` file
- **Usage context**:
  - PostgreSQL role authentication
  - FastAPI application database connection
- **Secret origin**:
  - Original source: supplied as a hardcoded value in the Chef recipe
  - Migration target: retrieved from Ansible Vault or an AAP credential at execution time
  - Generated `.env`: written locally during execution using the retrieved value; it is not an operator-supplied generated artifact
- **Migration handling**:
  - Store the value as `fastapi_db_password` in Ansible Vault or the configured AAP credential mechanism.
  - Use the vaulted value with `community.postgresql.postgresql_user`.
  - Render the vaulted value into `/opt/fastapi-tutorial/.env`.
  - Consider reducing `.env` permissions from `0644` if application requirements permit; retain `0644` only when exact semantic parity is required and document the exposure.

No TLS certificate, private key, API key, environment-variable secret lookup, Chef Vault lookup, encrypted data-bag lookup, Conjur lookup, or external database connection string was detected.

## Checks for the Migration

**Files to verify**:

- `/opt/fastapi-tutorial`
- `/opt/fastapi-tutorial/requirements.txt`
- `/opt/fastapi-tutorial/venv`
- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service`

The systemd unit path must be confirmed because the supplied structured analysis does not independently define `service_name`.

**Database objects to verify**:

- PostgreSQL role: `fastapi`
- PostgreSQL database: `fastapi_db`
- Database owner: `fastapi`
- Privileges granted to `fastapi` on `fastapi_db`

**Log locations**:

- No application log file is configured.
- No PostgreSQL log file is configured by the cookbook.
- The systemd journal is the configured service-log source.

**Service endpoints to check**:

- FastAPI application: `0.0.0.0:8000`
- PostgreSQL: default port because no explicit port is configured
- Unix sockets: none are explicitly configured

**Templates rendered**:

- No ERB templates are rendered.
- `/opt/fastapi-tutorial/.env` is written by one inline `file` resource.
- `/etc/systemd/system/fastapi-tutorial.service` is written by one inline `file` resource.
- Render/write count: one Chef write resource for each file, subject to normal Chef convergence behavior.

## Pre-flight checks

### FastAPI application instance: `fastapi-tutorial`

```bash
# Confirm the application directory
stat -c '%A %U:%G %n' /opt/fastapi-tutorial

# Confirm the repository checkout
git -C /opt/fastapi-tutorial rev-parse --is-inside-work-tree
git -C /opt/fastapi-tutorial rev-parse --abbrev-ref HEAD

# Confirm the requirements file and virtual-environment pip
test -f /opt/fastapi-tutorial/requirements.txt
test -x /opt/fastapi-tutorial/venv/bin/pip

# Confirm the virtual environment
/opt/fastapi-tutorial/venv/bin/python --version

# Confirm non-secret environment configuration
grep -E '^(PROJECT_NAME|API_VERSION)=' /opt/fastapi-tutorial/.env

# Inspect the database URL structure without printing its credential
sed -E 's#(postgresql://[^:]+:)[^@]+(@.*)#\1<redacted>\2#' \
  /opt/fastapi-tutorial/.env

# Validate the resolved systemd unit path
test -f /etc/systemd/system/fastapi-tutorial.service
systemd-analyze verify /etc/systemd/system/fastapi-tutorial.service

# Confirm the service is enabled and running
systemctl is-enabled fastapi-tutorial
systemctl status fastapi-tutorial --no-pager

# Confirm the configured command and port
systemctl show fastapi-tutorial \
  --property=ExecStart,User,WorkingDirectory,Environment,Restart

# Confirm the FastAPI process
ps aux | grep '[u]vicorn app.main:app'

# Confirm port 8000 is listening
ss -tlnp | grep ':8000'

# Confirm the application responds
curl -i http://127.0.0.1:8000/
```

The service name and unit path must be confirmed against the underlying recipe before running service-specific checks. The cookbook does not define a health endpoint; `/` is the only generic HTTP check derivable without inventing an application route.

### PostgreSQL instance: `postgresql`

```bash
# PostgreSQL service status
systemctl status postgresql --no-pager

# Confirm PostgreSQL is enabled
systemctl is-enabled postgresql

# Confirm the fastapi role exists
sudo -u postgres psql -tAc \
  "SELECT rolname FROM pg_roles WHERE rolname = 'fastapi';"

# Confirm the fastapi_db database and owner
sudo -u postgres psql -tAc \
  "SELECT datname, pg_get_userbyid(datdba) FROM pg_database WHERE datname = 'fastapi_db';"

# Confirm database privileges without exposing credentials
sudo -u postgres psql -tAc \
  "SELECT datname, datacl FROM pg_database WHERE datname = 'fastapi_db';"

# Retrieve the database password from Ansible Vault or the AAP credential
# without placing the value in shell history or documentation.
PGPASSWORD="$FASTAPI_DB_PASSWORD_FROM_SECRET_STORE" \
psql -h localhost -U fastapi -d fastapi_db \
  -c "SELECT current_database(), current_user;"
```

### Service and deployment checks

```bash
# Reload systemd after validating or changing the unit
systemctl daemon-reload

# FastAPI service logs
journalctl -u fastapi-tutorial --no-pager -n 100

# PostgreSQL service logs
journalctl -u postgresql --no-pager -n 100

# Check recent service failures
systemctl show fastapi-tutorial \
  --property=ActiveState,SubState,Result,ExecMainStatus

systemctl show postgresql \
  --property=ActiveState,SubState,Result,ExecMainStatus
```

### Deployment ordering validation

Verify that the Ansible implementation performs these operations in this order:

1. Install the platform-specific package list.
2. Initialize PostgreSQL on Fedora/RHEL-family systems when `/var/lib/pgsql/data/PG_VERSION` is absent.
3. Create `/opt/fastapi-tutorial`.
4. Synchronize the `main` revision of the Git repository.
5. Create `/opt/fastapi-tutorial/venv`.
6. Install `/opt/fastapi-tutorial/requirements.txt` using the virtual-environment pip.
7. Enable and start `postgresql`.
8. Create the `fastapi` role and `fastapi_db` database.
9. Write `/opt/fastapi-tutorial/.env` using the secret-store value.
10. Write the resolved FastAPI systemd unit.
11. Reload systemd when the unit changes.
12. Enable and start the resolved `fastapi-tutorial` service.