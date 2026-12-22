---
name: touying-author
description: Author, refactor, and troubleshoot Typst slide decks built with Touying
---

# Touying Author

Guide Typst presentation authoring with Touying, emphasizing clean structure, repeatable configuration, and slide-safe patterns.

This skill targets Touying 0.8.1, which requires Typst 0.15 or newer. `docs/changelog.md` has the migration guides for older decks.

## Quick start
- Import Touying and a theme, then apply the theme with `#show: <theme>.with(...)`.
- Keep configuration centralized; include slide content from separate files.
- Use headings to create slides; use `#slide` for custom layouts or animations.
- Start from `examples/simple.typ` for a minimal deck, or `examples/default.typ` for the bare theme.

Snippet from `examples/simple.typ`:

```typst
#import "@preview/touying:0.8.1": *
#import themes.simple: *

#show: simple-theme.with(
  aspect-ratio: "16-9",
  footer: [Simple slides],
)
```

## Best practices and code structure

- Use a single entry file (e.g., `main.typ`) that applies `#show` and all `config-*` calls.
- For multi-file decks, follow the `globals.typ` + `main.typ` + `content.typ` pattern; use `#include` for content and `#import` for globals to avoid circular refs.
- Docs use both `config.typ` (see `docs/start.md`) and `globals.typ` (see `docs/tutorials/multi-file.md`) for the shared config file; pick one name and use it consistently in your project.
- For large decks, move `content.typ` into `sections/` and include `sections/content.typ` (and optional `sections/another-section.typ`) from `main.typ`.
- Prefer `config-page`, `config-common`, `config-info`, `config-colors`, `config-methods`, and `config-store` over direct `set page` or ad-hoc global `show`.
- Use headings for most slides; use `config-common(slide-level: n)` to choose which heading levels create slides.
- Use `#slide` only for custom layout or animation; always wrap slide functions with `touying-slide-wrapper`.
- For callback-style animation (`#slide(repeat: n, self => [...])`), set `repeat` explicitly and use `utils.methods(self)` to access `uncover`, `only`, and `alternatives`.
- Overflowing slide content continues on extra pages by default. Use `config-common(breakable: false)` to keep one page per slide and get a warning on overflow.

### Single-file structure

```
.
├── globals.typ
├── main.typ
└── content.typ
```

### Multi-file structure

```
.
├── globals.typ
├── main.typ
└── sections/
    ├── content.typ
    └── another-section.typ
```

## Core API map (exports)

- Slides: `touying-slides`, `slide`, `touying-slide`, `touying-slide-wrapper`, `empty-slide`
- Dynamics: `pause`, `meanwhile`, `jump`, `uncover`, `only`, `effect`, `alternatives`, `alternatives-match`, `alternatives-fn`, `alternatives-cases`, `item-by-item`, `animate`, `animate-hidden`, `animate-removed`
- Waypoints: `waypoint`, `from-wp`, `until-wp`, `get-first`, `get-last`, `prev-wp`, `next-wp`, `not-wp`
- Output modes: `handout-only`, `presentation-only`, `slides-only`, `article-only`, `article-text`
- Config: `config-common`, `config-page`, `config-info`, `config-colors`, `config-methods`, `config-store`, `config-article`, `default-config`, `touying-set-config`, `touying-get-config`, `appendix`
- Utilities: `utils.*` (fit-to-height, fit-to-width, cover helpers, progress, heading helpers), `short-heading`
- Components: `cols` (alias `components.side-by-side`), `lazy-v`, `lazy-layout`, `components.adaptive-columns`, `components.progressive-outline`, `components.custom-progressive-outline`
- Integrations: `touying-reduce` (alias `touying-diagram`), `touying-reducer`, `touying-raw`, `touying-mitex`, `speaker-note`, `pdfpc.*`
- Recall and wrappers: `touying-recall`, `touying-render`, `touying-fn-wrapper`, `touying-fn-wrapper-raw`

## Slide structure and headings

- Use heading labels to control numbering/outline/bookmarks: use `<touying:hidden>` (see `docs/tutorials/code-styles.md`), and see `docs/tutorials/sections.md` for `<touying:unnumbered>`, `<touying:unoutlined>`, `<touying:unbookmarked>`, `<touying:skip>`, and the output-mode labels (`<touying:handout>`, `<touying:never>`, ...).
- In themes with section slides, text under a level-1 heading goes to the slide after the section slide, unless `config-common(receive-body-for-new-section-slide-fn: true)`.
- Use `#short-heading[..]` after a long heading; labels are no longer converted into short headings by default.
- Use `components.adaptive-columns(outline(...))` for a table of contents slide; use `components.progressive-outline` for progress-aware outlines.
- Use `== <touying:hidden>` to insert a blank title slide and clear the previous heading context.
- Use `#pagebreak()` or `---` to split slides without changing headings. Keep blank lines around `---`; an em dash between inline text stays in the sentence.
- Use `#empty-slide[...]` for slides without header/footer.
- Use `config-common(handout: true)` (or `typst compile --input export-mode=handout`) to keep only the last subslide per slide in handout output; `handout-subslides` picks others.
- Use `#show: appendix` to freeze the total slide count after the main deck.

