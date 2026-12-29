---
name: Guillaume Cozic · Product IA Engineer
description: CV interactif, quatre produits livrés avec des agents IA, chacun montré en scène animée.
colors:
  night: "#0b0d12"
  night-raised: "#11141b"
  panel: "#151922"
  hairline: "#262b37"
  bone: "#ece9e2"
  ash: "#a9adb8"
  slate: "#888d99"
  ember-ink: "#160b05"
  ember: "#e0703a"
  harbor-blue: "#6f9be0"
  qa-green: "#3ddc84"
  qa-red: "#ff5d5d"
  attelya-lilac: "#c49bff"
  attelya-apricot: "#f6b97a"
  butterfly-amber: "#f5a524"
  zourite-blue: "#3b82f6"
  zourite-coral: "#f2675a"
  light-bench: "#e7ebf1"
  light-raised: "#f3f5f8"
  light-panel: "#fbfcfd"
  light-hairline: "#c3cad6"
  light-ink: "#131926"
  light-ink-2: "#414a5b"
  light-ink-3: "#576071"
  light-on-ember: "#ffffff"
  light-ember: "#c64a10"
  light-harbor-blue: "#3a66a6"
  light-qa-green: "#0c7841"
  light-qa-red: "#c4262e"
  light-attelya-violet: "#7741c8"
  light-attelya-apricot: "#a85f10"
  light-butterfly-ochre: "#ba6e00"
  light-zourite-blue: "#1d5fe0"
  light-zourite-coral: "#c93a2c"
typography:
  display:
    fontFamily: "Space Grotesk, system-ui, sans-serif"
    fontSize: "clamp(3rem, 9vw, 6.5rem)"
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: "-0.04em"
  headline:
    fontFamily: "Space Grotesk, system-ui, sans-serif"
    fontSize: "clamp(2.6rem, 6vw, 4.2rem)"
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: "-0.03em"
  section:
    fontFamily: "Space Grotesk, system-ui, sans-serif"
    fontSize: "clamp(2rem, 4.5vw, 3rem)"
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: "-0.03em"
  tagline:
    fontFamily: "Inter, system-ui, sans-serif"
    fontSize: "clamp(1.125rem, 2vw, 1.375rem)"
    fontWeight: 400
    lineHeight: 1.45
  lead:
    fontFamily: "Inter, system-ui, sans-serif"
    fontSize: "1.125rem"
    fontWeight: 400
    lineHeight: 1.6
  title:
    fontFamily: "Space Grotesk, system-ui, sans-serif"
    fontSize: "1.25rem"
    fontWeight: 600
    lineHeight: 1.1
  subtitle:
    fontFamily: "Space Grotesk, system-ui, sans-serif"
    fontSize: "1.0625rem"
    fontWeight: 600
    lineHeight: 1.1
  body:
    fontFamily: "Inter, system-ui, sans-serif"
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.6
  small:
    fontFamily: "Inter, system-ui, sans-serif"
    fontSize: "0.9375rem"
    fontWeight: 400
    lineHeight: 1.6
  meta:
    fontFamily: "Inter, system-ui, sans-serif"
    fontSize: "0.875rem"
    fontWeight: 400
  serif-accent:
    fontFamily: "Fraunces, Georgia, serif"
    fontSize: "clamp(1.25rem, 2.6vw, 1.75rem)"
    fontWeight: 400
    lineHeight: 1.35
  label:
    fontFamily: "JetBrains Mono, ui-monospace, monospace"
    fontSize: "0.75rem"
    fontWeight: 500
rounded:
  micro: "2px"
  swatch: "4px"
  chip: "999px"
  control: "12px"
  card: "16px"
  stage: "22px"
spacing:
  gutter: "16px"
  card-padding: "22px"
  section: "clamp(72px, 12vw, 140px)"
  container: "1180px"
