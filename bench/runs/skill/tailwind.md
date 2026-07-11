## [4.1.0] - 2025-04-01

This consolidates every user-facing change shipped across the v4.0.1–v4.0.17 patch
releases and v4.1.0, relative to v4.0.0. Changes that were reverted inside the range
(e.g. the `color-mix()`-on-`currentColor` change, and a same-day `@utility` revert/
re-revert pair) are omitted since they never reached a net-different released state.

### Removed
- **BREAKING**: Removed the `min-w-none` and `min-h-none` utilities (#15845)
- **BREAKING**: Removed the `force` variant (#16007)
- **BREAKING**: Removed the `max-w-auto` and `max-h-auto` utilities (#16917)

### Changed
- Preflight: removed a redundant `line-height` declaration on `body` that dated back to
  working around a `modern-normalize` rule that turned out not to exist (#15212)
- `--theme(…)` now returns a CSS `var(…)` reference instead of a resolved value, except
  where `var()` isn't valid CSS (e.g. inside `@media (width >= theme(--breakpoint-md))`)
  (#17036)
- `@reference` now emits variable fallbacks instead of duplicate CSS variable declarations
  (#16774)
- Only CSS variables actually used in the output are emitted, instead of the full theme
  (shipped, briefly reverted, then re-enabled within the range) (#16211, #16676)
- Replaced the `scripting`, `scripting-none`, and `scripting-initial` variants (added and
  released earlier in the v4.0.x line) with a single `noscript` variant matching the
  `<noscript>` element; the previous "scripting" case is now `not-noscript` (#11929,
  #17431)
- Plugins can no longer modify CSS variables from within a plugin callback (#16103)
- The compiler no longer emits empty rules or at-rules (#16121)
- The CSS parser now discards invalid declarations instead of keeping them (#16093)
- `tailwindcss` and `@tailwindcss/*` packages now pin exact versions of each other instead
  of a caret range, preventing version-mismatched installs (#16623)
- Standalone CLI (Windows): Visual Studio redistributables are now statically linked,
  removing an external runtime dependency (#16602)
- Standalone CLI (Linux, then all x64 platforms including macOS): builds now use bun's
  baseline target for wider compatibility with older server/CPU hardware (#16244, #17267)
- Vite plugin: replaced the module-graph-based candidate scanner with a file-system-based
  one, fixing classes being missed across builds that span multiple Vite instances (#16631)
- Improved compatibility with Safari 15: theme colors default to percentage-based `oklch()`
  values, `@property` is polyfilled behind a `@supports` check for older Safari/Firefox,
  and `color-mix()` uses inlined fallback values so older browsers still get a usable color
  (#17435)
- Upgraded the bundled `lightningcss` (the CSS transform/minification engine), including
  in the Standalone CLI build (#17043, #17169)
- Reworked the Oxide candidate extractor for easier maintenance and improved performance
  (#16306)
- Improved incremental rebuild performance (#16283)

### Added
- New utilities: `wrap-anywhere` (#12128), bare `col-*`/`row-*` values (#15183),
  `items-baseline-last` and `self-baseline-last` (#13888, #17476), safe alignment utilities
  (#14607), `bg-{top,bottom}-{left,right}` and `bg-{position,size}-*` (#17378, #17432),
  `object-{top,bottom}-{left,right}` (#17437), `text-shadow-*` utilities with intensity
  modifiers for box and text shadows (#17389, #17398), new `mask-image` utilities (#17134),
  and color support for `drop-shadow-*` (#17434)
- New variants: `:user-valid`/`:user-invalid` (#12370), `details-content` (#15319),
  `inverted-colors` (#11693), `pointer-*` (#16946); `:open` is now included in the `open`
  variant (#15349); added a `:host` rule to the `@theme` layer (#15975)
- `@source not "…"` to exclude files from source detection (#17255)
- `@source inline(…)` to generate candidates without scanning source files (#17147)
- Literal string values in `--value('…')` and `--modifier('…')` (#17304), plus suggestions
  when `--spacing(--value(integer, number))` is used (#17308)
- `@variant` can now be used at the top level of a stylesheet (#16129)
- `!important` is now allowed on CSS variable declarations (#16873)
- `theme(…)` options can now be used with `@import` (#16514)
- New template pre-processors: Razor/`.cshtml` (#17027), Haml (#17051), and JSON (#17125),
  plus improved candidate extraction in Clojure/ClojureScript, Slim embedded in Ruby, and
  Vue `<template lang="…">` blocks (#17087, #17336, #17252)
- CLI: added an input/output file check that errors when the two paths are identical,
  preventing accidental overwrites of source files (#17311)
- PostCSS plugin: enabled URL rewriting (#16965)
- Standalone CLI: bundled the JS APIs (`tailwindcss`, `tailwindcss/plugin`,
  `tailwindcss/colors`, etc.) so plugins and configs that import them now work (#15934)
- Vite plugin: transform `<style>` blocks inside `.html` files (#16069); watch CSS module
  files for changes (#17467); emit build dependencies on partial rebuilds (#17347)
- Compatibility exports for projects migrating from v3: `tailwindcss/lib/util/
  flattenColorPalette.js` (#16411), legacy type exports on `tailwindcss/plugin` (#16505),
  and a `PluginUtils` export from `tailwindcss/plugin` (#17299)
- CSS variables used inside plain `.css` files (not just templates) are now detected and
  kept (#17433)
- Added a FreeBSD build target for the Standalone CLI (#16277)
- IntelliSense: added suggestions for fractions (#16353)

### Fixed
- Ensured CSS variable shorthand resolves to valid CSS variables (#15738)
- Fixed font-size utilities combined with a `none` line-height modifier, e.g. `text-sm/none`
  (#15921)
- Fixed handling of absolute config file paths in the upgrade tool (#15927)
- Fixed IntelliSense class suggestions (#15857); stopped replacing `_` in suggested theme
  keys (#16433)
- Ensured the browser build doesn't pollute the global namespace (#15978)
- Ignore files outside an initialized repo are no longer consulted during source scanning
  (#15941)
- Fixed several Oxide content-scanner bugs (#15974), including not scanning
  `tailwind-merge`'s own source for candidates (#16005), not extracting links as arbitrary
  properties (#17129), not extracting candidates containing a JS `${` interpolation pattern
  (#17142), and correctly extracting classes containing a number followed by `-`/`_`
  (#16980), containing `.` characters (#17113), between `>` and `<` (#17094), using `{`/`}`
  as boundary characters (#17001), with arbitrary variables that have data types (#16986),
  and arbitrary container queries (#16984)
- Fixed a crash in `resolve_globs` when run at the filesystem root (#15988)
- Fixed migration of `leading-*` classes in the upgrade tool (#16004)
- Fixed `@custom-variant foo ()` producing an empty selector list (#16009)
- Fixed processing of Tailwind CSS features when using `@reference` (#16057)
- Fixed several Vite plugin issues: incompatibility with SolidStart (#16052), rebasing URLs
  that were actually aliases (#16078), parsing stylesheets carrying the `?commonjs-proxy`
  flag (#16238), crashes with `.svg` files containing `#` or `?` (#16957), and crashes with
  virtual module dependencies (#16780)
- Fixed unescaping of `\_` in the first argument to `var(…)` (#16206)
- Stopped emitting `@keyframes` inside `@theme reference` (#16120), and fixed `@keyframes`
  not always being emitted correctly (#16237) or being lost in a prefixed setup (#16850);
  preserved custom properties inside keyframes (#16376); fixed extracting a keyframe name
  followed by a comma (#17352)
- Fixed handling of escaped theme variables (#16064)
- Fixed `@import url()` being stripped (#16144)
- Fixed the upgrade CLI mishandling `containers` config (#16169)
- Fixed a crash when a JS theme value is set to `null` (#16210)
- Fixed `order-first`/`order-last` not working in Firefox (#16266)
- `NODE_PATH` is now taken into account when resolving modules (#16274)
- Fixed `replaceNode` not properly skipping over nodes (#16300)
- Removed a stray `console.log` from the `@tailwindcss/vite` package (#16307)
- Fixed sorting of numeric utilities with different magnitudes (#16414), of classes with
  undefined declarations (#16995), and improved sort correctness by counting all used
  properties instead of only known ones (#16715)
- Fixed the upgrade tool modifying the Next.js `Image` `blur` property unexpectedly
  (#16405)
- `--default-outline-width` is now read from correctly (#16469); `--tw-drop-shadow` is now
  emitted correctly (#16471)
- Upgrade tool now reports errors instead of failing silently when updating dependencies
  (#16504), handles `darkMode` values using block syntax (#16507), and resolves packages
  using the `latest` tag (#16620)
- Fixed plugins with nested rules referring to the utility name incorrectly (#16539)
- Scan Next.js dynamic route segments even when manual `@source` rules are configured
  (#16457)
- Fixed `!important` being incorrectly removed from CSS variable declarations (#16668)
- Fixed `z-*!` important-modifier utilities (#16795)
- Correctly handle a byte-order mark (BOM) at the start of a file (#16800)
- Ensured nested functions in selectors used by JavaScript plugins aren't truncated (#16802)
- Fixed `outline-hidden` not behaving like `outline-none` outside forced-colors mode
  (#16943)
- Fixed `@apply` inside nested rules swallowing subsequent `@utility` declarations (#16940)
- Fixed inferring the data type of `border-[…]` when given multiple values (#17248)
- Fixed `-bg-conic-*` utilities (#17174)
- Fixed a segmentation fault when loading `@tailwindcss/oxide` inside a Worker thread
  (#17276)
- Fixed multiple `--value(…)`/`--modifier(…)` calls deleting subsequent declarations
  (#17273)
- Fixed the CSS file not rebuilding when a new CSS variable was introduced from a template
  (#17301)
- Worked around a Preflight crash related to `color-mix()` handling (#17306)
- Fixed Ruby files that could cause the CLI to hang indefinitely (#17383)
- Fixed resolving symlinked paths in `@source` directives (#17391)
- Fixed `@("@")md:…`-style syntax extraction in Razor files (#17427)
- Improved arbitrary-value validation when parsing candidates, affecting the CDN and Play
  builds too (#17361)
- Fixed `--theme(…)` when legacy JS plugins are used (#17458)
- Class-shorthand extraction fixes for template languages: Slim attributes (#16985),
  strings in Pug and Slim (#17000), a starting single quote in Slim (#17085), classes
  followed by `(` in Slim (#17278) and in Pug (#17320), and classes extracted from JS
  embedded in a PHP string (#17031)
- Added `.node` and `.wasm` to the known-binary file list so they're skipped during
  scanning (#17123)
