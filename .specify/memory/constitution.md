# memberSystem Constitution

## Core Principles

### I. De-Identified Domain

The project must remain a generic member system. It may abstract concepts from existing systems, but it must not copy source-project names, table prefixes, route shapes, business text, third-party identifiers, or real operational data.

Forbidden domain leakage includes source-project-specific verticals, external platform identifiers, sales-system identifiers, communication-channel identifiers, relationship-management identifiers, or source-project-specific naming unless explicitly added as a future adapter.

### II. Docker-Only PHP Execution

All PHP-related commands must run inside the Docker `php` container.

This includes:

- `composer`
- `php artisan`
- `phpunit`
- `php -l`

Local host PHP execution is forbidden for this project.

### III. OOM/OOP Core

Core business rules must be expressed through clear objects and use cases.

Controllers, Filament resources, Blade views, Livewire components, and Eloquent callbacks must not become the primary home for membership, points, coupons, rewards, notification, or audit rules.

### IV. MVP Before Platform

The MVP prioritizes:

- registration and login
- member profile
- membership tier
- point ledger
- coupon and reward basics
- notification record
- admin management
- audit log

The MVP defers:

- payment
- source-project-specific transaction workflows
- external platform login flows
- complex QRCode / Barcode
- large BI reports
- multi-tenant platform features
- third-party relationship-management or sales-system integration

### V. Common Member UI

The member-facing UI should use common membership-system patterns. It should be clear, stable, responsive, and maintainable. Avoid overdesigned marketing layouts and avoid copying visuals from the source project.

## Technical Baseline

- Laravel 13
- Filament 5.x
- PHP-FPM 8.5
- nginx
- MySQL
- Redis
- Reverb
- Docker compose

Version compatibility must be checked again immediately before implementation.

## MVP Architecture Constitution

The whole MVP architecture is governed here, not inside an individual feature spec. Feature specs may refine their own behavior, data fields, validation rules, and tests, but they must not redefine these system boundaries.

### Runtime Boundary

`specs/000-base-environment/` owns the runtime baseline:

- Docker compose
- nginx
- PHP-FPM
- Laravel scaffold
- Filament package baseline
- MySQL
- Redis
- Reverb boundary
- environment variables
- local verification commands

All later specs depend on this baseline. Later specs must not duplicate Docker, host PHP, Laravel scaffold, or Filament installation decisions unless they are explicitly revising `000-base-environment`.

### Laravel Layering

The Laravel application uses four conceptual layers:

- Interface: HTTP controllers, request validation, Blade or Livewire surfaces, Filament resources, API resources, event listeners, console commands.
- Application: use cases, command handlers, transaction boundaries, orchestration, authorization-aware workflows.
- Domain: member status rules, profile invariants, membership tier rules, point ledger invariants, coupon and reward state rules, notification state rules, audit requirements.
- Infrastructure: Eloquent persistence, database migrations, Redis, queue, mail, Reverb, filesystem, external adapters.

Interface code may call Application use cases. Application code may coordinate Domain and Infrastructure. Domain code must not depend on Interface or framework-specific UI concepts. Filament resources must not become the owner of core business rules.

### Bounded Contexts

The MVP is split into bounded contexts. Each future spec must declare which context it owns and which contexts it depends on.

1. Base Environment: Docker, runtime, Laravel, Filament, MySQL, Redis, Reverb baseline.
2. Member Core: registration, login, logout, password flow, member profile, member account status, frontend member guard, admin guard boundary.
3. Membership And Points: membership tiers, tier benefits, point ledger, point balance, manual point adjustment, point reversal.
4. Coupons And Rewards: coupon catalog, reward catalog, member coupon ownership, claim/use/expire/revoke transitions.
5. Admin And Audit: Filament resources, admin-only actions, policies, audit log recording, admin operation review.
6. Notifications And Events: notification records, domain events, queued work, Reverb broadcast boundary, future realtime UI boundary.

Cross-context behavior must pass through explicit Application use cases, events, policies, or documented contracts. A spec must not silently mutate another context's data model or business rules.

### Data Ownership

MySQL is the source of truth for member, admin, membership tier, point, coupon, reward, notification, and audit data.

Redis may be used for cache, session, queue, rate limit, broadcast metadata, and short-lived state. Redis must not be the only permanent source for any core business record.

Each bounded context owns its invariants:

- Member Core owns identity, authentication, profile, and account status rules.
- Membership And Points owns point ledger append-only behavior, point balance derivation, and tier rules.
- Coupons And Rewards owns coupon/reward lifecycle and member coupon transitions.
- Admin And Audit owns admin authorization surfaces and audit log requirements.
- Notifications And Events owns notification delivery records and event dispatch/broadcast boundaries.

### Event Direction

Events may notify other contexts that something happened, but events must not become hidden write paths for core state changes.

Allowed event uses:

- create notification records
- create audit records
- enqueue follow-up work
- broadcast UI updates through Reverb
- update read-oriented projections when explicitly documented

Not allowed:

- using an event listener as the primary place for membership, point, coupon, or account-state business decisions
- changing another context's source-of-truth state without a documented Application use case or contract
- making Reverb or Redis required for core transactional correctness

### Interface Boundary

The frontend member interface can only expose the authenticated member's own account, profile, points, coupons, rewards, and notifications.

The Filament admin interface can expose management workflows, but it must call Application use cases for operations that change member status, points, coupons, rewards, notifications, or audit-sensitive state.

Public APIs, member web pages, admin pages, and event consumers must share the same Application and Domain rules instead of duplicating business logic per interface.

### Spec Decomposition Rules

Specs must be written top-down from this architecture. They must not define architecture incrementally while implementation is already underway.

Each future spec must include:

- owned bounded context
- explicit dependencies
- in-scope behavior
- out-of-scope behavior
- data ownership changes
- events emitted or consumed
- authorization boundary
- verification criteria

Each future spec must avoid:

- redefining the runtime baseline
- mixing unrelated bounded contexts for convenience
- adding third-party integration not listed in scope
- placing core rules in Controller, Filament Resource, Blade, Livewire, Eloquent callback, queue worker, or event listener as the primary owner
- using another context's table or model as an undocumented write surface

## Speckit Workflow

Feature work starts from:

- `specs/000-base-environment/spec.md`
- `specs/000-base-environment/research.md`
- `specs/000-base-environment/plan.md`
- `specs/000-base-environment/quickstart.md`
- `specs/001-member-system-mvp/spec.md`
- `specs/001-member-system-mvp/research.md`
- `specs/001-member-system-mvp/data-model.md`
- `specs/001-member-system-mvp/contracts/api.md`
- `specs/001-member-system-mvp/plan.md`
- `specs/001-member-system-mvp/quickstart.md`

Implementation begins only after the specification is reviewed and the Docker/PHP command boundary is understood.

New or revised feature specs must first conform to the MVP Architecture Constitution above. If a spec needs to change a boundary, update this constitution first, then update dependent specs.

## Security & Privacy

- Passwords and tokens must never appear in API output.
- Sensitive member fields must use minimum disclosure.
- QRCode or Barcode payloads must use opaque, revocable, short-lived identifiers if implemented.
- Redis must not be the only source of truth for member, points, coupons, rewards, notifications, or audit logs.
- Admin operations that change member state, points, coupons, rewards, or notifications must write audit logs.
