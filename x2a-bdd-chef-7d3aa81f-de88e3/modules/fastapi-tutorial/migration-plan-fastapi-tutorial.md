---
source-path: cookbooks/fastapi-tutorial
---

# Migration Plan: fastapi-tutorial

**TLDR**: This cookbook deploys one FastAPI application from `https://github.com/dibanez/fastapi_tutorial.git` at revision `main`, installs Python, Git, PostgreSQL, and platform-specific development dependencies, creates a Python virtual environment, installs the repository requirements, creates the PostgreSQL database and user, writes an application environment file, and manages a FastAPI systemd service. The analyzed application port is **8000**. The PostgreSQL password is embedded in the Chef recipe and must be migrated to Ansible Vault or an AAP credential without exposing the value.

## Service Type and Instances

**Service Type**: Application Server with a PostgreSQL database dependency

**Configured Instances**:

- **fastapi-tutorial**: FastAPI application instance
  - Application path: `/opt/fastapi-tutorial`
  - Repository: `https://github.com/dibanez/fastapi_tutorial.git`
  - Revision: `main`
  - Virtual environment: `/opt/fastapi-tutorial/venv`
  - Application import target: `app.main:app`
  - Listen address: `0.0.0.0`
  - Listen port: **8000**, from `node['fastapi_tutorial']['service_port']`
  - Expected systemd service name: `fastapi-tutorial`; exact unit path and unit contents require source verification
  - Service user, working directory, restart policy, and systemd ordering: require source verification

- **PostgreSQL**: Local database dependency
  - Service name: `postgresql`
  - Database: `fastapi_db`
  - Database user: `fastapi`
  - Database host: `localhost`
  - Database owner: `fastapi`
  - Connection port: PostgreSQL’s conventional default, **5432**; no port is explicitly configured by the analyzed recipe
  - Socket path and non-RHEL data directory: package-managed and not explicitly configured by the analyzed recipe

The analyzed recipe has two platform-specific package branches.

**Fedora/RHEL family**:

- `python3`
- `python3-pip`
- `git`
- `postgresql-server`
- `postgresql-contrib`
- `libpq-devel`

**Other supported platforms**:

- `python3`
- `python3-pip`
- `python3-venv`
- `git`
- `postgresql`
- `postgresql-contrib`
- `libpq-dev`

No package versions are specified in the analyzed recipe. Ubuntu support and version constraints require metadata verification.

## File Structure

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

No template files are identified. The analyzed recipe uses inline `file` resources for configuration files.

**Attributes:**
```text
cookbooks/fastapi-tutorial/attributes/default.rb
```

**Files:**
```text
```

No static files are identified for deployment with `cookbook_file` or `remote_file`.

The repository catalog contains data bags named `nginx_secrets` and `nginx_sites`, but neither is referenced by the reachable execution flow of `fastapi-tutorial`. They are not migration dependencies for this cookbook.

## Module Explanation

The cookbook performs operations in the following analyzed order. Details marked as requiring source verification are not treated as confirmed until checked against the recipe.

1. **`default` recipe — Fedora/RHEL package branch** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Runs when `platform_family?('fedora', 'rhel')` is true.
   - Installs `python3`, `python3-pip`, `git`, `postgresql-server`, `postgresql-contrib`, and `libpq-devel`.
   - Uses one package resource receiving the six-package list.
   - Package versions are not specified.

2. **`initialize_postgresql`** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Analyzed resource: `execute[initialize_postgresql]`.
   - Runs on Fedora/RHEL-family platforms.
   - Executes `postgresql-setup --initdb`.
   - The `creates` guard and exact PostgreSQL data path require source verification. If confirmed, the equivalent Ansible task should use `creates: /var/lib/pgsql/data/PG_VERSION`.

3. **`default` recipe — non-Fedora/RHEL package branch** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Runs on platforms outside the Fedora/RHEL branch.
   - Installs `python3`, `python3-pip`, `python3-venv`, `git`, `postgresql`, `postgresql-contrib`, and `libpq-dev`.
   - Uses one package resource receiving the seven-package list.

4. **Application directory** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Analyzed resource: `directory[node['fastapi_tutorial']['app_path']]`.
   - Resolves to `/opt/fastapi-tutorial`.
   - Creates the application directory.
   - Ownership, permissions, and recursive creation behavior require source verification.

5. **Git checkout** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Analyzed resource: `git[node['fastapi_tutorial']['app_path']]`.
   - Uses repository attribute `node['fastapi_tutorial']['repository']`.
   - Uses revision attribute `node['fastapi_tutorial']['revision']`.
   - The configured values are `https://github.com/dibanez/fastapi_tutorial.git`, destination `/opt/fastapi-tutorial`, and revision `main`.
   - Exact synchronization and update behavior require source verification.

6. **Python virtual environment** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Analyzed resource: `execute[create_venv]`.
   - Creates `/opt/fastapi-tutorial/venv` using `python3 -m venv`.
   - The exact guard behavior requires source verification.

