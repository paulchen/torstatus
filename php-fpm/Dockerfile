FROM php:8.5-fpm

RUN --mount=type=bind,from=ghcr.io/php/pie:bin,source=/pie,target=/usr/local/bin/pie \
    apt-get update && \
    apt-get -y dist-upgrade && \
    apt-get -y install monitoring-plugins-basic libmemcached-dev zlib1g-dev libssl-dev libpng-dev unzip && \
    apt-mark manual libmemcached11t64 libmemcachedutil2t64 libpng16-16t64 && \
    \
    docker-php-ext-install mysqli && docker-php-ext-enable mysqli && \
    docker-php-ext-install gd && docker-php-ext-enable gd && \
    pie install php-memcached/php-memcached && \
    \
    apt-get -y remove libmemcached-dev zlib1g-dev libssl-dev libpng-dev unzip && \
    apt-get -y autoremove && \
    apt-get -y purge $(dpkg -l | grep '^rc' | awk '{print $2}') && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

COPY torstatus.ini /usr/local/etc/php/conf.d/

