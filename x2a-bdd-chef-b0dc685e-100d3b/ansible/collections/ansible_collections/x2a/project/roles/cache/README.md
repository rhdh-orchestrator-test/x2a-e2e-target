# cache

Configures the Memcached service and a standalone Redis instance on port 6379.

## Requirements

Install the `eloy.redis` collection from the configured AAP Private Hub. Redis authentication is supplied by the `redis_password` AAP credential variable.

## Role variables

Memcached defaults reproduce the source cookbook: TCP and UDP port 11211, 64 MB, 1024 connections, and a 1 MB maximum object size. Redis uses port 6379 and package installation through `eloy.redis.redis`.
