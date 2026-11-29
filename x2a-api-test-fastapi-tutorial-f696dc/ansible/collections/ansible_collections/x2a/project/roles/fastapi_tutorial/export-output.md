# Migration Summary for fastapi_tutorial

- **Total items:** 18
- **Completed:** 18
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
- No findings. Reviewed all task files, defaults, vars, handlers, and argument specifications.
- Category 2 verification completed:
  - FastAPI application files are backed by the Git checkout task.
  - PostgreSQL service and configuration are backed by PostgreSQL package installation.
  - FastAPI systemd service is created by the role itself.
- No missing users, groups, or directories were identified.
- No unguarded commands or idempotency failures were identified.
- No ordering issues were identified.
- No invalid module parameters were identified.
- Argument specifications cover the role defaults with matching types.

### Changes Made
- None. The role was semantically correct as generated.

### No Issues Found
- Missing prerequisites
- Missing application/package dependencies
- Idempotency failures
- Ordering issues
- Invalid module parameters
- Missing or incorrect argument specifications

### Molecule Test Generation

**Status:** statically_validated_not_executed

Scenario files passed static validation. Molecule was not run by the converter; developer/CI execution is required for runtime acceptance.

### Final Checklist

## Checklist: fastapi_tutorial

### Recipes → Tasks
- [x] cookbooks/fastapi-tutorial/recipes/default.rb → ansible/collections/ansible_collections/x2a/project/roles/fastapi_tutorial/tasks/main.yml (complete)

### Attributes → Variables
- [x] cookbooks/fastapi-tutorial/attributes/default.rb → ansible/collections/ansible_collections/x2a/project/roles/fastapi_tutorial/defaults/main.yml (complete)

### Structure Files
- [x] N/A → ansible/collections/ansible_collections/x2a/project/roles/fastapi_tutorial/meta/main.yml (complete) - Created standard meta/main.yml
- [x] N/A → ansible/collections/ansible_collections/x2a/project/roles/fastapi_tutorial/handlers/main.yml (complete)
- [x] defaults/main.yml → ansible/collections/ansible_collections/x2a/project/roles/fastapi_tutorial/meta/argument_specs.yml (complete)

### Molecule Testing
- [x] N/A → ansible/run_fastapi_tutorial.yml (complete) - Generated and statically validated; runtime execution is pending.
- [x] N/A → ansible/molecule/requirements.yml (complete) - Generated and statically validated; runtime execution is pending.
- [x] N/A → ansible/molecule/README.md (complete) - Generated and statically validated; runtime execution is pending.
- [x] N/A → ansible/molecule/fastapi_tutorial/molecule.yml (complete) - Generated and statically validated; runtime execution is pending.
- [x] N/A → ansible/molecule/fastapi_tutorial/inventory/hosts.yml (complete) - Generated and statically validated; runtime execution is pending.
- [x] N/A → ansible/molecule/fastapi_tutorial/create.yml (complete) - Generated and statically validated; runtime execution is pending.
- [x] N/A → ansible/molecule/fastapi_tutorial/destroy.yml (complete) - Generated and statically validated; runtime execution is pending.
- [x] N/A → ansible/molecule/fastapi_tutorial/prepare.yml (complete) - Generated and statically validated; runtime execution is pending.
- [x] N/A → ansible/molecule/fastapi_tutorial/converge.yml (complete) - Generated and statically validated; runtime execution is pending.
- [x] N/A → ansible/molecule/fastapi_tutorial/verify.yml (complete) - Generated and statically validated; runtime execution is pending.

### Credentials → AAP Configuration
- [x] N/A → ansible/collections/ansible_collections/x2a/project/roles/fastapi_tutorial/aap-configuration/controller_credential_types.yml (complete)
- [x] N/A → ansible/collections/ansible_collections/x2a/project/roles/fastapi_tutorial/aap-configuration/controller_credentials.yml (complete)
- [x] N/A → ansible/collections/ansible_collections/x2a/project/roles/fastapi_tutorial/tasks/validate_credentials.yml (complete)


## Telemetry

```
Phase: migrate
Duration: 0.00s

Agent Metrics:
  AAP Collection Discovery: 23.24s
    Tokens: 24636 in, 397 out
    Tools: aap_search_collections: 10
    collections_found: 0
  Credential Extractor: 3.23s
    Tokens: 7927 in, 522 out
    credentials_found: 1
  Export Planner: 10.93s
    Tokens: 30835 in, 1676 out
    Tools: add_checklist_task: 5, list_checklist_tasks: 2
  Ansible Role Writer: 52.79s
    Tokens: 255374 in, 4196 out
    Tools: ansible_lint: 1, ansible_write: 4, list_checklist_tasks: 2, read_file: 2, update_checklist_task: 4
    attempts: 1
    complete: True
    files_created: 8
    files_total: 18
  ReviewAgent: 10.09s
    Tokens: 17616 in, 1643 out
    Tools: list_directory: 4, read_file: 7
  Molecule Test Generator: 26.70s
    Tokens: 34501 in, 3961 out
    Tools: ansible_lint: 1, ansible_role_check: 1, write_file: 1
    molecule_generation_attempts: 1
    molecule_static_validation: True
  Ansible Validator: 20.79s
    Tokens: 33569 in, 2835 out
    Tools: ansible_lint: 1, ansible_role_check: 1, ansible_write: 1, read_file: 4
    violations: 0
    errors: 0
    warnings: 0
    attempts: 1
    complete: True
    has_errors: False
```