---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys the `fastapi-tutorial` application from the `main` branch of `https://github.com/dibanez/fastapi_tutorial.git` to `/opt/fastapi-tutorial`. It installs Python, Git, PostgreSQL, and PostgreSQL development packages; creates a Python virtual environment; installs application requirements; initializes and starts PostgreSQL; creates the `fastapi` PostgreSQL role and `fastapi_db` database; writes a protected environment file containing the database connection settings; and manages the application with a systemd service listening on port `8000`. The cookbook has one application instance and no collection iterations.

## Service Type and Instances

**Service Type**: Application Server with a PostgreSQL database dependency

**Configured Instances**:

- **fastapi-tutorial**: FastAPI application service
  - Application path: `/opt/fastapi-tutorial`
  - Repository: `https://github.com/dibanez/fastapi_tutorial.git`
  - Revision: `main`
  - Python virtual environment: `/opt/fastapi-tutorial/venv`
  - Environment file: `/opt/fastapi-tutorial/.env`
  - Systemd unit: `/etc/systemd/system/fastapi-tutorial.service`
  - Service user: `root`
  - Uvicorn bind address: `0.0.0.0`
  - Port: `8000`
  - Start command: `/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000`
  - Restart policy: `always`

- **postgresql**: PostgreSQL database dependency
  - PostgreSQL service name: `postgresql`
  - Database role: `fastapi`
  - Database name: `fastapi_db`
  - Database owner: `fastapi`
  - Database host: `localhost`
  - Database port: Distribution default, normally `5432`
  - Database connection scheme: `postgresql`

There are no `.each` loops, collection attributes, or additional configured application instances.

## File Structure

Only files used by the selected cookbook’s reachable execution flow are listed below.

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

No ERB templates are used. Configuration is written using inline Chef `file` resources.

**Attributes:**
```text
cookbooks/fastapi-tutorial/attributes/default.rb
```

**Files:**
```text
```

No static files are deployed with `cookbook_file` or `remote_file`.

**Data bags:**
```text
```

No data bags are referenced by the reachable execution flow. Repository catalog entries under `nginx_secrets` and `nginx_sites` are unrelated to this cookbook and are not migration dependencies.

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Branches on `platform_family?('fedora', 'rhel')`.
   - On Fedora/RHEL, installs `python3`, `python3-pip`, `git`, `postgresql-server`, `postgresql-contrib`, and `libpq-devel`.
   - On non-Fedora/RHEL platforms, installs `python3`, `python3-pip`, `python3-venv`, `git`, `postgresql`, `postgresql-contrib`, and `libpq-dev`.
   - On Fedora/RHEL, runs `execute[initialize_postgresql]` with command `postgresql-setup --initdb` when `/var/lib/pgsql/data/PG_VERSION` does not exist.
   - Creates `/opt/fastapi-tutorial` as a recursive directory owned by `root:root` with mode `0755`.
   - Synchronizes `https://github.com/dibanez/fastapi_tutorial.git` at revision `main` into `/opt/fastapi-tutorial`.
   - Creates `/opt/fastapi-tutorial/venv` with `python3 -m venv /opt/fastapi-tutorial/venv`, guarded by the existence of that path.
   - Installs `/opt/fastapi-tutorial/requirements.txt` into `/opt/fastapi-tutorial/venv` using `/opt/fastapi-tutorial/venv/bin/pip`.
   - Enables and starts the `postgresql` service.
   - Creates the PostgreSQL role `fastapi`, database `fastapi_db`, and database privileges using PostgreSQL commands executed as the operating-system user `postgres`.
   - Uses the protected migration variable `fastapi_db_password` for PostgreSQL role creation; the original recipe stores this credential directly in the recipe and must not be copied as plaintext.
   - Creates `/opt/fastapi-tutorial/.env` with owner `root`, group `root`, and source mode `0644`; the migration should preferably use mode `0600`.
   - Writes the non-secret environment values `PROJECT_NAME="FastAPI Tutorial"` and `API_VERSION=1.0.0`.
   - Writes `DATABASE_URL` using the protected `fastapi_db_password` variable with username `fastapi`, host `localhost`, and database `fastapi_db`.
   - Creates `/etc/systemd/system/fastapi-tutorial.service` with owner `root`, group `root`, and mode `0644`.
   - Defines the systemd service as type `simple`, running as `root`, using `/opt/fastapi-tutorial` as its working directory and `/opt/fastapi-tutorial/venv/bin` in `PATH`.
   - Starts Uvicorn with `app.main:app` on `0.0.0.0:8000` and configures `Restart=always`.
   - Declares ordering after `network.target` and `postgresql.service`.
   - Notifies `execute[systemd_reload]` immediately when the systemd unit changes.
   - Runs `systemctl daemon-reload` through `execute[systemd_reload]` only when notified.
   - Enables and starts the `fastapi-tutorial` service after the application, virtual environment, dependencies, database, environment file, and systemd unit are configured.
   - Iterations: none.

