# Mihiway

Buy/Sell Platform PHP 8 + MariaDB, no build step, no dependency manager.

## Development with Docker (recommended)

Requires Docker with the Compose plugin.

```bash
cp .env.example .env
sed -i "s/^DB_PASS=.*/DB_PASS=$(openssl rand -hex 16)/;s/^DB_ROOT_PASS=.*/DB_ROOT_PASS=$(openssl rand -hex 16)/" .env
docker compose up -d --build
```

`.env` is git-ignored and holds the only copy of those passwords. Compose
refuses to start without them rather than falling back to a default, so no
checkout ever runs on credentials that are public in this repository.

Service              | Address
App                  | http://localhost:8080
phpMyAdmin           | http://localhost:8081
Mail inbox (Mailpit) | http://localhost:8025
MariaDB              | `127.0.0.1:3307`, credentials from your `.env`

The database, phpMyAdmin and mail ports are bound to loopback, so none is reachable from
the rest of your network. The app port is not that way you can open it from a
phone on the same WLAN, but it also means `display_errors` output is visible
there. Keep it off untrusted networks.

The database is created and populated from `db/` on the **first** start:

- `db/01-schema.sql` table definitions
- `db/02-seed-lang.sql` the `lang_variables` and `al_sys_lang` rows the UI needs for its texts

There are no user or article fixtures; register an account through the UI.

Mails are never sent anywhere. Password-reset messages from
`cor/log/forgot_password.php` land in the Mailpit inbox instead.

### Everyday commands

```bash
docker compose up -d           # start
docker compose down            # stop
docker compose logs -f web     # Apache + PHP errors
docker compose exec web bash   # shell in the PHP container
```

### Resetting the database

The schema only loads into an empty data directory, so re-importing means
dropping the volume:

```bash
docker compose down -v && docker compose up -d
```

### After a schema change

Changes made through a SQL client live only in the volume. Export them so the
repository stays the source of truth:

```bash
docker compose exec db sh -c 'mariadb-dump -u root -p"$MARIADB_ROOT_PASSWORD" \
  --no-data --skip-comments --skip-add-drop-table --skip-set-charset \
  "$MARIADB_DATABASE"' > db/01-schema.sql
```

## Development with XAMPP/LAMPP

Still supported. `cor/fct/fct.php` reads its connection from the environment and
falls back to the XAMPP defaults (`127.0.0.1`, user `root`, empty password,
database `mihiway`), so no configuration is needed.

```bash
sudo /opt/lampp/lampp start
```

The app then lives under http://localhost/mihiway/cor/index.php. Import `db/`
manually into a fresh database:

```bash
/opt/lampp/bin/mysql -u root -e "CREATE DATABASE mihiway CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci"
/opt/lampp/bin/mysql -u root mihiway < db/01-schema.sql
/opt/lampp/bin/mysql -u root mihiway < db/02-seed-lang.sql
```

## Configuration

Read from the environment by `cor/fct/fct.php`, with XAMPP-compatible defaults:

Variable  | Default
`DB_HOST` | `127.0.0.1`
`DB_PORT` | `3306`
`DB_NAME` | `mihiway`
`DB_USER` | `root`
`DB_PASS` | *(empty)*

## Layout

```
cor/          application code
  art/        articles: create, view, seller dashboard, media upload
  fct/        database wrapper and helpers
  inc/        shared header
  lan/        i18n (DE/EN), database-backed
  log/ reg/   login, logout, password reset, registration
  set/ ser/   settings, service pages
db/           schema and seed data, auto-imported by Docker
docker/php/   PHP/Apache image, php.ini, msmtp, vhost config
uploads/      user media (git-ignored)
```