7. **Python dependency installation** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Analyzed resource: `execute[install_dependencies]`.
   - Installs dependencies from `/opt/fastapi-tutorial/requirements.txt`.
   - Uses `/opt/fastapi-tutorial/venv/bin/pip`.
   - Working directory and exact command guards require source verification.

8. **PostgreSQL service** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Analyzed resource: `service[postgresql]`.
   - Enables and starts the `postgresql` service.

9. **PostgreSQL database and user creation** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
   - Analyzed resource: `execute[create_db_user]`.
   - Executes PostgreSQL commands as the `postgres` operating-system user.
   - Creates the PostgreSQL role `fastapi`.
   - Creates database `fastapi_db` owned by `fastapi`.
   - Grants privileges on `fastapi_db` to `fastapi`.
   - The original password is embedded in the recipe and must be replaced with a protected Ansible variable.
   - The original shell commands use error suppression; the migration should use idempotent `community.postgresql` modules instead of reproducing unconditional `|| true` behavior.

10. **Application environment file** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
    - Analyzed resource: `file[#{node['fastapi_tutorial']['app_path']}/.env]`.
    - Resolves to `/opt/fastapi-tutorial/.env`.
    - Contains the application configuration and a PostgreSQL `DATABASE_URL`; exact keys, contents, ownership, and permissions require source verification.
    - Render the file with `ansible.builtin.copy` or `ansible.builtin.template`.
    - Store the database password in Ansible Vault or an AAP credential.
    - Use `no_log: true` on tasks that could expose the rendered connection string.

11. **FastAPI systemd unit** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
    - Analyzed resource: `file[/etc/systemd/system/#{service_name}.service]`.
    - The exact value of `service_name`, unit path, unit contents, ownership, permissions, command, working directory, restart policy, and ordering require source verification.
    - The analyzed port attribute supports port `8000`.
    - The expected migrated service is `fastapi-tutorial.service`; verify this name against the source before deployment.
    - Deploy the unit with `ansible.builtin.copy` or `ansible.builtin.template`.

12. **Systemd reload** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
    - Analyzed resource: `execute[systemd_reload]`.
    - Executes `systemctl daemon-reload`.
    - Notification timing requires source verification.
    - Implement as a handler notified when the systemd unit changes.

13. **FastAPI service** (`cookbooks/fastapi-tutorial/recipes/default.rb`):
    - Analyzed resource: `service[fastapi-tutorial]`.
    - Enables and starts the FastAPI service.
    - Preserve the analyzed service resource name, while verifying the exact unit name before migration.

There are no iterable collection attributes and no `.each` loops. No additional instance expansion is required.

## Dependencies

**External cookbook dependencies**: Not established by the supplied metadata analysis; verify `metadata.rb` before migration.

**System package dependencies**:

Fedora/RHEL branch:

- `python3`
- `python3-pip`
- `git`
- `postgresql-server`
- `postgresql-contrib`
- `libpq-devel`

Non-Fedora/RHEL branch:

- `python3`
- `python3-pip`
- `python3-venv`
- `git`
- `postgresql`
- `postgresql-contrib`
- `libpq-dev`

**Service dependencies**:

- `postgresql.service`
- `fastapi-tutorial.service` as the expected application unit name, subject to source verification

The application requires PostgreSQL to be available before database connectivity is tested. Any systemd `After=` declaration must be confirmed from the source unit content.

## Credentials

**Detection Summary**: 1 credential detected across 1 source file, used in two related contexts: PostgreSQL user creation and the application database connection string.

**Source**:
  - **Provider**: None detected; the current credential is hardcoded in the Chef recipe.
  - **URL**: No secret-management URL detected.
  - **Path**: No Vault, CyberArk, AWS Secrets Manager, Chef Vault, encrypted data bag, or other secret-provider path detected.
  - **Referenced data bags**: None. The unrelated `nginx_secrets` and `nginx_sites` data bags are not consumed by this cookbook.

### PostgreSQL application password

- **Variable(s)**:
  - No named Chef attribute is used.
  - The password is embedded directly in the `create_db_user` command.
  - The same credential is embedded in the `DATABASE_URL` written to `.env`.
- **Inputs**:
  - PostgreSQL user: `fastapi`
  - PostgreSQL database: `fastapi_db`
  - PostgreSQL host: `localhost`
  - PostgreSQL connection scheme: `postgresql://`
  - PostgreSQL password: hardcoded in the recipe; value intentionally omitted
  - PostgreSQL commands execute through `sudo -u postgres psql`
- **Source file(s)**:
  - `cookbooks/fastapi-tutorial/recipes/default.rb` — PostgreSQL role, database, and privilege commands
  - `cookbooks/fastapi-tutorial/recipes/default.rb` — `.env` resource containing `DATABASE_URL`
- **Current storage**: Hardcoded in Chef source.
- **Usage context**:
  - Authenticates PostgreSQL role `fastapi`.
  - Supplies the application database connection through `DATABASE_URL`.
