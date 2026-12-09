# nginx_multisite

Installs and configures nginx for the `ci.cluster.local`, `status.cluster.local`, and `test.cluster.local` SSL-enabled sites.

The role installs nginx, fail2ban, UFW (on Debian-family systems), OpenSSL, and CA certificates. It applies kernel and SSH hardening, creates self-signed certificates, deploys available static content, and configures nginx virtual hosts.

## Secret input

Provide the AAP-injected `token` variable for the nginx site token. Secret-handling tasks use `nginx_multisite_secure_logging`, which defaults to `true`.
