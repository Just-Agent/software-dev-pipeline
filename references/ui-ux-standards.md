# UI/UX Standards

Use this when the software has visible UI.

## Product Fit

- Match the interface to the domain. Operational tools should be dense, calm, and scannable. Consumer apps can be more expressive. Developer tools should favor clarity, speed, and trustworthy feedback.
- Put the real product workflow in the first screen. Avoid placeholder hero sections for apps and tools.
- Make the primary action obvious and keep secondary actions discoverable but quieter.

## Screen Design

- Define key screens, dialogs, empty states, loading states, failure states, settings, onboarding, and confirmation flows.
- Use stable dimensions for fixed-format controls, boards, grids, toolbars, counters, and tiles to prevent layout shift.
- Keep text inside containers at all viewports; use wrapping or responsive constraints instead of viewport-scaled font hacks.
- Use icons for common commands, tooltips for unfamiliar icons, and text labels where ambiguity would slow users down.
- Keep repeated cards compact and avoid nesting cards inside cards.

## Interaction

- Every user action needs feedback: hover/focus, pressed, loading, success, error, disabled, optimistic save, or undo.
- Long operations need progress or cancel/retry affordances.
- Destructive operations need confirmation or undo depending on cost.
- Forms need validation close to the field and final error summaries for complex forms.
- Preserve state across navigation when users would expect continuity.

## Visual Quality

- Use a deliberate palette with contrast and hierarchy; avoid one-note color themes.
- Use consistent spacing, type scale, border radius, shadows, and motion.
- Avoid decorative visuals that compete with the task.
- For websites, games, portfolios, product pages, and visual experiences, use real or generated visual assets when helpful.

## Accessibility And Adaptation

- Support keyboard navigation for controls and dialogs.
- Provide visible focus states.
- Respect reduced-motion preferences for non-essential animation.
- Ensure contrast and readable font sizes.
- Design for mobile, tablet, and desktop where the product requires it.

## Browser Verification

For web UI:

- Start the local app.
- Open the relevant local URL with the browser tool when available.
- Check desktop and mobile-sized viewports.
- Verify no blank canvas, broken media, overlapping text, clipped buttons, or blocked primary flow.