Snippet from `examples/default.typ`:

```typst
= Outline <touying:hidden>

#components.adaptive-columns(outline(title: none, indent: 1em))
```

## Animations and dynamic content

- Use `#pause` and `#meanwhile` for simple reveals; avoid using them inside `context` where marks are not supported.
- Use `#uncover` to reserve layout space; use `#only` to remove layout space when hidden.
- Prefer waypoints (`#waypoint(<name>)`, then `#uncover(<name>)[..]`) over hand-counted subslide numbers.
- When marks fail with `Unsupported mark` (inside `context`, measured containers, or other animation functions), use callback-style slides with `repeat` and `utils.methods(self)`.
- For math animations, use `pause`/`meanwhile`, `#uncover`, etc. directly inside `$ ... $`; `touying-equation` is deprecated.
- A `#pause` after `#uncover`/`#only`/`#alternatives` does not skip the subslides they reserve.
- Animate CeTZ and Fletcher with `touying-reduce.with(cetz)` / `touying-reduce.with(fletcher)`; use `touying-reduce.with(theorem)` to allow `#pause` inside theorem bodies.
- Package counters (e.g. `theorem-counter`) need `config-common(frozen-counters: (..))`, or numbers drift across subslides (see `docs/tutorials/dynamic/freezing.md`).
- See `examples/example.typ` for simple/complex/callback animations and equation animations, and `examples/waypoints.typ` for waypoints.

Snippet from `examples/simple.typ`:

```typst
== Dynamic slide

Did you know that...

#pause

...you can see the current section at the top of the slide?
```

Snippet from `examples/example.typ`:

```typst
#slide(
  repeat: 3,
  self => [
    #let (uncover, only, alternatives) = utils.methods(self)

    At subslide #self.subslide, we can

    use #uncover("2-")[`#uncover` function] for reserving space,

    use #only("2-")[`#only` function] for not reserving space,

    #alternatives[call `#only` multiple times \u{2717}][use `#alternatives` function #sym.checkmark] for choosing one of the alternatives.
  ],
)
```

## Layout and theming
- Preserve visual consistency: new layouts, figures, tables, and drawings must reuse the document's existing fonts, colors, and typographic hierarchy (unless instructed otherwise). Internal consistency should be maintained (same function → same size and color). Use the smallest set of hues that communicates the hierarchy, preferring theme colors and their tints over one-off colors.
- Separate template from content: styles, colors, components, and slide functions belong in the theme or `globals.typ`; content files hold content and structural layout, so switching themes changes only the template. A visual pattern used on more than one slide must be a template component; one-off layout decisions are fine in content files.
- In content files, reference template colors and components instead of raw `rgb(...)` values, ad-hoc styled `block(fill: ..)`/`rect(fill: ..)`, or font family changes.
- Follow the theme's type hierarchy, and keep text contrast at least 4.5:1 (3:1 above 18pt). Check that a font is installed (`typst fonts`) before using it.
- Keep bullets and stacked cards short enough to scan at delivery size. When a slide is too dense, trim content, then split it; reduce margins or base font size only as a last resort, and never wrap a slide's content in `#text(size: ..)` to make it fit.
- Use `composer` in `#slide` for columns; pass `(1fr, 2fr)` or a custom `grid` function. Use `#cols` for columns inside a slide and `grid` for multi-row layouts, not custom two-column wrappers.
- Prefer `1fr` and percentage widths over hardcoded `pt` values.
- Let complete components follow each other in normal flow; do not add fixed `v()` or `stack()` merely to separate them (`v(1fr)` for stretching is fine). Inside one visual group (header, KPI, card), control spacing with `stack(spacing: .8em)` rather than chains of `v()`.
- With `cols(lazy-layout: true)`, give each column exactly one component ending in `lazy-v(1fr)`; use ordinary `cols` when a column holds several.
- Avoid `height: 100%` in components: without a fixed-height parent it expands to the page height and pushes siblings off the slide. Use `lazy-v(1fr)` to fill a column, or `place()` for decoration.
- Wrap tables in `#figure()` so they are not split across slides.
- Use `config-page` for margin, header, footer, and background; do not use `set page` directly. Set full-bleed backgrounds with `config-page(background: ..)` and reserve `place()` for overlays (labels, badges, watermarks).
- Use `config-methods(cover: utils.alpha-changing-cover)` (or `utils.color-changing-cover`) to dim hidden content instead of hiding it; `semi-transparent-cover` is deprecated.
- Use `config-store` to stash theme-specific values for headers/footers or navigation elements.
- Use `config-common(new-section-slide-fn: none)` to disable automatic section slides, or provide a custom function to replace them.
- Apply global styles either around `#show: <theme>.with(...)` or via `config-methods(init: ...)` in a theme. Put third-party setup `#show` rules (e.g. theorion, codly) before the theme rule.
- Use `config-info(...)` for title/author/date and `config-common(datetime-format: ...)` to control date formatting.
- In custom themes, style slides with `touying-slide(setting: ..)` rather than wrapping the body, set the paper with `utils.page-args-from-aspect-ratio`, and style the notes panel with `config-common(notes-fn: ..)`.
- For helper components that need `self`, use `touying-fn-wrapper-raw` and pass the body positionally so animations inside it work.
- In component APIs, take titles, labels, and bodies as content blocks rather than strings or arrays; keep strings for paths, URLs, and option names.
- Verify the physical page count and every rendered page (`typst compile --ppi 144 main.typ "slide-{0p}.png"`); compile success and overflow settings do not replace visual review.

