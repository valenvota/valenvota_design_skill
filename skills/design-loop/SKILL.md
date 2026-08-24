---
name: design-loop
description: Repeatedly renders and critiques an interface against the brief, project system, and a real craft bar. Use when the user asks for /design-loop, critic loop, polish loop, repeated refinement, or explicit comparison against a reference.
---

# Design Loop

Use this after the product direction is sufficiently understood. The loop is for craft convergence, not for postponing unresolved product decisions.

## Phase 1 — Resolve inputs

Recover answers from the prompt, repository, current conversation, and existing artifacts before asking anything.

You need:

1. What is being built and what scope is in the loop?
2. What is the craft bar? Prefer a specific page, state, or artifact rather than a vague brand name.
3. What project inputs govern the work: design system, brand file, existing implementation, content, or constraints?

Ask only for a genuinely missing blocker. If the user supplied a vague reference, push once for a specific page/state; if they cannot provide one, choose a defensible bar and say what you chose.

Do not build yet.

## Phase 2 — Preflight

Confirm what each critic can actually inspect.

- Can the reference be opened or captured?
- Can our output be rendered to screenshots or another visual artifact?
- Are project design-system/brand files available when a system critic is expected?
- Are required generation or browser tools available?

Report missing visibility plainly. Never pretend a critic saw something it could not inspect.

## Phase 3 — Establish the bar

If a `design-teardown` exists for the reference, use it as the strongest evidence source. Preserve the distinction between measured, observed, and inferred findings.

Otherwise inspect the reference and extract 5–7 mechanisms that a critic can verify visually. Prefer mechanisms such as hierarchy, density, type scale, media behavior, motion sequencing, whitespace, navigation behavior, or component rhythm over adjectives.

Create `bar.md` with:

- the reference and exact page/state;
- 5–7 observable craft mechanisms;
- any measured values that actually matter;
- what must transfer as a standard of craft;
- what must NOT be copied literally.

Show the bar when the user has asked to collaborate on the comparison; otherwise keep it concise and proceed.

## Phase 4 — Split the work

Break the scope into the smallest independently judgeable pieces. Usually 2–4 pieces are enough. Good examples: hero/navigation, primary content/story section, conversion section, responsive/mobile behavior.

Avoid creating pieces for every component; the loop cost grows multiplicatively.

## Phase 5 — Build and render

For each piece:

1. Make the strongest implementation pass.
2. Render the result.
3. Capture the state(s) each critic needs.

Critics judge rendered results, not implementation intent. Code may be inspected later to diagnose a failure, never as the primary evidence of visual quality.

## Phase 6 — Independent critics

Use separate fresh-context critics/subagents when the environment supports them. If not, simulate separate review passes and withhold build rationale from the craft judgment.

### Brief critic
Evidence: user goal + rendered result.

Question: does the piece clearly accomplish the intended user/product job?

Ignore whether it is fashionable.

Verdict: PASS or FAIL. On failure, name the single biggest gap.

### System critic
Evidence: project design system/brand rules + rendered result.

Question: does the result obey the project's actual system while preserving necessary flexibility?

Verdict: PASS or FAIL. On failure, name the single biggest gap.

If no design system exists, mark this critic NOT APPLICABLE rather than inventing one.

### Craft critic
Evidence: `bar.md`, the reference render, and our render. Do not provide build rationale.

Question: does our execution reach the relevant craft standard without merely copying the reference?

Compare hierarchy, composition, typography, media treatment, spacing, rhythm, interaction/motion, and finish as applicable.

Verdict: PASS or FAIL. On failure, name the single biggest visible gap.

## Phase 7 — Fix the biggest gaps

A failure returns to the builder with the critic's largest gap. Fix structural issues before cosmetic ones.

Do not spray ten micro-tweaks across the page because one critic failed. Re-render after each meaningful correction batch.

All applicable critics must pass before the piece exits.

## Exit rules

There is no mandatory round count. Exit when:

- all applicable critics pass;
- the user stops the loop; or
- a stated checkpoint/ceiling is reached, in which case report current state and remaining gaps before continuing.

Do not claim that our work is objectively “better than” a world-class reference. The useful standard is that no material craft gap relevant to our brief remains unexplained or unfixed.

## Progress

Track for each piece:

- status;
- round count;
- each critic verdict;
- current largest gap;
- short gap history.

Do not report fabricated token costs.

## Failure modes

- vague craft bar;
- critic cannot see the render;
- builder evaluates its own rationale instead of the result;
- copying reference cosmetics instead of mechanisms;
- soft scores that drift upward;
- fixed iteration counts;
- endless polishing when the real problem is unresolved content or product structure;
- over-specifying every choice until the model has no room for design judgment.
