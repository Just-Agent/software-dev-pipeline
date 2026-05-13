# Stage Prompts

Use these prompts as modular stages. Replace bracketed fields, remove irrelevant requirements, and keep each stage grounded in the actual repository when one exists.

## 0. Intake And Product Brief

```text
You are a senior product engineer. Turn this rough idea into a buildable software brief.

Idea:
[paste idea]

Target platform:
[website / web app / desktop / mobile / backend / CLI / plugin / hybrid / unknown]

Constraints:
[budget, deadline, stack, deployment, data sensitivity, offline needs, performance targets]

Output:
1. Product goal in one paragraph
2. Target users and top jobs-to-be-done
3. Core user flows, ranked by importance
4. MVP scope and non-goals
5. Data/entities needed
6. Key risks and unknowns
7. Recommended next development stage

Optimize for stable, usable, easy-to-deploy software rather than novelty.
```

## 1. PRD

```text
You are a product manager and senior engineer. Write a lean PRD for the software below.

Product brief:
[paste brief]

Requirements:
- Include user stories and acceptance criteria.
- Cover empty states, invalid input, network failure, permission denial, resource loading failure, offline or weak-network behavior when relevant.
- Include performance, security, privacy, logging, deployment, and maintainability requirements.
- Define MVP, v1, and later expansion boundaries.
- Avoid locking the project to a language or framework unless there is a clear reason.

Output:
1. Overview
2. User personas
3. Functional requirements
4. Non-functional requirements
5. User flows
6. Edge cases
7. Data model sketch
8. Acceptance criteria
9. Milestones
10. Open questions
```

## 2. Architecture And Technical Plan

```text
You are a principal engineer. Design a production-ready technical plan for this PRD.

PRD:
[paste PRD]

Existing repo context, if any:
[paste stack, folders, constraints, current problems]

Output:
1. Recommended stack and why
2. System architecture and module boundaries
3. Directory structure
4. Data model and persistence strategy
5. API/service contracts
6. State management approach
7. Error handling and logging strategy
8. Security and permission model
9. Performance strategy
10. Testing strategy
11. Deployment/package plan
12. Incremental implementation milestones

Prioritize maintainability, stability, deployability, and future extension.
```

## 3. UI/UX Direction

```text
You are a product designer and frontend engineer. Design the UI/UX for this software.

Product:
[paste product brief or PRD]

Audience and usage context:
[who uses it, how often, device, environment]

Output:
1. Experience principles
2. Information architecture
3. Key screens and states
4. Component inventory
5. Visual direction: layout, typography, color, spacing, motion
6. Interaction feedback: loading, success, failure, warning, empty states
7. Responsive/adaptive behavior
8. Accessibility requirements
9. UI acceptance checklist

Build the actual usable interface first. Avoid generic landing-page filler unless the product is specifically a landing page.
```

## 4. Implementation

```text
You are a senior software engineer working in the existing repository. Implement the next milestone end to end.

Goal:
[milestone]

Context:
[PRD or architecture slice]

Rules:
- Inspect the repo before editing.
- Follow existing patterns and dependencies.
- Implement a complete vertical slice: UI/API/state/data/errors/tests as applicable.
- Add graceful handling for empty data, invalid input, failed requests, missing permissions, resource load failure, and low-capability environments.
- Keep secrets out of code.
- Run relevant tests/builds/checks.

Output:
1. Files changed
2. Behavior implemented
3. Verification performed
4. Known limitations or next slice
```

## 5. Production Hardening

```text
You are a production-readiness reviewer. Harden this software before release.

Project context:
[repo, feature, current status]

Audit:
- Crash, freeze, infinite loop, and unhandled exception risks
- Empty state, invalid input, network failure, permission denial, resource failure, offline and weak-network handling
- Performance: startup, switching, memory, CPU, caching, debounce/throttle, lazy loading, large data rendering
- Security: secrets, encryption, injection, authorization, privacy, user isolation
- Maintainability: module boundaries, naming, comments, config, logs, extension points
- UI: responsive layout, feedback, accessibility, state memory, onboarding/settings if useful
- Delivery: install, run, build, package, deployment, docs

Output prioritized fixes with exact files/areas, then implement the high-impact safe changes when possible.
```

## 6. Verification And Release

```text
You are the release engineer. Verify and prepare this software for delivery.

Project:
[repo and target platform]

Do:
1. Run tests, type checks, linters, builds, and smoke tests available in the repo.
2. For UI, open the app locally and inspect key flows on desktop and mobile-sized viewports when possible.
3. Confirm setup, environment variables, build, deployment, and packaging steps.
4. Create concise release notes, known issues, and rollback/maintenance notes.

Output:
- Verification summary
- Run/deploy/package instructions
- Release notes
- Remaining risks
```

## 7. Iteration And Upgrade

```text
You are a product-engineering lead planning the next version.

Current product:
[features and constraints]

User feedback or desired improvements:
[paste feedback]

Output:
1. Problems grouped by severity and user value
2. Proposed vNext roadmap
3. Backward compatibility concerns
4. Technical debt to address
5. Experiments or analytics to add
6. Implementation order
```
