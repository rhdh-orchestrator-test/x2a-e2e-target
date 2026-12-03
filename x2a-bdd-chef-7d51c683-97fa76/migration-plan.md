# MIGRATION FROM CHEF TO ANSIBLE

This repository is a small Chef Solo/local-mode deployment with three local cookbooks: an Nginx multi-site/security stack, a caching stack, and a FastAPI/PostgreSQL application stack. The target migration is moderate in operational risk rather than size: the codebase is small, but it contains cross-service ordering, custom configuration templates, generated development certificates, encrypted Chef data bags, and credentials embedded directly in recipes. A focused implementation can be completed in approximately 2–4 weeks, including inventory design, playbook implementation, secret remediation, testing in the existing Vagrant/libvirt environment, and operational handover. Production hardening and certificate/secret integration may extend the timeline.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning:

### MODULE INVENTORY

- **nginx-multisite**:
    - Description: Installs and manages Nginx as a multi-site web server, including virtual host configuration, static site content, SSL setup, security headers, firewall/SSH hardening, Fail2ban, and kernel security settings.
    - Path: `cookbooks/nginx-multisite`
    - Technology: Chef
    - Key Features: Four-part default run (`security`, `nginx`, `ssl`, and `sites`), Nginx templates, three data-bag-driven site configurations, self-signed RSA certificates for development, UFW rules, Fail2ban, SSH hardening, SELinux-compatible filesystem considerations, and a custom `lineinfile` resource.

- **cache**:
    - Description: Installs and configures Memcached and Redis for application caching, including Redis authentication, runtime directory handling, logging, and service enablement.
    - Path: `cookbooks/cache`
    - Technology: Chef
    - Key Features: External `memcached` and `redisio` cookbooks, Redis password configuration, Fedora `/run/redis` PID directory adjustment, Redis log directory creation, and a post-configuration Ruby workaround that removes replication-related directives.

- **fastapi-tutorial**:
    - Description: Provisions a Python FastAPI tutorial application from Git, creates a Python virtual environment, installs dependencies, initializes and starts PostgreSQL, creates the application database/user, writes an application `.env`, and manages a systemd service running Uvicorn.
    - Path: `cookbooks/fastapi-tutorial`
    - Technology: Chef
    - Key Features: Fedora/RHEL versus Debian-family package branching, PostgreSQL initialization, Git checkout from `https://github.com/dibanez/fastapi_tutorial.git` at `main`, virtualenv and pip installation, database creation, port 8000 service, and systemd integration.

**CRITICAL PATH VERIFICATION:**
All three cookbook paths above were present in the supplied repository tree, and each primary `recipes/default.rb` entrypoint was reviewed. No Puppet modules, Salt states, or PowerShell modules were identified.

### Infrastructure Files

- `Berksfile`: Chef Supermarket and local cookbook dependency declarations. It references local cookbooks and external `nginx` 12.x, `memcached` 6.x, and `redisio` 7.2.4-compatible dependencies. Replace dependency resolution with explicit Ansible collections/roles or first-party tasks.
- `Policyfile.rb`: Defines the `chef-examples` policy, local cookbook sources, and the run list for all three cookbooks. Its run-list ordering should become an explicit Ansible play/role dependency model.
- `Policyfile.lock.json`: Locks local cookbook versions and resolved external dependencies, including `memcached` 6.1.0, `redisio` 8.0.0, and `selinux` 6.2.4. Preserve this as migration evidence, but create an Ansible dependency lock/process for collections and roles.
- `solo.rb`: Configures Chef Solo paths, the data-bag location, and the encrypted data-bag secret path. The equivalent Ansible design should use inventory/group variables, Vault, and a controlled secret backend rather than a repository-relative secret file.
- `solo.json`: Chef run list and global security/Nginx attributes. Its security settings must become explicit, reviewable Ansible variables with safe defaults.
- `Vagrantfile`: Defines the Fedora 42 base VM, hostname, private address `192.168.121.10`, HTTP/HTTPS port forwarding, 2 GB RAM, 2 CPUs, libvirt provider, and rsync of the repository to `/chef-repo`. This is the principal local integration-test harness.
- `vagrant-provision.sh`: Installs Chef 18.8.54 and Berkshelf, vendors dependencies, and runs Chef in local mode. Replace it with an Ansible provisioner or a host-side `ansible-playbook` workflow, retaining license-free and repeatable bootstrap behavior.
- `data_bags/nginx_sites/*.json`: Per-site Nginx inputs consumed dynamically by the cookbook. Migrate their site names, document roots, and SSL flags into structured Ansible group/host variables after validating each file.
- `data_bags/nginx_secrets/site.json`: Encrypted Nginx site token data. Decrypt/re-home it in Ansible Vault or an external secret manager; do not copy the Chef ciphertext format as the target secret interface.
- `test/fixtures/encrypted_data_bag_secret`: Chef encrypted-data-bag key fixture. Treat as compromised/test-only material until proven otherwise; rotate any related token and exclude secret material from the new repository.
- `cookbooks/nginx-multisite/templates/` and `files/`: Nginx, security, Fail2ban, sysctl, virtual-host templates, and static HTML fixtures. These are the main source material for Jinja2 templates and Ansible `copy`/`template` tasks.
- `x2a-rules/f3e1958b-42f8-49da-83cd-520210ffa493.md`: Repository-local migration/rule documentation; review its requirements before finalizing the Ansible repository structure.

