---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys the FastAPI application from `https://github.com/dibanez/fastapi_tutorial.git` at revision `main` into `/opt/fastapi-tutorial`. It installs Python, Git, PostgreSQL, and build dependencies; initializes and starts PostgreSQL; creates a Python virtual environment; installs application requirements; creates the `fastapi` PostgreSQL user and `fastapi_db` database; writes `/opt/fastapi-tutorial/.env`; and manages the `fastapi-tutorial` systemd service on port `8000`. The database password is currently hardcoded and must be migrated to Ansible Vault or an approved secret backend.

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
  - Working directory: `/opt/fastapi-tutorial`
  - Start command: `/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000`
  - Listening address: `0.0.0.0`
  - Listening port: `8000`
  - Restart policy: `always`
  - Systemd dependency: `postgresql.service`

- **fastapi_db**: PostgreSQL application database
  - Database user: `fastapi`
  - Database host: `localhost`
  - Database connection URL: `postgresql://fastapi:fastapi_password@localhost/fastapi_db`
  - Database owner: `fastapi`
  - Privileges: All privileges granted to `fastapi`

The cookbook configures one application service and one PostgreSQL database/user pair. No `.each` loops or collection iterations are present.

## File Structure

```text
cookbooks/fastapi-tutorial/
├── attributes/
│   └── default.rb
├── files/
│   └── [none]
├── providers/
│   └── [none]
├── recipes/
│   └── default.rb
└── templates/
    └── [none]
```

No custom Chef resources or provider files are used. No static files from `files/default/` or `files/` are deployed. No ERB templates are rendered; configuration files are created with inline `file` resources.

## Module Explanation

The cookbook performs operations in this order:

1. **`default` recipe** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Reads the configured application path and service name from `node['fastapi_tutorial']['app_path']` and the service-name value used to construct the systemd unit path.
   - The migration plan assumes these attributes resolve to `/opt/fastapi-tutorial` and `fastapi-tutorial`; verify those values in `cookbooks/fastapi-tutorial/attributes/default.rb`.

2. **Platform-specific package installation** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - On Fedora/RHEL platforms, installs `python3`, `python3-pip`, `git`, `postgresql-server`, `postgresql-contrib`, and `libpq-devel`.
   - On non-Fedora/RHEL platforms, installs `python3`, `python3-pip`, `python3-venv`, `git`, `postgresql`, `postgresql-contrib`, and `libpq-dev`.
   - Use `ansible.builtin.package` with conditions based on `ansible_os_family`.

3. **PostgreSQL initialization** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Runs `postgresql-setup --initdb` on Fedora/RHEL systems.
   - Represents `execute[initialize_postgresql]`.
   - Use `ansible.builtin.command` or `ansible.builtin.shell` with `creates: /var/lib/pgsql/data/PG_VERSION`.
   - Initialization occurs before PostgreSQL is enabled and started.

4. **Application directory creation** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Represents `directory[/opt/fastapi-tutorial]`.
   - Creates `/opt/fastapi-tutorial` recursively with owner `root`, group `root`, and mode `0755`.
   - Use `ansible.builtin.file`.

5. **Repository synchronization** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Represents `git[/opt/fastapi-tutorial]`.
   - Synchronizes `https://github.com/dibanez/fastapi_tutorial.git` at revision `main` into `/opt/fastapi-tutorial`.
   - Use `ansible.builtin.git`.
   - Complete this before creating the virtual environment.

6. **Python virtual-environment creation** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Represents `execute[create_venv]`.
   - Runs `python3 -m venv /opt/fastapi-tutorial/venv`.
   - Use `ansible.builtin.command` with `creates: /opt/fastapi-tutorial/venv`.
   - Run after repository synchronization and before dependency installation.

7. **Python dependency installation** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Represents `execute[install_dependencies]`.
   - Runs `/opt/fastapi-tutorial/venv/bin/pip install -r /opt/fastapi-tutorial/requirements.txt` with working directory `/opt/fastapi-tutorial`.
   - Use `ansible.builtin.command` with `chdir: /opt/fastapi-tutorial`, or use `ansible.builtin.pip` with the specified virtual environment and requirements file.

8. **PostgreSQL service management** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Represents `service[postgresql]`.
   - Enables PostgreSQL at boot and starts it immediately.
   - Use `ansible.builtin.service` with `enabled: true` and `state: started`.
   - Fedora/RHEL may require a versioned PostgreSQL service name; verify the platform-specific service name before migration.

