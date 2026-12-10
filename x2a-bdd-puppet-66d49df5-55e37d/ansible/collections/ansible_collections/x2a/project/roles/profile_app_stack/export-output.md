# Migration Summary for profile_app_stack

- **Total items:** 51
- **Completed:** 51
- **Pending:** 0
- **Missing:** 0
- **Errors:** 0
- **Write attempts:** 1
- **Validation attempts:** 1

## Final Validation Report

All migration tasks have been completed successfully

<apme_check_results total="0" errors="0" warnings="0"/>

### Review Report

## Review Summary

### Findings
- **[Category 2 – Missing application prerequisite] Severity: High: `tasks/monitoring.yml: Schedule application health check`** - The cron job referenced `/usr/local/bin/app-healthcheck.sh`, but the role never installed or created that script. Replaced it with a direct `systemctl is-active` health check.
- **[Category 1 – Missing prerequisite] Severity: High: `tasks/redis.yml`** - Redis configuration referenced undefined `profile_redis_cluster_maxmemory_mb`. Added a role default of `256`.
- **[Category 4 – Ordering] Severity: Medium: `tasks/main.yml`** - The role’s task orchestration did not execute the base system, Redis, and related profile configuration tasks. Updated the include order so credentials are validated first, followed by base services, Redis, Python/runtime setup, PostgreSQL, database provisioning, application deployment, service configuration, and monitoring.
- **[Category 6 – Argument specs] Severity: High: `meta/argument_specs.yml`** - Argument specifications documented `app_stack_secret_key`, while the AAP injector supplies `secret_key`. Database credentials were also incorrectly treated as optional despite being required by runtime validation. Updated argument names, requiredness, and the Redis memory input.
- **[Category 5 – Invalid module parameters]** Severity: None found.
- **[Category 3 – Idempotency]** Severity: None requiring correction. Repository, virtual-environment, package, service, and database provisioning tasks have appropriate idempotent behavior or checks.
- **[Category 1 – Users/groups/directories]** Severity: None remaining. Application users, groups, application directories, and log directories are created before use.

### Changes Made
- `defaults/main.yml`: Added `profile_redis_cluster_maxmemory_mb: 256`; removed the unused default database user so the AAP-supplied value is authoritative.
- `tasks/main.yml`: Corrected task inclusion and execution ordering.
- `tasks/monitoring.yml`: Replaced the nonexistent health-check script reference with a direct systemd health check.
- `meta/argument_specs.yml`: Corrected externally supplied credential names and requiredness; documented the Redis memory variable.
- `templates/app.env.j2`: Changed the secret lookup from `app_stack_secret_key` to the injected `secret_key`.

### No Issues Found
- Invalid Ansible module parameters.
- Missing user/group creation.
- Missing application and log directory prerequisites.
- PostgreSQL package/service ordering.
- Application package/configuration/service ordering.
- Unprotected Git clone or virtual-environment creation operations.

### Molecule Test Generation

**Status:** statically_validated_not_executed

Scenario files passed static validation. Molecule was not run by the converter; developer/CI execution is required for runtime acceptance.

### Final Checklist

## Checklist: profile_app_stack

### Templates
- [x] site-modules/profile_app_stack/templates/logrotate.conf.erb → ansible/collections/ansible_collections/x2a/project/roles/profile_app_stack/templates/logrotate.conf.j2 (complete) - Source template was unavailable in the supplied workspace; generated from the migration-plan-described logrotate behavior.
- [x] site-modules/profile_app_stack/templates/app.env.erb → ansible/collections/ansible_collections/x2a/project/roles/profile_app_stack/templates/app.env.j2 (complete) - Source template was unavailable in the supplied workspace; converted the documented application environment inputs and secret bindings.
- [x] site-modules/profile_app_stack/templates/app.service.epp → ansible/collections/ansible_collections/x2a/project/roles/profile_app_stack/templates/app.service.j2 (complete) - Source template was unavailable in the supplied workspace; generated from the documented service inputs and runtime behavior.

