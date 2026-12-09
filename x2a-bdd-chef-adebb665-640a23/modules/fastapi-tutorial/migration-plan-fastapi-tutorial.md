---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys the FastAPI Tutorial application from the `main` branch of GitHub into `/opt/fastapi-tutorial`, installs Python, Git, and PostgreSQL dependencies, creates a Python virtual environment, installs application requirements, provisions the PostgreSQL role and database, writes an environment file, and manages the `fastapi-tutorial` systemd service. The application listens on `0.0.0.0:8000` and connects to PostgreSQL at `localhost:5432` using database `fastapi_db`.

## Service Type and Instances

**Service Type**: Application Server with PostgreSQL database dependency

**Configured Instances**:

- **fastapi-tutorial**: FastAPI application service
  - Location/Path: `/opt/fastapi-tutorial`
  - Repository: `https://github.com/dibanez/fastapi_tutorial.git`
  - Revision: `main`
  - Python virtual environment: `/opt/fastapi-tutorial/venv`
  - Systemd unit: `/etc/systemd/system/fastapi-tutorial.service`
  - Service user: `root`
  - Listen address: `0.0.0.0`
  - Port: `8000`
  - Application command: `/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000`
  - Working directory: `/opt/fastapi-tutorial`
  - Restart policy: `always`
  - Startup ordering: after `network.target` and `postgresql.service`

- **postgresql**: Local PostgreSQL database service
  - Service resource name: `postgresql`
  - Enabled and started by Chef
  - Database: `fastapi_db`
  - Database owner: `fastapi`
  - Connection host: `localhost`
  - Port: `5432`
  - Socket: Distribution-default PostgreSQL Unix socket
  - Operating-system provisioning identity: `postgres`

There are no collection attributes or `.each` iterations in the reachable execution flow. The repository data bags are not referenced by this cookbook and are not migration inputs.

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
cookbooks/fastapi-tutorial/recipes/default.rb
```

**Providers:**
```text
```

No custom resources are used, so no provider files are executed.

**Templates:**
```text
```

No Chef templates are rendered. Configuration is written by inline `file` resources.

**Attributes:**
```text
cookbooks/fastapi-tutorial/attributes/default.rb
```

**Files:**
```text
```

No static files from `files/` are deployed by the cookbook.

The following repository data bags are not used by the reachable cookbook flow and must not be included as migration inputs:

- `data_bags/nginx_secrets/site.json`
- `data_bags/nginx_sites/ci.cluster.local.json`
- `data_bags/nginx_sites/status.cluster.local.json`
- `data_bags/nginx_sites/test.cluster.local.json`

## Module Explanation

The cookbook performs operations in this order:

1. **default** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Selects the package list based on the target platform family.
   - On Fedora/RHEL-family systems, installs:
     - `python3`
     - `python3-pip`
     - `git`
     - `postgresql-server`
     - `postgresql-contrib`
     - `libpq-devel`
   - On non-Fedora/non-RHEL systems, installs:
     - `python3`
     - `python3-pip`
     - `python3-venv`
     - `git`
     - `postgresql`
     - `postgresql-contrib`
     - `libpq-dev`
   - On Fedora/RHEL-family systems, runs `postgresql-setup --initdb` only when `/var/lib/pgsql/data/PG_VERSION` does not exist.
   - Creates `/opt/fastapi-tutorial` recursively with owner `root`, group `root`, and mode `0755`.
   - Synchronizes `https://github.com/dibanez/fastapi_tutorial.git` at revision `main` into `/opt/fastapi-tutorial`.
   - Creates `/opt/fastapi-tutorial/venv` with:
     ```bash
     python3 -m venv /opt/fastapi-tutorial/venv
     ```
   - Installs Python dependencies from `/opt/fastapi-tutorial/requirements.txt` using:
     ```bash
     /opt/fastapi-tutorial/venv/bin/pip install -r /opt/fastapi-tutorial/requirements.txt
     ```
   - Enables and starts the `postgresql` service.
   - Provisions PostgreSQL role `fastapi`, database `fastapi_db`, database ownership, and privileges using the operating-system `postgres` identity. Repeated execution is tolerated by the source command; the Ansible migration should use idempotent PostgreSQL modules.
   - Writes `/opt/fastapi-tutorial/.env` with owner `root`, group `root`, and mode `0644`. The file contains:
     ```dotenv
     PROJECT_NAME="FastAPI Tutorial"
     API_VERSION=1.0.0
     DATABASE_URL=postgresql://fastapi:<redacted>@localhost/fastapi_db
     ```
   - Writes `/etc/systemd/system/fastapi-tutorial.service` with owner `root`, group `root`, and mode `0644`. The unit configures:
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
   - Runs `systemctl daemon-reload` only when `/etc/systemd/system/fastapi-tutorial.service` changes.
   - Enables and starts the `fastapi-tutorial` systemd service.
   - The Ansible migration should deploy the unit with a handler for `systemctl daemon-reload` and restart or otherwise refresh the service when the unit changes.

