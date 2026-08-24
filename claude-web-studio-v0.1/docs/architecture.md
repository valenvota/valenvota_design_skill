# Architecture

Claude Web Studio is intentionally a coordinator plus specialists, not one giant prompt.

## Core

### web-art-director
Owns product-specific visual direction, reference transfer, composition, anti-generic checks, rendering discipline, and quality gates.

### design-loop
Owns repeated comparison and convergence after a direction exists.

## External specialists

### design-teardown
Use when the user wants to understand or borrow from a real site. It should supply measured evidence and assets; the art director decides what transfers.

### UI/UX Pro Max
Use as a searchable advisory database for UX, accessibility, typography, color, charts, interaction, responsive behavior, and stack-specific questions. Avoid letting generated style recommendations override a stronger product-specific direction.

### shadcn
Use for component primitives and implementation discipline in shadcn projects. Reuse primitives without turning every visual structure into a stock component-library composition.

### GSAP skills
Use for complex motion, timelines, scroll-driven interaction, plugins, framework lifecycle, and performance. Do not use GSAP when CSS is sufficient.

### Awesome Design Skills / TypeUI
Use as a visual vocabulary library. Pull one direction deliberately; do not activate dozens of conflicting styles at once.

## Decision graph

```text
brief / repo / brand
        |
        v
web-art-director
  |     |       |
  |     |       +--> UI/UX knowledge (targeted questions)
  |     +----------> style vocabulary (optional, one at a time)
  +----------------> design-teardown (when real reference evidence matters)
        |
        v
implementation
  |        |
  |        +--> shadcn (components/primitives)
  +-----------> CSS / GSAP (motion by complexity)
        |
        v
render
        |
        +--> normal quality gates
        |
        +--> design-loop when explicit high-polish iteration is warranted
```