## Dependencies

**External cookbook dependencies**: None declared in `metadata.rb`.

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

- `postgresql.service`
- `fastapi-tutorial.service`

**Runtime dependency**:

- `/opt/fastapi-tutorial/requirements.txt`, installed into `/opt/fastapi-tutorial/venv`

## Credentials

**Detection Summary**: One hardcoded PostgreSQL password is detected in `cookbooks/fastapi-tutorial/recipes/default.rb`. It is consumed during PostgreSQL role creation and in the application database connection string. The literal value is intentionally omitted from this plan.

**Source**:
  - **Provider**: Originally supplied as a hardcoded value in the Chef recipe; migrate it as a protected Ansible Vault variable or AAP credential.
  - **URL**: None detected.
  - **Path**: No Vault, CyberArk, AWS Secrets Manager, Chef Vault, or encrypted data bag path detected.
  - **Data bags**: None referenced by this cookbook.

### PostgreSQL database password

- **Variable(s)**: `fastapi_db_password`
- **Inputs**:
  - PostgreSQL role: `fastapi`
  - Database: `fastapi_db`
  - Host: `localhost`
  - Connection scheme: `postgresql`
  - PostgreSQL command consumer: `sudo -u postgres psql`
  - Application connection key: `DATABASE_URL`
  - Original source expressions: password embedded in the `execute[create_db_user]` command and in the inline `.env` content in `cookbooks/fastapi-tutorial/recipes/default.rb`
- **Source file(s)**:
  - `cookbooks/fastapi-tutorial/recipes/default.rb`: `execute[create_db_user]` creates the PostgreSQL role and database.
  - `cookbooks/fastapi-tutorial/recipes/default.rb`: `file[/opt/fastapi-tutorial/.env]` writes the application connection string.
- **Current storage**: Hardcoded in the Chef recipe and written to the plaintext `.env` file.
- **Migration storage**: Ansible Vault or an AAP credential, exposed to tasks as `fastapi_db_password`.
- **Secret origin**: Originally supplied in recipe source; during migration it must be retrieved from protected Ansible or AAP storage. It is not generated locally.
- **Usage context**:
  - PostgreSQL role authentication.
  - FastAPI application database connectivity.
  - PostgreSQL user creation and `/opt/fastapi-tutorial/.env` rendering.
- **Protection requirements**:
  - Use `no_log: true` on credential-consuming tasks.
  - Do not print the value in command output, logs, checks, examples, or task arguments.
  - Prefer mode `0600` for `/opt/fastapi-tutorial/.env`.

No TLS certificate, private key, API key, token, environment-variable secret lookup, Chef Vault lookup, encrypted data bag lookup, CyberArk integration, or Conjur integration was detected.

## Checks for the Migration

**Files to verify**:

- `cookbooks/fastapi-tutorial/recipes/default.rb`
- `cookbooks/fastapi-tutorial/attributes/default.rb`
- `/opt/fastapi-tutorial`
- `/opt/fastapi-tutorial/requirements.txt`
- `/opt/fastapi-tutorial/venv`
- `/opt/fastapi-tutorial/app/main.py`
- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service`
- Fedora/RHEL PostgreSQL initialization marker: `/var/lib/pgsql/data/PG_VERSION`
- Distribution-managed PostgreSQL data directory on non-Fedora/RHEL systems

**Service endpoints to check**:

- `fastapi-tutorial`: `0.0.0.0:8000`
- `postgresql`: `localhost:5432`, using the distribution default unless configured otherwise
- PostgreSQL Unix socket: distribution-managed and not explicitly configured

**Templates rendered**:

- None; `0` templates rendered.

**Inline files written**:

- `/opt/fastapi-tutorial/.env`: written once by the Chef `file` resource
- `/etc/systemd/system/fastapi-tutorial.service`: written once by the Chef `file` resource

## Pre-flight checks:

```bash
# Identify the platform
cat /etc/os-release