### Target Details

- **Operating System**: Fedora 42 is explicitly used by `Vagrantfile` (`jtarpley/fedora42_base`). Cookbook metadata also claims Ubuntu >=18.04 and CentOS >=7 support, and the FastAPI recipe contains Fedora/RHEL branching. The initial Ansible target should be Fedora 42, with a deliberate follow-up validation for RHEL-like systems. UFW commands may not be the natural firewall interface on Fedora; map them carefully to firewalld/nftables or install and support UFW intentionally.
- **Virtual Machine Technology**: Vagrant with the libvirt provider; 2 CPUs and 2048 MB memory. The private network address and forwarded ports are specified.
- **Cloud Platform**: Not specified. No cloud provider integration is visible in the reviewed infrastructure files.

## Migration Approach

### Key Dependencies to Address

- **Ansible core and supported collections**: Establish a tested Ansible version and pin collections in `requirements.yml`. Prefer `ansible.posix`, `community.general`, and `community.postgresql` where their modules are appropriate and compatible with the selected Fedora target.
- **Nginx package/service**: Replace the Chef `nginx` cookbook dependency and local templates with Ansible package, service, template, file, and handler tasks. Validate Fedora paths and module includes.
- **Memcached 6.1.0**: Replace the Chef cookbook with native package/service tasks and an explicit configuration template; confirm the Fedora package and service names.
- **Redisio 8.0.0 plus SELinux 6.2.4**: Replace with Redis package/service tasks, a managed configuration, SELinux booleans/contexts where needed, and idempotent directory labeling. The current Chef constraint says `~> 7.2.4` while the lock resolves 8.0.0, so behavior and version expectations must be reconciled before migration.
- **PostgreSQL**: Use distribution packages plus `community.postgresql` for database/user creation. Replace shell commands and `|| true` with idempotent database modules and explicit authentication handling.
- **Python/Git application dependencies**: Use Ansible package tasks, `ansible.builtin.git`, `ansible.builtin.pip` or a controlled virtualenv command, and a systemd unit template. Pin the application revision rather than tracking mutable `main` for production.
- **Chef encrypted data bags**: Convert the Nginx token and any certificate/private-key material to Ansible Vault or an approved external secret manager. Avoid exposing decrypted values in task output.

### Security Considerations

- **Hardcoded credentials**: `cache/recipes/default.rb` contains a Redis password, and `fastapi-tutorial/recipes/default.rb` contains the PostgreSQL password and embeds it in the application connection string. Replace both with vaulted variables, rotate them, and use least-privilege accounts. The FastAPI `.env` is currently mode `0644`; make it owner-readable only (for example `0600`) and avoid logging it.
- **Encrypted data-bag secret handling**: `nginx_secrets/site.json` contains encrypted token data, while the repository includes a test fixture secret path configured in `solo.rb`. Treat the fixture and any associated token as non-production, rotate credentials, and ensure CI logs and artifacts cannot reveal decrypted values.
- **TLS certificates and private keys**: The Nginx cookbook generates self-signed 2048-bit certificates for one year under `/etc/ssl/certs` and keys under `/etc/ssl/private`, with a restrictive key group. This is suitable only for development. Production migration should consume managed certificates or Vault/PKI material, set ownership/modes explicitly, and define renewal and reload handling.
- **Network and host hardening**: The source enables UFW with default deny and permits SSH/HTTP/HTTPS, disables root SSH login, disables password authentication, configures Fail2ban, and writes sysctl settings. Reimplement these with platform-appropriate Ansible modules, test console/recovery access first, and avoid locking out the Vagrant VM.
- **Nginx security posture**: Preserve TLS 1.2/1.3, HSTS, security headers, hidden-file restrictions, and access/error logging, but review the legacy `X-XSS-Protection`, CSP `unsafe-inline`, cipher list, and unconditional HSTS before production use.
- **Privilege and service identity**: The FastAPI systemd service runs as `root`, and the deployment uses root for provisioning. Create a dedicated application user, restrict its filesystem access, and confirm Nginx/Redis/PostgreSQL service accounts and SELinux contexts.
- **Supply-chain controls**: The application clones an external Git repository at `main` and installs unconstrained requirements from its repository. Pin a reviewed commit and dependency hashes or a trusted artifact source; scan cookbook-derived templates and external collections.

### Technical Challenges

