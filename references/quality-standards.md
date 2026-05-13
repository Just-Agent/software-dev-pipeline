# Production Quality Standards

Apply these standards proportionally. A tiny script needs fewer gates than a public product, but every product should handle its core failure modes.

## Stability And Fault Tolerance

- Avoid crashes, freezes, unbounded loops, runaway timers, and uncontrolled background work.
- Handle network failure, empty data, invalid input, resource load failure, denied permission, unavailable APIs, corrupted local data, and interrupted sessions.
- Preserve key user data locally when appropriate; support offline use or clear offline messaging.
- Sync automatically when connectivity returns if the product promises offline work.
- Add graceful degradation for low-performance devices, weak networks, unavailable animations/media, or disabled browser capabilities.

## Engineering And Maintainability

- Use modular, layered architecture with clear feature, UI, data, domain, config, and utility boundaries.
- Prefer the existing project style, framework, package manager, naming, and test tools.
- Keep business logic out of presentation components when complexity grows.
- Separate configuration from code; avoid hardcoded URLs, keys, tokens, user IDs, and environment-specific paths.
- Add logs for important actions and errors without leaking secrets or private data.
- Leave extension points for likely vNext features without building speculative frameworks.

## Performance

- Optimize startup and first useful interaction.
- Lazy-load heavy screens, media, optional modules, and non-critical data.
- Cache repeated requests or expensive computations where correctness allows.
- Debounce or throttle repeated input, resize, scroll, search, and network events.
- Use pagination, streaming, chunking, workers, or virtualization for large data.
- Clean up timers, subscriptions, object URLs, event listeners, and background tasks.
- Avoid hidden CPU, memory, battery, or network usage after the user leaves a flow.

## Security And Privacy

- Never commit or hardcode secrets.
- Store sensitive data encrypted or in platform-approved secure storage when available.
- Use secure transport for remote data.
- Validate and sanitize untrusted input; defend against injection and unsafe deserialization.
- Enforce authorization server-side when a backend exists; do not rely on UI hiding alone.
- Isolate user data by tenant/account/user where applicable.
- Request permissions only when needed and explain blocked states through UI behavior.
- Collect the minimum useful personal data.

## UI And Product Experience

- Keep layouts coherent across screen sizes, zoom levels, and window sizes.
- Provide feedback for loading, success, failure, warning, saving, syncing, disabled states, and destructive actions.
- Make core flows short, discoverable, and recoverable.
- Include empty states, first-run states, permission-denied states, offline states, and error states.
- Preserve useful preferences and last state when appropriate.
- Meet practical accessibility: keyboard paths, focus states, labels, contrast, readable type, reduced-motion handling.

## Delivery

- Provide complete runnable source, configuration, and dependency instructions.
- Verify install, run, build, test, and package commands.
- Include architecture/module notes when the project is more than a prototype.
- Include deployment, rollback, maintenance, bug-fix, and upgrade guidance when shipping.
- For packaged apps, produce or document installable artifacts when requested.
