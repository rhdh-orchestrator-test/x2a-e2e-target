---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys the `fastapi-tutorial` FastAPI application from the `main` branch of `https://github.com/dibanez/fastapi_tutorial.git` into `/opt/fastapi-tutorial`. It installs Python, Git, PostgreSQL, and required development packages; creates a virtual environment; installs application dependencies; initializes and starts PostgreSQL; creates the `fastapi` role and `fastapi_db` database; writes the application environment file; and enables a systemd service listening on port `8000`.

## Service Type and Instances

**Service Type**: Application Server with a PostgreSQL database dependency

**Configured Instances**:

- **fastapi-tutorial**: FastAPI application service
  - Location/Path: `/opt/fastapi-tutorial`
  - Repository: `https://github.com/dibanez/fastapi_tutorial.git`
  - Revision: `main`
  - Virtual environment: `/opt/fastapi-tutorial/venv`
  - Service unit: `/etc/systemd/system/fastapi-tutorial.service`
  - Service user: `root`
  - Listen address: `0.0.0.0`
  - Port/Socket: TCP `8000`
  - Application command: `/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000`
  - Restart policy: `always`
  - Database dependency: PostgreSQL database `fastapi_db`, owned by role `fastapi`

No collection attributes or `.each` iterations exist in the reachable execution flow.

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

No static files are deployed through `cookbook_file` or `remote_file`.

The following repository data bags are not referenced by the selected cookbook's reachable execution flow and are not migration dependencies:

- `nginx_secrets/site`
- `nginx_sites/ci.cluster.local`
- `nginx_sites/status.cluster.local`
- `nginx_sites/test.cluster.local`

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Branches on `platform_family?('fedora', 'rhel')`.
   - On Fedora/RHEL, installs:
     - `python3`
     - `python3-pip`
     - `git`
     - `postgresql-server`
     - `postgresql-contrib`
     - `libpq-devel`
   - On Fedora/RHEL, runs `postgresql-setup --initdb` only when `/var/lib/pgsql/data/PG_VERSION` does not exist.
   - On non-Fedora/RHEL systems, installs:
     - `python3`
     - `python3-pip`
     - `python3-venv`
     - `git`
     - `postgresql`
     - `postgresql-contrib`
     - `libpq-dev`
   - Creates `/opt/fastapi-tutorial` recursively with owner `root`, group `root`, and mode `0755`.
   - Checks out `https://github.com/dibanez/fastapi_tutorial.git` at revision `main` into `/opt/fastapi-tutorial`.
   - Creates `/opt/fastapi-tutorial/venv` with `python3 -m venv`.
   - Installs `/opt/fastapi-tutorial/requirements.txt` into the virtual environment.
   - Enables and starts the `postgresql` service. Platform-specific PostgreSQL unit names must be mapped where required.
   - Runs PostgreSQL commands as the `postgres` operating-system user to create role `fastapi`, database `fastapi_db`, and grant all privileges on `fastapi_db` to `fastapi`. Existing-object errors are tolerated by the original shell command; the migration should use idempotent PostgreSQL modules.
   - Writes `/opt/fastapi-tutorial/.env` with:
     - `PROJECT_NAME="FastAPI Tutorial"`
     - `API_VERSION=1.0.0`
     - A local PostgreSQL `DATABASE_URL` for database `fastapi_db` and role `fastapi`
   - Creates `/etc/systemd/system/fastapi-tutorial.service` with:
     - Description: `FastAPI Tutorial Service`
     - Ordering after `network.target` and `postgresql.service`
     - Type: `simple`
     - User: `root`
     - Working directory: `/opt/fastapi-tutorial`
     - `PATH`: `/opt/fastapi-tutorial/venv/bin`
     - ExecStart: `/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000`
     - Restart policy: `always`
     - Install target: `multi-user.target`
   - Runs `systemctl daemon-reload` when `/etc/systemd/system/fastapi-tutorial.service` changes.
   - Enables and starts the `fastapi-tutorial` service after the repository, dependencies, `.env`, PostgreSQL service, and systemd unit are present.
   - Iterations: None. No `.each` loops are present.