components:
  button-primary:
    backgroundColor: "{colors.ember}"
    textColor: "{colors.ember-ink}"
    rounded: "{rounded.control}"
    padding: "11px 18px"
  button-outline:
    textColor: "{colors.ember}"
    rounded: "{rounded.chip}"
    padding: "6px 12px"
  button-outline-hover:
    backgroundColor: "{colors.ember}"
    textColor: "{colors.ember-ink}"
  nav-link:
    textColor: "{colors.slate}"
    rounded: "{rounded.chip}"
    padding: "6px 12px"
  nav-link-active:
    backgroundColor: "{colors.bone}"
    textColor: "{colors.night}"
  chip:
    textColor: "{colors.ash}"
    typography: "{typography.label}"
    rounded: "{rounded.chip}"
    padding: "3px 9px"
  card:
    backgroundColor: "{colors.night-raised}"
    rounded: "{rounded.card}"
    padding: "{spacing.card-padding}"
---

# Design System: Guillaume Cozic · Product IA Engineer

## Overview

**Creative North Star: "The Demo Bench"**

Dark is the original theme and the reference for the descriptions below; the light theme is specified under Colors.

A dark, quiet workbench where four real products are switched on one after the other. The frame stays neutral (night backgrounds, bone text, hairline borders) so each product can bring its own colour and its own animated scene. The page is a CV, so it reads top to bottom like a document: identity and the two missions on offer (AI in a product, AI in a team), AI in a team (roles and rules), AI in a product (practices with their proof), then one section per product, each with the same rhythm of scene, explanation, problem and solution, then what AI changed; it closes on the career timeline, the working style and the contact block.

Personality comes from three precise details rather than decoration: the ember orange of the person (download, portrait ring, principle numbers), the italic serif motto as the only literary voice, and monospace kept for real technical material (stack chips, timings, the `claude` prompt).

**Key Characteristics:**
- Neutral night frame; colour belongs to products, not to the page.
- One accent per section, passed as `--accent` and reused for borders, tints and labels.
- Scenes are faithful reproductions of the real product screens, not illustrations.
- Content stays readable without JavaScript and in print.

## Colors

A cool near-black frame with warm bone text, and one saturated hue per product.

### Primary
- **Ember** (ember): the person's colour. Download button, top-bar CV link, portrait ring, principle numbers, text selection, focus ring.

### Secondary
- **Harbor Blue** (harbor-blue): the "Tech" pole of the role line and "code du support" in the Butterfly flow.

### Tertiary (product accents)
- **QA Green** / **QA Red**: QA Runner; red only for a failed scenario.
- **Attelya Lilac** / **Attelya Apricot**: Attelya.
- **Butterfly Amber**: Butterfly 360 and "décision humaine" in the flow.
- **Zourite Blue** / **Zourite Coral**: Zouritebnb; coral for the solidarity heart.

### Neutral
- **Night** (night): page background.
- **Night Raised** (night-raised): cards, terminal, steps.
- **Panel** (panel): scene frames, problem/solution block, flow outputs.
- **Hairline** (hairline): every 1px border and divider.
- **Bone** (bone): headings and primary text.
- **Ash** (ash): body copy and descriptions.
- **Slate** (slate): metadata, nav links at rest, labels. Lowest text tier; 4.9:1 on the darkest panel tint.
- **Ember Ink** (ember-ink): text on ember.

### Named Rules
**The Borrowed Accent Rule.** A section never hard-codes a product hue; it sets `--accent` once and derives tints with `color-mix()` from it and `--tint-base` (night in dark, panel in light).

**The Accent Ink Rule.** Accent-coloured text on a tinted panel uses `--accent-ink` (accent mixed at `--accent-mix` with `--ink`: 78% in dark, 74% in light), never the raw accent, so it always clears 4.5:1. Accent text set straight on the page background mixes at `--accent-text`: 100% in dark, 74% in light, where the raw accent is only guaranteed 3:1.

### Light theme: the same bench by day
The page turns to a cool blue-grey, the daylight counterpart of night, never to cream. It stays clearly darker than white so panels, cards and the mostly white product screens stand out as the lit objects. Accents are re-pitched rather than inverted: ember turns burnt and carries white text, amber turns ochre, lilac turns violet, green deepens.

- `src/styles/light.css` redefines the tokens of `global.css` and nothing else, apart from the toggle icon. A component never tests the theme; if it needs a different value, that value becomes a token.
- **Depth reads upwards:** bench, raised, panel, from darkest to lightest. Tints mix into the panel (`--tint-base`), because mixed into the bench they look dirty.
- **No wash:** `--wash` (the accent wash behind project sections) is 0% in light.
- **Lowest ratios:** white on ember 4.8:1, `--accent-ink` on the 14% ochre tint 4.9:1, `--ink-3` on the bench 5.3:1; raw ochre as a graphic 3.3:1. Re-measure when changing an accent or a background.
- Scenes keep their product colours in both themes.

