# MIGRATION FROM CHEF TO ANSIBLE

This repository is a Chef Solo/local-mode project with three local cookbooks and a Fedora 42 Vagrant/libvirt test target. The migration is small in module count but moderate in risk because it manages firewall and SSH hardening, Nginx TLS, encrypted Chef data bags, Redis and PostgreSQL credentials, application deployment, and systemd services. A development conversion should take approximately 1–2 weeks; production secret migration, certificate lifecycle, testing, and cutover may require 2–4 weeks.

## Module Migration Plan

This repository contains Chef cookbooks that need individual migration planning.

### MODULE INVENTORY

**cache**
- Description: Configures local Memcached and Redis caching services. The default recipe includes the Memcached and Redisio cookbooks, configures Redis on port 6379 with authentication, sets the Redis PID directory, creates the Redis log directory, removes selected generated replication directives, and enables Redis.
- Path: `cookbooks/cache`
- Technology: Chef cookbook
- Primary entrypoint: `cookbooks/cache/recipes/default.rb`
- Key Features: Memcached, Redisio, Redis `requirepass`, `/run/redis`, `/var/log/redis`, and a Ruby post-configuration workaround.

**fastapi-tutorial**
- Description: Provisions a FastAPI tutorial application and its PostgreSQL runtime. It installs Python, Git, PostgreSQL packages, initializes PostgreSQL on Fedora/RHEL, checks out the application, creates a virtual environment, installs requirements, creates the application database and user, writes `.env`, and manages a Uvicorn systemd service on port 8000.
- Path: `cookbooks/fastapi-tutorial`
- Technology: Chef cookbook
- Primary entrypoint: `cookbooks/fastapi-tutorial/recipes/default.rb`
- Key Features: Fedora/RHEL package branching, PostgreSQL initialization, Git deployment from `https://github.com/dibanez/fastapi_tutorial.git` at `main`, Python virtualenv, database provisioning, and systemd service management.

**nginx-multisite**
- Description: Installs and secures Nginx, then configures the three data-driven sites `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local`. It manages Nginx configuration, SSL virtual hosts, static site content, security headers, rate limits, Fail2ban, UFW, sysctl settings, SSH hardening, and an encrypted site token.
- Path: `cookbooks/nginx-multisite`
- Technology: Chef cookbook
- Primary entrypoint: `cookbooks/nginx-multisite/recipes/default.rb`
- Key Features: Central `nginx.rb`, `security.rb`, `ssl.rb`, and `sites.rb` recipes; HTTP-to-HTTPS redirects; TLS 1.2/1.3; HSTS; CSP and other security headers; self-signed certificates; per-site access/error logs; UFW default deny; Fail2ban; and disabling SSH root/password authentication.

**CRITICAL PATH VERIFICATION:**
The supplied repository tree confirms all three paths above. Each has `recipes/default.rb`, so each is listed separately. No `manifests/init.pp` Puppet modules or `.psd1` PowerShell modules are present in the supplied tree. No additional Chef cookbook directory with `recipes/default.rb` was identified.

### Infrastructure Files

- `Berksfile`: Declares the three local cookbooks and external Supermarket dependencies `nginx ~> 12.0`, `memcached ~> 6.0`, and `redisio ~> 7.2.4`; the SSL cookbook declaration is commented out.
- `Policyfile.rb`: Defines policy `chef-examples`, the three local cookbook sources, and the run list.
- `Policyfile.lock.json`: Resolves local cookbook versions to 1.0.0 and locks Memcached 6.1.0, Redisio 8.0.0, and Selinux 6.2.4. It shows `cache` depending on Memcached and Redisio, and Redisio depending on Selinux.
- `solo.rb`: Defines Chef cache, cookbook, data-bag, and encrypted data-bag secret paths and local-mode logging.
- `solo.json`: Supplies the run list, Nginx certificate/key paths, and security attributes.
- `Vagrantfile`: Defines Fedora 42, hostname `chef-nginx`, libvirt, 2 GB RAM, 2 CPUs, private IP `192.168.121.10`, and guest ports 80/443 forwarded to host ports 8080/8443.
- `vagrant-provision.sh`: Installs Chef 18.8.54 and Berkshelf, vendors cookbook dependencies, and runs Chef local mode as root.
- `data_bags/nginx_sites/*.json`: Defines the three site IDs, document roots under `/var/www`, and SSL enabled for every site.
- `data_bags/nginx_secrets/site.json`: Contains an encrypted site token.
- `test/fixtures/encrypted_data_bag_secret`: Development decryption fixture referenced by `solo.rb`; it is not a suitable production secret store.
- `cookbooks/nginx-multisite/templates/default/`: Nginx, virtual-host, security, sysctl, and Fail2ban templates.
- `cookbooks/nginx-multisite/files/default/`: Static `index.html` content for the `ci`, `status`, and `test` sites.