**Attributes defined in `cookbooks/fastapi-tutorial/attributes/default.rb`:**

- `node['fastapi_tutorial']['app_path']`: `/opt/fastapi-tutorial`
- `node['fastapi_tutorial']['repository']`: `https://github.com/dibanez/fastapi_tutorial.git`
- `node['fastapi_tutorial']['revision']`: `main`
- `node['fastapi_tutorial']['service_port']`: `8000`

## Dependencies

**External cookbook dependencies**: None listed in the analyzed metadata.

**System package dependencies**:

- Fedora/RHEL:
  - `python3`
  - `python3-pip`
  - `git`
  - `postgresql-server`
  - `postgresql-contrib`
  - `libpq-devel`
- Non-Fedora/non-RHEL:
  - `python3`
  - `python3-pip`
  - `python3-venv`
  - `git`
  - `postgresql`
  - `postgresql-contrib`
  - `libpq-dev`

**Service dependencies**:

- `postgresql`
  - Enabled and started by the recipe.
  - Must be available before database provisioning.
- `fastapi-tutorial`
  - Enabled and started by the recipe.
  - Ordered after `network.target` and `postgresql.service`.

## Credentials

**Detection Summary**: 1 database credential detected in 2 source locations.

**Source**:

- **Provider**: Hardcoded in Chef source
- **URL**: None detected
- **Path**: None detected
- **Referenced data bags**: None
- **External secret store**: None detected
- **Locally generated credentials**: None; the PostgreSQL password is not generated by the cookbook

### PostgreSQL application password

- **Variable(s)**:
  - No named Chef attribute is used.
  - The password is embedded directly in the PostgreSQL role-provisioning command.
  - The password is also embedded in the `DATABASE_URL` value written to `.env`.
- **Inputs**:
  - PostgreSQL role name: `fastapi`
  - PostgreSQL database name: `fastapi_db`
  - PostgreSQL host: `localhost`
  - PostgreSQL port: default PostgreSQL port, `5432`, because no explicit port is supplied
  - Password: sensitive value, omitted
  - Operating-system authentication identity: `postgres`
  - Original access expressions: direct embedded value in the `create_db_user` command and direct embedded value in the `DATABASE_URL` assignment
- **Source file(s)**:
  - `cookbooks/fastapi-tutorial/recipes/default.rb`
    - Lines 47–54: PostgreSQL role, database, and privilege provisioning
    - Lines 57–66: `.env` file and `DATABASE_URL` creation
- **Current storage**: Hardcoded plaintext in the Chef recipe
- **Usage context**:
  - PostgreSQL role authentication
  - FastAPI application database connection
- **Ansible migration**:
  - Store the password in Ansible Vault or an approved external secret manager.
  - Supply it to an idempotent PostgreSQL role task without exposing it in command-line arguments or task output.
  - Render `.env` with protected permissions, preferably `0600`, unless application requirements require another mode.
  - Keep secret-store authentication credentials distinct from the retrieved PostgreSQL password if an external provider is introduced.

## Checks for the Migration

**Files to verify**:

