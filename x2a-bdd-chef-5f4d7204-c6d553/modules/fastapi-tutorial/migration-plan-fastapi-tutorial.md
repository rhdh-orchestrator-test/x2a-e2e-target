---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys the FastAPI application from the `main` branch of `https://github.com/dibanez/fastapi_tutorial.git` into `/opt/fastapi-tutorial`, creates a Python virtual environment, installs application requirements, provisions PostgreSQL database `fastapi_db` and user `fastapi`, writes a protected environment file, and manages the application with the `fastapi-tutorial` systemd service. The application listens on TCP port `8000` on `0.0.0.0`. RHEL/Fedora and Debian/Ubuntu package differences must be preserved.

## Service Type and Instances

**Service Type**: Application Server

**Configured Instances**:

- **fastapi-tutorial**: FastAPI application served by Uvicorn
  - Location/Path: `/opt/fastapi-tutorial`
  - Repository: `https://github.com/dibanez/fastapi_tutorial.git`
  - Revision: `main`
  - Virtual environment: `/opt/fastapi-tutorial/venv`
  - Systemd unit: `/etc/systemd/system/fastapi-tutorial.service`
  - Service user: `root`
  - Working directory: `/opt/fastapi-tutorial`
  - Startup command: `/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000`
  - Listening address: `0.0.0.0`
  - Port: `8000`
  - Restart policy: `always`
  - Database: `fastapi_db`
  - Database user: `fastapi`
  - Database host: `localhost`

- **postgresql**: Local PostgreSQL database service
  - Database: `fastapi_db`
  - Database user: `fastapi`
  - Socket/Host: `localhost`
  - Service dependency: `fastapi-tutorial`

No collection attributes or `.each` loops are present in the reachable recipe execution flow.

## File Structure

```text
cookbooks/fastapi-tutorial/
├── attributes/
│   └── default.rb
└── recipes/
    └── default.rb
```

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

No Chef ERB templates are rendered. Configuration is written by `file` resources using inline content. The Ansible migration should use templates for the environment file and systemd unit so protected variables can be parameterized securely.

**Attributes:**
```text
cookbooks/fastapi-tutorial/attributes/default.rb
```

**Files:**
```text
```

No static files are deployed by `cookbook_file` or `remote_file`.

**Data bags:**
```text
```

No data bags are referenced by the selected cookbook's reachable execution flow. Repository-level `nginx_secrets` and `nginx_sites` entries are unrelated and must not be migrated.

## Module Explanation

The cookbook performs operations in this order:

1. **`default`** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Installs platform-specific system packages.
   - On RHEL/Fedora, installs `python3`, `python3-pip`, `git`, `postgresql-server`, `postgresql-contrib`, and `libpq-devel`.
   - On RHEL/Fedora, runs `postgresql-setup --initdb`, guarded by `/var/lib/pgsql/data/PG_VERSION`.
   - On Debian/Ubuntu, installs the following seven packages: `python3`, `python3-pip`, `python3-venv`, `git`, `postgresql`, `postgresql-contrib`, and `libpq-dev`.
   - The Debian/Ubuntu branch contains one package resource with seven packages.
   - Uses platform detection through `platform_family?('fedora', 'rhel')`.

2. **Application directory** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Creates `/opt/fastapi-tutorial`.
   - Uses owner `root`, group `root`, mode `0755`, and recursive creation as defined by the recipe.

3. **Git checkout** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Synchronizes `https://github.com/dibanez/fastapi_tutorial.git` into `/opt/fastapi-tutorial`.
   - Checks out revision `main`.

4. **Python virtual environment** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Runs `python3 -m venv /opt/fastapi-tutorial/venv`.
   - Uses `/opt/fastapi-tutorial/venv` as the creation guard.

5. **Python dependency installation** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Runs `/opt/fastapi-tutorial/venv/bin/pip install -r /opt/fastapi-tutorial/requirements.txt`.
   - Uses `/opt/fastapi-tutorial` as the working directory.
   - Runs during Chef converge with `action :run`.

6. **PostgreSQL service** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Enables and starts the `postgresql` service.
   - The Ansible implementation must account for versioned PostgreSQL service names where applicable.

7. **PostgreSQL user and database** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - `execute[create_db_user]` runs PostgreSQL commands as the operating-system `postgres` user through embedded `sudo -u postgres`.
   - Creates database user `fastapi`.
   - Creates database `fastapi_db` owned by `fastapi`.
   - Grants all privileges on `fastapi_db` to `fastapi`.
   - The original commands end with `|| true`, suppressing both already-exists conditions and unrelated errors.
   - The Ansible migration should use `community.postgresql.postgresql_user`, `community.postgresql.postgresql_db`, and `community.postgresql.postgresql_privs` with `become_user: postgres`.

