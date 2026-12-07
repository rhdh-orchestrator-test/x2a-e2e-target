---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys one FastAPI application from `https://github.com/dibanez/fastapi_tutorial.git` at revision `main` into `/opt/fastapi-tutorial`. It installs Python, Git, PostgreSQL, and PostgreSQL development packages, creates a Python virtual environment, installs dependencies from `requirements.txt`, creates the PostgreSQL database `fastapi_db` and user `fastapi`, generates an environment file using a protected database-password variable, and manages a systemd service named `fastapi-tutorial` listening on port `8000`.

## Service Type and Instances

**Service Type**: Application Server with a PostgreSQL database dependency

**Configured Instances**:

- **fastapi-tutorial**: FastAPI application server
  - Application path: `/opt/fastapi-tutorial`
  - Repository: `https://github.com/dibanez/fastapi_tutorial.git`
  - Revision: `main`
  - Virtual environment: `/opt/fastapi-tutorial/venv`
  - Systemd unit: `/etc/systemd/system/fastapi-tutorial.service`
  - Start command: `/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000`
  - Listen address: `0.0.0.0`
  - Listen port: `8000`
  - Runs as: `root`
  - Working directory: `/opt/fastapi-tutorial`
  - Restart policy: `always`

- **postgresql**: PostgreSQL database service
  - Database: `fastapi_db`
  - Database owner: `fastapi`
  - PostgreSQL user: `fastapi`
  - Service name: `postgresql`
  - Connection host: `localhost`
  - Connection port: PostgreSQL default port; no explicit port is configured

## File Structure

Only files used by the selected cookbook's reachable execution flow are listed below.

**Recipes:**
```text
cookbooks/fastapi-tutorial/recipes/default.rb
```

**Providers:**
```text
```

No custom Chef resources are used.

**Templates:**
```text
```

No ERB templates are rendered. Configuration is written using inline `file` resources.

**Attributes:**
```text
cookbooks/fastapi-tutorial/attributes/default.rb
```

**Files:**
```text
```

No static files are deployed with `cookbook_file` or `remote_file`.

**Data bags:**

No data bags are referenced by `cookbooks/fastapi-tutorial/recipes/default.rb`. Repository-level data bag catalog entries for `nginx_secrets` and `nginx_sites` are unrelated and are not migration dependencies.

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Selects platform-specific package lists.
   - On Fedora/RHEL, installs `python3`, `python3-pip`, `git`, `postgresql-server`, `postgresql-contrib`, and `libpq-devel`.
   - On non-Fedora/RHEL platforms, installs `python3`, `python3-pip`, `python3-venv`, `git`, `postgresql`, `postgresql-contrib`, and `libpq-dev`.
   - On Fedora/RHEL, runs `postgresql-setup --initdb` only when `/var/lib/pgsql/data/PG_VERSION` does not exist.
   - Creates `/opt/fastapi-tutorial` with owner `root`, group `root`, and mode `0755`.
   - Synchronizes `https://github.com/dibanez/fastapi_tutorial.git` at revision `main` into `/opt/fastapi-tutorial`.
   - Creates `/opt/fastapi-tutorial/venv` with `python3 -m venv` when the directory does not exist.
   - Installs dependencies from `/opt/fastapi-tutorial/requirements.txt` using `/opt/fastapi-tutorial/venv/bin/pip`.
   - Enables and starts the `postgresql` service.
   - Creates PostgreSQL role `fastapi`, database `fastapi_db`, and grants all privileges on `fastapi_db` to `fastapi`.
   - Runs PostgreSQL administration commands as the operating-system user `postgres` through `sudo -u postgres`.
   - Uses a protected variable, `fastapi_db_password`, for the PostgreSQL role password and the application connection string. The original recipe contains a hardcoded password that must not be carried into the migration.
   - Writes `/opt/fastapi-tutorial/.env` with owner `root`, group `root`, and mode `0644`. The file contains `PROJECT_NAME`, `API_VERSION`, and a `DATABASE_URL` built from the protected password variable.
   - Writes `/etc/systemd/system/fastapi-tutorial.service` with owner `root`, group `root`, and mode `0644`.
   - Configures the unit with `After=network.target postgresql.service`, `User=root`, working directory `/opt/fastapi-tutorial`, the virtual-environment `PATH`, the Uvicorn start command, and `Restart=always`.
   - Reloads systemd after the unit changes.
   - Enables and starts the `fastapi-tutorial` service.
   - No `.each` loops or collection iterations are present.

## Dependencies

**External cookbook dependencies**: None are declared in the supplied `metadata.rb`.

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

**Application dependency installation**:

- Requirements file: `/opt/fastapi-tutorial/requirements.txt`
- Virtual-environment pip: `/opt/fastapi-tutorial/venv/bin/pip`

## Credentials

**Detection Summary**: One database credential was detected across one source file. It is consumed during PostgreSQL role creation and embedded in the generated application connection string.

**Source**:
  - **Provider**: Hardcoded in the original Chef recipe; migration target is Ansible Vault or an AAP credential
  - **URL**: None
  - **Path**: None
  - **Data bags**: None
  - **Vault integration in source cookbook**: None detected
  - **Environment-variable secret lookup in source cookbook**: None detected

### PostgreSQL password for the `fastapi` database user

- **Variable(s)**:
  - Original Chef recipe: no variable; password is embedded as a literal.
  - Migration variable: `fastapi_db_password`
- **Inputs**:
  - PostgreSQL operating-system administration account: `postgres`, accessed with `sudo -u postgres`
  - PostgreSQL user: `fastapi`
  - Database name: `fastapi_db`
  - Database host: `localhost`
  - Database port: PostgreSQL default port, not explicitly configured
  - Original SQL password expression: `CREATE USER fastapi WITH PASSWORD '<hardcoded literal>'`
  - Generated connection-string expression: `postgresql://fastapi:${fastapi_db_password}@localhost/fastapi_db`
