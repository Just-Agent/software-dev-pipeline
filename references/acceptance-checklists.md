# Acceptance Checklists

Use these before calling software "done".

## PRD Checklist

- The target user and core job are clear.
- MVP, v1, later scope, and non-goals are separated.
- Main user flows have success and failure states.
- Acceptance criteria are testable.
- Data ownership, privacy, and permissions are named.
- Open questions are only those that change product behavior or architecture.

## Build Checklist

- The main flow works end to end.
- Empty, loading, success, failure, invalid input, permission denied, and offline/weak-network states are handled where relevant.
- State and user data persist when expected.
- Errors are recoverable and do not expose secrets.
- Code follows local architecture and naming.
- Config and secrets are not hardcoded.
- Tests/build/type checks pass or limitations are explained.

## UI Checklist

- The first screen exposes the real product workflow.
- Primary action is visible and unambiguous.
- Components align, wrap, and resize without overlap.
- Keyboard focus and accessible labels exist for interactive controls.
- Colors have enough contrast.
- Motion is useful and respects reduced-motion settings when applicable.
- Feedback exists for hover, focus, loading, success, error, disabled, and destructive states.

## Performance Checklist

- Startup and first useful interaction are acceptable.
- Heavy assets and optional screens are lazy-loaded.
- Repeated requests or computations are cached where safe.
- Search, resize, scroll, and input loops use debounce/throttle where needed.
- Large lists use pagination, virtualization, chunking, or streaming.
- Timers, subscriptions, listeners, and background tasks are cleaned up.

## Security Checklist

- No tokens, keys, passwords, or private config are committed.
- Sensitive data is encrypted or stored with platform-approved secure storage.
- Untrusted inputs are validated and sanitized.
- Authorization is enforced outside the UI when there is a backend.
- User or tenant data is isolated.
- Permissions are requested only when needed.

## Release Checklist

- Install/run/build/test commands are verified.
- Deployment or packaging path is documented.
- Required environment variables are documented without revealing values.
- README or usage docs reflect the actual product.
- Known limitations and rollback/maintenance notes are written when shipping.
- Repository status is clean except intentional changes.