### Target Details

- **Operating System**: Fedora 42 is explicit in `Vagrantfile`. Cookbook metadata also supports Ubuntu >=18.04 and CentOS >=7, and FastAPI has Fedora/RHEL-specific package logic. Fedora is the primary migration target; Ubuntu/RHEL portability requires separate testing.
- **Virtual Machine Technology**: Vagrant with libvirt; private guest address `192.168.121.10`, 2 CPUs, and 2 GB RAM.
- **Cloud Platform**: Not specified. No AWS, Azure, or GCP configuration is present.

## Migration Approach

Create an Ansible project with an inventory for the Fedora VM, a top-level site playbook, and three initial roles named `cache`, `fastapi_tutorial`, and `nginx_multisite`. Preserve the cookbook boundaries to support parallel ownership and staged validation. Convert Chef attributes to role defaults/vars, data bags to structured inventory/group variables, templates to Jinja2, recipe notifications to handlers, and Chef package/service/file resources to Ansible modules. Use Molecule or equivalent integration tests against Fedora before cutover.

### Key Dependencies to Address

- **Chef 18.8.54 and Berkshelf**: Remove from provisioning. Replace cookbook execution with Ansible roles, collections, inventory, and CI.
- **Memcached 6.1.0**: Replace the external cookbook with Fedora package/service tasks or an approved Ansible role. Explicitly define bind address and firewall exposure because the local recipe only includes the cookbook.
- **Redisio 8.0.0**: Replace with an Ansible Redis role or explicit tasks for installation, authentication, service enablement, `/run/redis`, logging, and configuration. Investigate the current Ruby workaround before reproducing it.
- **Selinux 6.2.4**: Redisio pulls this dependency. Validate Fedora SELinux policy, file contexts, and service access with `ansible.posix.selinux` and file-context modules.
- **Nginx cookbook `~> 12.0`**: Declared in `Berksfile` but not used by the visible local recipes and absent from the displayed policy lock. Confirm whether it is stale; implement the observed local Nginx behavior directly in an Ansible role.
- **PostgreSQL/Python packages**: Replace Chef package resources with Fedora package tasks and use PostgreSQL modules for roles/databases rather than shell commands.
- **FastAPI Git and Python dependencies**: Pin a reviewed commit rather than mutable `main`; install requirements in the virtualenv with controlled package sources.
- **UFW and Fail2ban**: Confirm Fedora availability and whether firewalld is the organizational standard. Reconcile the Fail2ban `/var/log/auth.log` setting with Fedora journald/auth logs.
- **OpenSSL and CA certificates**: Replace shell-generated certificates with approved CA certificates in production, or an explicitly development-only Ansible self-signed workflow.

### Security Considerations