8. **Application environment file** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Writes `/opt/fastapi-tutorial/.env`.
   - Uses owner `root`, group `root`, and mode `0644` as defined by the recipe; consider `0600` during migration because the file contains database credentials.
   - Defines `PROJECT_NAME`, `API_VERSION`, and `DATABASE_URL`.
   - Builds `DATABASE_URL` from the PostgreSQL user, protected database password, `localhost`, and `fastapi_db`.
   - The Ansible implementation should render this file from a protected variable stored in Ansible Vault or an approved external secret provider.

9. **Systemd service unit** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Writes `/etc/systemd/system/fastapi-tutorial.service`.
   - Uses owner `root`, group `root`, and mode `0644`.
   - Defines service description `FastAPI Tutorial Service`.
   - Starts after `network.target` and `postgresql.service`.
   - Runs as `root` with working directory `/opt/fastapi-tutorial`.
   - Sets `PATH` to `/opt/fastapi-tutorial/venv/bin`.
   - Executes `/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000`.
   - Uses `Restart=always`.
   - Installs into `multi-user.target`.

10. **Systemd reload** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
    - Defines `execute[systemd_reload]` with command `systemctl daemon-reload`.
    - Uses action `nothing`.
    - The systemd unit file change immediately triggers this resource.

11. **FastAPI service** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
    - Enables and starts `fastapi-tutorial`.

## Dependencies

**External cookbook dependencies**: None declared in the provided metadata.

**System package dependencies**:

- **RHEL/Fedora**:
  - `python3`
  - `python3-pip`
  - `git`
  - `postgresql-server`
  - `postgresql-contrib`
  - `libpq-devel`
- **Debian/Ubuntu**:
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

**Application dependency source**:

- Repository: `https://github.com/dibanez/fastapi_tutorial.git`
- Revision: `main`
- Requirements file: `/opt/fastapi-tutorial/requirements.txt`

## Credentials

**Detection Summary**: One database credential is detected in two consuming locations within `cookbooks/fastapi-tutorial/recipes/default.rb`: the PostgreSQL user creation command and the application `DATABASE_URL`.

**Source**:

- **Provider**: Hardcoded in the Chef recipe
- **URL**: None
- **Path**: None
- **Data bag usage**: None detected
- **Chef Vault usage**: None detected
- **CyberArk or Conjur usage**: None detected
- **Environment-variable secret lookup**: None detected

### FastAPI PostgreSQL database password

- **Variable(s)**: No named Chef attribute; the value is embedded directly in the `create_db_user` command and `.env` content.
- **Inputs**:
  - PostgreSQL operating-system account: `postgres`
  - Database username: `fastapi`
  - Database name: `fastapi_db`
  - Database host: `localhost`
  - Database password: hardcoded in the recipe; literal value omitted
- **Source file(s)**:
  - `cookbooks/fastapi-tutorial/recipes/default.rb`, `execute[create_db_user]`: creates the PostgreSQL user using the embedded password.
  - `cookbooks/fastapi-tutorial/recipes/default.rb`, `file[/opt/fastapi-tutorial/.env]`: embeds the password in `DATABASE_URL`.
- **Current storage**: Hardcoded in the Chef recipe.
- **Usage context**:
  - PostgreSQL authentication for user `fastapi`.
  - Application database connection through `/opt/fastapi-tutorial/.env`.
- **Migration storage and origin**:
  - Replace the hardcoded value with an operator-supplied Ansible Vault variable or an externally retrieved secret.
  - Use the protected value in both the PostgreSQL user task and generated `DATABASE_URL`.
  - The generated `.env` file is an execution artifact and does not require operators to supply a plaintext credential at runtime.
  - Do not print the password in logs, checks, diffs, or command output.

## Checks for the Migration

**Files to verify**:

- `cookbooks/fastapi-tutorial/attributes/default.rb`
- `cookbooks/fastapi-tutorial/recipes/default.rb`
- `/opt/fastapi-tutorial`
- `/opt/fastapi-tutorial/requirements.txt`
- `/opt/fastapi-tutorial/venv`
- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service`
- `/var/lib/pgsql/data/PG_VERSION` on RHEL/Fedora

**Service endpoints to check**:

- `fastapi-tutorial`: TCP `0.0.0.0:8000`
- `postgresql`: local PostgreSQL connectivity through `localhost`
- No Unix socket path is explicitly configured by the cookbook.

**Templates rendered**:

- Chef templates: none.
- Chef file resources:
  - `/opt/fastapi-tutorial/.env`: one file resource, evaluated once per converge.
  - `/etc/systemd/system/fastapi-tutorial.service`: one file resource, evaluated once per converge.
- Recommended Ansible templates:
  - `fastapi-tutorial.env.j2`: one rendered environment file.
  - `fastapi-tutorial.service.j2`: one rendered systemd unit.

## Pre-flight checks

### Platform and package checks

```bash
cat /etc/os-release
python3 --version
python3 -m pip --version
git --version
psql --version
```

RHEL/Fedora:

```bash
rpm -q python3 python3-pip git postgresql-server postgresql-contrib libpq-devel
```

Debian/Ubuntu:

```bash
dpkg-query -W python3 python3-pip python3-venv git postgresql postgresql-contrib libpq-dev
```

### PostgreSQL instance: `postgresql`

```bash
systemctl status postgresql
systemctl is-enabled postgresql
systemctl is-active postgresql
```

Verify the user:

```bash
sudo -u postgres psql -tAc "SELECT usename FROM pg_user WHERE usename = 'fastapi';"
```

Expected result:

```text
fastapi
```

Verify the database:

```bash
sudo -u postgres psql -tAc "SELECT datname FROM pg_database WHERE datname = 'fastapi_db';"
```

Expected result:

```text
fastapi_db
```

Verify ownership:

```bash
sudo -u postgres psql -tAc \
  "SELECT pg_get_userbyid(datdba) FROM pg_database WHERE datname = 'fastapi_db';"