9. **PostgreSQL user and database creation** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Represents `execute[create_db_user]`.
   - Creates PostgreSQL user `fastapi` with password `fastapi_password`.
   - Creates database `fastapi_db` owned by `fastapi`.
   - Grants all privileges on `fastapi_db` to `fastapi`.
   - Use `community.postgresql.postgresql_user`, `community.postgresql.postgresql_db`, and, if necessary, `community.postgresql.postgresql_privs`.
   - Run with `become: true` and `become_user: postgres`.
   - The Chef commands suppress errors with `|| true`; native Ansible modules should provide idempotence and report actual failures unless exact compatibility is required.

10. **Environment-file creation** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
    - Represents `file[/opt/fastapi-tutorial/.env]`.
    - Creates `/opt/fastapi-tutorial/.env` with owner `root`, group `root`, and mode `0644`.
    - Expected content is:
      ```dotenv
      PROJECT_NAME="FastAPI Tutorial"
      API_VERSION=1.0.0
      DATABASE_URL=postgresql://fastapi:fastapi_password@localhost/fastapi_db
      ```
    - Use `ansible.builtin.copy` with inline content or `ansible.builtin.template`.
    - Verify these exact values against the Chef file resource because the structured source analysis did not include the file contents.
    - Store the database password securely rather than embedding it in the playbook.

11. **Systemd unit creation** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
    - Represents `file[/etc/systemd/system/fastapi-tutorial.service]`.
    - Creates the unit with owner `root`, group `root`, and mode `0644`.
    - Expected unit content is:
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
    - Use `ansible.builtin.copy` or `ansible.builtin.template`.
    - Verify the unit content and the `fastapi-tutorial` service-name attribute against the source recipe before migration.

12. **Systemd reload** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
    - Represents `execute[systemd_reload]`.
    - Runs `systemctl daemon-reload` with action `nothing`.
    - Implement an Ansible handler using `ansible.builtin.systemd` with `daemon_reload: true`.
    - The source analysis confirms the resource and `action: nothing`, but does not confirm a notification from the systemd unit file resource. Verify the Chef notification relationship before claiming that reload occurs automatically when the unit changes.

13. **FastAPI service management** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
    - Represents `service[fastapi-tutorial]`.
    - Enables `fastapi-tutorial` at boot and starts it immediately.
    - Use `ansible.builtin.systemd` with `name: fastapi-tutorial`, `enabled: true`, and `state: started`.
    - Start only after the repository, virtual environment, dependencies, PostgreSQL service, database objects, `.env` file, systemd unit, and systemd reload are complete.

**Iterations**: None. The recipe contains no `.each` loops.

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
  - `postgresql-setup --initdb`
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
- `fastapi-tutorial`

**Application dependency source**: `/opt/fastapi-tutorial/requirements.txt`, obtained from `https://github.com/dibanez/fastapi_tutorial.git` at revision `main`.

## Credentials

**Detection Summary**: 1 credential detected in 2 source locations and 1 generated configuration file.

**Source**:

- **Provider**: Hardcoded in Chef recipe
- **URL**: None
- **Path**: None
- **Secret value**: `fastapi_password`

### PostgreSQL application password

- **Variable(s)**: PostgreSQL password for user `fastapi`, embedded in `DATABASE_URL`
- **Source file(s)**:
  - `cookbooks/fastapi-tutorial/recipes/default.rb`
  - Generated `/opt/fastapi-tutorial/.env`
- **Current storage**: Hardcoded in an `execute` command and inline `file` resource
- **Usage context**:
  - Creates the PostgreSQL user:
    ```sql
    CREATE USER fastapi WITH PASSWORD 'fastapi_password';
    ```
  - Supplies:
    ```dotenv
    DATABASE_URL=postgresql://fastapi:fastapi_password@localhost/fastapi_db
    ```

Store the password in Ansible Vault or an external secret manager using a protected variable such as `fastapi_db_password`. Use `no_log: true` where task arguments or output could expose it. No Chef data bags, encrypted data bags, Chef Vault, CyberArk, Conjur, AWS Secrets Manager, TLS certificates, private keys, API tokens, or additional credentials were detected.

## Checks for the Migration

**Files to verify**:

