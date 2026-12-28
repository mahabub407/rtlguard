# Changelog

## v1.15.0 — 2026-12-29

- Scan static Tailwind classes in Pug templates (`.pug`) for physical
  utilities that should use logical properties (#33).

- Locale flattening now keeps `__proto__` / `constructor` locale keys as
  data (null-prototype result) instead of silently dropping them.
- Dual ESM/CJS types in the `exports` map and `sideEffects: false`, so
  CommonJS TypeScript consumers get CJS-flavored declarations and bundlers
  can tree-shake safely.

## v1.14.1 — 2026-12-28

- Docs/metadata: expanded npm keywords and description, and added
  Related packages cross-links for discoverability. No runtime changes.


## v1.14.0 — 2026-12-27

- Scan Mustache static `class` attributes in `.mustache` templates for physical Tailwind utilities (report-only). Thanks @SaltGardenia for this contribution in PR #32!

## v1.13.0 — 2026-12-27

- Scan ASP.NET Razor static `class` attributes in `.cshtml` templates for physical Tailwind utilities (report-only); Razor comments/expressions are masked and dynamic class attributes are skipped. Thanks @9jaDevo for this contribution in PR #31, closing #30!

## v1.12.0 — 2026-12-26

- Scan EJS static `class` attributes in `.ejs` templates for physical Tailwind utilities (report-only). Thanks @mahabub407 for this contribution in PR #25, closing #24!

## v1.11.0 — 2026-12-26

- Scan Liquid static `class` attributes in `.liquid` templates for physical Tailwind utilities (report-only). Thanks @mahabub407 for this contribution in PR #23, closing #22!

## v1.10.0 — 2026-12-26

- Scan Jinja2 static `class` attributes in `.jinja`/`.j2` templates for physical Tailwind utilities (report-only). Thanks @surya57596 for this contribution in PR #21, closing #20!

## v1.9.0 — 2026-12-26

- Scan Nunjucks static `class` attributes in `.njk` templates for physical Tailwind utilities (report-only). Thanks @StillnWater for this contribution in PR #19, closing #18!

## v1.8.0 — 2026-12-26

- Scan Twig static `class` attributes in `.twig` templates for physical Tailwind utilities (report-only). Thanks @aliraza254 for this contribution in PR #17!

## v1.7.0 — 2026-12-26

- Scan Handlebars static `class` attributes in `.hbs` templates for physical Tailwind utilities (report-only). Thanks @IrisBud for this contribution in PR #15!

## v1.6.0 — 2026-12-26

- Scan Rails ERB static `class` attributes in `.erb`/`.html.erb` templates for physical Tailwind utilities, with suggestions parity with HTML (report-only; no global `--fix`). Thanks @StillnWater for this contribution in PR #13!

## v1.5.0 — 2026-12-25

- Scan MDX static `className`/`class` attributes in `.mdx` files for physical Tailwind utilities, with suggestions parity with HTML/JSX (report-only; no global `--fix`). Fenced code blocks, inline code, and dynamic `className={...}` expressions are skipped. Thanks @aaqilmohamedkt for this contribution in PR #11!

## v1.4.0 — 2026-12-25

- Scan Astro static `class`/`class:list` attributes in `.astro` files for physical Tailwind utilities, with suggestions parity with HTML (report-only; no global `--fix`). Thanks @StillnWater for this contribution in PR #8 — their fourth merged contribution to rtlguard!
- Thanks also to @MikeiasYuri for the parallel implementation and review effort on the same issue in PR #9.

## v1.3.0 — 2026-12-25

- Scan Svelte/SvelteKit static `class` attributes and `class:` directives in `.svelte` files for physical Tailwind utilities. Thanks @StillnWater for this contribution in PR #6!
- Includes the 1.2.0 Vue template support by @StillnWater in PR #4, which had not yet been published to npm.

## v1.2.0 — 2026-12-25

- Scan Vue template class bindings (`class`, `:class`, `v-bind:class`) in `.vue` files for physical Tailwind utilities. Thanks @StillnWater for this contribution in PR #4!

## v1.1.0 — 2026-12-25

- Flag horizontal Tailwind utilities (`space-x`, `divide-x`, etc.) that are missing their RTL reverse companions, with regression tests. Thanks to @StillnWater for this contribution in PR #3!