## Dependencies

**External cookbook dependencies**: None declared in the provided metadata.

**System package dependencies**:

- Fedora/RHEL:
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

- PostgreSQL service: `postgresql`
- FastAPI service: `fastapi-tutorial`
- FastAPI startup ordering: after `network.target` and `postgresql.service`

The cookbook metadata supports Ubuntu `>= 18.04` and CentOS `>= 7.0`.

## Credentials

**Detection Summary**: One database credential was detected in `cookbooks/fastapi-tutorial/recipes/default.rb`. It is consumed by both the PostgreSQL role-creation command and the generated `DATABASE_URL`.

**Source**:
  - **Provider**: Hardcoded in the original Chef recipe; migration value will be supplied through Ansible Vault or an approved AAP credential/secret integration
  - **URL**: None detected
  - **Path**: None detected; PostgreSQL is local and uses database `fastapi_db`

### PostgreSQL `fastapi` database password

- **Variable(s)**:
  - Original Chef recipe: no named Chef attribute; the value is embedded directly in the `execute[create_db_user]` SQL command and the `.env` file content.
  - Migration variable: `fastapi_db_password`
- **Inputs**:
  - PostgreSQL role: `fastapi`
  - Database: `fastapi_db`
  - Database host: `localhost`
  - Database URL scheme: `postgresql`
  - Original command consumer: `sudo -u postgres psql`
  - Original generated configuration consumer: `/opt/fastapi-tutorial/.env`
  - Migration secret input: `fastapi_db_password`, stored in Ansible Vault or the approved external secret integration
- **Source file(s)**:
  - Definition and original role-creation usage: `cookbooks/fastapi-tutorial/recipes/default.rb`, `execute[create_db_user]`
  - Definition and original application-configuration usage: `cookbooks/fastapi-tutorial/recipes/default.rb`, `/opt/fastapi-tutorial/.env` file resource
  - Migration consumers: PostgreSQL user task and `.env` template
- **Current storage**: Hardcoded plaintext in the original Chef recipe and generated environment file
- **Usage context**:
  - PostgreSQL role authentication
  - FastAPI application database connection
- **Secret origin and migration handling**:
  - The original value is supplied by hardcoded recipe content.
  - The migration value must be retrieved from Ansible Vault or an approved secret integration, not written to task files, logs, or documentation.
  - Use `fastapi_db_password` for both the PostgreSQL user task and the `.env` template.
  - The generated `.env` file is an execution artifact and does not create an additional operator-supplied credential.
  - Use mode `0600` for the migrated `.env` file unless compatibility with the existing `0644` behavior is explicitly required.

No data bags, Chef Vault items, CyberArk integrations, Conjur variables, environment-variable secret lookups, TLS certificate references, or external secret-manager URLs are referenced by the reachable execution flow.

## Checks for the Migration

**Files to verify**:

