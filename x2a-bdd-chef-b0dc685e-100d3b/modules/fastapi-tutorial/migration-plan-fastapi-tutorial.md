---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys the FastAPI tutorial application from `https://github.com/dibanez/fastapi_tutorial.git` at `/opt/fastapi-tutorial`, creates a Python virtual environment, installs `requirements.txt`, provisions a local PostgreSQL database and user, writes a protected environment configuration, and runs the application through the `fastapi-tutorial` systemd service. The application listens on `0.0.0.0:8000`, and PostgreSQL uses its distribution default port on localhost.

## Service Type and Instances

**Service Type**: Application Server with a PostgreSQL database dependency

**Configured Instances**:

- **fastapi-tutorial**: FastAPI application service
  - Location/Path: `/opt/fastapi-tutorial`
  - Repository: `https://github.com/dibanez/fastapi_tutorial.git`
  - Revision: `main`
  - Virtual environment: `/opt/fastapi-tutorial/venv`
  - Systemd unit: `/etc/systemd/system/fastapi-tutorial.service`
  - Run user: `root`
  - Working directory: `/opt/fastapi-tutorial`
  - Startup command: `/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000`
  - Port/Socket: `8000/tcp`
  - Restart policy: `always`
  - Dependency: `postgresql.service`

- **postgresql**: Local PostgreSQL database service
  - Service: `postgresql`
  - Database: `fastapi_db`
  - Database user: `fastapi`
  - Database ownership: `fastapi`
  - Connection host: `localhost`
  - Port/Socket: PostgreSQL distribution default port; no explicit port override
  - Privileges: `fastapi` receives all privileges on `fastapi_db`

There are no collection attributes or `.each` iterations in the reachable recipe flow.

## File Structure

Only files used by the selected cookbook's reachable execution flow are listed. Repository data bags are not referenced by this cookbook.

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

No ERB templates are rendered. Configuration is written using inline `file` resources.

**Attributes:**
```text
cookbooks/fastapi-tutorial/attributes/default.rb
```

**Files:**
```text
```

No static files are deployed with `cookbook_file` or `remote_file`.

## Attributes

**Source file:**
```text
cookbooks/fastapi-tutorial/attributes/default.rb
```

| Attribute | Value | Ansible equivalent |
|---|---|---|
| `node['fastapi_tutorial']['app_path']` | `/opt/fastapi-tutorial` | `fastapi_app_path` |
| `node['fastapi_tutorial']['repository']` | `https://github.com/dibanez/fastapi_tutorial.git` | `fastapi_repository` |
| `node['fastapi_tutorial']['revision']` | `main` | `fastapi_revision` |
| `node['fastapi_tutorial']['service_port']` | `8000` | `fastapi_service_port` |

## Module Explanation

The cookbook performs operations in this order:

1. **Install platform-specific system packages** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - On Fedora/RHEL, install `python3`, `python3-pip`, `git`, `postgresql-server`, `postgresql-contrib`, and `libpq-devel`.
   - On Fedora/RHEL, run `postgresql-setup --initdb` only when `/var/lib/pgsql/data/PG_VERSION` is absent.
   - On non-Fedora/RHEL systems, install `python3`, `python3-pip`, `python3-venv`, `git`, `postgresql`, `postgresql-contrib`, and `libpq-dev`.
   - No explicit package versions are specified.
   - Resources: `package`, `execute[initialize_postgresql]`, and `package`.

2. **Create the application directory** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Create `/opt/fastapi-tutorial` recursively.
   - Set owner and group to `root`.
   - Set mode to `0755`.
   - Resource: `directory[node['fastapi_tutorial']['app_path']]`.

3. **Synchronize the Git repository** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Synchronize `https://github.com/dibanez/fastapi_tutorial.git`.
   - Check out revision `main` into `/opt/fastapi-tutorial`.
   - Resource: `git[node['fastapi_tutorial']['app_path']]`.

4. **Create the Python virtual environment** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Run `python3 -m venv /opt/fastapi-tutorial/venv`.
   - Create the environment only when `/opt/fastapi-tutorial/venv` does not exist.
   - Resource: `execute[create_venv]`.

5. **Install Python dependencies** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Run `/opt/fastapi-tutorial/venv/bin/pip install -r /opt/fastapi-tutorial/requirements.txt`.
   - Use `/opt/fastapi-tutorial` as the working directory.
   - Reproduce the Chef behavior of running the command on every convergence.
   - Resource: `execute[install_dependencies]`.