- `cookbooks/fastapi-tutorial/attributes/default.rb`
- `cookbooks/fastapi-tutorial/recipes/default.rb`
- `/opt/fastapi-tutorial`
- `/opt/fastapi-tutorial/requirements.txt`
- `/opt/fastapi-tutorial/venv`
- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service`
- Fedora/RHEL PostgreSQL data directory: `/var/lib/pgsql/data`
- Distribution-specific PostgreSQL data directory on non-RHEL systems
- PostgreSQL service journal
- `fastapi-tutorial` service journal

**Service endpoints to check**:

- `fastapi-tutorial`: HTTP endpoint at `127.0.0.1:8000`; service listener configured as `0.0.0.0:8000`
- `postgresql`: TCP endpoint at `localhost:5432`
- `postgresql`: distribution-default Unix socket

**Templates rendered**:

- None
- Inline configuration files written:
  - `/opt/fastapi-tutorial/.env`: 1
  - `/etc/systemd/system/fastapi-tutorial.service`: 1

## Pre-flight checks

### fastapi-tutorial instance

Verify the application directory, source checkout, virtual environment, and dependencies:

```bash
test -d /opt/fastapi-tutorial
test -f /opt/fastapi-tutorial/requirements.txt
test -x /opt/fastapi-tutorial/venv/bin/python
test -x /opt/fastapi-tutorial/venv/bin/pip
test -x /opt/fastapi-tutorial/venv/bin/uvicorn
git -C /opt/fastapi-tutorial rev-parse --abbrev-ref HEAD
git -C /opt/fastapi-tutorial rev-parse HEAD
/opt/fastapi-tutorial/venv/bin/pip check
/opt/fastapi-tutorial/venv/bin/python --version
/opt/fastapi-tutorial/venv/bin/uvicorn --version
```

Verify the environment file without printing its sensitive connection value:

```bash
test -f /opt/fastapi-tutorial/.env
stat -c '%U:%G %a %n' /opt/fastapi-tutorial/.env
grep '^PROJECT_NAME=' /opt/fastapi-tutorial/.env
grep '^API_VERSION=' /opt/fastapi-tutorial/.env
grep '^DATABASE_URL=' /opt/fastapi-tutorial/.env
```

Verify the systemd unit and service:

```bash
test -f /etc/systemd/system/fastapi-tutorial.service
systemctl cat fastapi-tutorial
systemctl is-enabled fastapi-tutorial
systemctl is-active fastapi-tutorial
systemctl status fastapi-tutorial --no-pager
systemd-analyze verify /etc/systemd/system/fastapi-tutorial.service
```

Verify the configured application command:

```bash
grep '^WorkingDirectory=' /etc/systemd/system/fastapi-tutorial.service
grep '^Environment=' /etc/systemd/system/fastapi-tutorial.service
grep '^ExecStart=' /etc/systemd/system/fastapi-tutorial.service
grep '^Restart=' /etc/systemd/system/fastapi-tutorial.service
```

Expected values include:

- `WorkingDirectory=/opt/fastapi-tutorial`
- `PATH=/opt/fastapi-tutorial/venv/bin`
- Uvicorn host `0.0.0.0`
- Uvicorn port `8000`
- `Restart=always`

Verify the listener, process, endpoint, and logs:

```bash
ss -ltnp | grep ':8000'
ps aux | grep '[u]vicorn'
curl -I http://127.0.0.1:8000/
curl -sS http://127.0.0.1:8000/
curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8000/
journalctl -u fastapi-tutorial --no-pager -n 100
systemctl show fastapi-tutorial --property=ActiveState,SubState,MainPID
```

The application should accept a TCP connection and return its expected successful HTTP response, commonly status `200`.

### postgresql instance

Verify required packages.

On Fedora/RHEL-family systems:

```bash
rpm -q postgresql-server
rpm -q postgresql-contrib
rpm -q libpq-devel
test -f /var/lib/pgsql/data/PG_VERSION
```

On non-Fedora/non-RHEL systems:

```bash
dpkg-query -W postgresql
dpkg-query -W postgresql-contrib
dpkg-query -W libpq-dev
```

Verify the service state and listener:

```bash
systemctl status postgresql
systemctl is-enabled postgresql
systemctl is-active postgresql
ss -ltnp | grep ':5432'
systemctl show postgresql --property=ActiveState,SubState,MainPID
```

Verify the application role:

```bash
sudo -u postgres psql -tAc "SELECT rolname FROM pg_roles WHERE rolname = 'fastapi';"
```

Expected output:

```text
fastapi
```

Verify the database and owner:

```bash
sudo -u postgres psql -tAc "SELECT datname FROM pg_database WHERE datname = 'fastapi_db';"
sudo -u postgres psql -tAc "SELECT pg_get_userbyid(datdba) FROM pg_database WHERE datname = 'fastapi_db';"
```

Expected outputs:

```text
fastapi_db
fastapi
```

Verify a local connection to the application database:

```bash
sudo -u postgres psql -d fastapi_db -c "SELECT version();"
sudo -u postgres psql -d fastapi_db -c "SELECT current_database();"
```

Review PostgreSQL logs:

```bash
journalctl -u postgresql --no-pager -n 100
```

### Operating-system package checks

On Fedora/RHEL-family systems:

```bash
rpm -q python3
rpm -q python3-pip
rpm -q git
rpm -q postgresql-server
rpm -q postgresql-contrib
rpm -q libpq-devel
```

On non-Fedora/non-RHEL systems:

```bash
dpkg-query -W python3
dpkg-query -W python3-pip
dpkg-query -W python3-venv
dpkg-query -W git
dpkg-query -W postgresql
dpkg-query -W postgresql-contrib
dpkg-query -W libpq-dev
```

### Cross-service and resource checks

```bash
systemctl show fastapi-tutorial --property=ActiveState,SubState,MainPID
systemctl show postgresql --property=ActiveState,SubState,MainPID
curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8000/
journalctl -u fastapi-tutorial -f
```

Both services should report `ActiveState=active` and `SubState=running`, and the FastAPI endpoint should return the application's expected successful status code.