## Typography

**Display Font:** Space Grotesk (with system-ui)
**Body Font:** Inter (with system-ui)
**Label/Mono Font:** JetBrains Mono (with ui-monospace)
**Serif accent:** Fraunces italic 400

**Character:** a slightly mechanical grotesk for names and product titles, a neutral sans for reading, and a single italic serif line that carries the human tone.

### Hierarchy
Every size is a `--text-*` custom property in `global.css`; components never set a raw size.

- **Display** (`--text-display`): the name only.
- **Headline** (`--text-headline`): product names.
- **Section** (`--text-section`): Méthode, Fonctionnement, Savoir-être headings.
- **Tagline** (`--text-tagline`): the one-line promise under a product name.
- **Lead** (`--text-lead`): the intro paragraph of the hero and of each section.
- **Title** (`--text-title`, Space Grotesk 600): project cards, guardrail cards, soft-skill cards.
- **Subtitle** (`--text-subtitle`, Space Grotesk 600): principles, flow nodes, "Ce que l'IA a changé", the brand.
- **Body** (`--text-body`, 1.6): descriptions, max ~64–72ch.
- **Small** (`--text-small`): secondary paragraphs inside cards, flow nodes, problem/solution, AI bullet list; the hero role line and terminal.
- **Meta** (`--text-meta`): nav, dates, contact list, card subtitles, replay, footer.
- **Label** (`--text-label`, mono 500): stack chips, flow badges, legend, numbers, problem/solution labels. 12px floor.

### Named Rules
**The Token-Only Rule.** A new size means a new role; if a role already fits, reuse it. Two roles never sit less than one step apart.

**The One Serif Rule.** Fraunces appears once, for the motto, in italic 400 only.

**The Self-Hosted Rule.** All four faces are self-hosted Latin woff2 files in `src/assets/fonts` (variable weights in one file per family), declared in `global.css`. Inter and Space Grotesk are preloaded; Inter falls back to a metric-adjusted Arial so the swap does not shift layout. Adding a weight outside the declared ranges means re-fetching the file.

**The Real-Mono Rule.** Monospace is for technical material (stacks, timings, commands, file names), never as general decoration.

## Layout

Single column of full-width sections inside a 1180px container with 16px gutters. Sections are separated by a hairline top border and generous vertical padding (clamp(72px, 12vw, 140px)). Project sections use a two-column top row (scene and text, alternating sides with `reverse`), collapsing to one column at 900px. Grids (offers, principles, cards, method row, rule lists, timeline rows, soft skills) collapse to one column at 900px; the role diagram stacks at 1100px; the hero portrait moves above the name at 640px. Headings use `text-wrap: balance`, paragraphs `text-wrap: pretty`; nothing uses `white-space: nowrap` on prose.

## Elevation & Depth

Mostly flat, with tonal layering (night, night raised, panel). Shadows are neutral and offset, never coloured.

### Shadow Vocabulary
- **Stage lift** (`box-shadow: 0 24px 48px -24px rgb(0 0 0 / 0.8)`): scene frames only.
- **Button lift** (`box-shadow: 0 10px 24px -10px rgb(0 0 0 / 0.7)`): primary button on hover.
- In light, the same offsets with ink at 35% and 45% (`--shadow-stage`, `--shadow-button`).

### Named Rules
**The No-Glow Rule.** No zero-offset or coloured halos. Accent colour reaches a surface through a border or a 8–14% tint, never through a shadow.

## Shapes

Soft rectangles: 2px for micro shapes (burger bars, bullet diamonds), 4px for legend swatches and the focus ring, 12px for controls, mobile nav links and the terminal, 16px for cards and panels, 22px for scene frames, full pills for chips, nav links and the replay button. Borders are 1px hairlines; external systems in the flow use a dashed border.

## Components

### Buttons
- **Primary (download):** ember fill, ember-ink text, 12px radius, 11px 18px padding, 600 weight; lifts 2px on hover, settles on press. File size note hidden below 400px.
- **Outline (top-bar CV):** ember border and text in a pill; fills ember on hover.
- **Replay:** hairline pill, ash text, turns to the section accent on hover.

