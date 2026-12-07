---
name: upsola-frontend-quality
description: Improve Upsola's interface, accessibility, responsive behaviour and frontend maintainability across HTML, CSS, JavaScript and React where actually present.
---

# Upsola Frontend Quality

## Inspect before choosing a framework

- Read the actual source tree, package manifests, build configuration, and existing component patterns.
- The repository's language statistics include HTML, JavaScript, CSS and Python; those percentages do not establish whether a particular page uses React.
- Use the framework and conventions already present in the affected area. Do not migrate vanilla JavaScript to React, or introduce TypeScript, Next.js, or another framework, without an explicit product/technical decision.
- Reuse existing components, tokens, styles, utilities and icons before creating new ones.

## Visual principles

- Preserve Upsola's established premium, minimalist visual identity and sage-green/gold direction where already implemented.
- Prefer clear hierarchy, whitespace, restrained decoration and readable typography.
- Avoid generic dashboard clutter, excessive cards, gradients, shadows, badges, animation, or decorative icons.
- Category icons should remain consistent with the approved visual system; do not add labels or frames to icons unless the existing design requires them.
- Do not redesign unrelated screens during a targeted fix.

## Responsive behaviour

- Check narrow mobile widths as well as desktop.
- Prevent horizontal overflow, clipped controls, overlapping labels, inaccessible menus, and charts that become unreadable.
- Ensure touch targets are usable and forms remain practical on small screens.
- Test long French labels, large monetary amounts, empty states, and missing data.

## Accessibility

- Use semantic HTML and correct heading order.
- Associate form labels and validation messages with their controls.
- Ensure keyboard access, visible focus, sufficient contrast, and meaningful accessible names.
- Do not communicate status by colour alone.
- Respect reduced-motion preferences when adding animation.

## Implementation quality

- Keep state and rendering logic understandable and localized.
- Avoid duplicated event handlers, global CSS leakage, brittle selectors, unnecessary dependencies, and hidden coupling between screens.
- Escape or safely render user-provided text; never inject untrusted HTML.
- Preserve existing routes, navigation, persistence formats, and browser support.
- For React components, follow the repository's existing patterns and avoid unnecessary re-renders; do not impose React-specific abstractions on non-React areas.

## Verification

Run the available project checks. Inspect the affected screen in a browser when possible. Report any checks that were unavailable instead of implying they passed.
