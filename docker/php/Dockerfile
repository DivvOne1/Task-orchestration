FROM php:8.3-fpm-alpine

RUN apk add --no-cache \
    $PHPIZE_DEPS \
    bash \
    curl \
    git \
    libpq-dev \
    linux-headers \
    postgresql-client \
    unzip \
    zip \
    && docker-php-ext-install pdo_pgsql sockets

COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

WORKDIR /var/www/html
