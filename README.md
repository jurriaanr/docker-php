Based on https://hub.docker.com/_/php/

Using:
* PHP-modules management: https://github.com/mlocati/docker-php-extension-installer
* FPM-healthcheck: https://github.com/renatomefi/php-fpm-healthcheck

Changelog:
* 

PHP-FPM based containers, adding PHP extensions that we often use:

Support for locales:
* en_GB.UTF-8
* en_US.UTF-8
* nl_NL.UTF-8
* de_DE.UTF-8
* fr_FR.UTF-8
* es_ES.UTF-8

Enabled default PHP extensions:
* gd 
* exif 
* mcrypt 
* zip 
* mbstring 
* intl 
* bcmath 
* curl 
* pdo_mysql 
* xsl 
* soap 
* mysqli 
* simplexml 
* sockets 
* xmlrpc 
* opcache 
* mysql 
* ldap
* memcache
* memcached
* redis
* imagick

# Extra software
Used for apps that have no separated front-end (like react), we have added nodejs so these can also be build inside the same container:
* nodejs
* npm
* yarn 
* pm2

## EXAMPLE docker-compose.yml, using the VIRTUAL_HOST tag and the jwilder-proxy:
```
services:
    web:
        image: jurriaanr/apache:2.4-fpm
        restart: always
        network_mode: "bridge"
        environment:
            - "VIRTUAL_HOST=${DOCKER_VHOST}"
        links:
            - php
        depends_on:
            - php
        volumes:
            - .:/app/:cached

    php:
        image: jurriaanr/php:8.5-fpm
        restart: always
        network_mode: "bridge"
        volumes:
            - .:/app/:cached
        environment:
            - "PHP_SESSION_SAVE_HANDLER=redis"
            - "PHP_SESSION_SAVE_PATH=tcp://redis:6379"
        links:
            - redis
        depends_on:
            - redis

    redis:
        image: redis:alpine
        restart: always
        network_mode: "bridge"
```

## DEFAULT VALUES:

These values can be overwritten in your .env or "environment"-tag in your docker-compose.yml:

PHP_MAX_EXECUTION_TIME=120\
PHP_MEMORY_LIMIT=256M\
PHP_UPLOAD_LIMIT=8M\
PHP_OPCACHE_LIMIT=64M\
PHP_OPCACHE_REVALIDATE=2\
PHP_SESSION_SAVE_HANDLER=files\
PHP_SESSION_SAVE_PATH=""\
PHP_SMTP_HOST=localhost\
PHP_MAX_INPUT_VARS=1000

For example, you can add a redis container and change the redis-settings in your PHP-container:
```
services:
    php:
        image: jurriaanr/php:8.5-fpm
        network_mode: "bridge"
        environment:
            - "PHP_SESSION_SAVE_HANDLER=redis"
            - "PHP_SESSION_SAVE_PATH=tcp://redis:6379"
        links:
            - redis
        depends_on:
            - redis

    redis:
        image: redis:alpine
        network_mode: "bridge"
```

For development, set PHP_OPCACHE_REVALIDATE to "0", the default value "2" is somewhat of a tradeoff.

# RETIRED VERSIONS

Versions PHP no longer patches are moved into `archived/`, where the docker-update
script does not pick them up, and are no longer built. Their last published tag
stays on Docker Hub but gets no further updates.

* 8.1: retired October 2026, as PHP 8.1 did not get the fix for CVE-2026-109618
  and CVE-2026-109619 (PHP 8.2.35 / 8.3.36 / 8.4.27 / 8.5.12).

# HOW TO UPDATE OR ADD NEW VERSION

Create a new folder in the same naming scheme (php85 f.e.)
Copy the files as used in the other folders and edit the Dockerfile

Now build the image, tag it and deploy it

    docker image build --network=host -t 8.6-fpm .
    docker image tag 8.6-fpm jurriaanr/php:8.6-fpm
    docker push jurriaanr/php:8.6-fpm

Since 'latest' is only a tag, you may want to update it as well with the latest version

    docker image tag 8.6-fpm jurriaanr/php:latest
    docker push jurriaanr/php:latest

You can see the result at https://hub.docker.com/repository/docker/jurriaanr/php/general

Check the php version the build is based on:

    docker run --rm jurriaanr/php:8.5-fpm php -v
