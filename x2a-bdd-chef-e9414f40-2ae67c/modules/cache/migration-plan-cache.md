---
source-path: cookbooks/cache
---

# Migration Plan: cache

**TLDR**: The `cache` cookbook configures a Memcached instance named `memcached` on TCP/UDP port `11211` and one Redis instance represented as `redis-6379` on TCP port `6379`. Memcached uses the reachable `memcached_instance[memcached]` resource with 64 MB memory, wildcard listening, 1024 maximum connections, a 1 MB maximum object size, and start/enable actions reported by the analyzed recipe. Redis configuration is referenced by the parent recipe, but the `redisio` and `redisio::enable` implementations are unavailable; the migration must therefore explicitly provide Redis installation, configuration, and service management. The Redis authentication value must be supplied through protected secret storage rather than source control.

## Service Type and Instances

**Service Type**: Cache

**Configured Instances**:

- **memcached**: Memcached caching service
  - Location/Path: `/var/log/memcached`, `/var/run/memcached`
  - Port/Socket: TCP `11211`, UDP `11211`
  - Key Config: 64 MB memory, listen address `0.0.0.0`, maximum connections `1024`, maximum object size `1m`, ulimit `1024`, empty experimental and additional option lists, no explicit package version, start and enable actions
  - Threads: `node['memcached']['threads']`; no default is present in the supplied attributes file
  - Service user/group: Receives `service_user`; exact custom-resource group behavior depends on the unavailable implementation

- **redis-6379**: Redis server configured by the parent recipe on port `6379`
  - Location/Path: Configuration `/etc/redis/6379.conf`; PID directory `/run/redis`; log directory `/var/log/redis`
  - Port/Socket: TCP `6379`
  - Key Config: Redis authentication through the `requirepass` field, with the value supplied through protected migration secret storage
  - Configuration cleanup: Removes matching lines for `replica-serve-stale-data`, `replica-read-only`, `repl-ping-replica-period`, `client-output-buffer-limit`, and `replica-priority` when present
  - Service management: Intended to be installed, enabled, and started through the unavailable `redisio` and `redisio::enable` recipes; the exact package and service unit are unresolved

## File Structure

**MANDATORY: Preserve this section from the original plan.**

### Recipes

```text
cookbooks/cache/recipes/default.rb
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb
```

### Providers

```text
```

No provider file is present in the supplied execution tree. The Memcached provider is encapsulated by the external `memcached_instance` custom resource.

### Templates

```text
```

No templates are rendered by the reachable execution flow.

### Attributes

```text
migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb
```

### Files

```text
```

No static files are deployed by `cookbook_file` or `remote_file`.

### Data bags

No data bags are referenced by the reachable `cache` execution flow. The repository catalog entries `nginx_secrets` and `nginx_sites` are unrelated and are excluded from this migration.

## Module Explanation

The cookbook performs operations in this order:

1. **`cache::default`** (`cookbooks/cache/recipes/default.rb`):
   - Includes the Memcached dependency through `include_recipe 'memcached'`.
   - Sets one Redis server on port `6379`.
   - Sets the Redis base PID directory to `/run/redis`.
   - Includes the unavailable `redisio` recipe.
   - Creates `/var/log/redis` with owner `redis`, group `redis`, mode `0755`, and recursive directory handling.
   - Runs `ruby_block[fix_redis_config]` against `/etc/redis/6379.conf`.
   - Includes the unavailable `redisio::enable` recipe.
   - The detailed recipe behavior is present in the migration-plan source, but the validation summary does not independently expose the recipe contents. Redis-specific values and cleanup behavior should be confirmed against the source before implementation.

2. **`memcached::default`** (`migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`):
   - Instantiates `memcached_instance[memcached]`.
   - Passes memory `64`, TCP port `11211`, UDP port `11211`, listen address `0.0.0.0`, maximum connections `1024`, maximum object size `1m`, ulimit `1024`, empty experimental options, and empty additional CLI options.
   - Passes `node['memcached']['threads']`, whose default is unresolved in the supplied attributes file.
   - Passes `service_user` as the service user.
   - Requests start and enable actions.
   - The custom-resource implementation is external and is not included in the supplied execution tree; service-user group creation and runtime directory behavior must be verified during migration.

3. **`redisio`** (referenced by `cookbooks/cache/recipes/default.rb`):
   - Intended to install and configure the Redis instance represented as `redis-6379`.
   - The recipe file is unavailable.
   - The supplied source does not establish the Redis package name, service unit name, configuration template, or exact generated service behavior.
   - The Ansible implementation must provide these operations after selecting verified package and service variables for the target distribution.

4. **`ruby_block[fix_redis_config]`** (`cookbooks/cache/recipes/default.rb`):
   - Checks whether `/etc/redis/6379.conf` exists.
   - Removes complete lines beginning with `replica-serve-stale-data`, `replica-read-only`, `repl-ping-replica-period`, `client-output-buffer-limit`, and `replica-priority`.
   - Writes the modified file back in place.
   - Does nothing when the file does not exist.
   - The migration should preserve this behavior with controlled configuration editing after Redis configuration generation.
   - No explicit service restart notification is declared; restart or reload should occur only when the Ansible configuration task changes the file.

5. **`redisio::enable`** (referenced by `cookbooks/cache/recipes/default.rb`):
   - Intended to enable Redis at boot and provide service management.
   - The recipe file is unavailable.
   - The migration must explicitly enable and start the verified Redis service unit for the target operating system.

## Dependencies

