---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook provisions a FastAPI application from the `main` branch of `https://github.com/dibanez/fastapi_tutorial.git` under `/opt/fastapi-tutorial`. It installs platform-specific Python, Git, PostgreSQL, and PostgreSQL development packages; creates a Python virtual environment; installs application requirements; initializes and starts PostgreSQL; creates the `fastapi` role and `fastapi_db` database; writes an application environment file; reloads systemd; and manages a FastAPI application service. The configured application name, port, systemd unit contents, and file metadata listed below are based on the original plan but require confirmation from the recipe source where noted by validation.

## Service Type and Instances

**Service Type**: Application Server with a PostgreSQL database dependency

**Configured Instances**:

- **fastapi-tutorial** *(service name and unit path assumed; confirm `service_name` in the recipe)*
  - Application path: `/opt/fastapi-tutorial`
  - Repository: `https://github.com/dibanez/fastapi_tutorial.git`
  - Revision: `main`
  - Virtual environment: `/opt/fastapi-tutorial/venv`
  - Systemd unit: `/etc/systemd/system/fastapi-tutorial.service` *(assumed; confirm from `service_name`)*
  - Runtime user: `root` *(unverified)*
  - Bind address: `0.0.0.0` *(unverified)*
  - Port: `8000` *(attribute value is verified; systemd usage is unverified)*
  - Startup command: `/opt/fastapi-tutorial/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000` *(unverified)*
  - Restart policy: `always` *(unverified)*
  - Startup dependency: `network.target` and `postgresql.service` *(unverified)*

**PostgreSQL dependency**:

- Service name: `postgresql`
- Database role: `fastapi`
- Database name: `fastapi_db`
- Database owner: `fastapi`
- Database host: `localhost`
- Port: PostgreSQL distribution default; no explicit port is configured in the cookbook

**Iterations**: None. No `.each` loops, collection iterations, or multiple application instances are used.

## File Structure

Only files used by the selected cookbook's reachable execution flow are listed below.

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

No static files are deployed with `cookbook_file` or `remote_file`.

The detected data bag files are not included because this cookbook does not reference any data bags in its reachable execution flow.

## Module Explanation

The cookbook performs operations in this order:

1. **`default`** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Evaluates `platform_family?('fedora', 'rhel')`.
   - On RHEL/Fedora systems, installs:
     - `python3`
     - `python3-pip`
     - `git`
     - `postgresql-server`
     - `postgresql-contrib`
     - `libpq-devel`
   - On non-RHEL/Fedora systems, installs:
     - `python3`
     - `python3-pip`
     - `python3-venv`
     - `git`
     - `postgresql`
     - `postgresql-contrib`
     - `libpq-dev`
   - On RHEL/Fedora systems, runs `execute[initialize_postgresql]` with `postgresql-setup --initdb`, guarded by `/var/lib/pgsql/data/PG_VERSION`.
   - Creates `/opt/fastapi-tutorial` with a `directory` resource. Owner, group, mode `0755`, and recursive creation are specified in the original plan but are unverified by the structured analysis.
   - Synchronizes the Git repository into `/opt/fastapi-tutorial` at revision `main` using `git[/opt/fastapi-tutorial]`.
   - Creates the virtual environment with `execute[create_venv]`:
     ```bash
     python3 -m venv /opt/fastapi-tutorial/venv
     ```
     The command is skipped when `/opt/fastapi-tutorial/venv` exists.
   - Installs Python dependencies with `execute[install_dependencies]` from:
     ```text
     /opt/fastapi-tutorial/requirements.txt
     ```
     The original plan states that this runs on every convergence because no idempotency guard is configured.
   - Enables and starts `service[postgresql]`.
   - Runs `execute[create_db_user]` as the PostgreSQL operating-system user through `sudo -u postgres`.
     - Creates the PostgreSQL role `fastapi` with a password.
     - Creates the `fastapi_db` database owned by `fastapi`.
     - Grants all privileges on `fastapi_db` to `fastapi`.
     - The original plan states that each command ends with `|| true`; confirm this behavior in the recipe.
   - Writes `/opt/fastapi-tutorial/.env` with `file[/opt/fastapi-tutorial/.env]`.
     - The file contains `PROJECT_NAME`, `API_VERSION`, and a PostgreSQL `DATABASE_URL`.
     - Exact values, ownership, group, and mode are unverified by the structured analysis. The original plan specifies `PROJECT_NAME="FastAPI Tutorial"`, `API_VERSION=1.0.0`, owner `root`, group `root`, and mode `0644`.
     - The database password must be stored in Ansible Vault or an approved secret backend during migration and must not be committed to source control.
   - Writes the systemd unit with `file[/etc/systemd/system/fastapi-tutorial.service]`.
     - The service name, unit path, contents, ownership, mode, and service behavior require confirmation from the recipe source.
     - The original plan proposes a unit that runs uvicorn from the virtual environment, uses `/opt/fastapi-tutorial` as its working directory, listens on port `8000`, runs as `root`, restarts automatically, and starts after `network.target` and `postgresql.service`.
   - Defines `execute[systemd_reload]` with:
     ```bash
     systemctl daemon-reload
     ```
     The original plan states that this resource has action `nothing` and is triggered immediately when the unit file changes; confirm notification behavior in the recipe.
   - Enables and starts the application service identified in the recipe as `service[service_name]`. The value `fastapi-tutorial` and corresponding unit path are assumptions requiring source confirmation.
   - The Ansible migration should use:
     - `ansible.builtin.package` for platform-specific packages.
     - `ansible.builtin.git` for the repository checkout.
     - A guarded command or virtual-environment module for virtual-environment creation.
     - PostgreSQL modules for role, database, and privilege management.
     - `ansible.builtin.copy` or `ansible.builtin.template` for `.env` and the systemd unit.
     - A systemd handler with `daemon_reload: true` when the unit changes.

