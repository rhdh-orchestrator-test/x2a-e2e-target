---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: This cookbook provides one confirmed Memcached custom-resource instance named `memcached` and invokes Redis-related configuration through the `redisio` dependency. The analyzed Memcached attributes define memory, ports, listen address, connection limits, object size, experimental options, extra CLI options, and ulimit. The parent recipe also creates `/var/log/redis` and runs a configuration-cleanup block for `/etc/redis/6379.conf`. Redis server fields, authentication details, password storage, and the exact `redisio` service behavior are not verifiable from the supplied analysis because the relevant dependency recipes and complete recipe-level details are unavailable.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **`memcached`**: Confirmed Memcached custom-resource instance
  - Location/Path: Managed by the external `memcached` cookbook dependency
  - Port/Socket: TCP `11211`; UDP `11211`
  - Key Config:
    - Memory: `64` MB
    - Listen address: `0.0.0.0`
    - Maximum connections: `1024`
    - Maximum object size: `1m`
    - Experimental options: `[]`
    - Additional CLI options: `[]`
    - Ulimit: `1024`
    - Version: `nil` in the analyzed dependency attributes; no explicit version is selected by this cookbook
    - `threads`: No default is defined in the analyzed attributes
    - Service user: Not present in the analyzed attributes; source is unverified
    - Actions: The custom resource is present; `start` and `enable` actions are not explicitly confirmed by the supplied validation analysis

- **Redis server**: Redis-related configuration assigned by `cookebooks/cache/recipes/default.rb`; the exact server entry and resulting instance details are not fully verifiable
  - Location/Path: `/etc/redis/6379.conf` is referenced by the configuration-cleanup block
  - Port/Socket: Port `6379` is claimed by the original plan but is not confirmed by the supplied recipe-level analysis
  - Key Config:
    - Redis server attributes are assigned by the parent recipe
    - `node['redisio']['base_piddir'] = '/run/redis'` is claimed by the original plan but not confirmed by the supplied validation analysis
    - Authentication through `requirepass` is claimed but not confirmed
    - Removal of replication-related directives is confirmed as the intended behavior of the cleanup block:
      - `replica-serve-stale-data`
      - `replica-read-only`
      - `repl-ping-replica-period`
      - `client-output-buffer-limit`
      - `replica-priority`
    - The `redisio` and `redisio::enable` recipes are not present in the supplied repository listing, so exact installation, configuration, unit naming, enablement, and startup behavior cannot be derived

**Iterations**:

- One confirmed Memcached custom-resource instance: `memcached`
- No confirmed multi-item site, database, or server loop is reachable from the supplied analysis
- Redis server count and port-specific configuration are not verifiable from the supplied recipe-level analysis
- The `nginx_secrets` and `nginx_sites` catalog entries are unrelated to the reachable `cache` execution flow

## File Structure

**MANDATORY: Preserve this section from the original plan.**

Only files used or directly referenced by the reachable execution flow are listed below.

**Recipes:**
```text
cookbooks/cache/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
```

**Providers:**
```text
```

No provider file is present in the supplied reachable file listing. The `memcached_instance` custom resource is implemented by the external `memcached` dependency, but its provider path is not available in the analyzed files.

**Templates:**
```text
```

No templates are rendered by the reachable recipes.

**Attributes:**
```text
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb
```

**Files:**
```text
```

No static files are deployed by `cookbook_file` or `remote_file`.

The supplied structured summary reports 11 analyzed files, but does not enumerate the remaining files. This file structure is therefore limited to the reachable execution-flow files listed above.

## Module Explanation

The cookbook performs operations in this order:

1. **Memcached dependency** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - The parent recipe includes the external `memcached` recipe.
   - The dependency creates one confirmed custom resource: `memcached_instance['memcached']`.
   - The instance uses the analyzed attribute values:
     - Memory: `64`
     - TCP port: `11211`
     - UDP port: `11211`
     - Listen address: `0.0.0.0`
     - Maximum connections: `1024`
     - Maximum object size: `1m`
     - Experimental options: `[]`
     - Additional CLI options: `[]`
     - Ulimit: `1024`
   - The analyzed attributes do not define a default for `threads` or `service_user`.
   - Resource-level actions and any provider-generated configuration are supplied by the external dependency and are not fully available for verification.
   - Resources: one `memcached_instance` custom resource.
   - Iterations: `memcached` is the only confirmed named instance.