```

Expected result:

```text
fastapi
```

Verify privileges:

```bash
sudo -u postgres psql -d fastapi_db -c \
  "SELECT has_database_privilege('fastapi', 'fastapi_db', 'CONNECT');"
```

Expected result:

```text
 t
```

### Application instance: `fastapi-tutorial`

```bash
test -d /opt/fastapi-tutorial
test -f /opt/fastapi-tutorial/requirements.txt
test -d /opt/fastapi-tutorial/venv
test -x /opt/fastapi-tutorial/venv/bin/python
test -x /opt/fastapi-tutorial/venv/bin/pip
test -x /opt/fastapi-tutorial/venv/bin/uvicorn
```

Verify the checkout:

```bash
git -C /opt/fastapi-tutorial remote -v
git -C /opt/fastapi-tutorial branch --show-current
git -C /opt/fastapi-tutorial rev-parse HEAD
```

Verify the environment file without exposing its secret value:

```bash
test -f /opt/fastapi-tutorial/.env
stat -c '%U:%G %a %n' /opt/fastapi-tutorial/.env
grep -E '^(PROJECT_NAME|API_VERSION|DATABASE_URL)=' \
  /opt/fastapi-tutorial/.env | sed -E 's/(DATABASE_URL=).*/\1[REDACTED]/'
```

Confirm that the protected database URL contains user `fastapi`, host `localhost`, and database `fastapi_db` without printing the password.

Verify the systemd unit:

```bash
test -f /etc/systemd/system/fastapi-tutorial.service
systemctl daemon-reload
systemctl cat fastapi-tutorial
systemctl is-enabled fastapi-tutorial
systemctl is-active fastapi-tutorial
systemd-analyze verify /etc/systemd/system/fastapi-tutorial.service
```

Check the configured command and service settings:

```bash
grep -E '^(After|User|WorkingDirectory|Environment|ExecStart|Restart)=' \
  /etc/systemd/system/fastapi-tutorial.service
```

Expected command characteristics:

```text
/opt/fastapi-tutorial/venv/bin/uvicorn
app.main:app
--host 0.0.0.0
--port 8000
```

Verify the process and endpoint:

```bash
systemctl status fastapi-tutorial
systemctl is-enabled fastapi-tutorial
systemctl is-active fastapi-tutorial
ps aux | grep '[u]vicorn'
ss -tlnp | grep ':8000'
curl -i http://127.0.0.1:8000/
```

Expected result: Uvicorn is listening on TCP port `8000` on `0.0.0.0`, and the HTTP request receives an application response rather than a connection-refused error.

If the application provides a health endpoint:

```bash
curl -i http://127.0.0.1:8000/health
```

### Application and PostgreSQL logs

```bash
journalctl -u fastapi-tutorial --no-pager -n 100
journalctl -u postgresql --no-pager -n 100
journalctl -u fastapi-tutorial -f
```

Check for successful Uvicorn startup, binding to port `8000`, PostgreSQL connection errors, import errors for `app.main:app`, and missing Python dependencies.

### Resource and dependency checks

```bash
systemctl show fastapi-tutorial \
  -p ActiveState \
  -p SubState \
  -p ExecMainStatus \
  -p Restart

curl -sS -o /dev/null -w 'HTTP status: %{http_code}\n' \
  http://127.0.0.1:8000/

ls -ld /opt/fastapi-tutorial
ls -ld /opt/fastapi-tutorial/venv
ls -l /opt/fastapi-tutorial/.env
ls -l /etc/systemd/system/fastapi-tutorial.service
```

A successful migration must show:

- PostgreSQL enabled and active.
- Database `fastapi_db` present and owned by `fastapi`.
- `/opt/fastapi-tutorial/venv` present.
- Python dependencies installed.
- `.env` deployed without exposing the database credential.
- `fastapi-tutorial.service` enabled and active.
- Uvicorn listening on TCP port `8000`.
- HTTP requests reaching the FastAPI application.