- `cookbooks/fastapi-tutorial/attributes/default.rb`
- `cookbooks/fastapi-tutorial/recipes/default.rb`
- `/opt/fastapi-tutorial/`
- `/opt/fastapi-tutorial/requirements.txt`
- `/opt/fastapi-tutorial/venv/`
- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service`
- `/var/lib/pgsql/data/PG_VERSION` on Fedora/RHEL systems

**Database objects to verify**:

- PostgreSQL user: `fastapi`
- PostgreSQL database: `fastapi_db`
- Database owner: `fastapi`
- All privileges granted to `fastapi`

**Service endpoints to check**:

- **fastapi-tutorial**: `0.0.0.0:8000`
- **fastapi_db**: PostgreSQL on `localhost`
- PostgreSQL local Unix socket: platform-managed socket, if enabled

**Templates rendered**: None. `/opt/fastapi-tutorial/.env` is created once by an inline Chef `file` resource, and `/etc/systemd/system/fastapi-tutorial.service` is created once by an inline Chef `file` resource.

## Pre-flight checks

### Platform and packages

```bash
cat /etc/os-release
python3 --version
python3 -m pip --version
git --version
psql --version
```

```bash
# Fedora/RHEL
rpm -q python3 python3-pip git postgresql-server postgresql-contrib libpq-devel

# Debian/Ubuntu
dpkg -s python3 python3-pip python3-venv git postgresql postgresql-contrib libpq-dev
```

### fastapi-tutorial instance

```bash
ls -ld /opt/fastapi-tutorial
git -C /opt/fastapi-tutorial remote -v
git -C /opt/fastapi-tutorial rev-parse --abbrev-ref HEAD
test -f /opt/fastapi-tutorial/requirements.txt
test -x /opt/fastapi-tutorial/venv/bin/python
test -x /opt/fastapi-tutorial/venv/bin/pip
test -x /opt/fastapi-tutorial/venv/bin/uvicorn
/opt/fastapi-tutorial/venv/bin/pip list

test -f /etc/systemd/system/fastapi-tutorial.service
systemd-analyze verify /etc/systemd/system/fastapi-tutorial.service
systemctl is-enabled fastapi-tutorial
systemctl is-active fastapi-tutorial
systemctl status fastapi-tutorial
ss -tlnp | grep ':8000'
curl -I http://127.0.0.1:8000/
journalctl -u fastapi-tutorial --no-pager -n 100
```

### fastapi_db instance

```bash
systemctl status postgresql
systemctl is-enabled postgresql
systemctl is-active postgresql
sudo -u postgres psql -c "SELECT version();"

sudo -u postgres psql -tAc \
  "SELECT rolname FROM pg_roles WHERE rolname = 'fastapi';"

sudo -u postgres psql -tAc \
  "SELECT datname FROM pg_database WHERE datname = 'fastapi_db';"

sudo -u postgres psql -tAc \
  "SELECT pg_get_userbyid(datdba) FROM pg_database WHERE datname = 'fastapi_db';"

sudo -u postgres psql -tAc \
  "SELECT has_database_privilege('fastapi', 'fastapi_db', 'CONNECT');"

PGPASSWORD='<retrieve-securely>' \
psql -h localhost -U fastapi -d fastapi_db -c "SELECT current_database(), current_user;"
```

### Fedora/RHEL PostgreSQL initialization

```bash
test -f /var/lib/pgsql/data/PG_VERSION
ls -ld /var/lib/pgsql/data
```

### Environment file and systemd unit

```bash
ls -l /opt/fastapi-tutorial/.env
grep -E '^(PROJECT_NAME|API_VERSION)=' /opt/fastapi-tutorial/.env
grep '^DATABASE_URL=' /opt/fastapi-tutorial/.env | \
  sed -E 's#://[^:]+:[^@]+@#://REDACTED:REDACTED@#'

systemctl cat fastapi-tutorial
systemctl show fastapi-tutorial \
  --property=ActiveState,SubState,User,WorkingDirectory,ExecStart,Restart
```

### PostgreSQL connectivity and application integration

```bash
ss -ltnp | grep postgres
sudo -u postgres psql -tAc "SHOW unix_socket_directories;"

systemctl is-active postgresql
systemctl is-active fastapi-tutorial

journalctl -u fastapi-tutorial --no-pager -n 100 | \
  grep -Ei 'database|postgres|connection|error|exception'
```

### Ownership and runtime checks

```bash
stat -c '%A %U:%G %n' /opt/fastapi-tutorial
stat -c '%A %U:%G %n' /opt/fastapi-tutorial/.env
stat -c '%A %U:%G %n' /etc/systemd/system/fastapi-tutorial.service
ps -o user,group,pid,cmd -C uvicorn
```

The source configuration runs `fastapi-tutorial` as `root`. Preserve this only when strict semantic equivalence is required; a production migration should normally use a dedicated non-root application account.