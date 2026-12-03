# nginx_multisite

An Ansible role that installs and configures Nginx for multiple virtual hosts with security hardening, Fail2ban, UFW, optional self-signed TLS certificates, and per-site document roots.

## Requirements

The role uses built-in Ansible modules and `ansible.posix.sysctl`. Install the `ansible.posix` collection in the execution environment.

## Variables

- `nginx_multisite_sites`: Mapping of site names to `id`, `document_root`, and `ssl_enabled` values.
- `nginx_multisite_certificate_path`: Certificate directory; defaults to `/etc/ssl/certs`.
- `nginx_multisite_private_key_path`: Private-key directory; defaults to `/etc/ssl/private`.
- `token`: AAP-injected secret written to `/etc/nginx/secrets/site_token`.

## Example

```yaml
nginx_multisite_sites:
  example.com:
    id: example.com
    document_root: /var/www/example.com
    ssl_enabled: true
```