- **Redis credential**: `cache/recipes/default.rb` contains `redis_secure_password_123`. Rotate it and store it only in Ansible Vault or an external secret manager; use `no_log` for secret-bearing tasks.
- **PostgreSQL credentials**: `fastapi-tutorial/recipes/default.rb` contains `fastapi_password` in shell commands and a mode `0644` `.env`. Rotate the password, use PostgreSQL modules, run FastAPI as a dedicated non-root user, and restrict the environment file.
- **Encrypted data-bag token**: `nginx_secrets/site.json` is encrypted with the fixture at `test/fixtures/encrypted_data_bag_secret`. Migrate the decrypted value to Vault/external secret storage, audit history, and rotate it if exposed.
- **TLS**: The SSL recipe generates self-signed RSA 2048 certificates for all three sites and stores private keys under `/etc/ssl/private`. Treat these as development certificates only unless an approved renewal and trust process is defined.
- **SSH**: Root login and password authentication are disabled. Verify key-based automation access and sudo before applying the change; manage SSH with validated configuration and a safe handler.
- **Firewall/service exposure**: Preserve default-deny intent but confirm permitted source ranges. Ensure Redis and Memcached are not externally reachable.
- **Nginx controls**: Preserve TLS policy, HSTS, security headers, request-size/timeouts, hidden-file blocking, version hiding, and Fail2ban rules. Validate the cipher suite and CSP against current standards.
- **Privilege boundaries**: The current FastAPI systemd service runs as root. Change it to a dedicated service account and limit ownership of application, credentials, and logs.

### Technical Challenges

- **Data-driven sites**: Convert the three JSON data-bag records into one Ansible site list used consistently for directories, content, templates, links, certificates, and logs.
- **Fedora versus advertised platforms**: Package names, PostgreSQL initialization, SELinux, Nginx paths, UFW/firewalld, and Fail2ban logs differ across Fedora, Ubuntu, and CentOS. Use OS-family variables and test the actual Fedora target first.
- **Nginx template conversion**: Port ERB conditionals to Jinja2, preserve redirects and headers, and run `nginx -t` before reload.
- **Redis workaround**: Identify why selected directives are deleted after Redisio runs; use supported Redis variables rather than copying a fragile text mutation.
- **Database idempotency**: Replace `psql ... || true` with explicit readiness checks and `community.postgresql` modules so failures are visible.
- **Certificate lifecycle**: Define CA ownership, renewal, private-key permissions, and reload behavior before production use.
- **Testing and rollback**: No automated integration tests are shown. Add tests for services, all three virtual hosts, TLS, redirects, firewall state, Redis authentication, PostgreSQL connectivity, and SSH safety.

### Migration Order

1. Build Fedora inventory, SSH/sudo prerequisites, Ansible Vault workflow, common variables, and an integration-test baseline.
2. Migrate `cache`; validate Memcached, Redis authentication, SELinux, service state, and secret handling.
3. Migrate `fastapi-tutorial`; validate PostgreSQL, application dependencies, systemd, non-root execution, and health checks.
4. Migrate `nginx-multisite`; validate templates, static content, certificates, site routing, firewall, Fail2ban, sysctl, and SSH hardening. Apply SSH/firewall changes only after access safeguards pass.
5. Compare Chef and Ansible outputs in an isolated VM, perform acceptance testing, cut over, and retire Chef/Berkshelf provisioning.

### Assumptions

- The supplied tree is complete for migration-relevant source and contains only the three local Chef cookbooks listed above.
- Fedora 42/libvirt is the intended initial target; production hosts and cloud provider are not specified.
- The FastAPI Git repository, `requirements.txt`, and `app.main:app` remain available at a reviewed revision.
- The three cluster-local DNS names will resolve to the target; the Vagrant `/etc/hosts` provisioning block is commented out.
- Self-signed certificates and the encrypted data-bag fixture are development examples, not approved production mechanisms.
- Desired Redis/PostgreSQL versions, persistence, backups, replication, monitoring, and bind addresses are unspecified.
- The organization must choose Ansible and collection versions, CI tooling, secret manager, firewall standard, certificate authority, and rollback process.
- No application migration/health-check procedure is provided; it must be added to acceptance criteria.
- Estimate: 1–2 weeks for a tested development conversion and 2–4 weeks including production security, certificates, CI, and cutover.
