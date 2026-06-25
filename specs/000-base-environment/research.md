# Research: Base Environment

## Technical Context

The project needs a stable local foundation before member-system features are implemented. The intended runtime is Docker compose with nginx, PHP-FPM 8.5, Laravel 13, Filament 5.x, MySQL, Redis, and Reverb.

The current repository is still in specification mode. No Laravel project has been created yet, and PHP-related commands must not be run on the host.

## Decisions

### Decision 1: Use Docker Compose As The Local Runtime Boundary

**Decision**: Use Docker compose to run nginx, php, mysql, redis, and reverb-related services.

**Rationale**: The project requires repeatable local setup and must isolate PHP tooling from the host environment.

**Alternatives Considered**

- Host PHP/MySQL/Redis: rejected because it violates the container-only PHP rule and increases environment drift.
- Single all-in-one container: rejected because it hides service boundaries needed by Laravel, queues, database, Redis, and future Reverb work.
- Kubernetes: rejected as too heavy for the MVP.

### Decision 2: Use nginx + PHP-FPM

**Decision**: Use nginx as the HTTP entrypoint and PHP-FPM as the Laravel runtime.

**Rationale**: This matches the existing technical baseline and common Laravel deployment topology.

**Alternatives Considered**

- Apache + mod_php: workable, but it does not match the desired deployment shape.
- Laravel Octane: deferred because it increases runtime complexity before the MVP proves its basic workflows.

### Decision 3: Keep Reverb As A Boundary In The Base Environment

**Decision**: Reserve Reverb service/configuration in the base environment, but avoid building realtime UI in `000`.

**Rationale**: Later notification and event specs need a clear broadcast boundary. The base environment should make that possible without forcing realtime product behavior into the scaffold.

**Alternatives Considered**

- Defer Reverb entirely: simpler now, but later specs would need to reopen environment wiring.
- Build full realtime notification UI now: rejected because it belongs to product functionality, not environment setup.

### Decision 4: Install Filament After Laravel Scaffold

**Decision**: Treat Filament as part of the base application scaffold, but not as member-domain implementation.

**Rationale**: Later admin specs depend on the package and panel baseline. Actual resources and actions remain in later feature specs.

**Alternatives Considered**

- Put Filament install in the member MVP spec: possible, but it mixes environment setup with admin domain features.
- Delay Filament until the admin spec: possible, but it blocks early verification of the admin panel route and package compatibility.

## Assumptions

- Laravel 13 and Filament 5.x are still the target versions.
- PHP-FPM 8.5 remains the target runtime, subject to image and package compatibility verification.
- MySQL is the primary persistent database.
- Redis supports cache, session, queue, rate-limit, and short-lived state.
- Reverb is for future broadcasting and notification workflows.
- `/admin` is the default Filament admin path unless deliberately changed later.

## Open Checks Before Implementation

- Confirm current Laravel 13 installation command and PHP constraints.
- Confirm current Filament 5.x installation command and Laravel compatibility.
- Confirm PHP-FPM 8.5 Docker image availability and required extensions.
- Confirm Reverb setup pattern for the selected Laravel version.
- Confirm local host ports that avoid conflicts with other SideProjects.
