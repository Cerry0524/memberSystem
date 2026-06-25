# Base Environment Quickstart

## Current Stage

This repository is currently in specification mode.

Do not run:

- `composer`
- `php artisan`
- `phpunit`
- `php -l`

Do not create the Laravel project until `000-base-environment` is approved for implementation.

## Future Local Development Flow

### 1. Start Docker Compose

```bash
docker compose up -d
```

### 2. Check Service Status

```bash
docker compose ps
```

Expected services:

- `nginx`
- `php`
- `mysql`
- `redis`
- `reverb` or a clearly documented Reverb runtime boundary

### 3. Enter The PHP Container

All PHP-related commands must run in the `php` container.

```bash
docker compose exec php bash
cd /var/www/html
```

### 4. Create Laravel Project

Only after implementation begins:

```bash
composer create-project laravel/laravel .
```

Confirm the installed Laravel version matches the approved Laravel 13 target.

### 5. Configure Environment

Expected Docker service hostnames:

- `DB_HOST=mysql`
- `REDIS_HOST=redis`
- Reverb host/name depends on the verified service layout.

Expected local app entry:

- Member frontend and Laravel app: host port selected during implementation.
- Filament admin: `/admin` by default.

### 6. Install Filament

Only after Laravel exists, and only inside the `php` container:

```bash
composer require filament/filament
php artisan filament:install
```

Exact commands must be verified against current Filament documentation immediately before implementation.

### 7. Verify Base Environment

Inside the `php` container:

```bash
php artisan about
php artisan migrate
php artisan test
```

Additional checks:

- nginx serves Laravel.
- PHP-FPM processes Laravel requests.
- Laravel can connect to MySQL.
- Laravel can connect to Redis.
- Reverb boundary is documented or service is running.

## Important Rules

- Host PHP execution is forbidden.
- All PHP tooling runs in Docker.
- Redis is not a permanent source of truth.
- Reverb is a future event/broadcasting boundary, not a requirement to build realtime UI in `000`.
- Member-system product features begin in later specs after this base environment is verified.
