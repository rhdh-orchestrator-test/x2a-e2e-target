---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys one FastAPI application from the `main` branch of `https://github.com/dibanez/fastapi_tutorial.git` to `/opt/fastapi-tutorial`, with a Python virtual environment at `/opt/fastapi-tutorial/venv` and an intended systemd service named `fastapi-tutorial` listening on port `8000`. It installs Python, Git, PostgreSQL, and PostgreSQL development packages; initializes and starts PostgreSQL; creates the `fastapi` role and `fastapi_db` database; writes an application environment file; and starts the FastAPI service. The PostgreSQL password is hardcoded in the Chef source and must be replaced by an Ansible-managed secret. The resolved directory metadata, environment-file contents, systemd values, PostgreSQL host, and `service_name` require confirmation from source-level analysis because they are not fully verifiable from the supplied structured analysis.

## Service Type and Instances

**Service Type**: Application Server with a PostgreSQL database dependency

**Configured Instances**:

- **fastapi-tutorial**: FastAPI application instance
  - Location/Path: `/opt/fastapi-tutorial`
  - Repository: `https://github.com/dibanez/fastapi_tutorial.git`
  - Revision: `main`
  - Virtual environment: `/opt/fastapi-tutorial/venv`
  - Systemd unit: `/etc/systemd/system/fastapi-tutorial.service` *(resolved value requires source confirmation)*
  - Service user: `root` *(requires source confirmation)*
  - Working directory: `/opt/fastapi-tutorial` *(requires source confirmation)*
  - Process command: `/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000` *(requires source confirmation)*
  - Listen address: `0.0.0.0` *(requires source confirmation)*
  - Listen port: `8000`
  - Restart policy: `always` *(requires source confirmation)*
  - Startup dependency: `network.target` and `postgresql.service` *(requires source confirmation)*

The cookbook has no `.each` loops, collection attributes, or multiple application instances.

**PostgreSQL database configuration**:

- PostgreSQL service: `postgresql`
- Database role: `fastapi`
- Database name: `fastapi_db`
- Database owner: `fastapi`
- Database privilege: `ALL` on `fastapi_db`
- PostgreSQL connection host: `localhost` *(requires source confirmation)*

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

No ERB templates are used. Configuration is written by inline Chef `file` resources.

**Attributes:**
```text
cookbooks/fastapi-tutorial/attributes/default.rb
```

**Files:**
```text
```

No static files are deployed with `cookbook_file` or `remote_file`.

**Data bags:**

No data bag is referenced by the reachable execution flow. The repository catalog contains `nginx_secrets/site` and the following unrelated `nginx_sites` items:

- `nginx_sites/ci.cluster.local`
- `nginx_sites/status.cluster.local`
- `nginx_sites/test.cluster.local`

These items are not dependencies of `fastapi-tutorial` and must not be migrated with it.

## Module Explanation

The cookbook performs operations in this order:

### 1. `default` (`cookbooks/fastapi-tutorial/recipes/default.rb`)

The recipe has no `include_recipe` calls and branches based on `platform_family?('fedora', 'rhel')`.

- On RHEL/Fedora, install:
  - `python3`
  - `python3-pip`
  - `git`
  - `postgresql-server`
  - `postgresql-contrib`
  - `libpq-devel`
- Run `postgresql-setup --initdb` using `execute[initialize_postgresql]`.
- Skip PostgreSQL initialization when `/var/lib/pgsql/data/PG_VERSION` exists.
- On non-RHEL/Fedora platforms, install:
  - `python3`
  - `python3-pip`
  - `python3-venv`
  - `git`
  - `postgresql`
  - `postgresql-contrib`
  - `libpq-dev`
- The Ubuntu/Debian-style package branch is the applicable branch for supported Ubuntu systems.

### 2. `default` (`cookbooks/fastapi-tutorial/recipes/default.rb`)

Create the application directory with `directory[node['fastapi_tutorial']['app_path']]`.

- Resolved path: `/opt/fastapi-tutorial`
- Intended owner: `root` *(requires source confirmation)*
- Intended group: `root` *(requires source confirmation)*
- Intended mode: `0755` *(requires source confirmation)*
- Recursive creation: enabled *(requires source confirmation)*

### 3. `default` (`cookbooks/fastapi-tutorial/recipes/default.rb`)

Synchronize the application source using `git[node['fastapi_tutorial']['app_path']]`.

- Destination: `/opt/fastapi-tutorial`
- Repository: `https://github.com/dibanez/fastapi_tutorial.git`
- Revision: `main`
- Action: `sync`