- **Secret origin**: Currently supplied as a hardcoded recipe value. During migration, retrieve it from Ansible Vault or an AAP credential. It is not generated locally.
- **Migration handling**:
  - Pass the protected value to `community.postgresql.postgresql_user`.
  - Use the same protected value when rendering `.env`.
  - Apply `no_log: true` to credential-consuming tasks where practical.
  - Do not commit the credential to Git or expose it in command output, logs, or shell history.

## Checks for the Migration

**Files to verify**:

- `/opt/fastapi-tutorial`
- `/opt/fastapi-tutorial/requirements.txt`
- `/opt/fastapi-tutorial/venv`
- `/opt/fastapi-tutorial/.env`
- Expected unit path `/etc/systemd/system/fastapi-tutorial.service`, subject to source verification
- Fedora/RHEL initialization path `/var/lib/pgsql/data/PG_VERSION`, if confirmed by the recipe
- PostgreSQL database `fastapi_db`
- PostgreSQL role `fastapi`

**Service endpoints to check**:

- FastAPI HTTP endpoint: `0.0.0.0:8000`
- PostgreSQL local endpoint: `localhost:5432` as the conventional default; no explicit cookbook port is confirmed
- PostgreSQL local Unix socket: package-managed; exact path is not configured by the analyzed recipe

**Templates rendered**: None identified.

**Inline files created**:

- `/opt/fastapi-tutorial/.env` — one analyzed file resource
- Expected `/etc/systemd/system/fastapi-tutorial.service` — one analyzed systemd file resource; exact resolved path requires source verification

## Pre-flight checks

```bash
# Verify the application instance
test -d /opt/fastapi-tutorial
test -f /opt/fastapi-tutorial/requirements.txt
test -d /opt/fastapi-tutorial/venv

# Verify the repository checkout
git -C /opt/fastapi-tutorial remote -v
git -C /opt/fastapi-tutorial rev-parse --abbrev-ref HEAD
git -C /opt/fastapi-tutorial rev-parse HEAD

# Verify the application import target is provided by the repository
/opt/fastapi-tutorial/venv/bin/python -c 'import app.main'

# Verify the Python environment
test -x /opt/fastapi-tutorial/venv/bin/python
test -x /opt/fastapi-tutorial/venv/bin/pip
/opt/fastapi-tutorial/venv/bin/python --version
/opt/fastapi-tutorial/venv/bin/pip check

# Verify environment-file permissions and key names without printing its contents
stat -c '%U:%G %a %n' /opt/fastapi-tutorial/.env
grep -E '^(PROJECT_NAME|API_VERSION|DATABASE_URL)=' /opt/fastapi-tutorial/.env
```

Do not print the complete `.env` file because it contains a database credential.

```bash
# Verify the PostgreSQL instance
systemctl status postgresql --no-pager
systemctl is-enabled postgresql
systemctl is-active postgresql

# Check the conventional PostgreSQL port if the deployment uses the default
ss -ltnp | grep ':5432'
```

```bash
# Verify the PostgreSQL role and database
sudo -u postgres psql -d postgres -c "\du fastapi"
sudo -u postgres psql -d postgres -c "\l fastapi_db"
sudo -u postgres psql -d fastapi_db -c "SELECT current_database(), current_user;"

# Validate application-role connectivity without placing a password in shell history
psql -W -h localhost -U fastapi -d fastapi_db -c "SELECT version();"
psql -W -h localhost -U fastapi -d fastapi_db -c "SELECT current_database();"
```

```bash
# Verify the expected FastAPI service instance after confirming the unit name
systemctl cat fastapi-tutorial.service
systemctl is-enabled fastapi-tutorial
systemctl is-active fastapi-tutorial
systemctl status fastapi-tutorial --no-pager

# Validate the unit file if the expected path is confirmed
systemd-analyze verify /etc/systemd/system/fastapi-tutorial.service

# Verify the running FastAPI process
ps aux | grep '[u]vicorn'
```

```bash
# Verify the FastAPI endpoint
ss -ltnp | grep ':8000'
curl -I http://127.0.0.1:8000/
curl -sS http://127.0.0.1:8000/ | head
```

The HTTP request should connect successfully and return an application response. The cookbook does not establish a dedicated health endpoint, so `/health` must not be required unless the checked-out application provides it.

```bash
# Verify service logs
journalctl -u fastapi-tutorial --no-pager -n 100
journalctl -u postgresql --no-pager -n 100

# Verify current service states and recent failures
systemctl show fastapi-tutorial -p ActiveState -p SubState -p ExecMainStatus -p NRestarts
systemctl show postgresql -p ActiveState -p SubState
```

### Platform-specific PostgreSQL initialization check

On Fedora/RHEL systems, verify the initialization path only if it is confirmed by the recipe:

```bash
test -f /var/lib/pgsql/data/PG_VERSION
```

On non-Fedora/RHEL systems, verify that the installed PostgreSQL package initialized its package-managed data directory and that `postgresql.service` is active. The analyzed cookbook does not define a custom non-Fedora/RHEL data path.