---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys the `fastapi-tutorial` FastAPI application as a systemd-managed service backed by PostgreSQL. It installs the platform-specific Python, Git, PostgreSQL, and development packages; clones the `main` branch into `/opt/fastapi-tutorial`; creates a Python virtual environment; installs `requirements.txt`; initializes and starts PostgreSQL; creates the `fastapi` PostgreSQL role and `fastapi_db` database; writes the application environment file; and enables and starts `fastapi-tutorial.service` on TCP port `8000`. The cookbook has one recipe, one application instance, no Chef templates, no custom resources, and no referenced data bags.

## Service Type and Instances

**Service Type**: Application Server with a PostgreSQL database dependency

**Configured Instances**:

- **fastapi-tutorial**: FastAPI application server
  - Location/Path: `/opt/fastapi-tutorial`
  - Repository: `https://github.com/dibanez/fastapi_tutorial.git`
  - Revision: `main`
  - Virtual environment: `/opt/fastapi-tutorial/venv`
  - Systemd unit: `/etc/systemd/system/fastapi-tutorial.service`
  - Port/Socket: TCP `8000`, bound to `0.0.0.0`
  - ASGI command: `/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app`
  - Working directory: `/opt/fastapi-tutorial`
  - Runtime user: `root`
  - Restart policy: `always`
  - Dependency: `postgresql.service`

Supporting database configuration:

- **postgresql**: PostgreSQL service
  - Database: `fastapi_db`
  - Database user: `fastapi`
  - Host: `localhost`
  - Connection consumption: The application reads the PostgreSQL connection from `/opt/fastapi-tutorial/.env`.
  - Port/socket: Not specified by the cookbook.

The service name and unit path are resolved in the migration plan as `fastapi-tutorial` and `/etc/systemd/system/fastapi-tutorial.service`. These values should be verified against the source definition of the cookbook's `service_name` variable before implementation.

## File Structure

The following are the cookbook files used by the reachable execution flow.

**Recipes:**
```text
cookbooks/fastapi-tutorial/recipes/default.rb
```

**Providers:**
```text
```

No custom resources are used, so no provider files are involved.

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

No static files under `files/` are deployed. The application repository is retrieved by the Chef `git` resource.

## Attributes

Source file:

```text
cookbooks/fastapi-tutorial/attributes/default.rb
```

Defined defaults:

| Attribute | Value | Ansible equivalent |
|---|---|---|
| `node['fastapi_tutorial']['app_path']` | `/opt/fastapi-tutorial` | Role default or variable |
| `node['fastapi_tutorial']['repository']` | `https://github.com/dibanez/fastapi_tutorial.git` | Role variable |
| `node['fastapi_tutorial']['revision']` | `main` | Role variable |
| `node['fastapi_tutorial']['service_port']` | `8000` | Role variable |

These are scalar attributes. No dictionary or list attributes are used in recipe iterations, and there are no `.each` loops to expand.

## Module Explanation

The cookbook performs operations in this order:

1. **`default`** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - **RHEL/Fedora package branch**: When `platform_family?('fedora', 'rhel')` is true, installs `python3`, `python3-pip`, `git`, `postgresql-server`, `postgresql-contrib`, and `libpq-devel`.
   - Runs `postgresql-setup --initdb` through `execute[initialize_postgresql]` only when `/var/lib/pgsql/data/PG_VERSION` does not exist.
   - **Non-RHEL/Fedora package branch**: On other platforms, installs `python3`, `python3-pip`, `python3-venv`, `git`, `postgresql`, `postgresql-contrib`, and `libpq-dev`.
   - Creates `/opt/fastapi-tutorial` recursively with owner `root`, group `root`, and mode `0755`.
   - Synchronizes `https://github.com/dibanez/fastapi_tutorial.git` at revision `main` into `/opt/fastapi-tutorial`.
   - Creates `/opt/fastapi-tutorial/venv` with `python3 -m venv /opt/fastapi-tutorial/venv`, guarded by the existence of the virtual-environment directory.
   - Installs Python dependencies with `/opt/fastapi-tutorial/venv/bin/pip install -r /opt/fastapi-tutorial/requirements.txt` from working directory `/opt/fastapi-tutorial`.
   - Enables and starts `service[postgresql]`.
   - Creates the PostgreSQL role `fastapi`, database `fastapi_db`, and corresponding privileges. The original Chef commands are tolerant of existing objects because they append `|| true`; the Ansible migration should use `community.postgresql.postgresql_user`, `community.postgresql.postgresql_db`, and `community.postgresql.postgresql_privs` for idempotency.
   - Writes `/opt/fastapi-tutorial/.env` with owner `root`, group `root`, and Chef-specified mode `0644`. The file contains:
     - `PROJECT_NAME="FastAPI Tutorial"`
     - `API_VERSION=1.0.0`
     - `DATABASE_URL` using the vaulted `fastapi_db_password` value.
   - Writes `/etc/systemd/system/fastapi-tutorial.service` with owner `root`, group `root`, and mode `0644`.
   - The systemd unit preserves:
     - `After=network.target postgresql.service`
     - `User=root`
     - `WorkingDirectory=/opt/fastapi-tutorial`
     - `Environment="PATH=/opt/fastapi-tutorial/venv/bin"`
     - `ExecStart=/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000`
     - `Restart=always`
     - `WantedBy=multi-user.target`
   - Notifies `execute[systemd_reload]`, which runs `systemctl daemon-reload` only when the unit file changes.
   - Enables and starts `service[fastapi-tutorial]`. The resolved service name is `fastapi-tutorial`; verify the source value of `service_name` before deployment.
   - Dependency installation and application changes should notify an application restart in Ansible when the checked-out revision or dependency set changes.

