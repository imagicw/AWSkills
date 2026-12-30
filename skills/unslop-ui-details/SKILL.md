---
name: unslop-ui-details
description: >-
  Build, polish, and audit high-craft web UI components using optically calibrated surfaces, concentric radii, ergonomic hit areas, and modern native CSS with progressive enhancement. Make sure to use this skill whenever designing, styling, or refining interactive web interfaces—especially dark or light theme surface layering, nested rounded cards, squircles, multi-layer shadows, switches, sliders, segmented controls, popovers or dropdown menus, docks, wheel pickers, compact icon buttons, hold-to-confirm actions, or 3D flip cards—even if the user only says a UI "feels off", "looks flat", or asks to polish CSS details without naming specific properties.
---

# Unslop UI Details

Craft web interfaces that feel optically balanced, physically continuous, and tactile—resolving the subtle "something feels off" flaws that separate generic UI from high-craft products. Prefer modern native CSS first, layered with clean progressive enhancement so production interfaces never break across browsers.

## Operating Modes

- **Build / Author Mode (creating or styling UI):** Apply the 4 Craft Pillars and 14 Rules proactively as you write markup and CSS.
- **Audit / Polish Mode (reviewing existing UI/CSS/PRs):** Inspect layout, styles, and interaction states against every applicable rule. Report findings ranked by severity (`High` = functional clipping or ergonomic failure, `Medium` = flattened surface hierarchy or missing state feedback, `Low` = optical/motion polish) using this exact structure:

```markdown
### [Severity] Rule #N — <Component or Selector>
- **Current (✗):** <Exact defect and why it hurts perception or usability>
- **Fix (○):** <Minimal drop-in CSS/markup patch, including @supports fallback when needed>
```

## Stack Adaptation & Precedence

- **Framework-agnostic contract:** Rules below are expressed in standard CSS and CSS custom properties. Translate them idiomatically into the repository's existing styling stack (Vanilla CSS, CSS Modules, Tailwind CSS `@utility`/arbitrary values, CSS-in-JS, or Web Components) without replacing the project's tooling.
- **Invariants vs. default baselines:**
  - **Hard invariants** govern optical geometry, elevation separation, ergonomics, and boundary safety—enforce these consistently across all codebases.
  - **Default baselines** (specific lightness steps, shadow offsets, durations, and angles) are calibrated defaults. **Respect existing project design tokens whenever they already satisfy the invariant; apply these baselines directly when no tokens exist.**
- **Scope restraint (apply selectively):** Apply only the rules relevant to the surfaces, controls, and interactions actually present in the user's task. Never invent unrequested widgets (such as docks, 3D flip cards, wheel pickers, or hold buttons) or add boilerplate just to check off more rules—precision beats exhaustiveness.

---

## Pillar 1: Optical Surface Hierarchy & Light

Model every interface as a 4-tier elevation stack: **Tray/Well < Page < Panel/Card < Overlay/Menu/Popover**. Depth comes from stepped surface luminance, subtle top-lighting on inactive controls, and physically attenuated shadows—not harsh flat extremes.

### Rule 1 — Dark Surface Hierarchy (Obsidian, Not Pure `#000`)
Pure `#000` swallows shadows and fuses every layer into one flat plane. Separate elevation tiers with stepped surface tokens (`background: var(--color-surface-*)`) whose luminance rises subtly with elevation.
- `✗` `background: #000` across page, panels, trays, and menus.
- `○` `background: var(--color-surface-*)` — *baseline lightness steps:* Tray `0` → Page `19.4` → Panel `23.5` → Menu/Overlay `26.4`.

### Rule 8 — Light Surface Hierarchy (Moonstone, Not Flat `#fff`)
Painting every light-mode surface pure `#fff` erases container boundaries and forces over-reliance on heavy borders. Differentiate elevation tiers with subtle off-white/stone luminance steps.
- `✗` `background: #fff` across every layer (`100 / 100 / 100 / 100`).
- `○` `background: var(--color-surface-*)` — *baseline lightness steps:* Tray `95.9` → Page `98.6` → Panel `99.6` → Menu/Overlay `100`.

### Rule 6 — Inactive Control Visibility (Off-State Still Catches Light)
When an off-state switch or recessed toggle drops darker than its host panel (e.g., track lightness `18` on a `23` panel), it disappears in peripheral vision. Give off-state tracks subtle top-lit contrast so inactive controls stay immediately scannable.
- `✗` `--color-switch-lit: initial` (dark off-track sinks into the panel).
- `○` Add a soft translucent light wash (e.g., `--color-switch-lit: #fff3` in dark mode, lifting off-track luminance above the host panel such as `41 > 23`).