2. **Redis-related configuration** (`cookbooks/cache/recipes/default.rb`):
   - The parent recipe assigns Redis-related node attributes.
   - The recipe references the `redisio` dependency.
   - The `redisio` and `redisio::enable` recipes are missing from the supplied repository listing.
   - Redis server fields such as port, authentication, PID directory, and service behavior cannot be confirmed from the supplied validation analysis.
   - The intended Redis server entry is described by the original plan as port `6379`, but this value must be verified against the source recipe before migration.

3. **Redis log directory** (`cookbooks/cache/recipes/default.rb`):
   - Creates `/var/log/redis`.
   - Uses a `directory` resource.
   - Sets owner to `redis`.
   - Sets group to `redis`.
   - Sets mode to `0755`.
   - Uses recursive creation.
   - The Ansible migration must ensure that the `redis` group and user exist before applying ownership.

4. **Redis configuration cleanup** (`cookbooks/cache/recipes/default.rb`):
   - Executes `ruby_block['fix_redis_config']`.
   - Checks whether `/etc/redis/6379.conf` exists.
   - Reads the file when present.
   - Removes lines matching:
     - `replica-serve-stale-data`
     - `replica-read-only`
     - `repl-ping-replica-period`
     - `client-output-buffer-limit`
     - `replica-priority`
   - Writes the modified content back to `/etc/redis/6379.conf`.
   - Resources: one `ruby_block`.

5. **Redis service enablement** (`cookbooks/cache/recipes/default.rb`):
   - References `redisio::enable`.
   - The referenced recipe is missing from the supplied repository listing.
   - The exact Redis service unit name and whether the dependency starts the service cannot be confirmed.
   - The Ansible implementation should enable and start the verified Redis service only after configuration and log-directory preparation.

## Dependencies

**External cookbook dependencies**:

- `memcached`, version constraint `~> 6.0`
- `redisio`, no version constraint

**System package dependencies**:

- No package names are explicitly declared by the reachable parent recipe.
- Memcached installation is delegated to the external `memcached_instance` resource.
- Redis installation is delegated to the missing `redisio` dependency.
- No system package name is verified by the supplied analysis; do not invent package names.

**Service dependencies**:

- Memcached: Managed by the external `memcached_instance['memcached']` resource; exact lifecycle actions require dependency verification.
- Redis: Referenced through the missing `redisio` and `redisio::enable` recipes.
- Redis configuration path referenced by the cleanup block: `/etc/redis/6379.conf`.

## Credentials

**Detection Summary**: No credential value is verifiable from the supplied validation analysis. One potential Redis authentication credential is reported by the original plan but remains unverified.

**Source**:
  - **Provider**: Reported as a recipe-supplied or hardcoded Chef value; not verified by the supplied analysis
  - **URL**: None identified
  - **Path**: Reported as the `requirepass` field in the Redis server attributes; not verified

### Potential Redis authentication password

- **Variable(s)**: `node['redisio']['servers']`, specifically the `requirepass` field in the reported Redis server configuration
- **Inputs**:
  - Redis server port: `6379` as reported by the original plan; unverified
  - Redis password field: `requirepass`
  - Redis configuration base PID directory: `node['redisio']['base_piddir']`
  - Original access expression: `node['redisio']['servers'][0]['requirepass']`
- **Source file(s)**:
  - `cookbooks/cache/recipes/default.rb` — reported as defining the Redis server configuration; the password field and literal value are not exposed by the supplied analysis
  - `/etc/redis/6379.conf` — reported target configuration path; port-specific use is unverified
- **Current storage**: Reported as a hardcoded Chef attribute value; unverified
- **Usage context**: Intended for Redis client authentication through the `redisio` server configuration
- **Secret origin**: If confirmed in the source recipe, the value is supplied locally by Chef rather than retrieved from an external secret store or generated during execution
- **Ansible migration**:
  - Store the value in Ansible Vault or an approved external secret manager.
  - Retain the input name and source reference without reproducing the secret.
  - Do not place the value in `defaults/main.yml`, plaintext task files, shell history, or generated logs.
  - Render it into the Redis configuration with protected permissions.
  - Notify the verified Redis service only when the configuration changes.

### Data bag and secret-provider analysis