- `/opt/fastapi-tutorial`
- `/opt/fastapi-tutorial/requirements.txt`
- `/opt/fastapi-tutorial/venv`
- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service`
- `/var/lib/pgsql/data` on Fedora/RHEL
- The platform-specific PostgreSQL data directory on non-RHEL systems

**Service endpoints to check**:

- `fastapi-tutorial`: TCP `0.0.0.0:8000`
- PostgreSQL: platform default port if TCP is enabled
- PostgreSQL Unix socket: not explicitly configured

**Templates rendered**:

- ERB templates: none
- `/opt/fastapi-tutorial/.env`: one inline Chef file resource rendering
- `/etc/systemd/system/fastapi-tutorial.service`: one inline Chef file resource rendering

## Pre-flight checks

### fastapi-tutorial service

```bash
systemctl status fastapi-tutorial
systemctl is-enabled fastapi-tutorial
systemctl is-active fastapi-tutorial
systemctl show fastapi-tutorial -p FragmentPath -p ExecStart -p User -p WorkingDirectory
curl -i http://127.0.0.1:8000/
curl -sS -o /dev/null -w 'HTTP status: %{http_code}\n' http://127.0.0.1:8000/
ss -ltnp | grep ':8000'
```

Expected results:

- `fastapi-tutorial` is enabled and active.
- The unit path is `/etc/systemd/system/fastapi-tutorial.service`.
- The working directory is `/opt/fastapi-tutorial`.
- ExecStart invokes uvicorn from `/opt/fastapi-tutorial/venv/bin`.
- The service listens on TCP port `8000`.
- The root endpoint returns an application response. A `404` is acceptable if the application does not implement a root route.

### PostgreSQL service and database

```bash
systemctl status postgresql
systemctl is-enabled postgresql
systemctl is-active postgresql
sudo -u postgres psql -d postgres -c "SELECT version();"
sudo -u postgres psql -d postgres -c "SELECT rolname FROM pg_roles WHERE rolname = 'fastapi';"
sudo -u postgres psql -d postgres -c "SELECT datname FROM pg_database WHERE datname = 'fastapi_db';"
sudo -u postgres psql -d fastapi_db -c "SELECT current_database();"
```

Expected results:

- `postgresql` is enabled and active.
- PostgreSQL returns its version.
- Role `fastapi` exists.
- Database `fastapi_db` exists and is owned by `fastapi`.
- The database connection reports `fastapi_db`.
- Do not place the database password on shell command lines during validation; obtain it through the approved secret store or vaulted environment.

### Application files and virtual environment

```bash
ls -ld /opt/fastapi-tutorial
ls -l /opt/fastapi-tutorial/requirements.txt
ls -ld /opt/fastapi-tutorial/venv
test -x /opt/fastapi-tutorial/venv/bin/python
test -x /opt/fastapi-tutorial/venv/bin/pip
test -x /opt/fastapi-tutorial/venv/bin/uvicorn
```

Expected results:

- `/opt/fastapi-tutorial` exists with root ownership and mode `0755`.
- The requirements file exists.
- The virtual environment exists.
- Python, pip, and uvicorn are executable.

### Repository revision

```bash
git -C /opt/fastapi-tutorial remote -v
git -C /opt/fastapi-tutorial branch --show-current
git -C /opt/fastapi-tutorial rev-parse --verify HEAD
```

Expected results:

- The remote points to `https://github.com/dibanez/fastapi_tutorial.git`.
- The checked-out branch or revision corresponds to `main`.

### Environment configuration

```bash
stat -c '%U:%G %a %n' /opt/fastapi-tutorial/.env
grep '^PROJECT_NAME=' /opt/fastapi-tutorial/.env
grep '^API_VERSION=' /opt/fastapi-tutorial/.env
sed -E 's#^(DATABASE_URL=).*#\1[redacted]#' /opt/fastapi-tutorial/.env
```

Expected results:

- The file exists with the intended owner, group, and secure migrated mode.
- It contains `PROJECT_NAME="FastAPI Tutorial"`.
- It contains `API_VERSION=1.0.0`.
- It contains a PostgreSQL URL for local database `fastapi_db` and role `fastapi`.
- The credential portion of `DATABASE_URL` is not printed to shared logs.

### systemd unit validation

```bash
systemd-analyze verify /etc/systemd/system/fastapi-tutorial.service
systemctl cat fastapi-tutorial
```

Expected results:

- `systemd-analyze verify` reports no unit-file errors.
- The unit runs as `root`.
- The working directory is `/opt/fastapi-tutorial`.
- ExecStart invokes `/opt/fastapi-tutorial/venv/bin/uvicorn`.
- The unit orders startup after `network.target` and `postgresql.service`.

### Service logs

```bash
journalctl -u fastapi-tutorial --no-pager -n 100
journalctl -u postgresql --no-pager -n 100
```

Check for:

- Successful uvicorn startup.
- Successful PostgreSQL connection by the application.
- No import errors for `app.main:app`.
- No dependency-installation failures.
- No PostgreSQL authentication or database-not-found errors.

### Fedora/RHEL PostgreSQL initialization

Run only on Fedora/RHEL systems:

```bash
test -f /var/lib/pgsql/data/PG_VERSION
ls -l /var/lib/pgsql/data/PG_VERSION
```

Expected result:

- `/var/lib/pgsql/data/PG_VERSION` exists after PostgreSQL initialization.