6. **Enable and start PostgreSQL** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Enable the `postgresql` service at boot.
   - Start the `postgresql` service immediately.
   - Map to a platform-specific service name only when required by the target distribution.
   - Resource: `service[postgresql]`.

7. **Create the PostgreSQL user, database, and privileges** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Create PostgreSQL user `fastapi`.
   - Create database `fastapi_db` owned by `fastapi`.
   - Grant all privileges on `fastapi_db` to `fastapi`.
   - Execute PostgreSQL administration as the operating-system user `postgres`.
   - Use `community.postgresql.postgresql_user`, `community.postgresql.postgresql_db`, and `community.postgresql.postgresql_privs` for idempotent Ansible behavior.
   - Use the protected database credential variable for the PostgreSQL user without exposing it in logs.
   - Resource: `execute[create_db_user]`.

8. **Write the application environment file** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Create `/opt/fastapi-tutorial/.env`.
   - Set owner and group to `root`.
   - Set mode to `0644`.
   - Write `PROJECT_NAME="FastAPI Tutorial"`.
   - Write `API_VERSION=1.0.0`.
   - Render `DATABASE_URL` using the protected database credential variable, host `localhost`, database user `fastapi`, and database `fastapi_db`.
   - Use `no_log: true` for tasks that could expose the credential.
   - Resource: `file[#{node['fastapi_tutorial']['app_path']}/.env]`.

9. **Create the systemd unit** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Create `/etc/systemd/system/fastapi-tutorial.service`.
   - Set owner and group to `root`.
   - Set mode to `0644`.
   - Configure description `FastAPI Tutorial Service`.
   - Start after `network.target` and `postgresql.service`.
   - Run as `root` with working directory `/opt/fastapi-tutorial`.
   - Set `PATH` to `/opt/fastapi-tutorial/venv/bin`.
   - Execute `/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000`.
   - Set `Restart=always`.
   - Configure `WantedBy=multi-user.target`.
   - Use `ansible.builtin.copy` or `ansible.builtin.template`; no Chef template file exists.
   - Resource: `file[/etc/systemd/system/#{service_name}.service]`.

10. **Reload systemd when the unit changes** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
    - Define `execute[systemd_reload]`.
    - Run `systemctl daemon-reload`.
    - Trigger the reload immediately when the `fastapi-tutorial.service` unit changes.
    - Resource: `execute[systemd_reload]`.

11. **Enable and start the FastAPI service** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
    - Enable the `fastapi-tutorial` service at boot.
    - Start the `fastapi-tutorial` service immediately.
    - Do not add restart notifications for application code, `.env`, or unit changes unless explicitly required by the migration implementation.
    - Resource: `service[service_name]`.

## Dependencies

**External cookbook dependencies**: None declared in the provided metadata.

**System package dependencies**:

- **Fedora/RHEL**: `python3`, `python3-pip`, `git`, `postgresql-server`, `postgresql-contrib`, `libpq-devel`
- **Non-Fedora/RHEL**: `python3`, `python3-pip`, `python3-venv`, `git`, `postgresql`, `postgresql-contrib`, `libpq-dev`

**Service dependencies**: `postgresql`, `fastapi-tutorial`

**Application dependency installation**:

- Requirements file: `/opt/fastapi-tutorial/requirements.txt`
- Installation target: `/opt/fastapi-tutorial/venv`

## Credentials

**Detection Summary**: 1 credential detected in 2 source locations. No data bag, Chef Vault, CyberArk, Conjur, or external secret-manager lookup is used by the reachable cookbook flow.

**Source**:
  - **Provider**: Hardcoded in the Chef cookbook
  - **URL**: None detected
  - **Path**: None detected
  - **Referenced data bags**: None

The repository catalog contains `nginx_secrets/site` and `nginx_sites` items, but none are referenced by `cookbooks/fastapi-tutorial/recipes/default.rb`.

### PostgreSQL database password

- **Variable(s)**: No Chef attribute variable is used. The credential is embedded in the PostgreSQL creation command and the `DATABASE_URL` value.
- **Inputs**:
  - PostgreSQL user: `fastapi`
  - Database: `fastapi_db`
  - Host: `localhost`
  - Connection string location: `/opt/fastapi-tutorial/.env`
  - Secret value: hardcoded in the Chef source; omitted from this plan
- **Source file(s)**:
  - `cookbooks/fastapi-tutorial/recipes/default.rb`, PostgreSQL creation command
  - `cookbooks/fastapi-tutorial/recipes/default.rb`, `.env` file content
- **Current storage**: Hardcoded plaintext in Chef recipe content
- **Usage context**:
  - PostgreSQL user authentication
  - Application database connection through `DATABASE_URL`
