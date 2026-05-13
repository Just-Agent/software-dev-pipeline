# Architecture Decision Guide

Use this when the platform, stack, deployment model, or project shape is unclear.

## Product Type Matrix

| Product type | Prefer | Watch for |
| --- | --- | --- |
| Static website | HTML/CSS/JS or framework already in repo | SEO, responsive media, content updates, forms |
| Web app | React/Vue/Svelte/Next-style stack based on repo conventions | state, auth, API contracts, caching, browser compatibility |
| Desktop app | Tauri/Electron/native stack based on target OS and package needs | installer, updates, file permissions, offline storage |
| Mobile app | Native/Flutter/React Native/existing stack | gestures, permissions, offline sync, device performance |
| Backend service | Existing language/framework; simple REST/RPC first | auth, validation, migrations, logs, rate limits |
| CLI | Language with easy packaging for target users | flags, stdin/stdout, exit codes, config, cross-platform paths |
| Plugin/extension | Host platform conventions first | permissions, manifest, sandbox, review rules |
| Internal tool | Fast maintainable web app or spreadsheet-backed workflow | auth, audit trail, data export, role boundaries |

## Stack Selection Rules

- Prefer the existing stack unless it blocks the product.
- Choose technology the user can run and deploy.
- Avoid adding servers, databases, queues, auth providers, or build systems unless the product needs them.
- Pick mature libraries for routing, forms, validation, charts, tables, auth, payments, rendering, AI, or domain logic.
- Keep the first version boring and extensible.

## Data And Persistence

- Use local storage or local files only for non-sensitive small data.
- Use SQLite for local-first structured data, desktop apps, CLIs, and small self-hosted products.
- Use Postgres/MySQL when multi-user consistency, relational queries, and production deployment matter.
- Use object storage for user files and generated media.
- Add migration strategy before shipping user-owned persistent data.
- Define backup/export paths for data users cannot easily recreate.

## API And Module Boundaries

- Keep domain logic independent from UI when business rules are non-trivial.
- Define typed contracts or schemas for API inputs, outputs, and persisted data.
- Put external integrations behind adapters so they can be mocked or replaced.
- Centralize error mapping so UI receives actionable messages.

## Deployment And Packaging

- Web: document install, dev, build, preview, deploy target, env vars, and rollback.
- Backend: document runtime, database, migrations, env vars, health check, logs, and restart strategy.
- Desktop/mobile: document signing, build artifacts, installer/package path, update story, and permissions.
- CLI: document install method, command examples, config file, exit codes, and supported platforms.

## Build Vs Buy

Use proven libraries for:

- authentication
- payments
- charts and tables
- rich text editors
- maps
- media processing
- calendar/date recurrence
- accessibility primitives
- game physics or established game rules
- cryptography

Build custom code for:

- product-specific workflows
- domain-specific validation
- simple UI composition
- integration glue
- narrow automation scripts