# Verify Python
python3 --version
python3 -m pip --version

# Verify Git
git --version

# Verify PostgreSQL client
psql --version
```

On Fedora/RHEL:

```bash
rpm -q python3 python3-pip git postgresql-server postgresql-contrib libpq-devel
test -f /var/lib/pgsql/data/PG_VERSION
```

On non-Fedora/RHEL systems:

```bash
dpkg-query -W python3 python3-pip python3-venv git postgresql postgresql-contrib libpq-dev
```

### fastapi-tutorial application checks

```bash
# Application directory
stat -c '%A %U:%G %n' /opt/fastapi-tutorial

# Repository content and revision
git -C /opt/fastapi-tutorial status --short
git -C /opt/fastapi-tutorial branch --show-current
test -f /opt/fastapi-tutorial/requirements.txt
test -f /opt/fastapi-tutorial/app/main.py

# Virtual environment
test -x /opt/fastapi-tutorial/venv/bin/python
/opt/fastapi-tutorial/venv/bin/python --version
/opt/fastapi-tutorial/venv/bin/pip list

# Environment file without printing its contents
stat -c '%A %U:%G %n' /opt/fastapi-tutorial/.env
grep -E '^(PROJECT_NAME|API_VERSION)=' /opt/fastapi-tutorial/.env
grep -q '^DATABASE_URL=' /opt/fastapi-tutorial/.env

# FastAPI systemd unit
stat -c '%A %U:%G %n' /etc/systemd/system/fastapi-tutorial.service
systemd-analyze verify /etc/systemd/system/fastapi-tutorial.service
systemctl daemon-reload

# FastAPI service state
systemctl status fastapi-tutorial
systemctl is-enabled fastapi-tutorial
systemctl is-active fastapi-tutorial
systemctl show fastapi-tutorial \
  --property=User,WorkingDirectory,ExecStart,Restart,After

# FastAPI process and endpoint
ps aux | grep '[u]vicorn'
ss -ltnp | grep ':8000'
curl -I http://127.0.0.1:8000/
curl -I http://localhost:8000/
curl -sS http://127.0.0.1:8000/
```

The expected result for the FastAPI checks is a successful HTTP connection and an application response rather than a connection-refused error. The exact status and response body depend on the repository implementation.

### postgresql database checks

```bash
# PostgreSQL service state
systemctl status postgresql
systemctl is-enabled postgresql
systemctl is-active postgresql

# PostgreSQL process and listener
ps aux | grep '[p]ostgres'
ss -ltnp | grep ':5432'

# Verify the role exists
sudo -u postgres psql -tAc \
  "SELECT rolname FROM pg_roles WHERE rolname = 'fastapi';"

# Verify the database and owner
sudo -u postgres psql -tAc \
  "SELECT datname, pg_get_userbyid(datdba) FROM pg_database WHERE datname = 'fastapi_db';"

# Supply the protected credential through the migration environment,
# without placing its value in shell history or command output.
PGPASSWORD="$FASTAPI_DB_PASSWORD" \
psql -h localhost -U fastapi -d fastapi_db -c "SELECT version();"

# Verify application-role connectivity
PGPASSWORD="$FASTAPI_DB_PASSWORD" \
psql -h localhost -U fastapi -d fastapi_db \
  -c "SELECT current_user, current_database();"
```

The database password must be supplied through a protected Ansible or AAP credential mechanism. Its literal value must not be placed in shell history, task output, logs, or migration documentation.

### Service logs

```bash
# FastAPI service logs
journalctl -u fastapi-tutorial --no-pager -n 100
journalctl -u fastapi-tutorial -f

# PostgreSQL service logs
journalctl -u postgresql --no-pager -n 100
```

Verify:

- Uvicorn starts successfully.
- The application binds to `0.0.0.0:8000`.
- PostgreSQL starts successfully.
- The `fastapi` role and `fastapi_db` database are available.
- `app.main` imports without errors.
- No PostgreSQL authentication or connection errors occur.
- The FastAPI service does not enter a repeated systemd restart loop.