- No data bags are confirmed as inputs to the reachable `cache` execution flow.
- The repository catalog contains unrelated Nginx entries:
  - `data_bags/nginx_secrets/site.json`
  - `data_bags/nginx_sites/ci.cluster.local.json`
  - `data_bags/nginx_sites/status.cluster.local.json`
  - `data_bags/nginx_sites/test.cluster.local.json`
- These entries are not migration inputs for the cache module.
- The supplied validation analysis does not identify a Chef Vault, Conjur, CyberArk, AWS Secrets Manager, environment-variable secret reference, TLS private key, or database connection string. These absence claims are limited to the supplied analysis.

## Checks for the Migration

**Files to verify**:

- `cookbooks/cache/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb`
- `/etc/redis/6379.conf`
- `/var/log/redis`
- `/run/redis`, if the Redis PID directory is confirmed
- Memcached service configuration generated by the external dependency

**Service endpoints to check**:

- Memcached TCP: `11211`
- Memcached UDP: `11211`
- Redis TCP: `6379`, only after confirming the Redis server configuration
- Unix sockets: None identified
- Memcached binding: `0.0.0.0`
- Redis binding: Not visible in the supplied reachable files

**Templates rendered**:

- Reachable templates: `0`
- No template files are present in the supplied file structure.
- External Memcached and Redis dependencies may generate configuration internally, but their templates are unavailable.

## Pre-flight checks

### Memcached instance: `memcached`

```bash
systemctl status memcached
systemctl is-enabled memcached
systemctl is-active memcached
```

If the external dependency uses a different unit name, determine the deployed unit name rather than assuming an alternate service name.

```bash
printf "version\r\n" | nc -w 2 127.0.0.1 11211
```

Expected result: a response beginning with `VERSION`.

```bash
ss -ltnp | grep ':11211'
ss -lunp | grep ':11211'
```

Expected result: Memcached is listening on TCP and UDP port `11211`.

Verify the deployed configuration or service command line contains:

```text
memory: 64 MB
TCP port: 11211
UDP port: 11211
listen address: 0.0.0.0
maximum connections: 1024
maximum object size: 1m
ulimit: 1024
```

### Redis server: reported port `6379`

Confirm the port and service unit from the source recipe or deployed `redisio` configuration before running port-specific checks.

```bash
systemctl status redis
systemctl is-enabled redis
systemctl is-active redis
```

If the dependency creates a versioned or port-specific unit, use the actual deployed unit name.

```bash
ss -ltnp | grep ':6379'
```

Run the authentication check only if `requirepass` is confirmed and provide the secret through a protected environment or approved secret-management mechanism:

```bash
REDISCLI_AUTH="$REDIS_PASSWORD" redis-cli -p 6379 PING
```

Expected result:

```text
PONG
```

Verify the configuration file and reported settings without exposing any secret value:

```bash
test -f /etc/redis/6379.conf
grep -nE '^(port|dir|pidfile|logfile)' /etc/redis/6379.conf
```

If authentication is confirmed, verify only the presence and protected handling of the authentication directive; do not print its value.

Verify that the cleanup directives are absent:

```bash
grep -nE '^(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' /etc/redis/6379.conf
```

Expected result: no matching lines are returned.

Check the Redis log directory and PID directory:

```bash
stat -c '%A %U:%G %n' /var/log/redis
test -d /run/redis
```

Expected `/var/log/redis` ownership and mode:

```text
redis:redis
0755
```

Check recent service logs using the verified Redis unit name:

```bash
journalctl -u redis --since "10 minutes ago" --no-pager
```

If Redis writes to a configured file, verify the exact path from `/etc/redis/6379.conf` before reading it.

If authentication is confirmed, validate basic operation without placing the secret in the command line:

```bash
REDISCLI_AUTH="$REDIS_PASSWORD" redis-cli -p 6379 SET migration_health_check ok
REDISCLI_AUTH="$REDIS_PASSWORD" redis-cli -p 6379 GET migration_health_check
REDISCLI_AUTH="$REDIS_PASSWORD" redis-cli -p 6379 DEL migration_health_check
```

Expected results:

- `SET` returns `OK`
- `GET` returns `ok`
- `DEL` returns `1` when the key exists

After changing the Ansible-managed Redis configuration:

```bash
systemctl status redis
journalctl -u redis --since "5 minutes ago" --no-pager
REDISCLI_AUTH="$REDIS_PASSWORD" redis-cli -p 6379 PING
```

Confirm that the verified Redis service remains active and responds with `PONG`.