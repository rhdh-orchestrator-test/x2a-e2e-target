---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys the FastAPI Tutorial application from `https://github.com/dibanez/fastapi_tutorial.git` at revision `main` under `/opt/fastapi-tutorial`. It installs platform-specific Python, Git, PostgreSQL, and development packages; initializes and starts PostgreSQL; creates the `fastapi` PostgreSQL user and `fastapi_db` database; creates a Python virtual environment; installs `requirements.txt`; writes an inline `.env` file containing the application database URL; and manages the `fastapi-tutorial` systemd service running Uvicorn on `0.0.0.0:8000`. The PostgreSQL password is currently hardcoded and must be migrated to Ansible Vault or an approved secret provider.

## Service Type and Instances

**Service Type**: Application Server backed by a PostgreSQL database

**Configured Instances**:

- **fastapi-tutorial**: FastAPI application served by Uvicorn and backed by PostgreSQL
  - Location/Path: `/opt/fastapi-tutorial`
  - Git repository: `https://github.com/dibanez/fastapi_tutorial.git`
  - Git revision: `main`
  - Virtual environment: `/opt/fastapi-tutorial/venv`
  - Dependency file: `/opt/fastapi-tutorial/requirements.txt`
  - Environment file: `/opt/fastapi-tutorial/.env`
  - Systemd unit: `/etc/systemd/system/fastapi-tutorial.service`
  - Service user: `root`
  - Working directory: `/opt/fastapi-tutorial`
  - Application command: `/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000`
  - Port/Socket: TCP `8000` on `0.0.0.0`; PostgreSQL uses default TCP port `5432` and its platform-default local socket
  - Restart policy: `Restart=always`
  - Database: `fastapi_db`
  - Database user: `fastapi`
  - Database host: `localhost`
  - Database URL: `postgresql://fastapi:fastapi_password@localhost/fastapi_db`

## File Structure

**MANDATORY: Preserve this section from the original plan.**

```text
cookbooks/fastapi-tutorial/
├── attributes/
│   └── default.rb
├── recipes/
│   └── default.rb
├── providers/
├── templates/
└── files/
```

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

No ERB templates are rendered. Both configuration files are created using inline Chef `file` resources.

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
   - Selects the package set based on whether the platform family is Fedora/RHEL or another supported platform.
   - On Fedora/RHEL, installs `python3`, `python3-pip`, `git`, `postgresql-server`, `postgresql-contrib`, and `libpq-devel`.
   - On non-Fedora/RHEL systems, including Ubuntu, installs `python3`, `python3-pip`, `python3-venv`, `git`, `postgresql`, `postgresql-contrib`, and `libpq-dev`.
   - On Fedora/RHEL, runs `postgresql-setup --initdb` only when `/var/lib/pgsql/data/PG_VERSION` does not exist.
   - Does not install both platform-specific package sets on the same host.

2. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Creates `/opt/fastapi-tutorial` recursively with owner `root`, group `root`, and mode `0755`.
   - Uses the `directory[node['fastapi_tutorial']['app_path']]` resource.

3. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Synchronizes `https://github.com/dibanez/fastapi_tutorial.git` at revision `main` into `/opt/fastapi-tutorial`.
   - Uses the `git[node['fastapi_tutorial']['app_path']]` resource.
   - Completes before the virtual environment and dependency installation tasks.

4. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Creates the virtual environment with:
     ```bash
     python3 -m venv /opt/fastapi-tutorial/venv
     ```
   - Uses `execute[create_venv]`.
   - Runs only when `/opt/fastapi-tutorial/venv` does not exist.

5. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Installs application dependencies with:
     ```bash
     /opt/fastapi-tutorial/venv/bin/pip install -r /opt/fastapi-tutorial/requirements.txt
     ```
   - Uses working directory `/opt/fastapi-tutorial`.
   - Uses `execute[install_dependencies]`.
   - Runs after repository synchronization and virtual environment creation.

6. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Enables and starts the `postgresql` service.
   - Uses `service[postgresql]`.
   - Ensures PostgreSQL is running before database provisioning.

7. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Executes PostgreSQL commands as the `postgres` operating-system user:
     ```bash
     sudo -u postgres psql -c "CREATE USER fastapi WITH PASSWORD 'fastapi_password';" || true
     sudo -u postgres psql -c "CREATE DATABASE fastapi_db OWNER fastapi;" || true
     sudo -u postgres psql -c "GRANT ALL PRIVILEGES ON DATABASE fastapi_db TO fastapi;" || true
     ```
   - Uses `execute[create_db_user]`.
   - Creates the `fastapi` role, the `fastapi_db` database owned by `fastapi`, and grants all database privileges.
   - The `|| true` suffix prevents failure when objects already exist, but the implementation is not strongly idempotent.
   - The migration should use `community.postgresql.postgresql_user`, `community.postgresql.postgresql_db`, and `community.postgresql.postgresql_privs`, with `become_user: postgres`.

8. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Creates `/opt/fastapi-tutorial/.env` with owner `root`, group `root`, and mode `0644`.
   - Uses `file[#{node['fastapi_tutorial']['app_path']}/.env]`.
   - Writes:
     ```dotenv
     PROJECT_NAME="FastAPI Tutorial"
     API_VERSION=1.0.0
     DATABASE_URL=postgresql://fastapi:fastapi_password@localhost/fastapi_db
     ```
   - The migrated implementation must source the password from Ansible Vault or an approved secret provider.

9. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Creates `/etc/systemd/system/fastapi-tutorial.service` with owner `root`, group `root`, and mode `0644`.
   - Uses `file[/etc/systemd/system/#{service_name}.service]`.
   - Uses `service_name = fastapi-tutorial`, `app_path = /opt/fastapi-tutorial`, and `service_port = 8000`.
   - Defines:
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

10. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
    - Defines `execute[systemd_reload]` for:
      ```bash
      systemctl daemon-reload
      ```
    - Uses action `:nothing`.
    - Triggers the reload immediately when `/etc/systemd/system/fastapi-tutorial.service` changes.

11. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
    - Enables and starts the `fastapi-tutorial` service through `service[service_name]`.
    - Uses the exact service name `fastapi-tutorial`.
    - Preserves the systemd dependency ordering after `network.target` and `postgresql.service`.

There are no collection-valued attributes and no `.each` loops.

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
  - PostgreSQL initialization command: `postgresql-setup --initdb`
- Non-Fedora/RHEL, including Ubuntu:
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

## Credentials

**Detection Summary**: 1 credential detected in 2 source usages within 1 file.

**Source**:
  - **Provider**: Hardcoded in the Chef recipe
  - **URL**: None
  - **Path**: None

### PostgreSQL password for the `fastapi` database user

- **Variable(s)**: No variable is used; the password is hardcoded as `fastapi_password`.
- **Source file(s)**:
  - `cookbooks/fastapi-tutorial/recipes/default.rb`
- **Current storage**: Hardcoded plaintext
- **Usage context**:
  - PostgreSQL role creation:
    ```bash
    CREATE USER fastapi WITH PASSWORD 'fastapi_password';
    ```
  - Application connection string in `/opt/fastapi-tutorial/.env`:
    ```dotenv
    DATABASE_URL=postgresql://fastapi:fastapi_password@localhost/fastapi_db
    ```

The Ansible migration must store the password in Ansible Vault or an approved external secret provider. The generated `.env` file must still contain a usable database URL without exposing the secret in task output.

No Chef data bags, encrypted data bags, Chef Vault calls, CyberArk integration, Conjur integration, environment-variable secret lookups, TLS certificate references, API keys, or tokens were detected.

## Checks for the Migration

**Files to verify**:

- `/opt/fastapi-tutorial`
- `/opt/fastapi-tutorial/requirements.txt`
- `/opt/fastapi-tutorial/venv`
- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service`
- `/var/lib/pgsql/data/PG_VERSION` on Fedora/RHEL
- The distribution-managed PostgreSQL data directory on Debian-family systems
- PostgreSQL logs through the `postgresql` service journal

**Service endpoints to check**:

- `fastapi-tutorial`: TCP `0.0.0.0:8000`
- PostgreSQL: TCP `localhost:5432`
- PostgreSQL local socket: platform default, not explicitly configured

**Templates rendered**:

- No ERB templates are rendered.
- `/opt/fastapi-tutorial/.env`: inline Chef `file` resource, rendered once.
- `/etc/systemd/system/fastapi-tutorial.service`: inline Chef `file` resource, rendered once.

## Pre-flight checks

### Instance: fastapi-tutorial

```bash
# Identify the operating system and verify required packages
cat /etc/os-release
python3 --version
python3 -m pip --version
git --version
psql --version

