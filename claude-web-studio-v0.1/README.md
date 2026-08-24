# Claude Web Studio — v0.1

A small coordination layer for building distinctive, usable, high-craft web interfaces with Claude Code.

The premise: **taste, reference analysis, UX knowledge, component engineering, motion, and critique are different jobs.** Do not collapse them into one giant skill.

## Core skills

### `web-art-director`
The default design lead. Turns subject + audience + content + constraints + references into a specific art direction, routes specialists, requires rendered checks, and fights generic template output.

### `design-loop`
Optional high-polish mode. Compares rendered work against the brief, project system, and a specific craft bar until the material gaps are resolved.

## Suggested external specialists

- Design Teardown — reference measurement/reverse engineering.
- UI/UX Pro Max — UX/accessibility/design intelligence.
- shadcn — component/project implementation.
- GSAP Skills — advanced motion.
- Awesome Design Skills / TypeUI — optional style vocabulary.

See `integrations/README.md`.

## Install locally for Claude Code

For personal use, copy the two skill folders into your Claude skills directory:

```bash
mkdir -p ~/.claude/skills
cp -R skills/web-art-director ~/.claude/skills/
cp -R skills/design-loop ~/.claude/skills/
```

For project-only use, place them under the project's `.claude/skills/` directory instead.

## Recommended use

Normal request:

> Build this landing page. Use the web art director. Here is the audience, content, brand material, and reference...

Reference-led request:

> Use the reference as a craft bar. Extract the mechanisms first; do not copy its visual identity.

High-polish request:

> /design-loop this landing against [specific URL/page].

## v0.1 principle

Do not add more skills yet. Run diverse tests, compare renders against a simpler baseline, and only promote rules that fix repeated visible failures.