### Recipes → Tasks
- [x] site-modules/role/manifests/app_server.pp → ansible/collections/ansible_collections/x2a/project/roles/profile_app_stack/tasks/app_server.yml (complete)
- [x] site-modules/profile/manifests/base/base.pp → ansible/collections/ansible_collections/x2a/project/roles/profile_app_stack/tasks/base.yml (complete)
- [x] site-modules/profile/manifests/loadbalancer/haproxy.pp → ansible/collections/ansible_collections/x2a/project/roles/profile_app_stack/tasks/haproxy.yml (complete)
- [x] site-modules/profile/manifests/app/stack.pp → ansible/collections/ansible_collections/x2a/project/roles/profile_app_stack/tasks/app_stack.yml (complete)
- [x] site-modules/profile/manifests/cache/redis.pp → ansible/collections/ansible_collections/x2a/project/roles/profile_app_stack/tasks/redis.yml (complete)
- [x] site-modules/profile_app_stack/manifests/init.pp → ansible/collections/ansible_collections/x2a/project/roles/profile_app_stack/tasks/main.yml (complete)
- [x] site-modules/profile_app_stack/manifests/python.pp → ansible/collections/ansible_collections/x2a/project/roles/profile_app_stack/tasks/python.yml (complete)
- [x] site-modules/profile_app_stack/manifests/database.pp → ansible/collections/ansible_collections/x2a/project/roles/profile_app_stack/tasks/database.yml (complete) - Replaced unapproved community.postgresql modules with ansible.builtin command tasks using argv, idempotent PostgreSQL role/database checks, and required secret logging suppression.
- [x] site-modules/profile_app_stack/manifests/app.pp → ansible/collections/ansible_collections/x2a/project/roles/profile_app_stack/tasks/app.yml (complete)
- [x] site-modules/profile_app_stack/manifests/service.pp → ansible/collections/ansible_collections/x2a/project/roles/profile_app_stack/tasks/service.yml (complete)
- [x] site-modules/profile_app_stack/manifests/monitoring.pp → ansible/collections/ansible_collections/x2a/project/roles/profile_app_stack/tasks/monitoring.yml (complete)
- [x] site-modules/profile_postgresql/manifests/init.pp → ansible/collections/ansible_collections/x2a/project/roles/profile_app_stack/tasks/postgresql.yml (complete)
- [x] site-modules/profile_postgresql/manifests/repo.pp → ansible/collections/ansible_collections/x2a/project/roles/profile_app_stack/tasks/postgresql_repo.yml (complete)
- [x] site-modules/profile_postgresql/manifests/install.pp → ansible/collections/ansible_collections/x2a/project/roles/profile_app_stack/tasks/postgresql_install.yml (complete)
- [x] site-modules/profile_postgresql/manifests/service.pp → ansible/collections/ansible_collections/x2a/project/roles/profile_app_stack/tasks/postgresql_service.yml (complete)
- [x] migration-dependencies/apt/manifests/init.pp → ansible/collections/ansible_collections/x2a/project/roles/profile_app_stack/tasks/apt.yml (complete)
- [x] migration-dependencies/apt/manifests/update.pp → ansible/collections/ansible_collections/x2a/project/roles/profile_app_stack/tasks/apt_update.yml (complete)
- [x] migration-dependencies/apt/manifests/setting.pp → ansible/collections/ansible_collections/x2a/project/roles/profile_app_stack/tasks/apt_setting.yml (complete)
- [x] migration-dependencies/apt/manifests/keyring.pp → ansible/collections/ansible_collections/x2a/project/roles/profile_app_stack/tasks/apt_keyring.yml (complete)
- [x] migration-dependencies/apt/manifests/key.pp → ansible/collections/ansible_collections/x2a/project/roles/profile_app_stack/tasks/apt_key.yml (complete)
- [x] migration-dependencies/apt/manifests/source.pp → ansible/collections/ansible_collections/x2a/project/roles/profile_app_stack/tasks/apt_source.yml (complete)
- [x] migration-dependencies/apt/manifests/pin.pp → ansible/collections/ansible_collections/x2a/project/roles/profile_app_stack/tasks/apt_pin.yml (complete)

### Attributes → Variables
- [x] data/common.yaml → ansible/collections/ansible_collections/x2a/project/roles/profile_app_stack/defaults/main.yml (complete) - Migrated resolved non-secret application defaults; secret credentials are supplied by AAP bindings.
- [x] site-modules/profile_app_stack/data/environment/production.yaml → ansible/group_vars/production.yml (complete)
- [x] site-modules/profile_app_stack/data/environment/staging.yaml → ansible/group_vars/staging.yml (complete)
- [x] data/environment/production.yaml → ansible/group_vars/production.yml (complete) - No source file was present in the supplied workspace; no additional application overrides were recoverable.
- [x] data/environment/staging.yaml → ansible/group_vars/staging.yml (complete) - No source file was present in the supplied workspace; no additional application overrides were recoverable.