# Verify the application directory and repository
test -d /opt/fastapi-tutorial
test -f /opt/fastapi-tutorial/requirements.txt
git -C /opt/fastapi-tutorial remote -v
git -C /opt/fastapi-tutorial rev-parse --abbrev-ref HEAD
git -C /opt/fastapi-tutorial rev-parse HEAD

# Verify the virtual environment and installed executables
test -x /opt/fastapi-tutorial/venv/bin/python
test -x /opt/fastapi-tutorial/venv/bin/pip
test -x /opt/fastapi-tutorial/venv/bin/uvicorn
/opt/fastapi-tutorial/venv/bin/python --version
/opt/fastapi-tutorial/venv/bin/pip --version
/opt/fastapi-tutorial/venv/bin/pip list
```

### PostgreSQL service and initialization

```bash
systemctl status postgresql
systemctl is-enabled postgresql
systemctl is-active postgresql
ss -ltnp | grep ':5432'
```

On Fedora/RHEL:

```bash
test -f /var/lib/pgsql/data/PG_VERSION
```

### PostgreSQL role, database, and connectivity

```bash
sudo -u postgres psql -tAc "SELECT rolname FROM pg_roles WHERE rolname = 'fastapi';"
```

Expected output:

```text
fastapi
```

```bash
sudo -u postgres psql -tAc "SELECT datname, pg_catalog.pg_get_userbyid(datdba) FROM pg_database WHERE datname = 'fastapi_db';"
```

Expected output:

```text
fastapi_db | fastapi
```

```bash
PGPASSWORD='fastapi_password' psql \
  -h localhost \
  -U fastapi \
  -d fastapi_db \
  -c "SELECT version();"

PGPASSWORD='fastapi_password' psql \
  -h localhost \
  -U fastapi \
  -d fastapi_db \
  -c "SELECT current_database(), current_user;"
```

### Environment file

```bash
stat -c '%U:%G %a %n' /opt/fastapi-tutorial/.env
```

Expected result:

```text
root:root 644 /opt/fastapi-tutorial/.env
```

```bash
grep -E '^(PROJECT_NAME|API_VERSION)=' /opt/fastapi-tutorial/.env
sed 's#postgresql://[^:]*:[^@]*@#postgresql://REDACTED:REDACTED@#' \
  /opt/fastapi-tutorial/.env
```

Expected redacted database URL:

```text
DATABASE_URL=postgresql://REDACTED:REDACTED@localhost/fastapi_db
```

### Systemd service

```bash
systemctl cat fastapi-tutorial
systemctl is-enabled fastapi-tutorial
systemctl is-active fastapi-tutorial
systemctl status fastapi-tutorial
systemd-analyze verify /etc/systemd/system/fastapi-tutorial.service
```

```bash
grep -E '^(Description|After|Type|User|WorkingDirectory|Environment|ExecStart|Restart|WantedBy)=' \
  /etc/systemd/system/fastapi-tutorial.service
ps aux | grep '[u]vicorn app.main:app'
```

### FastAPI endpoint

```bash
ss -ltnp | grep ':8000'
ss -ltnp | grep '0.0.0.0:8000'
curl -I http://127.0.0.1:8000/
curl -sS http://127.0.0.1:8000/
```

The expected HTTP status and response body depend on the repository application, but the request must complete without a connection error.

```bash
journalctl -u fastapi-tutorial --no-pager -n 100
journalctl -u fastapi-tutorial -f
```

### Configuration-change and restart validation

```bash
systemctl daemon-reload
systemctl restart fastapi-tutorial
systemctl status fastapi-tutorial
systemctl is-active fastapi-tutorial
ss -ltnp | grep ':8000'
curl -I http://127.0.0.1:8000/
```