# Base Environment Implementation Plan

> This plan is for the future implementation stage. The current stage only creates the specification documents.

**Goal:** Establish the local Docker and Laravel/Filament baseline required by later member-system MVP features.  
**Architecture:** Docker compose runs nginx, php-fpm, MySQL, Redis, and Reverb-related services. Laravel runs in the php container and is served through nginx.  
**Tech Stack:** Docker compose, nginx, PHP-FPM 8.5, Laravel 13, Filament 5.x, MySQL, Redis, Reverb.

## Current Phase

Currently only Speckit specification documents exist. Do not create the Laravel project yet. Do not run `composer`, `artisan`, `phpunit`, or `php -l` during this specification phase.

All future PHP-related commands must run inside the Docker `php` container.

## Phases

### Phase 0: Specification

- [x] Create `specs/000-base-environment/spec.md`.
- [x] Create `specs/000-base-environment/research.md`.
- [x] Create `specs/000-base-environment/plan.md`.
- [x] Create `specs/000-base-environment/quickstart.md`.
- [ ] Review with project owner before implementation.

### Phase 1: Version And Port Verification

- [ ] Re-check Laravel 13 compatibility.
- [ ] Re-check Filament 5.x compatibility.
- [ ] Re-check PHP-FPM 8.5 Docker image availability and extension requirements.
- [ ] Re-check Reverb setup requirements.
- [ ] Inspect local Docker port usage before assigning host ports.

### Phase 2: Docker Runtime Files

- [ ] Create `docker-compose.yml`.
- [ ] Create nginx config.
- [ ] Create PHP-FPM Dockerfile or image configuration.
- [ ] Configure MySQL service and local data volume.
- [ ] Configure Redis service and local data volume if needed.
- [ ] Configure Reverb-related runtime service or documented command boundary.

### Phase 3: Laravel Scaffold

- [ ] Start Docker compose services.
- [ ] Enter the `php` container.
- [ ] Create Laravel 13 project in `/var/www/html`.
- [ ] Configure `.env` for Docker service names.
- [ ] Generate application key.
- [ ] Verify Laravel can reach MySQL.
- [ ] Verify Laravel can reach Redis.

### Phase 4: Filament Baseline

- [ ] Install Filament 5.x inside the `php` container.
- [ ] Configure default admin panel path.
- [ ] Create or document admin user setup flow.
- [ ] Confirm Filament routes load through nginx and Laravel.

### Phase 5: Verification

- [ ] `docker compose ps` confirms required services.
- [ ] nginx serves Laravel through PHP-FPM.
- [ ] `php artisan about` runs inside the `php` container.
- [ ] `php artisan migrate` can connect to MySQL.
- [ ] Redis connection can be verified through Laravel config or a smoke command.
- [ ] Laravel tests can be launched from inside the `php` container.

## Handoff To Later Specs

After this spec is implemented and verified:

- `001-member-system-mvp` can start domain model and user-facing MVP work.
- Later specs should treat Docker, Laravel, Filament, MySQL, Redis, and Reverb baseline as already available.
- Later specs should not redefine host PHP rules; they inherit the container-only rule from this spec and the constitution.

## Risks

- Laravel 13, Filament 5.x, and PHP-FPM 8.5 compatibility may require concrete version pinning at implementation time.
- PHP extension requirements may differ between Laravel, Filament, MySQL, Redis, and Reverb.
- Local port conflicts may require non-default host ports.
- Reverb may be best represented as a command or separate service depending on the verified Laravel/Reverb version.