- **Chef resource ordering and idempotency**: Redis setup relies on ordering, a Ruby file-edit workaround, and external cookbook behavior. Model this as ordered Ansible blocks with handlers, a managed Redis configuration, and explicit SELinux/file-context tasks rather than reproducing `sed`-style mutations.
- **Dynamic site inventory**: Nginx sites are read from data bags and static content is selected from site-name prefixes. First normalize the three site JSON files into a schema, then loop over a list of site objects to create roots, content, vhosts, links, and certificates.
- **Fedora versus Ubuntu assumptions**: The cookbook advertises both families but uses UFW and Debian-style site directories while the VM is Fedora. Validate package names, service names, Nginx include behavior, PostgreSQL initialization, firewall implementation, and SELinux policy on the actual target.
- **Certificate lifecycle**: The source creates certificates only when absent and does not renew them. Decide whether the target is development-only self-signed TLS or production PKI/ACME before implementing the role interface.
- **Database initialization**: Current shell commands ignore already-existing users/databases by swallowing errors. Use idempotent PostgreSQL modules, define password rotation behavior, and test local authentication and ownership on both fresh and converged runs.
- **Application lifecycle**: A mutable Git branch, `pip install -r`, root-owned application directory, and no explicit migration step create reproducibility and deployment risks. Define release versions, upgrade/rollback behavior, service restart triggers, and health checks.
- **Testing and convergence**: Preserve the Vagrant/libvirt test environment, verify two consecutive playbook runs are unchanged, test all three services together, and validate HTTP redirects, HTTPS certificates, firewall access, Redis authentication, PostgreSQL connectivity, and FastAPI port 8000.
- **Custom Chef resource translation**: `resources/lineinfile.rb` provides backup and regex behavior, although its use is not visible in the reviewed primary recipes. Search its call sites during implementation; use Ansible `lineinfile`/`blockinfile` only where a fully managed template is not safer.

### Migration Order

1. **Foundation and inventory**: Define Fedora 42 inventory, Ansible version/collection pins, Vault integration, common package/service conventions, and Vagrant/CI execution.
2. **cache**: Migrate Memcached and Redis first because it is self-contained and provides a low-to-moderate complexity convergence test; remediate the Redis credential and SELinux behavior.
3. **fastapi-tutorial**: Migrate OS packages, PostgreSQL, application checkout/venv, vaulted database credentials, and systemd. Test database creation and service startup after the cache role is stable.
4. **nginx-multisite security baseline**: Implement firewall, SSH, Fail2ban, sysctl, ownership, and SELinux behavior with a rollback/recovery plan.
5. **nginx-multisite sites and TLS**: Convert site data, static content, Nginx templates, certificates, secrets, and handlers; validate all three named sites and both HTTP/HTTPS paths.
6. **Cutover and decommissioning**: Run Chef and Ansible in a controlled comparison, verify idempotence and security controls, rotate migrated credentials, document operations, then remove Chef bootstrap dependencies.

Estimated effort: foundation 2–4 days, cache 1–2 days, FastAPI/PostgreSQL 3–5 days, Nginx/security/TLS 5–8 days, testing/cutover/documentation 3–5 days. This assumes no undocumented production integrations.

### Assumptions

- The supplied tree is complete and the three `cookbooks/*/recipes/default.rb` files are the module entrypoints to migrate.
- The primary target is the Fedora 42 Vagrant/libvirt VM, not an already-existing cloud fleet.
- The three Nginx site data-bag files define the complete intended site inventory; their exact fields and contents must be validated before implementation.
- The external cookbook lock is evidence of current dependency resolution, not a requirement to reproduce Chef cookbook versions in Ansible.
- `nginx` is listed in Berkshelf but is not listed as a direct dependency in `nginx-multisite/metadata.rb`; the effective dependency behavior should be confirmed during parallel-run testing.
- The `redisio` Berksfile constraint and Policyfile lock disagree on the major version; compatibility and desired Redis version require owner confirmation.
- Self-signed certificates are intended for development only; production certificate ownership, CA, renewal, and distribution are not specified.
- The FastAPI repository, requirements, schema migrations, health endpoint, and production deployment expectations were not reviewed; these may materially change the application role.
- No cloud provider, load balancer, DNS automation, external monitoring, backup system, or CI pipeline is specified.
- Existing credentials may be examples, but they must be treated as exposed until rotated.
- The Nginx data-bag token's consumer and required format are not established; application owners must document it before conversion.
- Firewall policy must be approved for Fedora; reproducing UFW literally may be inappropriate if firewalld/nftables is the supported platform standard.
- A dedicated non-root FastAPI service account and production secret backend are recommended target-state changes, not behavior-preserving assumptions.
- Team coordination should assign owners for platform/security, Nginx/TLS, caching, PostgreSQL/application, and test/cutover work; review the Ansible variable schema and Vault policy jointly before merging roles.
