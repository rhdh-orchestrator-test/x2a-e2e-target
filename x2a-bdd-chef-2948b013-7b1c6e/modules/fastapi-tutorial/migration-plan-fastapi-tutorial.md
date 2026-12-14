---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys one FastAPI application from `https://github.com/dibanez/fastapi_tutorial.git` at revision `main`. It installs Python, Git, PostgreSQL, and PostgreSQL development libraries; creates a Python virtual environment; installs dependencies from `requirements.txt`; initializes and configures PostgreSQL; writes an application `.env` file; and manages a systemd service named `fastapi-tutorial` listening on port `8000`. The cookbook supports RHEL-family and Debian-family package layouts. The PostgreSQL application credential is currently hardcoded and must be migrated to Ansible Vault or an approved AAP secret mechanism.

## Service Type and Instances

**Service Type**: Application Server with a PostgreSQL database dependency

**Configured Instances**:

- **fastapi-tutorial**: FastAPI tutorial application
  - Location/Path: `/opt/fastapi-tutorial`
  - Repository: `https://github.com/dibanez/fastapi_tutorial.git`
  - Revision: `main`
  - Virtual environment: `/opt/fastapi-tutorial/venv`
  - Dependency file: `/opt/fastapi-tutorial/requirements.txt`
  - Systemd unit: `/etc/systemd/system/fastapi-tutorial.service`
  - Process command: `/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app`
  - Bind address: `0.0.0.0`
  - Port: `8000`
  - Run user: `root`
  - Working directory: `/opt/fastapi-tutorial`
  - Restart policy: `always`

- **postgresql**: Local PostgreSQL database service
  - Service name: `postgresql`
  - Database: `fastapi_db`
  - Database owner: `fastapi`
  - Database privileges: `fastapi` receives all privileges on `fastapi_db`
  - Host: `localhost`
  - Port: PostgreSQL package default; no explicit port is configured
  - Administrative operating-system user: `postgres`

The cookbook configures exactly one FastAPI instance and one PostgreSQL database. No `.each` loops or collection iterations are present.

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

No ERB templates are used. Configuration is written using inline `file` resources.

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

No data bags are referenced by the reachable execution flow. Repository items named `nginx_secrets` and `nginx_sites` are unrelated and must not be used in the Ansible migration.

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Selects the package branch based on `platform_family?('fedora', 'rhel')`.
   - On RHEL-family systems, installs `python3`, `python3-pip`, `git`, `postgresql-server`, `postgresql-contrib`, and `libpq-devel`.
   - On non-RHEL systems, including Debian-family systems, installs `python3`, `python3-pip`, `python3-venv`, `git`, `postgresql`, `postgresql-contrib`, and `libpq-dev`.
   - Runs `postgresql-setup --initdb` on RHEL-family systems with `creates: /var/lib/pgsql/data/PG_VERSION`.
   - Creates `/opt/fastapi-tutorial` as a recursive `root:root` directory with mode `0755`.
   - Synchronizes `https://github.com/dibanez/fastapi_tutorial.git` into `/opt/fastapi-tutorial` at revision `main`.
   - Creates `/opt/fastapi-tutorial/venv` using `python3 -m venv`, guarded by `creates: /opt/fastapi-tutorial/venv`.
   - Installs dependencies from `/opt/fastapi-tutorial/requirements.txt` using `/opt/fastapi-tutorial/venv/bin/pip`, with `/opt/fastapi-tutorial` as the working directory.
   - Enables and starts the `postgresql` service.
   - Runs the PostgreSQL user, database, and privilege configuration as the `postgres` operating-system user:
     - Creates the `fastapi` database role using a credential supplied through the migration's secret-management mechanism.
     - Creates `fastapi_db` owned by `fastapi`.
     - Grants all privileges on `fastapi_db` to `fastapi`.
   - Writes `/opt/fastapi-tutorial/.env` as `root:root` with mode `0644`, containing `PROJECT_NAME`, `API_VERSION`, and a generated `DATABASE_URL`.
   - Writes `/etc/systemd/system/fastapi-tutorial.service` as `root:root` with mode `0644`.
   - Configures the service with:
     - `Type=simple`
     - `User=root`
     - `WorkingDirectory=/opt/fastapi-tutorial`
     - `Environment="PATH=/opt/fastapi-tutorial/venv/bin"`
     - `ExecStart=/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000`
     - `Restart=always`
     - `After=network.target postgresql.service`
   - Reloads systemd with `systemctl daemon-reload` when the unit file changes.
   - Enables and starts the `fastapi-tutorial` service after the unit is installed and systemd has reloaded its definitions.
   - Iterations: none.

