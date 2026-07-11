# Tailwind CSS v4.1.0

Consolidated changelog for everything shipped between v4.0.0 and v4.1.0, including the intermediate v4.0.1 – v4.0.17 patch releases. Net of anything introduced and then reverted within the range (e.g. an "Only expose used CSS variables" change was shipped, reverted, and re-enabled — it is listed once, as shipped; a `color-mix()`-based Safari placeholder-crash fix was shipped and then reverted in favor of a different `@supports`-based fix — only the final behavior is listed; a `scripting`/`scripting-none`/`scripting-initial` variant set was added and later reworked into a single `noscript` variant — only the final `noscript` variant is listed).

## New utilities

- `text-shadow-*` utilities, including first-class support for a `--text-shadow` theme namespace and "intensity" modifiers (e.g. `text-shadow-lg/25`) that adjust shadow alpha via relative color syntax. Also added intensity-modifier support for `shadow-*`/box shadows.
- New `mask-image-*` utilities.
- `drop-shadow-{color}` and `drop-shadow-*/{alpha}` utilities to control drop-shadow color and intensity.
- `bg-{position,size}-*` utilities, plus `bg-{top,bottom}-{left,right}` positional keywords.
- `object-{top,bottom}-{left,right}` positional keywords for `object-position` (deprecating `object-left-top` → `object-top-left` and similar aliases).
- `wrap-anywhere` utility (`overflow-wrap: anywhere`).
- `items-baseline-last` and `self-baseline-last` utilities for `first`/`last` baseline alignment.
- Safe alignment utilities (`*-center-safe`, `*-end-safe`, etc.) for `justify`/`align` `content`/`items`/`self`.
- Support for bare `col-*` and `row-*` grid utilities.
- `--default-outline-width` is now read for the `outline` utilities, matching `--default-ring-width`/`--default-border-width`.

## New variants

- `:user-valid` and `:user-invalid` pseudo-class variants.
- `inverted-colors` media-query variant.
- `details-content` variant, matching the new `::details-content` pseudo-element, plus a `::-webkit-details-marker` addition to the `marker` variant.
- `pointer-*`/`any-pointer-*` variants (`pointer-none`, `pointer-coarse`, `pointer-fine`, `any-pointer-none`, `any-pointer-coarse`, `any-pointer-fine`).
- `noscript` variant, replacing the earlier `scripting`/`scripting-none`/`scripting-initial` variants (`not-noscript` covers the old `scripting` case).
- `:open` is now included in the existing `open` variant.

## New CSS features / at-rules

- `@source not "…"` to exclude specific files/paths from source detection.
- `@source inline(…)` (experimental) to force-generate utilities from a literal, brace-expandable string, independent of file scanning.
- `--value(…)`/`--modifier(…)` in custom `@utility` definitions now support literal string values, and multiple `--value(…)`/`--modifier(…)` calls no longer clobber subsequent declarations; IntelliSense now offers suggestions for patterns like `--spacing(--value(integer, number))`.
- `@variant` can now be used at the top level of a stylesheet.
- `!important` is now allowed on CSS custom-property (variable) declarations, and is no longer incorrectly stripped from them.
- `theme(…)` now accepts options (e.g. `theme(--color-red-500, inline)`-style flags) when used inside `@import`.
- `--theme(…)` now returns real CSS variables instead of inlined values (with a fix for when legacy JS plugins are involved).
- Only actually-used CSS variables are emitted in the compiled output, and used CSS variables referenced from plain `.css` files are now correctly detected.

## Compatibility

- Broad "improve compatibility with Safari 15" effort: theme colors now default to percentage-based `oklch()` values for wider support, `@property` is polyfilled via `@supports` for older Safari/Firefox, `color-mix()` and relative-color usages (shadows, gradients) get inlined-value fallbacks, and `@media` range syntax is polyfilled.
- Fixed a crash in Safari 16.4/16.5 caused by using `color-mix()` with `currentColor` in Preflight's `::placeholder` styling; the final fix scopes the `color-mix()`-based placeholder color behind an `@supports` feature query targeting unaffected browsers.
- `order-first`/`order-last` fixed on Firefox.

## Bug fixes