### Structure Files
- [x] N/A → ansible/collections/ansible_collections/x2a/project/roles/profile_app_stack/meta/main.yml (complete) - Created standard meta/main.yml
- [x] N/A → ansible/collections/ansible_collections/x2a/project/roles/profile_app_stack/meta/argument_specs.yml (complete)
- [x] N/A → ansible/collections/ansible_collections/x2a/project/roles/profile_app_stack/handlers/main.yml (complete)
- [x] N/A → ansible/collections/ansible_collections/x2a/project/roles/profile_app_stack/tasks/main.yml (complete)
- [x] site-modules/profile_app_stack/data/common.yaml → ansible/collections/ansible_collections/x2a/project/roles/profile_app_stack/defaults/main.yml (complete) - Same destination as the module defaults conversion; values are represented in role defaults.
- [x] N/A → ansible/collections/ansible_collections/x2a/project/roles/profile_app_stack/vars/main.yml (complete)

### Dependencies (requirements.yml)
- [x] collection:eloy.redis → ansible/collections/ansible_collections/x2a/project/roles/profile_app_stack/requirements.yml (complete)

### Molecule Testing
- [x] N/A → ansible/run_profile_app_stack.yml (complete) - Generated and statically validated; runtime execution is pending.
- [x] N/A → ansible/molecule/requirements.yml (complete) - Generated and statically validated; runtime execution is pending.
- [x] N/A → ansible/molecule/README.md (complete) - Generated and statically validated; runtime execution is pending.
- [x] N/A → ansible/molecule/profile_app_stack/molecule.yml (complete) - Generated and statically validated; runtime execution is pending.
- [x] N/A → ansible/molecule/profile_app_stack/inventory/hosts.yml (complete) - Generated and statically validated; runtime execution is pending.
- [x] N/A → ansible/molecule/profile_app_stack/create.yml (complete) - Generated and statically validated; runtime execution is pending.
- [x] N/A → ansible/molecule/profile_app_stack/destroy.yml (complete) - Generated and statically validated; runtime execution is pending.
- [x] N/A → ansible/molecule/profile_app_stack/prepare.yml (complete) - Generated and statically validated; runtime execution is pending.
- [x] N/A → ansible/molecule/profile_app_stack/converge.yml (complete) - Generated and statically validated; runtime execution is pending.
- [x] N/A → ansible/molecule/profile_app_stack/verify.yml (complete) - Generated and statically validated; runtime execution is pending.

### Credentials → AAP Configuration
- [x] N/A → ansible/collections/ansible_collections/x2a/project/roles/profile_app_stack/aap-configuration/controller_credential_types.yml (complete)
- [x] N/A → ansible/collections/ansible_collections/x2a/project/roles/profile_app_stack/aap-configuration/controller_credentials.yml (complete)
- [x] N/A → ansible/collections/ansible_collections/x2a/project/roles/profile_app_stack/aap-configuration/controller_credential_input_sources.yml (complete)
- [x] N/A → ansible/collections/ansible_collections/x2a/project/roles/profile_app_stack/tasks/validate_credentials.yml (complete)


## Telemetry

```
Phase: migrate
Duration: 0.00s

Agent Metrics:
  AAP Collection Discovery: 43.20s
    Tokens: 57006 in, 1099 out
    Tools: aap_get_collection_detail: 1, aap_search_collections: 14
    collections_found: 1
  Credential Extractor: 6.84s
    Tokens: 18096 in, 1049 out
    credentials_found: 4
  Export Planner: 25.66s
    Tokens: 71471 in, 3922 out
    Tools: add_checklist_task: 37, get_checklist_summary: 1, list_checklist_tasks: 1
  Ansible Role Writer: 226.98s
    Tokens: 2573403 in, 13057 out
    Tools: ansible_doc_lookup: 1, ansible_lint: 1, ansible_write: 31, file_search: 3, list_checklist_tasks: 2, list_directory: 4, read_file: 2, update_checklist_task: 37, write_file: 3
    attempts: 1
    complete: True
    files_created: 41
    files_total: 51
  ReviewAgent: 43.68s
    Tokens: 76700 in, 7530 out
    Tools: ansible_write: 6, file_search: 1, list_directory: 3, read_file: 33, write_file: 1
  Molecule Test Generator: 67.12s
    Tokens: 143387 in, 6426 out
    Tools: ansible_lint: 4, ansible_role_check: 4, write_file: 3
    molecule_generation_attempts: 1
    molecule_static_validation: True
  Ansible Validator: 133.32s
    Tokens: 472563 in, 15364 out
    Tools: ansible_lint: 4, ansible_role_check: 7, file_search: 1, read_file: 13, write_file: 16
    collections_installed: 1
    collections_failed: 0
    violations: 0
    errors: 0
    warnings: 0
    attempts: 1
    complete: True
    has_errors: False
```