## Dependencies

**External cookbook dependencies**: None declared in `metadata.rb`.

**System package dependencies**:

RHEL/Fedora branch:

- `python3`
- `python3-pip`
- `git`
- `postgresql-server`
- `postgresql-contrib`
- `libpq-devel`

Non-RHEL/Fedora branch:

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

The FastAPI unit starts after `network.target` and `postgresql.service`.

## Credentials

**Detection Summary**: 1 database credential detected in 2 source and consumption locations.

No data bags, Chef Vault items, CyberArk integrations, Conjur lookups, or environment-variable secret lookups are referenced by the reachable execution flow. Repository-level data bag items such as `nginx_secrets/site` and `nginx_sites` are not dependencies of this cookbook.

**Source**:

- **Provider**: Hardcoded in the Chef source
- **URL**: None
- **Path**: Embedded in the recipe's PostgreSQL user command and generated application connection string
- **Recommended Ansible storage**: Ansible Vault or an approved external secrets manager

### PostgreSQL application password

- **Variable(s)**: `fastapi_db_password`
- **Inputs**:
  - PostgreSQL operating-system account: `postgres`
  - Database user: `fastapi`
  - Database name: `fastapi_db`
  - Database host: `localhost`
  - Database URL scheme: `postgresql`
  - Original Chef access: embedded in `execute[create_db_user]` and the `DATABASE_URL` value in `file[/opt/fastapi-tutorial/.env]`
- **Source file(s)**:
  - `cookbooks/fastapi-tutorial/recipes/default.rb` — `execute[create_db_user]`, where the PostgreSQL role is created and authenticated
  - `cookbooks/fastapi-tutorial/recipes/default.rb` — `file[/opt/fastapi-tutorial/.env]`, where `DATABASE_URL` is generated
- **Current storage**: Hardcoded in Chef source
- **Usage context**: PostgreSQL authentication for the FastAPI application and creation of the `fastapi` database role
- **Secret origin**: Currently embedded in the source; migration value must be supplied from Ansible Vault or an approved external secret store
- **Migration requirement**: Store the value as vaulted variable `fastapi_db_password` and reuse it in both the PostgreSQL user task and the generated `.env` file. Do not print or embed the literal value in migration documentation, examples, logs, or checks.

## Checks for the Migration

**Files to verify**:

- `/opt/fastapi-tutorial`
- `/opt/fastapi-tutorial/requirements.txt`
- `/opt/fastapi-tutorial/venv`
- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service`
- `/var/lib/pgsql/data/PG_VERSION` on RHEL/Fedora systems

**Database objects to verify**:

- PostgreSQL service: `postgresql`
- PostgreSQL role: `fastapi`
- PostgreSQL database: `fastapi_db`
- Database owner: `fastapi`
- `fastapi` has required privileges on `fastapi_db`

**Service endpoints to check**:

- **fastapi-tutorial**: TCP `8000`, bind address `0.0.0.0`, URL `http://localhost:8000/`
- **postgresql**: Local PostgreSQL service at `localhost`; no TCP port or Unix socket path is specified by the cookbook.

