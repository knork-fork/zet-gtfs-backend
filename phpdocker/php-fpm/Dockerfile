FROM phpdockerio/php:8.4-fpm
WORKDIR "/application"

# Install Python and venv
RUN sed -i 's|http://archive.ubuntu.com/ubuntu/|http://mirror.eu.oneandone.net/ubuntu/|g' /etc/apt/sources.list \
    && apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates curl \
    && curl -fsSL https://packages.sury.org/php/apt.gpg -o /etc/apt/keyrings/sury-php.gpg \
    && echo "deb [signed-by=/etc/apt/keyrings/sury-php.gpg] https://packages.sury.org/php $(. /etc/os-release && echo $VERSION_CODENAME) main" > /etc/apt/sources.list.d/ondrej-php.list \
    && apt-get update \
    && apt-get install -y --only-upgrade 'php8.4-*' \
    && apt-get install -y python3 python3-pip python3-venv git php8.4-xdebug php8.4-pgsql \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* /usr/share/doc/*

# Create virtualenv and install GTFS bindings
RUN python3 -m venv /opt/venv \
    && /opt/venv/bin/pip install --upgrade pip \
    && /opt/venv/bin/pip install \
        gtfs-realtime-bindings \
        requests


ENV PATH="/opt/venv/bin:$PATH"

COPY xdebug.ini /etc/php/8.4/mods-available/xdebug.ini
    
COPY Entrypoint.sh /usr/local/bin/entrypoint.sh
RUN chmod +x /usr/local/bin/entrypoint.sh
ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]
CMD ["php-fpm8.4"]