### Chips
- **Style:** hairline pill, ash mono text at 0.75–0.78rem. Used for stacks and tools; never interactive.

### Cards / Containers
- **Corner Style:** 16px.
- **Background:** night raised or panel.
- **Border:** hairline; project cards in the hero tint the border toward their accent (35%) and switch to the full accent on hover.
- **Internal Padding:** 18–22px.
- **Offer cards (hero):** the two missions on offer, one accent each (ember for the product, blue for the team), border tinted 35% toward the accent, each ending on text links to the matching section.

### Text links
- **`.more`:** accent-ink text at 600 weight with a 14px arrow that slides 3px on hover; underlined on hover. Used to send the reader from an offer to its section.

### Role diagram
Four role nodes in a row (16px radius, night raised), joined by mono link labels with a small arrow. The two roles Guillaume holds take the full accent border, a 9% tint and a mono pill « mon rôle ». A bracket under each half names who decides (ember: the business defines the what; blue: engineering defines the how). Below, a panel with a slate border states what AI does at every step. Stacks vertically at 1100px, arrows rotated.

### Rule lists and timeline
- **Rule lists (`dl.rules`):** hairline-topped items, display 600 term, ash description capped at 62ch; two columns for the team rules, three for the AI practices. No cards, no numbering: the order carries no meaning.
- **Timeline (`ol.timeline`):** hairline rows on three columns: period in mono, company and role, then what was done (68ch).

### Navigation
Sticky top bar with 12px backdrop blur over 78% night. Links are slate pills turning bone on hover; the current section is a bone pill with night text. Below 860px (seven links and the theme toggle no longer fit), a burger opens a full-width list (aria-expanded, Escape and outside click close it).

### Theme toggle
A 38px hairline circle (44px target, 44px circle on coarse pointers) in both top bars. The icon and the French label name the theme it leads to. The light sheet is an inline `<style media="(prefers-color-scheme: light)">`: the system preference applies without JavaScript, and a stored choice (`localStorage.theme`) only rewrites that `media` attribute before first paint. Hidden without JavaScript.

### Method deck (`/methode/`)
The guardrail method lives on its own page as slides: a horizontal scroll-snap row, one full-height `section` per slide, each with its own hash. Guardrail slides pair text with one diagram in a panel frame (22px radius) and set `--accent` once. The bottom bar holds one segment per slide, the count and two 44px buttons; arrows, Page Up/Down, Space, Home and End also work. Columns stack at 900px and a slide taller than the screen scrolls vertically. Without JavaScript the segments still link to each slide; in print, one slide per page.

### Product Scene (signature)
A 600×400 SVG reproduction of the real product screen inside a 22px stage frame, `role="img"` with a full French description. Plays when 35% visible, loops on `data-loop`, pauses off-screen, jumps to its final frame under reduced motion.

On phones (≤560px) the stage becomes square and a camera follows the action: each scene lists its framings in `data-cam` as `[start s, x, y, side]` in the 600×400 viewBox, and the layout script glides between them (0.8s ease-in-out) on the scene's own animation clock. Keep framings at 270–380 units wide so 7-unit text lands at 6–8.5px; under reduced motion the last framing is shown. Without JavaScript the full scene stays.

Touch: on coarse pointers, contact rows, the brand link, the burger, the top-bar CV icon, the replay button, the "Ce que l'IA a changé" toggle and the `.more` text links reach 42–44px.

## Do's and Don'ts

### Do:
- **Do** pass product colour through `--accent` and derive tints with `color-mix()`.
- **Do** keep `.reveal` gated on the `js` class so content shows without JavaScript and in print.
- **Do** keep label text at 11.5px or more and slate as the lowest text tier.
- **Do** use ease-out curves (`cubic-bezier(.25,1,.5,1)`) for entrances.

### Don't:
- **Don't** put a small uppercase label above a heading; fold that information into the line under the heading.
- **Don't** use coloured glows, decorative grid backgrounds or fake blinking cursors.
- **Don't** number items unless the order carries meaning (the Butterfly flow steps and the five guardrails do; project cards do not).
- **Don't** use bounce or overshoot easing.