The application directory must exist before the Git synchronization task runs.

### 4. `default` (`cookbooks/fastapi-tutorial/recipes/default.rb`)

Create the Python virtual environment using `execute[create_venv]`.

- Command: `python3 -m venv /opt/fastapi-tutorial/venv`
- Skip execution when `/opt/fastapi-tutorial/venv` exists.

### 5. `default` (`cookbooks/fastapi-tutorial/recipes/default.rb`)

Install Python dependencies using `execute[install_dependencies]`.

- Command: `/opt/fastapi-tutorial/venv/bin/pip install -r /opt/fastapi-tutorial/requirements.txt`
- Working directory: `/opt/fastapi-tutorial`
- Action: `run`
- No `creates` guard is configured.
- Chef therefore runs this command on every convergence.
- The Ansible migration must preserve this always-run behavior unless a change-triggered implementation is explicitly approved.

### 6. `default` (`cookbooks/fastapi-tutorial/recipes/default.rb`)

Enable and start PostgreSQL using `service[postgresql]`.

- Service name: `postgresql`
- Actions: `enable`, `start`

The migration must not replace this with a version-specific PostgreSQL unit unless platform testing proves that replacement is required.

### 7. `default` (`cookbooks/fastapi-tutorial/recipes/default.rb`)

Create the PostgreSQL role and database using `execute[create_db_user]`.

The command runs as the PostgreSQL administrative user through `sudo -u postgres psql` and attempts to:

1. Create PostgreSQL role `fastapi` with a password.
2. Create database `fastapi_db` owned by `fastapi`.
3. Grant `ALL` privileges on `fastapi_db` to `fastapi`.

The Chef command appends `|| true` to each SQL command, allowing convergence to continue when the role, database, or grant already exists.

The Ansible implementation should use idempotent PostgreSQL modules:

- `community.postgresql.postgresql_user` for role `fastapi`
- `community.postgresql.postgresql_db` for database `fastapi_db` owned by `fastapi`
- `community.postgresql.postgresql_privs` for `ALL` privileges on `fastapi_db`

Use `become: true` and `become_user: postgres`. The password must be supplied through Ansible Vault, an AAP credential, or an approved external secret manager.

### 8. `default` (`cookbooks/fastapi-tutorial/recipes/default.rb`)

Write the application environment file using `file[#{node['fastapi_tutorial']['app_path']}/.env]`.

- Resolved destination: `/opt/fastapi-tutorial/.env` *(requires source confirmation)*
- Intended owner: `root` *(requires source confirmation)*
- Intended group: `root` *(requires source confirmation)*
- Intended mode: `0644` *(requires source confirmation)*
- Intended keys:
  - `PROJECT_NAME`
  - `API_VERSION`
  - `DATABASE_URL`
- `DATABASE_URL` uses PostgreSQL role `fastapi`, host `localhost`, and database `fastapi_db` *(host and exact source-level values require confirmation)*

The database password must be injected from a protected Ansible secret variable and must not be embedded in the playbook or exposed in logs. A stricter mode such as `0600` may be considered as a security improvement, but changing from the Chef mode requires explicit approval.

### 9. `default` (`cookbooks/fastapi-tutorial/recipes/default.rb`)

Write the systemd unit using `file[/etc/systemd/system/#{service_name}.service]`.

The plan currently resolves the service name and unit path as:

- Service name: `fastapi-tutorial` *(requires confirmation of `service_name`)*
- Unit path: `/etc/systemd/system/fastapi-tutorial.service` *(requires confirmation of `service_name`)*

The intended unit configuration is:

- Description: `FastAPI Tutorial Service`
- After: `network.target postgresql.service`
- Type: `simple`
- User: `root`
- Working directory: `/opt/fastapi-tutorial`
- Environment path: `/opt/fastapi-tutorial/venv/bin`
- ExecStart: `/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000`
- Restart: `always`
- WantedBy: `multi-user.target`

The intended file owner is `root`, group is `root`, and mode is `0644`; these values require source confirmation.

The file notifies `execute[systemd_reload]` immediately after it changes.

### 10. `default` (`cookbooks/fastapi-tutorial/recipes/default.rb`)

Reload systemd using `execute[systemd_reload]`.

- Command: `systemctl daemon-reload`
- Action: `nothing`
- Runs only when notified by the systemd unit file resource.

The Ansible equivalent is a handler that performs a systemd daemon reload.

