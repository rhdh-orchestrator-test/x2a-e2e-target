

## Adversarial Review Findings

**Agent:** qe-checklist-auditor

**Summary:** The migration plan has one critical secret-exposure issue and five warning-level completeness/security issues: plaintext Redis credentials are reproduced in artifacts; available Memcached/Redis implementation artifacts are incorrectly reported as unavailable; Redis configuration permissions are underspecified; public listeners lack firewall/trust-boundary requirements; the Redis template is omitted; and cleanup of Redis directives is not justified or represented declaratively.

### [CRITICAL] migration-plan-cache.md, Credentials section, lines 128–136; migration-dependencies/cookbook_artifacts/cache-28db65e747f15be0aaa641a4f01c3fc43fcb0eb6/recipes/default.rb:8

The Redis password is exposed in the migration plan and source-derived artifacts. The plaintext value is explicitly reproduced even though the plan recommends Vault or external secret integration.

**Evidence:**
```
migration-plan-cache.md contains `Value: redis_secure_password_123`; the dependency recipe contains `'requirepass' => 'redis_secure_password_123'`. Anyone with access to the migration artifacts can retrieve the credential. Remove the plaintext value from the plan and derived artifacts, record only that a hardcoded credential was detected, rotate it, source it from Ansible Vault or an AAP/external-secret credential, and protect the rendered Redis configuration from logs.
```

### [WARNING] migration-plan-cache.md, File Structure and Dependencies sections, lines 44, 66, 96, 108–115

The plan incorrectly states that Redis and Memcached implementation artifacts are unavailable, omitting available provider/resource logic, package names, service-name derivation, configuration templates, and Redis resource behavior.

**Evidence:**
```
Available artifacts contradict the plan: `migration-dependencies/cookbook_artifacts/memcached-7992788f1a376defb902059063f5295e37d281cb/resources/memcached_instance.rb`; `migration-dependencies/cookbook_artifacts/redisio-05af811a10202c4b16258be2a7ed14d79e00d89e/resources/`; and `.../libraries/helpers.rb:7-12,32-37,52-54`. Evidence includes Memcached `service memcached_instance_name`, platform-dependent Redis package names `redis-server`/`redis`, and Redis service name `redis@#{instance_name}`. Update the plan to include these paths and document platform-dependent package/service names, including Debian-family `redis-server`/`redis@6379` and corresponding RHEL-family names.
```

### [WARNING] migration-plan-cache.md, Credentials and Ownership sections, lines 136 and 276–280

Redis configuration permissions are not adequately specified or verified. The plan says to use protected permissions but does not define owner, group, mode, or assert secure values during verification.

**Evidence:**
```
The source resource `_partial/_server.rb:3-4` defines `property :permissions, String, default: '0644'`, while `requirepass` is written into the configuration. Verification only runs `ls -l /etc/redis/6379.conf`. Require an explicit restrictive mode such as `0600` or an environment-appropriate equivalent, set ownership to the Redis service account, and assert those values in the checklist rather than relying on the source default.
```

### [WARNING] migration-plan-cache.md, Service Type and Instances / Checks sections, lines 17, 93, 155–157

Public Memcached and Redis listeners are carried forward without a required security-risk assessment, firewall restrictions, or trusted-network controls.

**Evidence:**
```
The plan specifies Memcached TCP and UDP on `0.0.0.0:11211` and Redis TCP on `0.0.0.0:6379`. The Memcached resource defaults `listen` to `0.0.0.0`, and the cache recipe configures Redis port 6379 with a password. Memcached is unauthenticated and Redis relies on password authentication as the only described protection. Prefer loopback or a specified private interface; if broad binding is required, document the trust boundary and add firewall rules limiting approved clients; disable Memcached UDP unless required; and ensure Redis is not externally reachable without network controls and protected authentication.
```

### [WARNING] migration-plan-cache.md, File Structure / Templates sections, lines 46–51 and 162–164

The plan omits the available Redis template and therefore does not fully describe generated configuration behavior.

**Evidence:**
```
The plan says `No templates are rendered by the supplied recipes`, but the dependency contains `migration-dependencies/cookbook_artifacts/redisio-05af811a10202c4b16258be2a7ed14d79e00d89e/templates/default/redis.conf.erb`. The Redis resource exposes properties including `permissions`, `address`, `requirepass`, replication directives, and `base_piddir`. Add the template and relevant resource files, and identify which properties render into `/etc/redis/6379.conf`, including password, bind/address, PID directory, replication directives, and file permissions.
```

### [WARNING] migration-plan-cache.md, Module Explanation and Expected Results, lines 80–88 and 263–268

Cleanup verification removes Redis directives without distinguishing source-generated defaults from intentionally configured behavior, explaining operational impact, or preserving the desired state declaratively.

**Evidence:**
```
The plan removes lines beginning with `replica-serve-stale-data`, `replica-read-only`, `repl-ping-replica-period`, `client-output-buffer-limit`, and `replica-priority`, and requires them to be absent. The source `_partial/_server.rb:22-31` defines these as normal Redis properties with defaults (`yes`, `yes`, `10`, a default client-output-buffer-limit array, and `100`). Document the reason and impact on replication, pub/sub, and clients; implement the intended state declaratively in the Redis template/configuration; and, if removal remains required, add idempotent post-render validation/remediation tied to configuration changes and test restart behavior.
```

---