**External cookbook dependencies**:

- `memcached`, version constraint `~> 6.0`
- `redisio`, no version constraint

Reachable dependency status:

- `memcached::default` is reachable.
- `redisio` is referenced but unavailable.
- `redisio::enable` is referenced but unavailable.

**System package dependencies**:

- `memcached`, with no explicit version pin because `node['memcached']['version']` is `nil`
- Redis package: unresolved from the supplied source; select and verify the distribution-specific package before implementation

**Service dependencies**:

- `memcached`: start and enable
- `redis-6379`: intended to start and enable through `redisio` and `redisio::enable`; exact service unit unresolved

**Supported platforms**:

- Ubuntu `>= 18.04`
- CentOS `>= 7.0`

## Credentials

**Detection Summary**: 1 credential identified by the migration-plan source in 1 file; the validation summary cannot independently verify the recipe-level finding because the detailed recipe contents are not included in the structured analysis.

**Source**:

- **Provider**: Hardcoded Chef recipe value identified by the source plan; migrate to Ansible Vault, an external secret manager, or an AAP-managed credential
- **URL**: None detected
- **Path**: None detected
- **Secret origin**: Supplied in the original Chef recipe; the migration must retrieve or supply it through protected secret storage. It must not be reproduced in defaults, logs, examples, or source control.

### Redis password

- **Variable(s)**: `node['redisio']['servers'][0]['requirepass']`; migration variable `redis_password`
- **Inputs**:
  - Redis server collection: `node['redisio']['servers']`
  - Server port: `node['redisio']['servers'][0]['port']` → `6379`
  - Authentication field: `node['redisio']['servers'][0]['requirepass']`
  - PID directory: `node['redisio']['base_piddir']` → `/run/redis`
- **Source file(s)**:
  - Defined in `cookbooks/cache/recipes/default.rb`
  - Consumed by the Redis configuration for the `redis-6379` instance
- **Current storage**: Hardcoded Chef attribute value in the source plan
- **Usage context**: Redis client authentication through the `requirepass` configuration directive
- **Migration storage**: Store the value in Ansible Vault, an external secret manager, or an AAP credential. Render it without exposing it in task output or repository files.
- **Validation status**: The source plan reports this credential, but the supplied structured validation summary does not independently verify the recipe contents.

No Memcached password, token, API key, certificate, or private-key reference was detected.

## Checks for the Migration

**Files to verify**:

- `cookbooks/cache/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/recipes/default.rb`
- `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/attributes/default.rb`
- `/etc/redis/6379.conf`
- `/var/log/redis`
- `/var/log/memcached`
- `/var/run/memcached`
- `/run/redis`

**Service endpoints to check**:

- `memcached`: TCP `0.0.0.0:11211`
- `memcached`: UDP `0.0.0.0:11211`
- `redis-6379`: TCP port `6379`

**Templates rendered**:

- No Chef templates are rendered by the reachable execution flow.
- Render count: `0`

**Configuration transformations**:

- Verify that `/etc/redis/6379.conf` exists after Redis configuration.
- Verify that the five unwanted replication-related directive patterns are absent after cleanup.
- Verify that Redis authentication remains configured without exposing the secret in logs or command output.

## Pre-flight checks

### Memcached instance: `memcached`

```bash
systemctl status memcached
systemctl is-enabled memcached
systemctl is-active memcached
ps aux | grep '[m]emcached'

ss -tlnp | grep ':11211'
ss -lunp | grep ':11211'

printf "version\r\n" | nc -w 2 127.0.0.1 11211
printf "stats\r\n" | nc -w 2 127.0.0.1 11211

ls -ld /var/log/memcached
ls -ld /var/run/memcached
```

Expected results:

- The `memcached` service is active and enabled.
- A Memcached process is running.
- TCP and UDP listeners exist on port `11211`.
- The version check returns a response beginning with `VERSION`.
- The runtime and log directories exist with ownership suitable for the configured service user and group.

### Redis instance: `redis-6379`

The exact Redis service unit is unresolved because the `redisio` implementation is unavailable. Set the target platform’s verified service name before running the checks.

```bash
systemctl status <verified-redis-service-name>
systemctl is-enabled <verified-redis-service-name>
systemctl is-active <verified-redis-service-name>
ps aux | grep '[r]edis-server'

ss -tlnp | grep ':6379'

test -f /etc/redis/6379.conf
test -d /run/redis
test -d /var/log/redis

grep -q '^port[[:space:]]\+6379' /etc/redis/6379.conf

if grep -Eq '^(replica-serve-stale-data|replica-read-only|repl-ping-replica-period|client-output-buffer-limit|replica-priority)' /etc/redis/6379.conf; then
  echo "Unexpected replication-related directive found"
  exit 1
fi

REDISCLI_AUTH="$REDIS_PASSWORD" redis-cli -h 127.0.0.1 -p 6379 PING
journalctl -u <verified-redis-service-name> --no-pager -n 50
```

Expected results:

- The verified Redis service is active and enabled.
- A Redis server process is running.
- Redis is listening on TCP port `6379`.
- `/etc/redis/6379.conf`, `/run/redis`, and `/var/log/redis` exist.
- The configured port is `6379`.
- The five removed directive patterns produce no matching output.
- Authenticated Redis connectivity returns `PONG`.
- No secret value is printed in command output, logs, or migration artifacts.

After changing `/etc/redis/6379.conf`, verify that the service is restarted or reloaded only when the Ansible configuration task reports a change, then repeat the Redis listener and authenticated connectivity checks.