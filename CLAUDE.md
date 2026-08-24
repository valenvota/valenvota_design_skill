# Claude Web Studio repository instructions

This repository contains coordination skills for web design. Keep the core small.

When modifying the system:

1. Prefer a short, testable rule over a broad design slogan.
2. Put deep detail in `references/` rather than inflating `SKILL.md`.
3. Do not vendor third-party skill repositories unless there is a concrete offline/versioning need.
4. Do not add a new rule because it sounds sophisticated; add it after a repeated failure appears in rendered tests.
5. Keep art direction separate from implementation specialists.
6. Preserve the measured / observed / inferred distinction for reference analysis.
7. Test changes against at least two visually different product briefs before treating them as universal.
8. Judge output from renders, not code aesthetics.

Versioning:

- v0.x: workflow and rule discovery.
- v1.0: only after the system consistently beats the chosen baseline across diverse tests.