## Dependencies

**External cookbook dependencies**: None listed in the analyzed execution flow.

**System package dependencies**:

RHEL/Fedora:

- `python3`
- `python3-pip`
- `git`
- `postgresql-server`
- `postgresql-contrib`
- `libpq-devel`

Non-RHEL/Fedora:

- `python3`
- `python3-pip`
- `python3-venv`
- `git`
- `postgresql`
- `postgresql-contrib`
- `libpq-dev`

**Python application dependency source**:

```text
/opt/fastapi-tutorial/requirements.txt
```

This file is supplied by the synchronized Git repository and installed into `/opt/fastapi-tutorial/venv`.

**Service dependencies**:

- `postgresql`
- Application service name: `fastapi-tutorial` *(assumed; confirm from the recipe)*

**Database dependencies**:

- PostgreSQL role `fastapi`
- PostgreSQL database `fastapi_db`

## Credentials

**Detection Summary**: 1 credential detected in 1 recipe file and written into 1 generated application configuration file.

**Source**:

- **Provider**: Hardcoded in `cookbooks/fastapi-tutorial/recipes/default.rb`
- **URL**: No secret-manager URL detected
- **Path**: No secret-manager path detected
- **Data bags**: No data bags or data bag items are referenced by this cookbook
- **External secret lookup**: None detected
- **Generated artifacts**: The `.env` file is generated locally during execution; it is not an operator-supplied credential source

### PostgreSQL application password

- **Variable(s)**:
  - Password supplied in the PostgreSQL `CREATE USER` SQL command
  - Password embedded in the `DATABASE_URL` written to `/opt/fastapi-tutorial/.env`
- **Inputs**:
  - PostgreSQL role: `fastapi`
  - Database name: `fastapi_db`
  - Host: `localhost`
  - URL scheme: `postgresql`
  - Password: hardcoded secret in the Chef recipe; literal value omitted
- **Source file(s)**:
  - `cookbooks/fastapi-tutorial/recipes/default.rb`
    - Consumed by `execute[create_db_user]`
    - Consumed by `file[/opt/fastapi-tutorial/.env]`
  - `cookbooks/fastapi-tutorial/attributes/default.rb`
    - Defines the application path but not the password
- **Current storage**: Hardcoded in Chef source and rendered into a plaintext `.env` file
- **Usage context**:
  - PostgreSQL role authentication
  - FastAPI application database connection
- **Secret origin**: Currently supplied from a hardcoded recipe value; during migration it must be retrieved from Ansible Vault, an AAP credential, or an approved external secret provider.
- **Ansible migration requirement**:
  - Use the retrieved secret for both PostgreSQL role creation and `DATABASE_URL` rendering.
  - Do not place the value in playbooks, role defaults, Git, command-line arguments, logs, or validation output.
  - Keep the secret-store authentication mechanism distinct from the retrieved database password.
  - The generated `.env` file is a local execution artifact and does not represent an additional operator-supplied credential.

No TLS certificate, private key, API key, token, Chef Vault item, CyberArk integration, Conjur lookup, or environment-variable secret lookup was detected.

## Checks for the Migration

**Files to verify**:

- `/opt/fastapi-tutorial/requirements.txt`
- `/opt/fastapi-tutorial/venv/`
- `/opt/fastapi-tutorial/.env`
- `/etc/systemd/system/fastapi-tutorial.service` *(assumed unit path; confirm from the recipe)*
- `/var/lib/pgsql/data/` on RHEL/Fedora
- Distribution-specific PostgreSQL data directories on non-RHEL systems
- PostgreSQL journal logs
- FastAPI service journal logs