The analyzed Chef resource order places RHEL PostgreSQL initialization before the PostgreSQL service resource. The migration should preserve that order unless an intentional Ansible ordering change is documented and justified.

The detailed file ownership, modes, `.env` contents, systemd unit contents, and notification wiring should be confirmed directly against `cookbooks/fastapi-tutorial/recipes/default.rb` before implementation because they are not fully verifiable from the abbreviated structured summary.

**Attribute defaults** from `cookbooks/fastapi-tutorial/attributes/default.rb`:

| Chef attribute | Value | Ansible equivalent |
|---|---|---|
| `node['fastapi_tutorial']['app_path']` | `/opt/fastapi-tutorial` | `fastapi_app_path` |
| `node['fastapi_tutorial']['repository']` | `https://github.com/dibanez/fastapi_tutorial.git` | `fastapi_repository` |
| `node['fastapi_tutorial']['revision']` | `main` | `fastapi_revision` |
| `node['fastapi_tutorial']['service_port']` | `8000` | `fastapi_service_port` |

Recommended Ansible defaults location: `roles/fastapi_tutorial/defaults/main.yml`.

## Dependencies

**External cookbook dependencies**: None declared in `metadata.rb`.

**System package dependencies**:

- RHEL-family:
  - `python3`
  - `python3-pip`
  - `git`
  - `postgresql-server`
  - `postgresql-contrib`
  - `libpq-devel`
  - Initialization command: `postgresql-setup --initdb`
- Non-RHEL systems:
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

The FastAPI systemd unit declares `After=network.target postgresql.service`.

Ansible PostgreSQL tasks should use:

- `community.postgresql.postgresql_user`
- `community.postgresql.postgresql_db`
- `community.postgresql.postgresql_privs`, when an explicit privilege grant is required

## Credentials

**Detection Summary**: One database credential set detected across `cookbooks/fastapi-tutorial/recipes/default.rb`.

**Source**:

- **Provider**: Hardcoded in the Chef recipe; no Vault, CyberArk, Conjur, AWS Secrets Manager, Chef Vault, encrypted data bag, or environment-variable secret lookup detected
- **URL**: No secret-manager URL detected
- **Path**: No secret-manager path detected
- **Referenced data bags**: None

### PostgreSQL application credentials

- **Variable(s)**:
  - PostgreSQL user: `fastapi`
  - PostgreSQL password: hardcoded literal in the recipe; value omitted
  - Database: `fastapi_db`
  - Generated connection value: `DATABASE_URL` in `/opt/fastapi-tutorial/.env`
- **Inputs**:
  - `execute[create_db_user]` in `cookbooks/fastapi-tutorial/recipes/default.rb`
  - `file "#{node['fastapi_tutorial']['app_path']}/.env"` in `cookbooks/fastapi-tutorial/recipes/default.rb`
  - `node['fastapi_tutorial']['app_path']`, defined in `cookbooks/fastapi-tutorial/attributes/default.rb`
  - Known connection details: host `localhost`, database `fastapi_db`, user `fastapi`
- **Source file(s)**:
  - `cookbooks/fastapi-tutorial/recipes/default.rb:47-53`: creates the PostgreSQL user and database
  - `cookbooks/fastapi-tutorial/recipes/default.rb:57-66`: writes the connection URL to `.env`
  - `cookbooks/fastapi-tutorial/attributes/default.rb:1`: defines the application path
- **Current storage**: Hardcoded in the Chef recipe and rendered into a plaintext `.env` file
- **Usage context**: PostgreSQL authentication for the FastAPI application
- **Migration handling**:
  - Store the password in Ansible Vault or an approved AAP credential.
  - Pass the vaulted value to `community.postgresql.postgresql_user`.
  - Generate `DATABASE_URL` from Ansible variables without exposing the password in task output.
  - Do not print the complete `DATABASE_URL` in logs.
  - Consider changing `.env` mode to `0600`; use `0644` only when strict semantic equivalence is required.
  - The generated `.env` and `DATABASE_URL` are execution outputs, not operator-supplied credentials.