### 11. `default` (`cookbooks/fastapi-tutorial/recipes/default.rb`)

Enable and start the FastAPI service using `service[service_name]`.

The resolved service name is `fastapi-tutorial`, but the `service_name` attribute must be confirmed from source-level analysis.

- Actions: `enable`, `start`
- The service must start after:
  - The application source tree exists
  - The virtual environment exists
  - Python dependencies are installed
  - PostgreSQL is started
  - Role `fastapi` exists
  - Database `fastapi_db` exists
  - The environment file exists
  - The systemd unit exists
  - systemd has been reloaded

## Dependencies

**External cookbook dependencies**: None declared or used.

**System package dependencies**:

RHEL/Fedora:

- `python3`
- `python3-pip`
- `git`
- `postgresql-server`
- `postgresql-contrib`
- `libpq-devel`

Ubuntu/Debian-style branch:

- `python3`
- `python3-pip`
- `python3-venv`
- `git`
- `postgresql`
- `postgresql-contrib`
- `libpq-dev`

**Service dependencies**:

- `postgresql`
- `fastapi-tutorial` *(service name requires source confirmation)*

**Runtime dependency**:

- Python package requirements from `/opt/fastapi-tutorial/requirements.txt`
- Uvicorn executable at `/opt/fastapi-tutorial/venv/bin/uvicorn`

## Credentials

**Detection Summary**: 1 hardcoded database credential detected in 1 recipe. The same credential is consumed by the generated `.env` database connection string. No Chef data bags, Chef Vault items, CyberArk integration, Conjur integration, or environment-variable secret lookups were found.

**Source**:

- **Provider**: Hardcoded in Chef source; migrate to Ansible Vault, an AAP credential, or an approved external secret manager
- **URL**: None
- **Path**: None; the credential is embedded in the PostgreSQL role-creation command and generated database connection string

### PostgreSQL application password

- **Variable(s)**:
  - No Chef attribute variable is used for the password.
  - PostgreSQL role: `fastapi`
  - Ansible replacement variable: `fastapi_db_password`
  - Consuming connection variable: `DATABASE_URL`
- **Inputs**:
  - PostgreSQL role: `fastapi`
  - Database: `fastapi_db`
  - Host: `localhost` *(requires source confirmation)*
  - Connection scheme: `postgresql`
  - Password: hardcoded in Chef source; value intentionally omitted
- **Source file(s)**:
  - `cookbooks/fastapi-tutorial/recipes/default.rb:47-54`: creates the PostgreSQL role and database
  - `cookbooks/fastapi-tutorial/recipes/default.rb:57-66`: writes the `.env` file
  - `cookbooks/fastapi-tutorial/attributes/default.rb`: does not define a password attribute
- **Current storage**: Hardcoded in the Chef recipe
- **Usage context**:
  - PostgreSQL role authentication
  - Application database connection through `/opt/fastapi-tutorial/.env`
- **Secret origin**: Currently supplied as a hardcoded Chef value. During migration, retrieve it from Ansible Vault, an AAP credential, or an approved external secret manager.
- **Migration requirement**:
  - Use the same protected secret variable for the PostgreSQL role task and generated `DATABASE_URL`.
  - Use `no_log: true` on tasks that handle or render the secret where appropriate.
  - Do not print the password during validation or troubleshooting.

No TLS certificate, private key, API key, token, Chef Vault item, CyberArk lookup, or secret-related attribute namespace was detected in the selected cookbook.

## Checks for the Migration

**Files to verify**:

