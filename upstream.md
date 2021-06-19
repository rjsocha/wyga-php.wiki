# compatibility

wyga extensions are compatible with upstream PHP images:

```
FROM wyga/php-ext-igbinary:8.0

FROM php:8.0-fpm-buster
COPY --from=0 / /
RUN wyga-php-setup
```

build log
```
Step 1/4 : FROM wyga/php-ext-igbinary:8.0
 ---> 5d354f93da08
Step 2/4 : FROM php:8.0-fpm-buster
8.0-fpm-buster: Pulling from library/php
69692152171a: Pull complete
2040822db325: Pull complete
9b4ca5ae9dfa: Pull complete
ac1fe7c6d966: Pull complete
cf67d02c41d7: Pull complete
1debe7c3e1a7: Pull complete
d010503f18f5: Pull complete
6884577868bf: Pull complete
8091a9b8e63f: Pull complete
aa7512638287: Pull complete
Digest: sha256:1486c77a818ec93fcf2b76a39768b5b5d97b3b4fc50869b9a3d0de63f4737096
Status: Downloaded newer image for php:8.0-fpm-buster
 ---> 50fe93bd0dbc
Step 3/4 : COPY --from=0 / /
 ---> ab4c8d3f109a
Step 4/4 : RUN wyga-php-setup
 ---> Running in f91d719d5da0
no deps: OK
extensions: igbinary
activated: igbinary
Removing intermediate container f91d719d5da0
 ---> a1ccf9d919c6
Successfully built a1ccf9d919c6
```