No TLS certificates, private keys, API keys, tokens, external secret-store connection strings, or reachable data-bag credentials were detected.

## Checks for the Migration

**Files to verify**:

- `/opt/fastapi-tutorial`
- `/opt/fastapi-tutorial/venv`
- `/opt/fastapi-tutorial/requirements.txt`
- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service`
- `/var/lib/pgsql/data/PG_VERSION` on RHEL-family systems
- Package-managed Debian-family PostgreSQL data path

**Service endpoints to check**:

- FastAPI: `0.0.0.0:8000`
- PostgreSQL: local package-default endpoint
- PostgreSQL Unix socket: package-default socket path

**Templates rendered**: None.

**Generated files**:

- `/opt/fastapi-tutorial/.env`: rendered once by an inline Chef `file` resource
- `/etc/systemd/system/fastapi-tutorial.service`: rendered once by an inline Chef `file` resource

## Pre-flight checks

```bash
# FastAPI instance: fastapi-tutorial
systemctl status fastapi-tutorial
systemctl is-enabled fastapi-tutorial
systemctl is-active fastapi-tutorial
systemctl cat fastapi-tutorial
systemctl show fastapi-tutorial --property=SubState,ActiveState,ExecStart
ss -tlnp | grep ':8000'
curl -I http://127.0.0.1:8000/
ps aux | grep '[u]vicorn app.main:app'

# FastAPI files and runtime
ls -ld /opt/fastapi-tutorial
ls -ld /opt/fastapi-tutorial/venv
test -x /opt/fastapi-tutorial/venv/bin/python
test -x /opt/fastapi-tutorial/venv/bin/pip
test -f /opt/fastapi-tutorial/requirements.txt
test -f /opt/fastapi-tutorial/.env
stat -c '%U:%G %a %n' /opt/fastapi-tutorial/.env
grep -E '^(PROJECT_NAME|API_VERSION)=' /opt/fastapi-tutorial/.env
grep -q '^DATABASE_URL=' /opt/fastapi-tutorial/.env
echo "DATABASE_URL key present"
grep -E 'WorkingDirectory=|Environment="PATH=|ExecStart=' \
  /etc/systemd/system/fastapi-tutorial.service

# PostgreSQL instance: postgresql
systemctl status postgresql
systemctl is-enabled postgresql
systemctl is-active postgresql
ss -tlnp | grep postgres
sudo -u postgres psql -tAc \
  "SELECT datname FROM pg_database WHERE datname = 'fastapi_db';"
sudo -u postgres psql -tAc \
  "SELECT rolname FROM pg_roles WHERE rolname = 'fastapi';"
sudo -u postgres psql -tAc \
  "SELECT pg_get_userbyid(datdba) FROM pg_database WHERE datname = 'fastapi_db';"

# Run the following application connectivity check with the approved secret
# supplied non-interactively by Ansible Vault or the AAP credential mechanism.
psql -h localhost -U fastapi -d fastapi_db -c "SELECT 1;"

# Logs
journalctl -u fastapi-tutorial -n 100 --no-pager
journalctl -u postgresql -n 100 --no-pager
journalctl -u fastapi-tutorial --since "15 minutes ago" --no-pager \
  | grep -E 'ERROR|Traceback|failed|Failed'

# Repository and dependency consistency
git -C /opt/fastapi-tutorial rev-parse --abbrev-ref HEAD
git -C /opt/fastapi-tutorial rev-parse HEAD
test -f /opt/fastapi-tutorial/requirements.txt
/opt/fastapi-tutorial/venv/bin/pip check
```

Expected results:

- `fastapi-tutorial` is enabled and active.
- `postgresql` is enabled and active.
- FastAPI listens on TCP port `8000`.
- The FastAPI HTTP endpoint is reachable; its exact status code depends on the repository routes.
- The process uses `/opt/fastapi-tutorial/venv/bin/uvicorn`.
- `fastapi_db` exists.
- The `fastapi` role exists and owns `fastapi_db`.
- The application credential connects successfully to `fastapi_db`.
- The PostgreSQL connectivity query returns one row containing `1`.
- The deployed repository corresponds to the configured `main` revision.
- `pip check` reports no broken dependencies.
- Migration logs do not expose the database password or full `DATABASE_URL`.