**Service endpoints to check**:

- FastAPI: `0.0.0.0:8000` *(port and bind behavior require confirmation from the unit source)*
- PostgreSQL: local endpoint on the distribution-default port
- PostgreSQL Unix socket: no explicit socket path configured
- FastAPI Unix socket: none configured

**Templates rendered**:

- `.erb` templates: 0
- Inline generated files:
  - `/opt/fastapi-tutorial/.env`: 1 file resource render
  - `/etc/systemd/system/fastapi-tutorial.service`: 1 file resource render, if confirmed by the recipe

## Pre-flight checks

### Application instance: fastapi-tutorial

The application instance name and unit path must first be confirmed from the recipe's `service_name` value.

```bash
systemctl status fastapi-tutorial
systemctl is-enabled fastapi-tutorial
systemctl is-active fastapi-tutorial
systemctl cat fastapi-tutorial
```

Verify that the service is enabled and active, and that its unit references the expected application path, virtual-environment uvicorn binary, and configured port.

### PostgreSQL service

```bash
systemctl status postgresql
systemctl is-enabled postgresql
systemctl is-active postgresql
```

Expected result: PostgreSQL is enabled and active.

### Application directory and virtual environment

```bash
ls -ld /opt/fastapi-tutorial
ls -ld /opt/fastapi-tutorial/venv
test -x /opt/fastapi-tutorial/venv/bin/python
test -x /opt/fastapi-tutorial/venv/bin/pip
test -x /opt/fastapi-tutorial/venv/bin/uvicorn
```

Verify that the application directory and virtual environment exist and that Python, pip, and uvicorn are executable. The original plan specifies mode `0755` and root ownership for the application directory; confirm those values against the recipe.

### Repository and dependency validation

```bash
git -C /opt/fastapi-tutorial status --short
git -C /opt/fastapi-tutorial branch --show-current
test -f /opt/fastapi-tutorial/requirements.txt
/opt/fastapi-tutorial/venv/bin/pip check
```

Verify that the repository is present at the expected revision, `requirements.txt` exists, and `pip check` reports no broken dependencies.

### PostgreSQL role: fastapi

Use a secure authentication method and do not place the database password in shell history.

```bash
sudo -u postgres psql -d postgres -c "\du fastapi"
```

Expected result: the `fastapi` role exists.

### PostgreSQL database: fastapi_db

```bash
sudo -u postgres psql -d postgres -c "\l fastapi_db"
sudo -u postgres psql -d fastapi_db -c "SELECT current_database();"
sudo -u postgres psql -d fastapi_db -c "SELECT current_user;"
```

Expected result:

- `fastapi_db` exists.
- Its owner is `fastapi`.
- A connection to `fastapi_db` succeeds.

### Application configuration

```bash
stat -c '%a %U %G %n' /opt/fastapi-tutorial/.env
grep -E '^(PROJECT_NAME|API_VERSION|DATABASE_URL)=' /opt/fastapi-tutorial/.env
```

Verify that the file exists and has the expected ownership and permissions after confirming the recipe values. Confirm that the configured project name, API version, and local database connection are present without printing or exposing the password.

### Systemd configuration

```bash
systemd-analyze verify /etc/systemd/system/fastapi-tutorial.service
systemctl daemon-reload
systemctl show fastapi-tutorial --property=User,WorkingDirectory,ExecStart,Restart
```

Verify the unit syntax and confirm the service user, working directory, executable, restart policy, and port after the unit contents are confirmed from the recipe.

### FastAPI endpoint and port

```bash
curl -i http://127.0.0.1:8000/
curl -sS http://127.0.0.1:8000/ -o /tmp/fastapi-tutorial-response.txt -w '%{http_code}\n'
ss -ltnp | grep ':8000'
```

Verify that the application accepts TCP connections on port `8000` if that port is confirmed in the generated unit. The cookbook does not define a dedicated health endpoint, so `/health` must not be assumed.

### Application and PostgreSQL logs

```bash
journalctl -u fastapi-tutorial --since "15 minutes ago" --no-pager
journalctl -u postgresql --since "15 minutes ago" --no-pager
```

Verify that the FastAPI service has no startup traceback or import failure and that PostgreSQL has no startup or authentication errors.

### Process validation

```bash
pgrep -a -f '/opt/fastapi-tutorial/venv/bin/uvicorn'
ps -o user,pid,ppid,cmd -C uvicorn
```

Verify that uvicorn is running from `/opt/fastapi-tutorial/venv/bin/uvicorn`. Confirm the runtime user only after the systemd unit source verifies the configured `User` value.