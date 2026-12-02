FROM php:8.2-cli

# pdo_sqlite: base de datos de la demo, un archivo dentro del contenedor
# pdo_pgsql: por si se conecta a un PostgreSQL externo (DB_CONNECTION=pgsql y DB_URL)
RUN apt-get update && apt-get install -y \
        git unzip libzip-dev libsqlite3-dev libpq-dev \
    && docker-php-ext-install pdo pdo_pgsql pdo_sqlite zip \
    && rm -rf /var/lib/apt/lists/*

COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

WORKDIR /var/www/html
COPY . .

RUN composer install --no-dev --optimize-autoloader --no-interaction

# Las migraciones y el seed se ejecutan en el arranque del contenedor (ver CMD),
# no en build, porque en build todavía no están las variables de entorno del
# panel (APP_KEY...). El seeder solo inserta datos si la BD está vacía.
# Con SQLite, el archivo de la base de datos se crea antes de migrar.
EXPOSE 10000
CMD touch database/database.sqlite \
    && php artisan migrate --force \
    && php artisan db:seed --force \
    && php artisan serve --host=0.0.0.0 --port=${PORT:-10000}
