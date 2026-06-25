# Feature Specification: Base Environment

**Feature Branch**: `000-base-environment`  
**Created**: 2026-06-25  
**Status**: Draft  
**Input**: Establish the local development and application scaffold baseline before implementing the member-system MVP.

## Scope

This specification defines the foundation required before feature work begins:

- Docker compose local environment.
- nginx HTTP entrypoint.
- PHP-FPM 8.5 runtime container.
- Laravel 13 application scaffold.
- Filament 5.x admin package installation baseline.
- MySQL persistent database service.
- Redis cache, session, queue, and rate-limit service.
- Reverb service boundary for future broadcasting.
- Environment variable conventions.
- Local verification commands.

This specification does not implement member registration, profile management, points, coupons, rewards, notifications, audit logs, or admin resources. Those belong to later MVP feature specifications.

## User Scenarios & Testing

### Primary User Story

As a developer, I can clone or open the project, start the Docker environment, enter the PHP container, and run Laravel/Filament setup and verification commands without relying on host PHP.

### Scenario 1: Start Local Services

The developer can start all required services through Docker compose.

**Acceptance Criteria**

- `docker compose up -d` starts nginx, php, mysql, redis, and reverb-related services.
- `docker compose ps` shows all required services in a healthy or running state.
- Service names are stable and usable from Laravel configuration.
- Port choices avoid known local SideProject conflicts.

### Scenario 2: Run PHP Tooling In Container

The developer can execute PHP-related commands only inside the `php` container.

**Acceptance Criteria**

- `docker compose exec php bash` opens a shell in the application runtime.
- The Laravel project root is available at `/var/www/html`.
- `composer`, `php artisan`, `phpunit`, and `php -l` are documented as container-only commands.
- Project documentation does not instruct developers to run PHP tooling directly on the host.

### Scenario 3: Scaffold Laravel And Filament Baseline

The environment supports Laravel 13 and Filament 5.x setup.

**Acceptance Criteria**

- Laravel is installed inside the Docker-mounted project root.
- Filament is installed after Laravel is available.
- `.env.example` documents Docker service hostnames for MySQL, Redis, and Reverb.
- The application can reach MySQL and Redis through compose service names.
- The admin path convention is documented, with `/admin` as the default unless changed deliberately.

### Scenario 4: Verify Runtime Wiring

The developer can prove the base environment is ready before feature work.

**Acceptance Criteria**

- nginx serves the Laravel public entrypoint.
- PHP-FPM handles Laravel requests.
- Laravel can connect to MySQL.
- Laravel can connect to Redis.
- Reverb has a documented service boundary, even if MVP realtime UI is not implemented.
- Laravel tests can be launched from inside the `php` container.

## Requirements

### Functional Requirements

- **FR-000-001**: The project must provide a Docker compose configuration for nginx, php, mysql, redis, and reverb-related runtime.
- **FR-000-002**: The php service must run PHP-FPM 8.5 or the closest verified compatible PHP-FPM 8.5 image available at implementation time.
- **FR-000-003**: The nginx service must route Laravel requests through the php service and serve Laravel public assets.
- **FR-000-004**: The mysql service must be reachable from Laravel using the compose service name `mysql`.
- **FR-000-005**: The redis service must be reachable from Laravel using the compose service name `redis`.
- **FR-000-006**: The project must include environment examples for app, database, Redis, queue, cache, session, and Reverb settings.
- **FR-000-007**: Laravel and Filament setup commands must be documented as Docker-container commands.
- **FR-000-008**: The base environment must include a documented verification flow before any MVP feature implementation begins.

### Non-Functional Requirements

- **NFR-000-001**: Host PHP execution is forbidden; all PHP-related commands must run inside the Docker `php` container.
- **NFR-000-002**: The base environment should remain simple enough for a single-developer SideProject.
- **NFR-000-003**: Docker volumes must preserve MySQL data across container restarts during local development.
- **NFR-000-004**: Redis must not be documented as a permanent source of truth.
- **NFR-000-005**: The environment must support future queue, scheduler, and broadcast workflows without forcing them into the first feature implementation.
- **NFR-000-006**: Version compatibility for Laravel 13, Filament 5.x, PHP-FPM 8.5, and Reverb must be checked immediately before implementation.

## Boundaries

### In Scope

- Compose service topology.
- Runtime image and config files.
- Laravel project scaffold.
- Filament installation baseline.
- Environment configuration.
- Local verification commands.
- Documentation for container-only PHP usage.

### Out of Scope

- Member domain models.
- Member registration and login behavior.
- Filament resources for member management.
- Point ledger, coupons, rewards, notifications, and audit logs.
- Production deployment hardening.
- CI/CD pipeline.
- Kubernetes or cloud infrastructure.
- Third-party login, payment, relationship-management, sales-system, source-project-specific transaction, or communication-platform integration.

## Dependencies

- Existing constitution: `.specify/memory/constitution.md`.
- Existing Docker design note: `docker/README.md`.
- Later MVP feature spec: `specs/001-member-system-mvp/spec.md`.

## Success Criteria

- **SC-000-001**: A developer can start the local Docker environment with one compose command.
- **SC-000-002**: A developer can enter the php container and run Laravel/Composer/Artisan commands there.
- **SC-000-003**: The Laravel app can connect to MySQL and Redis using compose service names.
- **SC-000-004**: nginx and PHP-FPM serve the Laravel application locally.
- **SC-000-005**: Filament has a clear installation and admin path baseline.
- **SC-000-006**: The project has a documented verification checklist before `001-member-system-mvp` implementation begins.
