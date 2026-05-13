---
name: software-dev-pipeline
description: End-to-end software development workflow for turning vague ideas into production-ready apps, websites, web apps, desktop apps, mobile apps, backend services, CLIs, plugins, internal tools, and full-stack products. Use when the user asks to build, plan, improve, redesign, productize, stabilize, package, release, or iterate software; when they need PRD, architecture, UI/UX, implementation prompts, quality gates, deployment docs, performance, reliability, security, maintainability, or production-grade delivery.
---

# Software Dev Pipeline

Use this skill as a software-development operating system: convert an idea into shippable software through discovery, PRD, architecture, implementation, UI polish, quality gates, packaging, release, and iteration.

Do real work by default. If a repository exists, inspect it first, implement the next useful increment, run verification, and report what changed. Only stop for questions when missing information would materially change the product or create risk.

## Operating Modes

Choose the lightest mode that still protects product quality.

- **Fast slice**: Use for small features, fixes, and one-screen tools. Produce a compact plan, implement, verify, and report.
- **PRD to build**: Use for new products or fuzzy ideas. Create a lean PRD, architecture, milestones, then implement the first vertical slice.
- **Production hardening**: Use when the software exists but feels fragile, slow, ugly, risky, or hard to ship. Audit first, then fix the highest-impact issues.
- **Release packaging**: Use when the user asks to publish, deploy, package, create installers, write README/docs, or prepare GitHub release material.
- **Prompt pack**: Use when the user wants reusable prompts rather than immediate code changes. Read `references/stage-prompts.md`.

## Workflow

1. **Frame the product**
   - Identify software type: website, web app, mobile app, desktop app, backend service, CLI, plugin, automation, internal tool, game, or hybrid.
   - Define target users, core job, must-have flow, platform constraints, data sensitivity, and release target.
   - If the idea is vague, create a compact product brief and proceed with reasonable assumptions.

2. **Write the PRD when useful**
   - For non-trivial products, read `references/prd-template.md`.
   - Produce user stories, acceptance criteria, edge cases, non-goals, milestones, and measurable quality targets.
   - Keep PRD practical: enough to build, not a ceremony document.

3. **Choose architecture and stack**
   - Prefer the existing repo stack and conventions.
   - If starting fresh, choose boring, maintainable technology that fits the target platform and deployment path.
   - Read `references/architecture-decision-guide.md` when the stack, product type, or deployment model is unclear.
   - Define modules, data model, state management, API boundaries, error handling, logging, config, and extension points.

4. **Design the experience**
   - For UI-heavy work, use `$frontend-design`; for screenshot-to-UI work, use `$image-to-ui-skill`; for browser verification, use `$browser-use:browser`.
   - Read `references/ui-ux-standards.md` for product-grade interaction and visual requirements.
   - Build the actual usable screen first, not a marketing shell, unless the user explicitly asks for a landing page.

5. **Implement in small vertical slices**
   - Build one coherent user flow at a time: UI, state/data, validation, errors, empty states, persistence, and tests.
   - Keep architecture modular: feature, UI, domain, data, config, and utilities should have clear ownership.
   - Avoid hardcoded secrets and environment-specific assumptions.

6. **Apply production quality gates**
   - Read `references/quality-standards.md` before finalizing substantial work.
   - Check stability, error handling, performance, security, accessibility, compatibility, persistence, offline/weak-network behavior, maintainability, and observability.
   - Add graceful degradation for low-performance environments when effects, media, animation, or heavy computation are present.
   - Use `references/acceptance-checklists.md` for final release, handoff, or review requests.

7. **Verify and package**
   - Run the repo's tests, linters, type checks, builds, and relevant smoke tests.
   - For frontend apps, run the local server and verify with browser screenshots/interactions when available.
   - Provide deployment/run instructions only after they match the actual project.

8. **Release and iterate**
   - Prepare release notes, known limitations, next milestones, and maintenance guidance when the user asks to publish or ship.
   - For README or GitHub presentation, use `$readme-design`; for GitHub account/repo publishing, use `$gh-account-router`; for packaged app previews, use `$app-preview-lab`.

## Prompt System

Use `references/stage-prompts.md` when the user asks for prompts, when the work needs multi-stage planning, or when you need a reusable prompt chain for another AI/dev agent.

Default to this compressed sequence:

1. Product brief prompt
2. PRD prompt
3. Architecture prompt
4. UI/UX prompt
5. Implementation prompt
6. Quality hardening prompt
7. Verification and release prompt

Skip stages that would add ceremony for a tiny change. For a one-file fix, apply the relevant quality gate directly.

## Quality Levels

When the user asks for "production-grade", "全面提升", "稳定好用", or "流畅", target **Level 3** unless time or scope says otherwise.

- **Level 1 Prototype**: core flow works, minimal errors handled, local run instructions exist.
- **Level 2 MVP**: core flows, empty/error/loading states, basic persistence, responsive UI, build passes.
- **Level 3 Production-ready**: robust fault tolerance, security hygiene, tests, logging, performance pass, accessibility pass, deployment docs, maintainable architecture.
- **Level 4 Scale-ready**: observability, migrations, role/tenant isolation, advanced caching, large-data strategy, rollback plan, CI/CD, operational runbooks.

## Output Expectations

For planning-only requests, return:
- product brief or PRD
- architecture and module plan
- milestone plan
- risks and acceptance criteria
- next implementation prompt

For build requests, return:
- implemented code changes
- verification performed
- run/deploy instructions when needed
- remaining risks or next steps

For full delivery requests, also include:
- project structure
- setup and deployment notes
- usage guide
- maintenance and upgrade plan

## Reference Map

- `references/stage-prompts.md`: multi-stage prompts for product, PRD, architecture, UI, implementation, QA, release, and iteration.
- `references/prd-template.md`: lean PRD template and acceptance criteria format.
- `references/quality-standards.md`: production-grade standards adapted from stability, engineering, performance, security, UI, and delivery requirements.
- `references/ui-ux-standards.md`: interface design and interaction quality checklist.
- `references/architecture-decision-guide.md`: product type, stack, storage, deployment, and packaging decision guide.
- `references/acceptance-checklists.md`: practical checklists for PRD, build, UI, QA, release, and maintenance.
- `references/related-skills.md`: useful skills to combine with this one.
