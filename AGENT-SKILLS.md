# Upsola — Agent Skills

This repository maintains shared project guidance for coding agents.

## Canonical skills

The canonical, tool-neutral skill files live in `.agents/skills/`:

- `upsola-development`: safe change workflow, build and release checks.
- `upsola-financial-integrity`: financial calculation invariants and regression tests.
- `upsola-frontend-quality`: HTML, CSS, JavaScript and React-aware UI quality.
- `upsola-data-validation`: source provenance, ESMA catalogue and data-quality rules.

Claude Code mirrors are kept under `.claude/skills/` because Claude Code discovers project skills there. Keep each mirrored `SKILL.md` byte-for-byte aligned with its canonical counterpart.

## Compatibility

A `SKILL.md` is portable instruction content, not an executable plugin or MCP server. An agent must support the Agent Skills convention and be configured to read the relevant project directory. These files do not automatically install connectors in ChatGPT or Claude.

## Project facts and cautions

- GitHub language statistics currently show HTML, JavaScript, CSS and Python. They do not prove which framework or build system is used.
- Do not assume React, Vite, TypeScript, a database, or a test runner. Inspect the repository and its package/configuration files before choosing commands or changing architecture.
- The deployed artifact is the production output expected by the current ShipStatic workflow. Confirm the actual build output before packaging.
- Do not modify application code when the task only concerns agent documentation.

## Sync check

When editing a skill, update both its `.agents/skills/<name>/SKILL.md` and `.claude/skills/<name>/SKILL.md` copies in the same change.