### Rule 9 — Physically Attenuated Multi-Layer Shadows
A single oversized blur floats unnaturally because real light creates both a tight contact shadow near the edge and wide ambient falloff further away.
- `✗` Single-layer drop shadow (`box-shadow: 0 24px 48px -24px ...`).
- `○` Stack geometric shadow layers (`box-shadow: 0 y 2y -y, ...`) with tapering opacity — *baseline:* 6 layers at `y = 1px, 3px, 6px, 12px, 24px, 48px`.

---

## Pillar 2: Concentric Geometry & Ergonomic Hit Areas

Nested shapes should share optical centers and smooth curvature; visually compact controls should never penalize tap or click accuracy.

### Rule 2 — Concentric Nested Radii
Using the same `border-radius` on both outer and inner containers shifts their centers apart and inflates the corner wall (e.g., `16px` inside `16px` with a `4px` gap swells the diagonal gap to `5.7px`).
- `✗` Identical `border-radius: 16px` on outer and inner boxes.
- `○` Compute the outer radius concentrically: `border-radius: calc(var(--inner-radius) + var(--gap))` (e.g., `calc(16px + 4px) = 20px`) so the border thickness stays an even `4.0px` around the curve.

### Rule 3 — Continuous Curvature (Squircle)
Standard circular corners (`corner-shape: round`) suffer a curvature jump where a straight edge meets an arc, creating a subtle visual "seam". Smooth superellipse corners eliminate that kink.
- `✗` `corner-shape: round` left unenhanced on prominent surfaces.
- `○` Enhance rounded cards, panels, and buttons with `corner-shape: squircle` (noting squircle optical reach spans roughly `~1.6×` circular radius).
- *Fallback (visual-only, zero JS):* Gate with `@supports (corner-shape: squircle)`; unsupported engines cleanly fall back to the concentric `border-radius` from Rule 2.

### Rule 12 — Decoupled Visual Size vs. Touch Hit Area (`::after`)
Compact controls (such as `28px` inline actions or close icons) keep toolbars dense, but shrinking the interactive hit box below `44px` causes missed taps and pointer fatigue.
- `✗` Leaving the hit box equal to the visual frame (`inset: 0`).
- `○` Expand the hit target invisibly via `::after` without shifting visual layout:
  ```css
  .compact-btn { position: relative; }
  .compact-btn::after {
    content: "";
    position: absolute;
    inset: min(0px, (100% - 44px) / 2);
  }
  ```
- When compact buttons sit tightly side-by-side, verify adjacent `::after` boxes do not steal clicks from neighboring controls (cap horizontal expansion or maintain spacing).

---

## Pillar 3: Continuous Spatial Motion & Neighborhood Physics

State changes should travel smoothly through space instead of teleporting; scroll offset, drag position, and pointer proximity should drive proportional feedback.

### Rule 4 — Scroll-Driven 3D Wheel Perspective
Rendering wheel/drum pickers as completely flat `0°` rows robs them of depth cues. Map each row's 3D tilt directly to its position in the scrollport.
- `✗` `animation: none` (every row remains flat at `0°`).
- `○` Drive tilt with `animation-timeline: view()` — *baseline angle falloff:* `0°` active center → `22°` adjacent rows → `37°` outer rows.
- *Fallback (visual-only, zero JS):* Gate with `@supports (animation-timeline: view())`; unsupported browsers fall back to a clean, flat `scroll-snap` list with opacity/scale hierarchy.

### Rule 5 — Synchronized Slider Track Fill
An unfilled slider track forces users to locate the thumb to estimate value, losing immediate proportional feedback.
- `✗` `animation-timeline: none` (track fill remains `0%` regardless of thumb position).
- `○` Synchronize fill `0%–100%` with the thumb via named timeline (`animation-timeline: --slider-thumb`) where supported.
- *Fallback (functional):* When unsupported, update a single `--progress` CSS custom property on `input` (driving a `linear-gradient` or clip fill) so live fill feedback stays intact.

### Rule 7 — Continuous Sliding Selection Indicator
Toggling independent item backgrounds on segmented controls or tabs (`.segmented-item:has(:checked)` with `0ms` snap) breaks object permanence—the highlight teleports instead of moving.
- `✗` Per-item static background swap with no spatial continuity.
- `○` Move one shared indicator to the active option using CSS Anchor Positioning (`anchor-name` on active option + `inset: ... anchor(right) ... anchor(left)` on the indicator) — *baseline duration:* `280ms`.
- *Fallback (functional):* Gate with `@supports (anchor-name: --a)`; fallback to a shared indicator animated via `transform` or the project's existing UI primitive.

