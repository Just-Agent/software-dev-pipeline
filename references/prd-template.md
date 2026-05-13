# Lean PRD Template

Use this for non-trivial software. Keep it short enough to guide implementation.

## 1. Overview

- Product name:
- One-line promise:
- Problem:
- Target users:
- Primary platform:
- Success metrics:

## 2. Scope

- MVP:
- v1:
- Later:
- Non-goals:

## 3. User Stories

Format:

```text
As a [user], I want to [action], so that [outcome].

Acceptance criteria:
- Given [state], when [action], then [result].
- Handles [empty/error/permission/offline/etc.] by [fallback].
```

## 4. Core Flows

For each flow, define:

- Entry point
- Steps
- Success state
- Failure states
- Persistence or sync behavior
- Analytics/logging events if useful

## 5. Functional Requirements

- Feature:
- Inputs:
- Outputs:
- Permissions:
- Data stored:
- Edge cases:

## 6. Non-Functional Requirements

- Stability: no crashes, deadlocks, infinite loops, or unhandled core errors.
- Reliability: recover from failed network, empty data, invalid input, resource load failure, denied permissions, and interrupted sessions.
- Performance: fast startup, smooth navigation, bounded memory/CPU, lazy loading, caching, debounce/throttle, pagination or virtualization for large lists.
- Security: no hardcoded secrets, least-privilege access, encrypted sensitive data, protected transport, injection resistance, user isolation.
- Maintainability: modular architecture, clear naming, config separation, logs, extension points, minimal coupling.
- Compatibility: responsive layout, supported devices/browsers/OS versions, graceful degradation for weak devices or weak networks.

## 7. Data Model Sketch

List entities:

- Entity:
- Fields:
- Relationships:
- Persistence:
- Privacy/security notes:
- Migration/versioning notes:

## 8. Release Criteria

- Must pass:
- Manual smoke flows:
- Documentation:
- Packaging/deployment:
- Known acceptable limitations:

## 9. Open Questions

Only include questions that would change product behavior, architecture, privacy, or delivery.