- **Source file(s)**:
  - `cookbooks/fastapi-tutorial/recipes/default.rb`: PostgreSQL role creation and `.env` generation
  - `/opt/fastapi-tutorial/.env`: generated consumption location
- **Current storage**: Hardcoded in the Chef recipe and written to a mode `0644` environment file.
- **Migration storage**: Ansible Vault or an AAP credential, exposed to tasks as `fastapi_db_password`.
- **Usage context**:
  - Creating or updating PostgreSQL role `fastapi`
  - Generating `/opt/fastapi-tutorial/.env`
  - Application database connection through `DATABASE_URL`
- **Secret origin**: Supplied or retrieved externally through Ansible Vault or an AAP credential. The `.env` file is generated locally during execution from that protected input; it is not an operator-supplied generated secret.

Do not place the password in role defaults, task files, source control, command output, or unprotected examples. Prefer mode `0600` for `/opt/fastapi-tutorial/.env` unless exact `0644` compatibility is explicitly required.

## Checks for the Migration

**Files to verify**:

- `cookbooks/fastapi-tutorial/recipes/default.rb`
- `cookbooks/fastapi-tutorial/attributes/default.rb`
- `/opt/fastapi-tutorial`
- `/opt/fastapi-tutorial/requirements.txt`
- `/opt/fastapi-tutorial/venv`
- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service`

**PostgreSQL objects to verify**:

- Service `postgresql`
- Role `fastapi`
- Database `fastapi_db`
- Owner of `fastapi_db`: `fastapi`
- All privileges on `fastapi_db` granted to `fastapi`

**Service endpoints to check**:

- `fastapi-tutorial`: TCP port `8000` on `0.0.0.0`
- `postgresql`: platform-default port
- Unix sockets: none explicitly configured

**Templates rendered**:

- No templates are rendered.

**Files generated from inline content**:

- `/opt/fastapi-tutorial/.env`: one file generated
- `/etc/systemd/system/fastapi-tutorial.service`: one file generated

## Pre-flight checks:

```bash
# Confirm application prerequisites
command -v python3
python3 --version
command -v git

# Confirm the virtual environment
test -x /opt/fastapi-tutorial/venv/bin/python
/opt/fastapi-tutorial/venv/bin/python --version

# Confirm the repository and requirements file
git -C /opt/fastapi-tutorial rev-parse --is-inside-work-tree
git -C /opt/fastapi-tutorial branch --show-current
test -f /opt/fastapi-tutorial/requirements.txt

# Fedora/RHEL PostgreSQL initialization check
test -f /var/lib/pgsql/data/PG_VERSION

# Check the PostgreSQL instance
systemctl status postgresql --no-pager
systemctl is-enabled postgresql
systemctl is-active postgresql

# Confirm the PostgreSQL role and database
sudo -u postgres psql -tAc \
  "SELECT 1 FROM pg_roles WHERE rolname = 'fastapi';"
sudo -u postgres psql -tAc \
  "SELECT datname, pg_get_userbyid(datdba) FROM pg_database WHERE datname = 'fastapi_db';"
sudo -u postgres psql -d fastapi_db \
  -c "SELECT current_database(), current_user;"
sudo -u postgres psql -tAc \
  "SELECT datname, datacl FROM pg_database WHERE datname = 'fastapi_db';"

# Validate non-secret environment settings without printing DATABASE_URL
grep -E '^(PROJECT_NAME|API_VERSION)=' /opt/fastapi-tutorial/.env
test -s /opt/fastapi-tutorial/.env
awk -F= '$1 == "DATABASE_URL" && $2 != "" { found=1 } END { exit !found }' \
  /opt/fastapi-tutorial/.env

# Validate the FastAPI systemd unit
grep -E '^(Description|After|Type|User|WorkingDirectory|Environment|ExecStart|Restart|WantedBy)' \
  /etc/systemd/system/fastapi-tutorial.service
systemd-analyze verify /etc/systemd/system/fastapi-tutorial.service

# Check the fastapi-tutorial instance
systemctl daemon-reload
systemctl status fastapi-tutorial --no-pager
systemctl is-enabled fastapi-tutorial
systemctl is-active fastapi-tutorial

# Confirm the Uvicorn process and port
pgrep -af "uvicorn app.main:app"
ps -ef | grep '[u]vicorn app.main:app'
ss -tlnp | grep ':8000'

# Optional application smoke test if a root endpoint is available
curl -i http://127.0.0.1:8000/

# Review service logs without printing secret configuration
journalctl -u fastapi-tutorial --no-pager -n 100
journalctl -u postgresql --no-pager -n 100

# Confirm the restart policy
systemctl show fastapi-tutorial --property=Restart

# Verify file ownership and permissions
stat -c '%U %G %a %n' /etc/systemd/system/fastapi-tutorial.service
stat -c '%U %G %a %n' /opt/fastapi-tutorial/.env
```

Expected results:

- `postgresql` is enabled and active.
- Role `fastapi` exists.
- Database `fastapi_db` exists and is owned by `fastapi`.
- A connection to `fastapi_db` succeeds.
- `fastapi-tutorial` is enabled and active.
- Uvicorn runs from `/opt/fastapi-tutorial/venv/bin/uvicorn`.
- TCP port `8000` listens on `0.0.0.0`.
- `fastapi-tutorial` reports `Restart=always`.
- The systemd unit remains `root:root` mode `0644`.
- The environment file is protected according to the migration policy; mode `0600` is recommended because it contains a database connection credential.