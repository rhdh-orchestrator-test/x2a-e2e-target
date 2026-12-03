---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys one FastAPI application from `https://github.com/dibanez/fastapi_tutorial.git` at revision `main`. It installs Python, Git, PostgreSQL, and PostgreSQL development libraries; creates a Python virtual environment; installs dependencies from `requirements.txt`; creates the `fastapi` PostgreSQL role and `fastapi_db` database; writes an environment file containing the database connection string; and runs the application as the `fastapi-tutorial` systemd service on port `8000`.

## Service Type and Instances

**Service Type**: Application Server with a PostgreSQL database dependency

**Configured Instances**:

- **fastapi-tutorial**: FastAPI application server
  - Application Path: `/opt/fastapi-tutorial`
  - Repository: `https://github.com/dibanez/fastapi_tutorial.git`
  - Revision: `main`
  - Virtual Environment: `/opt/fastapi-tutorial/venv`
  - Application Command: `/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app`
  - Bind Address: `0.0.0.0`
  - Port: `8000`
  - Run User: `root`
  - Working Directory: `/opt/fastapi-tutorial`
  - Restart Policy: `always`
  - Systemd Unit: `/etc/systemd/system/fastapi-tutorial.service`
  - Dependency: `postgresql.service`

- **postgresql**: Local PostgreSQL database service
  - Service Name: `postgresql`
  - Role: `fastapi`
  - Database: `fastapi_db`
  - Database Owner: `fastapi`
  - Connection Host: `localhost`
  - Connection Port/Socket: Distribution-managed PostgreSQL endpoint; no explicit socket path or port is configured

The cookbook does not contain collection attributes or `.each` loops. There are no repeated application, database, or service instances to expand.

## File Structure

Only files present in the supplied execution tree and directory listing are included.

**Recipes:**
```text
recipes/default.rb
```

**Providers:**
```text
```

No custom resources or provider files are used.

**Templates:**
```text
```

No `.erb` templates are rendered. The `.env` file and systemd unit are created using inline Chef `file` resources.

**Attributes:**
```text
attributes/default.rb
```

**Files:**
```text
```

No static files are deployed with `cookbook_file` or `remote_file`.

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Evaluates the platform family using `platform_family?('fedora', 'rhel')`.
   - On Fedora/RHEL, installs `python3`, `python3-pip`, `git`, `postgresql-server`, `postgresql-contrib`, and `libpq-devel`.
   - On Fedora/RHEL, runs `postgresql-setup --initdb` only when `/var/lib/pgsql/data/PG_VERSION` does not exist.
   - On non-Fedora/RHEL platforms, installs `python3`, `python3-pip`, `python3-venv`, `git`, `postgresql`, `postgresql-contrib`, and `libpq-dev`.
   - Creates `/opt/fastapi-tutorial` with owner `root`, group `root`, mode `0755`, and recursive directory creation.
   - Synchronizes `https://github.com/dibanez/fastapi_tutorial.git` at revision `main` into `/opt/fastapi-tutorial`.
   - Creates `/opt/fastapi-tutorial/venv` with `python3 -m venv`, guarded by the virtual-environment path.
   - Installs dependencies using `/opt/fastapi-tutorial/venv/bin/pip install -r /opt/fastapi-tutorial/requirements.txt` with `/opt/fastapi-tutorial` as the working directory.
   - Enables and starts the `postgresql` service.
   - Creates the PostgreSQL role `fastapi` with password `fastapi_password`.
   - Creates the `fastapi_db` database owned by `fastapi`.
   - Grants all privileges on `fastapi_db` to `fastapi`.
   - Writes `/opt/fastapi-tutorial/.env` with owner `root`, group `root`, and mode `0644`.
   - Writes `/etc/systemd/system/fastapi-tutorial.service` with owner `root`, group `root`, and mode `0644`.
   - The systemd unit starts after `network.target` and `postgresql.service`, runs as `root`, uses `/opt/fastapi-tutorial` as its working directory, and starts Uvicorn on `0.0.0.0:8000`.
   - The systemd unit uses `Restart=always` and is enabled through `multi-user.target`.
   - Reloads systemd with `systemctl daemon-reload` immediately when the unit file changes.
   - Enables and starts the `fastapi-tutorial` service.
   - Iterations: None. The recipe has no `.each` loops.

### Resource execution order

