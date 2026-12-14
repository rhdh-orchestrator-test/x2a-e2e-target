# cache

Installs and configures Memcached and an authenticated standalone Redis cache.

## Role variables

Provide `redis_requirepass` through an AAP credential or Ansible Vault. The role
uses the `eloy.redis.redis` Private Hub role for Redis installation and
configuration.