### Rule 11 — Proportional Neighbor Yielding (Dock / Toolbar Magnification)
Scaling only the hovered item in isolation (`.dock-item:hover` jumping `40px → 60px` while neighbors stay frozen at `40px`) feels mechanical and cramped.
- `✗` Isolated `:hover` scale on a single item.
- `○` Propagate a smooth bell-curve gradient across neighbors using `:hover + .dock-item`, `:has(+ :hover)`, and second-degree sibling selectors — *baseline curve:* `40 / 44 / 51 / 60 / 51 / 44`.

---

## Pillar 4: Defensive Boundaries, Asymmetric Feedback & 3D Integrity

Interactive surfaces must anticipate viewport edges, distinguish intentional holds from quick aborts, and prevent 3D face bleed-through.

### Rule 10 — Viewport-Aware Overlay Flipping
An anchored menu that ignores remaining viewport space clips off-screen whenever required height exceeds the gap below its trigger.
- `✗` `position-try-fallbacks: none` (clips past the viewport boundary).
- `○` Use `position-try-fallbacks: flip-block, flip-inline, flip-block flip-inline` so the overlay flips automatically when constrained and restores its preferred side once scroll frees space.
- *Fallback (functional):* Gate with `@supports (position-try-fallbacks: flip-block)`; when unsupported, rely on the project's positioning utility (e.g., Floating UI / Radix) or a minimal viewport collision check.

### Rule 13 — Asymmetric Hold-to-Confirm Timing
Using one duration (`transition: 1.2s`) for both pressing and releasing a hold-to-confirm button makes aborting feel sluggish. Commitment should be deliberate; cancellation should be crisp.
- `✗` Symmetric `transition: 1.2s` for fill and retreat.
- `○` Scale duration asymmetrically by press state/progress: `transition: calc(1.2s * var(--p) + 0.28s * (1 - var(--p)))` (or distinct press `1.2s` vs. release `0.28s` transitions where typed `calc()` durations are unsupported).

### Rule 14 — Clean 3D Face Isolation (Flip Cards)
Leaving `backface-visibility: visible` during 3D card rotations causes mirrored back text to bleed through the front face.
- `✗` `backface-visibility: visible`.
- `○` Set `backface-visibility: hidden` on both front and back faces (`0°–90°` renders front cleanly; `90°–180°` renders back cleanly).

---

## Production & Accessibility Guards

- **Tiered progressive enhancement:**
  - *Visual-only enhancements* (Rule 3 squircle, Rule 4 3D wheel tilt): wrap in `@supports`, zero JS fallback—degrade silently to crisp static CSS.
  - *Functional / feedback enhancements* (Rule 5 slider fill, Rule 7 sliding indicator, Rule 10 viewport flip): prefer native CSS inside `@supports`, and provide minimal JS or reuse an existing project utility when unsupported so core usability never regresses.
- **Pointer capability guard:** Scope pointer-proximity and hover-amplification rules (Rule 11 Dock magnification and similar effects) inside `@media (hover: hover) and (pointer: fine)` to avoid sticky hover artifacts on touchscreens.
- **Reduced motion guard:** Under `@media (prefers-reduced-motion: reduce)`, disable 3D wheel tilt, Dock magnification, and 3D card flip rotations; replace sliding transitions with instant changes or brief opacity fades (`≤ 150ms`) while preserving clear state and progress indication.

---

## Pre-Delivery Self-Check

Before finishing a build or audit, verify:
- [ ] **Surfaces:** Four elevation tiers (Tray / Page / Panel / Overlay) are distinct—no flat `#000` dark theme or flat `#fff` light theme.
- [ ] **Controls & Shadows:** Off-state switches/toggles remain clearly readable against their host panel; elevated menus use stacked multi-layer shadows instead of one heavy blur.
- [ ] **Geometry & Hit Targets:** Nested radii satisfy `outer = inner + gap`; compact controls (`< 44px`) expand their hit area to `≥ 44px` via `::after` without sibling overlap.
- [ ] **Continuity & Boundaries:** Sliders fill synchronously; segmented controls move one shared indicator; overlays flip before clipping the viewport; hold buttons retreat faster than they fill; 3D flip cards apply `backface-visibility: hidden`.
- [ ] **Production Safety:** Bleeding-edge CSS (`corner-shape`, `anchor()`, `position-try-fallbacks`, `animation-timeline`) is guarded with `@supports` + tiered fallback; hover magnification checks `(hover: hover) and (pointer: fine)`; motion respects `prefers-reduced-motion: reduce`.