Snippet from `examples/default.typ`:

```typst
#import "@preview/touying:0.8.1": *
#import themes.default: *

#import "@preview/numbly:0.1.0": numbly

#show: default-theme.with(
  aspect-ratio: "16-9",
  config-common(
    slide-level: 3,
    zero-margin-header: false,
  ),
  config-colors(primary: blue),
  config-methods(alert: utils.alert-with-primary-color),
  config-page(
    header: text(gray, utils.display-current-short-heading(level: 2)),
  ),
)
```

## Speaker notes and presenter tools

- Add notes with `#speaker-note[...]`; a note attaches to the slide above it, section slides included.
- Show notes on second screen with `config-common(show-notes-on-second-screen: right)` (also `left`, `top`, `bottom`), or build a presenter PDF with `show-only-notes: true`.
- Export pdfpc metadata with `enable-pdfpc: true` and `typst eval 'query(<pdfpc-file>).first().value' --in main.typ > main.pdfpc`.

## Use bundled docs and examples

- Read only the specific docs needed for the task; avoid loading the full docs tree.
- Read `docs/start.md` and `docs/intro.md` for basics and import patterns.
- Search `docs/faq.md` for "how do I" questions.
- Read `docs/tutorials/multi-file.md` for multi-file layout and include patterns.
- Read `docs/tutorials/layout.md` and `docs/tutorials/sections.md` for slide-level and heading behavior.
- Read `docs/tutorials/code-styles.md` for simple vs block style and pagination tricks.
- Read `docs/tutorials/settings.md` for global styles and `config-*` usage.
- Read `docs/tutorials/dynamic/*.md` for `pause`, `meanwhile`, waypoints, cover behavior, counter freezing, and equation animation.
- Read `docs/tutorials/speaker-notes.md` and `docs/tutorials/output-modes.md` for notes, handouts, and article mode.
- Read `docs/themes/*.md` for theme-specific APIs and defaults, and `docs/tutorials/build-your-own-theme.md` for custom themes.
- Read `docs/external/*.md` for pdfpc and Pympress usage.
- Read `docs/integration/*.md` for package integrations (start with `reducer-bindings.md`).
- In `example` code blocks, `>>>` lines are compiled but hidden on the website, and `<<<` lines are shown but not compiled.
- Use `examples/*.typ` as working templates for each theme.

## File tree (docs and examples)

```
docs/
├── changelog.md
├── external
│   ├── gistd.md
│   ├── pdfpc.md
│   ├── pympress.md
│   ├── touying-exporter.md
│   ├── tylina.md
│   └── typst-preview.md
├── faq.md
├── integration
│   ├── algol-code.md
│   ├── algorithmic.md
│   ├── article-mode.md
│   ├── cetz-plot.md
│   ├── cetz.md
│   ├── codly.md
│   ├── ctheorems.md
│   ├── fletcher.md
│   ├── gentle-clues.md
│   ├── great-theorems.md
│   ├── lilaq.md
│   ├── lovelace.md
│   ├── mitex.md
│   ├── note-me.md
│   ├── pinit.md
│   ├── reducer-bindings.md
│   ├── showybox.md
│   ├── tblr.md
│   ├── theorion.md
│   ├── timeliney.md
│   └── zebraw.md
├── intro.md
├── start.md
├── themes
│   ├── aqua.md
│   ├── custom.md
│   ├── dewdrop.md
│   ├── metropolis.md
│   ├── simple.md
│   ├── stargazer.md
│   └── university.md
└── tutorials
    ├── build-your-own-theme.md
    ├── code-styles.md
    ├── dynamic
    │   ├── complex.md
    │   ├── cover.md
    │   ├── equation.md
    │   ├── freezing.md
    │   ├── handout.md
    │   ├── other.md
    │   ├── simple.md
    │   └── waypoints.md
    ├── layout.md
    ├── multi-file.md
    ├── output-modes.md
    ├── progress
    │   ├── counters.md
    │   ├── navigation.md
    │   └── sections.md
    ├── sections.md
    ├── settings.md
    ├── speaker-notes.md
    └── utilities
        └── fit-to.md

examples/
├── advanced.typ
├── aqua-zh.typ
├── aqua.typ
├── default.typ
├── dewdrop.typ
├── example.typ
├── metropolis.typ
├── simple.typ
├── stargazer.typ
├── university.typ
└── waypoints.typ
```
