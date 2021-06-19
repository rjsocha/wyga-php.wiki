# Comparison upstream build vs wyga
## Comparison

| version            | time (s) | diffrence      | size   | diffrence       | 
|--------------------|----------|----------------|--------|-----------------|
| php:8.0-fpm-buster |    436   |    3,8 / 100 % | 483 MB |     2 / 100%    |
| wyga/php:8.0       |    114   |    1   / 26%   | 240 MB |     1 / 50%     |



## Upstream

```
docker system prune -f -a
time docker build -t php-upstream -f Dockerfile.upstream .
```

```
real    7m16.148s
user    0m0.615s
sys     0m0.252s
```

## Wyga
```
docker system prune -f -a
time docker build -t php-wyga -f Dockerfile.wyga .
```

```
real    1m53.862s
user    0m0.109s
sys     0m0.052s
```

## Dockerfiles
Dockerfile.upstream
```
FROM php:8.0-fpm-buster
ADD https://github.com/mlocati/docker-php-extension-installer/releases/latest/download/install-php-extensions /usr/local/bin/
RUN chmod +x /usr/local/bin/install-php-extensions && sync && \
  install-php-extensions \
        gd \
        zip \
        pcntl \
        mysqli \
        mongodb \
        mcrypt \
        intl \
        gmp \
        gettext \
        bz2  \
        calendar  \
        bcmath \
        exif  \
        memcached \
        pdo_mysql \
        redis \
        uuid \
        xmlrpc \
        xsl \
        yaml \
        dba \
        imagick \
        sysvmsg \
        sysvsem \
        sysvshm \
        xdebug \
        sockets
```

Dockerfile.wyga
```
FROM wyga/php-ext-gd:8.0
FROM wyga/php-ext-zip:8.0
FROM wyga/php-ext-pcntl:8.0
FROM wyga/php-ext-mysqli:8.0
FROM wyga/php-ext-mongodb:8.0
FROM wyga/php-ext-mcrypt:8.0
FROM wyga/php-ext-intl:8.0
FROM wyga/php-ext-gmp:8.0
FROM wyga/php-ext-gettext:8.0
FROM wyga/php-ext-bz2:8.0
FROM wyga/php-ext-calendar:8.0
FROM wyga/php-ext-bcmath:8.0
FROM wyga/php-ext-exif:8.0
FROM wyga/php-ext-memcached:8.0
FROM wyga/php-ext-pdo_mysql:8.0
FROM wyga/php-ext-redis:8.0
FROM wyga/php-ext-uuid:8.0
FROM wyga/php-ext-xmlrpc:8.0
FROM wyga/php-ext-xsl:8.0
FROM wyga/php-ext-yaml:8.0
FROM wyga/php-ext-dba:8.0
FROM wyga/php-ext-imagick:8.0
FROM wyga/php-ext-sysvmsg:8.0
FROM wyga/php-ext-sysvsem:8.0
FROM wyga/php-ext-sysvshm:8.0
FROM wyga/php-ext-xdebug:8.0
FROM wyga/php-ext-sockets:8.0

FROM wyga/merge:30 as merge
FROM wyga/php-merge:8.0
```