**Templates rendered**:

- Chef templates: none
- `/opt/fastapi-tutorial/.env`: created once by an inline `file` resource
- `/etc/systemd/system/fastapi-tutorial.service`: created once by an inline `file` resource

## Pre-flight checks:

### Platform and package checks

For RHEL/Fedora systems:

```bash
rpm -q python3 python3-pip git postgresql-server postgresql-contrib libpq-devel
test -f /var/lib/pgsql/data/PG_VERSION
```

For non-RHEL/Fedora systems:

```bash
dpkg -s python3 python3-pip python3-venv git postgresql postgresql-contrib libpq-dev
```

### fastapi-tutorial instance checks

```bash
test -d /opt/fastapi-tutorial
test -f /opt/fastapi-tutorial/requirements.txt
test -x /opt/fastapi-tutorial/venv/bin/python
test -x /opt/fastapi-tutorial/venv/bin/pip
test -x /opt/fastapi-tutorial/venv/bin/uvicorn
git -C /opt/fastapi-tutorial rev-parse --abbrev-ref HEAD
git -C /opt/fastapi-tutorial status --short
test -f /opt/fastapi-tutorial/.env
test -f /etc/systemd/system/fastapi-tutorial.service
```

Expected repository branch:

```text
main
```

Verify the environment file without printing its database credential:

```bash
stat -c '%U:%G %a %n' /opt/fastapi-tutorial/.env
grep -E '^(PROJECT_NAME|API_VERSION)=' /opt/fastapi-tutorial/.env
grep -E '^DATABASE_URL=postgresql://fastapi:.+@localhost/fastapi_db$' /opt/fastapi-tutorial/.env
```

### PostgreSQL service and database checks

```bash
systemctl is-enabled postgresql
systemctl is-active postgresql
systemctl status postgresql --no-pager
```

Verify the role:

```bash
sudo -u postgres psql -tAc "SELECT rolname FROM pg_roles WHERE rolname = 'fastapi';"
```

Expected output:

```text
fastapi
```

Verify the database and owner:

```bash
sudo -u postgres psql -tAc "SELECT datname, pg_get_userbyid(datdba) FROM pg_database WHERE datname = 'fastapi_db';"
```

Expected output should identify:

```text
fastapi_db | fastapi
```

Test connectivity using the approved secret retrieval mechanism without placing the credential in shell history:

```bash
PGPASSWORD="$(retrieve-from-approved-secret-store)" \
psql -h localhost -U fastapi -d fastapi_db -c "SELECT 1;"
```

Expected output should contain:

```text
1
```

Verify database connectivity privileges:

```bash
sudo -u postgres psql -d fastapi_db -tAc "SELECT has_database_privilege('fastapi', 'fastapi_db', 'CONNECT');"
```

Expected output:

```text
t
```

### Systemd checks for fastapi-tutorial

```bash
systemctl daemon-reload
systemd-analyze verify /etc/systemd/system/fastapi-tutorial.service
systemctl is-enabled fastapi-tutorial
systemctl is-active fastapi-tutorial
systemctl status fastapi-tutorial --no-pager
```

Verify unit properties:

```bash
systemctl show fastapi-tutorial \
  --property=User,WorkingDirectory,ExecStart,Restart,After
```

Expected values include:

- `User=root`
- `WorkingDirectory=/opt/fastapi-tutorial`
- Uvicorn executable under `/opt/fastapi-tutorial/venv/bin/`
- Port `8000`
- `Restart=always`
- PostgreSQL dependency in the unit ordering

### FastAPI endpoint and process checks

```bash
curl -I http://localhost:8000/
curl -sS -o /dev/null -w '%{http_code}\n' http://localhost:8000/
ss -ltnp | grep ':8000'
systemctl show fastapi-tutorial --property=ActiveState,SubState,MainPID
ps -ef | grep '[u]vicorn.*--port 8000'
```

The `fastapi-tutorial` service should be active with a virtual-environment Uvicorn process listening on TCP port `8000`. The application should return an HTTP response rather than a connection failure; the exact status code depends on the application routes.

### Logs

```bash
journalctl -u fastapi-tutorial --no-pager -n 100
journalctl -u postgresql --no-pager -n 100
```

Check for:

- Successful Uvicorn startup
- Successful PostgreSQL connection
- No import errors for `app.main:app`
- No missing dependency errors
- No authentication failures for the `fastapi` database role