1. `package` resources for the applicable platform package set.
2. `execute[initialize_postgresql]` on Fedora/RHEL when `/var/lib/pgsql/data/PG_VERSION` is absent.
3. `directory[node['fastapi_tutorial']['app_path']]`.
4. `git[node['fastapi_tutorial']['app_path']]` with action `sync`.
5. `execute[create_venv]`.
6. `execute[install_dependencies]`.
7. `service[postgresql]` with enable and start actions.
8. `execute[create_db_user]`, including role, database, and privilege commands.
9. `file[/opt/fastapi-tutorial/.env]`.
10. `file[/etc/systemd/system/fastapi-tutorial.service]`.
11. `execute[systemd_reload]` with action `nothing`, notified immediately when the systemd unit changes.
12. `service[fastapi-tutorial]` with enable and start actions.

### Generated configuration

The `.env` file contains:

```dotenv
PROJECT_NAME="FastAPI Tutorial"
API_VERSION=1.0.0
DATABASE_URL=postgresql://fastapi:fastapi_password@localhost/fastapi_db
```

The systemd unit contains:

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

### Attribute notes

The migration plan documents these attributes from `cookbooks/fastapi-tutorial/attributes/default.rb`:

| Chef attribute | Documented value | Ansible equivalent |
|---|---|---|
| `node['fastapi_tutorial']['app_path']` | `/opt/fastapi-tutorial` | `fastapi_tutorial_app_path` |
| `node['fastapi_tutorial']['repository']` | `https://github.com/dibanez/fastapi_tutorial.git` | `fastapi_tutorial_repository` |
| `node['fastapi_tutorial']['revision']` | `main` | `fastapi_tutorial_revision` |
| `node['fastapi_tutorial']['service_port']` | `8000` | `fastapi_tutorial_service_port` |

The supplied structured analysis does not include the contents of `cookbooks/fastapi-tutorial/attributes/default.rb`; therefore, the attribute definitions and values are not independently verified. The documented defaults are:

```yaml
fastapi_tutorial_app_path: /opt/fastapi-tutorial
fastapi_tutorial_repository: https://github.com/dibanez/fastapi_tutorial.git
fastapi_tutorial_revision: main
fastapi_tutorial_service_port: 8000
```

The database username, database name, and password are documented as hardcoded recipe values rather than attributes.

The execution analysis resolves the dynamic service name to `fastapi-tutorial`, but does not show the assignment that defines `service_name`. Confirm the assignment in `cookbooks/fastapi-tutorial/recipes/default.rb` or the analyzed attributes before implementation.

## Dependencies

**External cookbook dependencies**: None listed in the supplied metadata.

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

The `fastapi-tutorial` systemd unit declares `After=network.target postgresql.service`.

## Credentials

**Detection Summary**: 1 database credential detected in `cookbooks/fastapi-tutorial/recipes/default.rb`. The credential is used to create the PostgreSQL role and is written into the application environment file and database connection string.

**Source**:
  - **Provider**: Hardcoded in the Chef recipe
  - **URL**: None
  - **Path**: None

### PostgreSQL application password

- **Variable(s)**: No Chef attribute variable; literal password is `fastapi_password`
- **Source file(s)**:
  - `cookbooks/fastapi-tutorial/recipes/default.rb`
- **Current storage**: Hardcoded in an `execute` command and inline `.env` content
- **Usage context**:
  - Sets the password for PostgreSQL role `fastapi`
  - Appears in `DATABASE_URL`
  - Connects the application to `fastapi_db` on `localhost`

Related database values are:

```text
PostgreSQL user: fastapi
PostgreSQL password: fastapi_password
Database: fastapi_db
DATABASE_URL: postgresql://fastapi:fastapi_password@localhost/fastapi_db
```

For Ansible, store the password in Ansible Vault or an AAP credential-backed variable. Do not store it in plaintext in defaults, public variables, or unencrypted task files. The migrated `.env` file should preferably use mode `0600` rather than the source mode `0644`, unless compatibility with the original permissions is mandatory.

No data bags, Chef Vault, CyberArk, Conjur, HashiCorp Vault, AWS Secrets Manager, environment-variable secret lookup, TLS certificate, private key, or API token references were detected.

## Checks for the Migration

**Files to verify**:

- `/opt/fastapi-tutorial`
- `/opt/fastapi-tutorial/requirements.txt`
- `/opt/fastapi-tutorial/venv`
- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service`
- `/var/lib/pgsql/data/PG_VERSION` on Fedora/RHEL systems

**Database objects to verify**:

- PostgreSQL role `fastapi`
- PostgreSQL database `fastapi_db`
- Database owner `fastapi`
- All privileges on `fastapi_db` granted to `fastapi`

**Service endpoints to check**:

- FastAPI: `0.0.0.0:8000`
- PostgreSQL: local PostgreSQL service using `localhost` in `DATABASE_URL`
- Unix sockets: no explicit socket path configured

**Templates rendered**:

- `/opt/fastapi-tutorial/.env` — inline content, rendered once
- `/etc/systemd/system/fastapi-tutorial.service` — inline systemd content, rendered once

No `.erb` templates are rendered.

## Pre-flight checks:

### Application instance: `fastapi-tutorial`

```bash
# Verify required executables
command -v python3
command -v git
command -v psql

