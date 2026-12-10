FROM phpdockerio/php:8.4-fpm
WORKDIR "/application"

# Install Python and venv
RUN grep -rlE 'ppa.launchpad.net/ondrej|packages.sury.org' /etc/apt/sources.list /etc/apt/sources.list.d | xargs -r rm -f \
    && apt-get update \
    && apt-get -y --no-install-recommends install ca-certificates curl \
    && curl -fsSL https://packages.sury.org/php/apt.gpg -o /etc/apt/keyrings/sury-php.gpg \
    && echo "deb [signed-by=/etc/apt/keyrings/sury-php.gpg] https://packages.sury.org/php noble main" > /etc/apt/sources.list.d/sury-php.list \
    && apt-get update \
    && V=$(apt-cache policy php8.4-pgsql | awk '/Candidate:/{print $2}') \
    && OLD=$(dpkg-query -W -f='${Version}' php8.4-common) \
    && PKGS=$(dpkg-query -W -f='${Package} ${Version}\n' 'php8.4-*' | awk -v o="$OLD" -v v="$V" '$2==o{printf "%s=%s ", $1, v}') \
    && apt-get -y --no-install-recommends --allow-downgrades install $PKGS php8.4-pgsql="$V" \
    && apt-get -y --no-install-recommends install python3 python3-pip python3-venv git php8.4-xdebug \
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