- **Migration storage**: Ansible Vault variable or AAP credential-backed variable
- **Migration usage**: Use the same protected variable when creating the PostgreSQL user and rendering `.env`; apply `no_log: true` to tasks that could expose it

No TLS certificate, private key, API key, token, environment-variable secret lookup, external database connection string, or secret-store authentication was detected.

## Checks for the Migration

**Files to verify**:

- `/opt/fastapi-tutorial/requirements.txt`
- `/opt/fastapi-tutorial/venv`
- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service`
- `/var/lib/pgsql/data/` on Fedora/RHEL
- Distribution-managed PostgreSQL data path on non-Fedora/RHEL systems
- Platform-configured PostgreSQL journal or log location

**Service endpoints to check**:

- `fastapi-tutorial`: `0.0.0.0:8000/tcp`
- `postgresql`: localhost on its configured default port
- Unix sockets: no explicit socket path configured

**Templates rendered**:

- None. The cookbook uses inline `file` resources for `.env` and the systemd unit.

## Pre-flight checks

### fastapi-tutorial instance

```bash
test -d /opt/fastapi-tutorial
test -f /opt/fastapi-tutorial/requirements.txt
test -x /opt/fastapi-tutorial/venv/bin/python
test -x /opt/fastapi-tutorial/venv/bin/pip
test -x /opt/fastapi-tutorial/venv/bin/uvicorn
test -f /opt/fastapi-tutorial/.env
stat -c '%a %U %G' /opt/fastapi-tutorial/.env
systemctl daemon-reload
systemctl status fastapi-tutorial
systemctl is-enabled fastapi-tutorial
systemctl is-active fastapi-tutorial
systemd-analyze verify /etc/systemd/system/fastapi-tutorial.service
ss -tlnp | grep ':8000'
curl -i http://127.0.0.1:8000/
curl -i http://127.0.0.1:8000/docs
journalctl -u fastapi-tutorial -n 100 --no-pager
pgrep -af 'uvicorn app.main:app'
/opt/fastapi-tutorial/venv/bin/python --version
/opt/fastapi-tutorial/venv/bin/pip check
```

Verify non-secret environment keys without printing the database credential:

```bash
grep -E '^(PROJECT_NAME|API_VERSION|DATABASE_URL)=' /opt/fastapi-tutorial/.env
```

Expected service configuration includes:

- `WorkingDirectory=/opt/fastapi-tutorial`
- `User=root`
- `ExecStart` using `/opt/fastapi-tutorial/venv/bin/uvicorn`
- Port `8000`
- `Restart=always`
- Dependency on `postgresql.service`

### postgresql instance

On Fedora/RHEL:

```bash
rpm -q python3 python3-pip git postgresql-server postgresql-contrib libpq-devel
test -f /var/lib/pgsql/data/PG_VERSION
```

On non-Fedora/RHEL systems:

```bash
dpkg -s python3 python3-pip python3-venv git postgresql postgresql-contrib libpq-dev
```

Verify the PostgreSQL service:

```bash
systemctl status postgresql
systemctl is-enabled postgresql
systemctl is-active postgresql
journalctl -u postgresql -n 100 --no-pager
```

Verify user `fastapi`:

```bash
sudo -u postgres psql -tAc "SELECT usename FROM pg_catalog.pg_user WHERE usename = 'fastapi';"
```

Expected result:

```text
fastapi
```

Verify database `fastapi_db`:

```bash
sudo -u postgres psql -tAc "SELECT datname FROM pg_database WHERE datname = 'fastapi_db';"
```

Expected result:

```text
fastapi_db
```

Verify database ownership:

```bash
sudo -u postgres psql -tAc "SELECT pg_catalog.pg_get_userbyid(datdba) FROM pg_database WHERE datname = 'fastapi_db';"
```

Expected result:

```text
fastapi
```

Verify connectivity without printing the password:

```bash
PGPASSWORD="$FASTAPI_DATABASE_PASSWORD" psql \
  -h localhost \
  -U fastapi \
  -d fastapi_db \
  -c "SELECT version();"
```

The command should return the PostgreSQL server version and exit successfully.

The final validation must confirm:

- PostgreSQL is enabled and active.
- User `fastapi` exists.
- Database `fastapi_db` exists and is owned by `fastapi`.
- `/opt/fastapi-tutorial/venv` exists.
- Python dependencies are installed.
- `/opt/fastapi-tutorial/.env` exists with mode `0644`.
- `fastapi-tutorial.service` is enabled and active.
- TCP port `8000` is listening.
- The FastAPI endpoint responds successfully.