# Verify application checkout
test -d /opt/fastapi-tutorial
test -f /opt/fastapi-tutorial/requirements.txt
git -C /opt/fastapi-tutorial rev-parse --abbrev-ref HEAD
git -C /opt/fastapi-tutorial remote -v

# Verify virtual environment
test -x /opt/fastapi-tutorial/venv/bin/python
test -x /opt/fastapi-tutorial/venv/bin/pip
/opt/fastapi-tutorial/venv/bin/python --version
/opt/fastapi-tutorial/venv/bin/pip check

# Verify environment file without exposing its contents
test -f /opt/fastapi-tutorial/.env
stat -c '%U:%G %a %n' /opt/fastapi-tutorial/.env
grep '^PROJECT_NAME="FastAPI Tutorial"$' /opt/fastapi-tutorial/.env
grep '^API_VERSION=1.0.0$' /opt/fastapi-tutorial/.env
grep '^DATABASE_URL=' /opt/fastapi-tutorial/.env

# Verify systemd unit
test -f /etc/systemd/system/fastapi-tutorial.service
systemd-analyze verify /etc/systemd/system/fastapi-tutorial.service
grep '^Description=FastAPI Tutorial Service$' /etc/systemd/system/fastapi-tutorial.service
grep '^After=network.target postgresql.service$' /etc/systemd/system/fastapi-tutorial.service
grep '^User=root$' /etc/systemd/system/fastapi-tutorial.service
grep '^WorkingDirectory=/opt/fastapi-tutorial$' /etc/systemd/system/fastapi-tutorial.service
grep 'ExecStart=/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000' \
  /etc/systemd/system/fastapi-tutorial.service
grep '^Restart=always$' /etc/systemd/system/fastapi-tutorial.service

# Verify fastapi-tutorial service
systemctl daemon-reload
systemctl status fastapi-tutorial
systemctl is-enabled fastapi-tutorial
systemctl is-active fastapi-tutorial
ps aux | grep '[u]vicorn app.main:app'

# Verify the FastAPI listener and HTTP endpoint
ss -tlnp | grep ':8000'
lsof -iTCP:8000 -sTCP:LISTEN
curl -I http://127.0.0.1:8000/

# Review application logs
journalctl -u fastapi-tutorial --no-pager -n 100
```

The HTTP check should return an application response rather than a connection failure. A `404 Not Found` still confirms that Uvicorn is reachable.

### Database instance: `postgresql`

```bash
# Verify PostgreSQL service
systemctl status postgresql
systemctl is-enabled postgresql
systemctl is-active postgresql

# Verify PostgreSQL is accepting local connections
sudo -u postgres pg_isready

# Verify the fastapi role
sudo -u postgres psql -tAc \
  "SELECT rolname FROM pg_roles WHERE rolname = 'fastapi';"

# Verify the fastapi_db database and owner
sudo -u postgres psql -tAc \
  "SELECT datname, pg_catalog.pg_get_userbyid(datdba) \
   FROM pg_database WHERE datname = 'fastapi_db';"

sudo -u postgres psql -d fastapi_db -tAc \
  "SELECT pg_catalog.pg_get_userbyid(datdba);"

# Verify the application role can connect
PGPASSWORD='fastapi_password' psql \
  -h localhost \
  -U fastapi \
  -d fastapi_db \
  -c "SELECT current_user, current_database();"

# Review PostgreSQL logs
journalctl -u postgresql --no-pager -n 100
```

Expected database results:

- Role: `fastapi`
- Database: `fastapi_db`
- Database owner: `fastapi`
- Connection succeeds using the configured application password

### Platform-specific PostgreSQL initialization

On Fedora/RHEL:

```bash
test -f /var/lib/pgsql/data/PG_VERSION
```

On non-Fedora/RHEL platforms, verify the distribution-managed PostgreSQL data directory through the active `postgresql` service rather than assuming the Fedora/RHEL path.

### Combined service log review

```bash
journalctl -u fastapi-tutorial --no-pager -n 100
journalctl -u fastapi-tutorial --no-pager -n 100 | \
  grep -iE 'error|exception|traceback'
```