- Ensure CSS variable shorthand syntax only produces valid CSS variable references.
- Fix `text-sm/none` and similar font-size utilities combined with a `none` line-height modifier.
- Fix `resolve_globs` crash when running from the filesystem root.
- Correctly migrate `leading-*` classes and fix handling of absolute config file paths in the upgrade (`npx @tailwindcss/upgrade`) tool; upgrade tool now also reports errors when updating dependencies, handles `darkMode` block-syntax config, and no longer strips the Next.js image blur CSS property.
- `@custom-variant foo ()` now requires a non-empty selector list instead of silently producing broken output.
- Only generate positive `grid-cols-*`/`grid-rows-*` utilities (no more meaningless negative variants).
- Ensure Tailwind features are processed correctly when only `@reference` is used (no `@import "tailwindcss"`); `@reference` now emits variable fallbacks rather than duplicate CSS variable declarations.
- Prevent plugins from mutating theme CSS variables; fix plugins with nested rules that reference the utility name; fix nested-function selectors used by JS plugins being truncated.
- Do not emit empty CSS rules/at-rules, and do not emit `@keyframes` inside `@theme reference` (later fixed again to ensure `@keyframes` are always emitted correctly, including in prefixed setups); custom properties are now preserved inside `@keyframes`, and keyframe names followed by a comma are now extracted correctly.
- Discard invalid declarations when parsing CSS instead of erroring or emitting bad output; improve arbitrary-value validation so malformed candidates like `[--foo:1rem;--bar:2rem]` no longer parse.
- Fix `@import url(...)` being incorrectly stripped.
- Fix sorting of utilities with numeric values of different magnitudes and of utilities with undefined declarations; use the number of properties as a sorting tiebreaker.
- Fix duplicated `translate-z-px` value generation.
- Fix `z-*!` important-utility variants and `-bg-conic-*` gradient utilities.
- Fix inferring the data type of `border-[…]` when multiple values are present.
- Fix `outline-hidden` to behave like `outline-none` outside of `forced-colors` mode.
- Fix `@utility` declarations being swallowed when `@apply` is used inside nested rules.
- Removed invalid utilities that were never valid CSS and were unintentionally shipped: `min-w-none`/`min-h-none`, `max-w-auto`/`max-h-auto`, and the undocumented, unintentionally-shipped `force` variant.
- Fix a segfault when loading the native Oxide (Rust) scanner inside a Worker thread, plus multiple candidate-extraction/scanner bug fixes (byte-classification/boundary handling, extraction across `.`, extraction of classes followed by `(` in Pug/Slim, strings in Pug/Slim templates, Slim single-quote handling, arbitrary container queries, arbitrary variables with data types, classes followed by `>`/`<`, JS-template-literal `${` false positives, Vue `<template lang="…">` blocks, Razor/`.cshtml` files, Slim-in-Ruby files, Clojure/ClojureScript candidates, symlinked `@source` paths, links no longer misparsed as arbitrary properties, Ruby files causing the CLI to hang).
- Add JSON and Haml source pre-processors; add `.node`/`.wasm` to the known-binary file list so they're skipped by the scanner.
- `tailwind-merge`'s own source files are no longer scanned for candidates.
- Add a `:host` rule inside the `@theme` layer, and add an `@custom-variant`/`not-*` fix so it no longer strips existing `:is(…)`.
- Escaped theme variable names (`\_`) are now handled/unescaped correctly, and suggested theme keys/fractions in IntelliSense no longer mis-replace underscores.

## Tooling: Vite / PostCSS / CLI / Node integrations

- Vite: don't rebase URLs that look like aliases; transform `<style>` blocks inside `.html` files; don't crash on virtual module dependencies; skip parsing stylesheets flagged with `?commonjs-proxy`; removed the module-graph scanner in favor of a simpler approach; work around a crash when an `.svg` file path contains `#` or `?`; emit build dependencies correctly on partial rebuilds; rebuild the CSS file when templates start using a new CSS variable; watch CSS module files for changes.
- PostCSS: enable URL rewriting.
- CLI: add an input/output-file collision check (errors if input and output paths are identical).
- Browser (`@tailwindcss/browser`) package no longer pollutes the global namespace, and a stray `console.log` was removed from the Vite plugin.
- Module resolution now takes `NODE_PATH` into account.
- `.gitignore`-style ignore files outside an initialized git repository are no longer consulted when scanning for candidates.
- Standalone CLI: JS APIs (plugins/configs) are now available; Linux builds use Bun's baseline build (later extended to all x64 builds) for wider CPU compatibility; FreeBSD build target added.
- `tailwindcss/plugin` gains legacy type exports and an exported `PluginUtils` type; a `tailwindcss/lib/util/flattenColorPalette.js` compatibility export was added.

## Notes

- A large share of the 249 commits in this range are internal-only: dependency/devDependency version bumps (eslint, prettier, next.js, playwright, turbo, postcss, bun, lightningcss, etc.), release-preparation commits, CI/build tooling, and documentation/changelog housekeeping. These are omitted above as not user-facing.
