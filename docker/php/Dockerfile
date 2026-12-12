FROM php:8.2-apache

ARG UID=1000
ARG GID=1000

# msmtp stands in for sendmail so PHP's mail() reaches the Mailpit container.
RUN apt-get update \
    && apt-get install -y --no-install-recommends msmtp ca-certificates \
    && rm -rf /var/lib/apt/lists/*

RUN docker-php-ext-install mysqli \
    && a2enmod rewrite

# Debian ships `Alias /icons/ "/usr/share/apache2/icons/"` for directory-listing icons,
# which shadows this project's own /icons/ folder, now that the project is the document root.
# Directory listings are off anyway (Options -Indexes), so the alias has no purpose here.
# A no-op if a future image drops the line.
RUN sed -i '\|Alias /icons/|d' /etc/apache2/mods-available/alias.conf

COPY php.ini /usr/local/etc/php/conf.d/zz-mihiway.ini
COPY msmtprc /etc/msmtprc
COPY apache-mihiway.conf /etc/apache2/conf-available/mihiway.conf
RUN chmod 0644 /etc/msmtprc && a2enconf mihiway

# Re-own www-data to the host user so uploads/ files are not root-owned outside.
RUN usermod  -u "${UID}" www-data \
    && groupmod -g "${GID}" www-data \
    && chown -R www-data:www-data /var/www
