# Dependency support

wyga build sytem support dependcy (conflicts & require)

For example:
```
FROM wyga/php-ext-memcached-igbinary:8.0

FROM wyga/merge:1 as merge
FROM wyga/php-merge:8.0

...build
Checking required extension igbinary (memcached-igbinary): MISSING

Please add:

        FROM wyga/php-ext-igbinary:8.0.7

Unable to contiune... aborting
```

Conflicts:
```
FROM wyga/php-ext-igbinary:8.0
FROM wyga/php-ext-memcached-igbinary:8.0
FROM wyga/php-ext-memcached:8.0

FROM wyga/merge:3 as merge
FROM wyga/php-merge:8.0

...build
Checking required extension igbinary (memcached-igbinary): OK
Checking confilicsts for memcached-igbinary: memcached

Extension memcached-igbinary conflicts with memcached

Unable to contiune... aborting
```

```