- `/opt/fastapi-tutorial`
- `/opt/fastapi-tutorial/requirements.txt`
- `/opt/fastapi-tutorial/venv`
- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service`
- RHEL/Fedora PostgreSQL data directory: `/var/lib/pgsql/data`
- Ubuntu/Debian PostgreSQL data directory: distribution-managed PostgreSQL data directory

**Service endpoints to check**:

- FastAPI instance `fastapi-tutorial`: `0.0.0.0:8000`
- PostgreSQL service `postgresql`: platform-default local listener accessed using host `localhost` *(host requires source confirmation)*
- Unix sockets: no explicit socket path is configured by the cookbook

**Templates rendered**:

None. The cookbook uses inline `file` resources:

- `/opt/fastapi-tutorial/.env`: rendered once
- `/etc/systemd/system/fastapi-tutorial.service`: rendered once *(unit path requires confirmation of `service_name`)*

## Pre-flight checks

Run these checks after the Ansible migration.

### FastAPI instance `fastapi-tutorial`

```bash
systemctl status fastapi-tutorial
systemctl is-enabled fastapi-tutorial
systemctl is-active fastapi-tutorial
```

Expected result:

- The `fastapi-tutorial` unit exists.
- The unit is enabled and active.
- The service name and unit path match the confirmed `service_name` source definition.

### PostgreSQL service `postgresql`

```bash
systemctl status postgresql
systemctl is-enabled postgresql
systemctl is-active postgresql
```

Expected result:

- The `postgresql` unit exists.
- PostgreSQL is enabled and active.

### Application files and virtual environment

```bash
ls -ld /opt/fastapi-tutorial
ls -l /opt/fastapi-tutorial/requirements.txt
ls -ld /opt/fastapi-tutorial/venv
test -x /opt/fastapi-tutorial/venv/bin/python
test -x /opt/fastapi-tutorial/venv/bin/pip
test -x /opt/fastapi-tutorial/venv/bin/uvicorn
```

Expected result:

- The application directory exists.
- The Git checkout contains `requirements.txt`.
- The virtual environment exists.
- Python, pip, and uvicorn executables are available.
- Confirm the directory ownership, group, mode, and recursive behavior against the source before enforcing them.

### Application configuration

Do not print the password while inspecting the environment file.

```bash
grep '^PROJECT_NAME=' /opt/fastapi-tutorial/.env
grep '^API_VERSION=' /opt/fastapi-tutorial/.env
grep '^DATABASE_URL=' /opt/fastapi-tutorial/.env | sed 's#://[^:]*:[^@]*@#://<redacted>:<redacted>@#'
stat -c '%U:%G %a %n' /opt/fastapi-tutorial/.env
```

Expected result:

- `PROJECT_NAME` is `FastAPI Tutorial` if confirmed from the source.
- `API_VERSION` is `1.0.0` if confirmed from the source.
- `DATABASE_URL` references the `fastapi` role, `localhost`, and `fastapi_db` without exposing the password.
- The file ownership and mode match the approved migration policy.
- The literal secret value is not displayed.

### PostgreSQL role and database

```bash
sudo -u postgres psql -d postgres -c "SELECT 1;"
sudo -u postgres psql -d postgres -c "SELECT rolname FROM pg_roles WHERE rolname = 'fastapi';"
sudo -u postgres psql -d postgres -c "SELECT datname, pg_get_userbyid(datdba) FROM pg_database WHERE datname = 'fastapi_db';"
sudo -u postgres psql -d fastapi_db -c "SELECT current_database(), current_user;"
```

Expected result:

- PostgreSQL accepts local administrative connections.
- Role `fastapi` exists.
- Database `fastapi_db` exists and is owned by `fastapi`.
- A connection to `fastapi_db` succeeds.

### FastAPI systemd unit

```bash
systemd-analyze verify /etc/systemd/system/fastapi-tutorial.service
systemctl cat fastapi-tutorial
systemctl show fastapi-tutorial --property=ExecStart,WorkingDirectory,User,Restart
```

Expected values, after confirming the source-level `service_name` and unit contents:

- `WorkingDirectory=/opt/fastapi-tutorial`
- `User=root`
- `Restart=always`
- `ExecStart` uses `/opt/fastapi-tutorial/venv/bin/uvicorn`
- Uvicorn binds to `0.0.0.0` on port `8000`
- The unit starts after `network.target` and `postgresql.service`

### FastAPI endpoint and port

```bash
curl -I http://127.0.0.1:8000/
curl -sS http://127.0.0.1:8000/ -o /dev/null -w 'HTTP status: %{http_code}\n'
ss -ltnp | grep ':8000'
```

Expected result:

- The `fastapi-tutorial` process responds over HTTP.
- The endpoint returns an HTTP response rather than a connection failure.
- A process is listening on TCP port `8000`.

### PostgreSQL connectivity from the application host

```bash
sudo -u postgres psql -h localhost -d fastapi_db -c "SELECT version();"
```

Expected result:

- PostgreSQL accepts a connection using the configured local host.
- Database `fastapi_db` is available.
- No secret value is printed.

### Logs

```bash
journalctl -u fastapi-tutorial --no-pager -n 100
journalctl -u postgresql --no-pager -n 100
journalctl -u fastapi-tutorial -f
```

Check for:

- Python import errors
- Missing dependencies
- Invalid `DATABASE_URL`
- PostgreSQL authentication failures
- Port `8000` bind failures
- Systemd restart loops
- Accidental logging of the database password