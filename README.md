# meridian-billing-engine

> Part of the [Meridian](https://github.com/alexgriffen/meridian) billing & revenue platform — split out as its own repository.

Invoice generation, proration, and plan changes. Source of truth for amounts owed.

**Type:** service · **Owner:** @billing-core @platform-api

## Depends on

Imports the following Meridian packages (cross-repo edges):

- [`@meridian/billing-core`](https://github.com/alexgriffen/meridian-billing-core)
- [`@meridian/db`](https://github.com/alexgriffen/meridian-db)
- [`@meridian/otel`](https://github.com/alexgriffen/meridian-otel)
- [`@meridian/shared-types`](https://github.com/alexgriffen/meridian-shared-types)

## Depended on by

- [`meridian-api-gateway`](https://github.com/alexgriffen/meridian-api-gateway)

## Development

This repository is consumed as a git submodule of the [`meridian`](https://github.com/alexgriffen/meridian) umbrella repo,
which provides the pnpm workspace, Postgres, migrations, and docker-compose to run it end to end:

```bash
git clone --recurse-submodules https://github.com/alexgriffen/meridian
cd meridian && docker compose up --build
```
