---
name: upsola-development
description: Apply Upsola's safe development and release workflow before changing application code, build scripts, dependencies, or deployment artifacts.
---

# Upsola Development Workflow

## Purpose

Make focused, reviewable changes to Upsola while preserving working features, the established visual identity, and the ShipStatic delivery process.

## Mandatory workflow

1. **Understand the request.** Restate the requested outcome internally. Identify the smallest relevant area and acceptance criteria.
2. **Audit before editing.** Inspect the repository tree, current branch, recent changes, existing components, utilities, scripts, and tests. Search for existing implementations before adding files or functions. Avoid duplicate components, calculations, styles, data sources, and dependencies.
3. **Verify the real stack.** Read the actual project manifests and configuration. GitHub language percentages are not proof of framework or build tooling. Do not assume React, TypeScript, Vite, a database, or a test runner.
4. **Map impact.** List the files to change and the likely side effects. Preserve public interfaces and existing data formats unless the task explicitly requires a migration.
5. **Make a targeted change.** Avoid broad refactors, unrelated formatting, dependency upgrades, generated-file churn, and redesigns outside the request.
6. **Check the change.** Run the repository's existing relevant lint, type, unit, integration, and build commands when available. Add or update tests for changed behaviour. If a check cannot run, say exactly why; never claim it passed.
7. **Inspect the production output.** Confirm the actual build output directory from project configuration. Verify that required assets and routes are present. Do not guess that the output is named `dist`.
8. **Visual and functional review.** Where a browser test tool is available, check the affected flow at desktop and mobile widths. Look for console errors, broken navigation, overflow, missing assets, and regressions.
9. **Package deliberately.** For a requested app delivery, package the verified production artifact expected by the current ShipStatic process. Include all required assets. Do not package source files instead of the deployable output unless requested.
10. **Report honestly.** Summarize changed files, tests actually run and their outcomes, build output, known limitations, and the exact ZIP/deployment artifact produced.

## Upsola product and design constraints

- The product is a manual personal-finance management app; do not introduce bank-account linking as a default feature.
- Preserve the simple, calm, premium visual direction. Avoid clutter and unnecessary complexity.
- Do not add unsolicited financial advice, trading recommendations, or claims that a data source is authoritative without evidence.
- Keep existing navigation and established user workflows stable.
- Do not use emojis in product UI unless explicitly requested.

## Git and release safety

- Never commit directly to the default branch when a review branch or pull request is appropriate.
- Never overwrite user work or force-push without explicit authorization.
- Do not publish or deploy without an explicit request.
- A successful commit is not proof that tests, build, packaging, or deployment succeeded.
