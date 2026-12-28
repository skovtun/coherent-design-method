# Changelog

All notable changes to this project are documented in this file.

## Migration guides

If you are upgrading across breaking releases, follow the matching migration doc:

- **v0.11.x → v0.12.0+**: see [`docs/MIGRATION-v0.12.md`](./MIGRATION-v0.12.md). Skill-rail status messages changed format (6 strings).
- v0.13.0: no breaking changes for end users. Internal infrastructure improvements only.
- **v0.26.x → v0.27.0**: see [`docs/MIGRATION-v0.27.md`](./MIGRATION-v0.27.md). `coherent init` now sets up agent mode; the old generator project is `init --classic` (deprecated).

---

## [0.33.2] — 2026-12-27 — fix: every /design-system page has its own title and description

### Fixed
- **The generated design-system viewer is searchable.** Every page under `/design-system` used to serve the layout's one title ("Design System") and the app's site-wide description, so search engines saw a dozen duplicates. Each static page now exports `metadata` with its own title ("Color tokens", "Shared components"…) and a description built from the same model the page renders (component names and counts, token counts by category, open recommendations). Component pages export `generateMetadata` from the component itself (kind, file, ID, variant groups, pages that use it). The layout keeps "Design System" as the fallback and suffixes page titles with `| <App> Design System`. When the app's root layout sets `metadataBase`, each page also names itself canonical; without one no canonical is written (a relative one would resolve against localhost). `packages/cli/src/governance/design-system-site.ts`, `session.ts` (`SiteContext.metadataBase`). Takes effect on the next `coherent ds sync` or governed edit.
- Classic generator fixes PJ-020…025 (#155): eyebrow budget, leaked code fences, never-written data imports, duplicate layout chrome, dynamic-route links.

## [0.33.1] — 2026-11-19

### Added
- **Coherent as a plugin and an MCP registry entry.** `plugins/coherent/` is a Claude Code and Codex plugin with one skill (`coherent`: set Coherent up in a Next.js app, the governed edit loop, design-system rules that hold without Coherent). The repository is its own marketplace: `/plugin marketplace add skovtun/coherent-design-method` in Claude Code, `.agents/plugins/marketplace.json` for Codex. `server.json` and `mcpName` in `@getcoherent/cli` list the agent MCP server (`coherent mcp --profile agent`) in the official MCP registry as `io.github.skovtun/coherent`. A test keeps the plugin, server.json and package versions equal.

## [0.33.0] — 2026-11-18 — feat: classes of tokens that do not exist fail the edit; design checks that outlive Coherent

### Added
- **Dead classes fail the edit.** A class that Tailwind parses as a utility but that compiles to no CSS (`text-success` after `--success` was renamed, `text-warning-foreground` for a token that never existed) is now a problem in the verdict, like a new type error. Tailwind 4 drops these silently: the build passes and the colour is just gone. Measured: in 17 of 30 agent sessions, agents wrote a renamed token's old class (PJ-028). The answer comes from the project's own Tailwind 4 (`@tailwindcss/node`, found directly or through `@tailwindcss/postcss` / `vite`, from the app's folder in a monorepo), loaded once per stylesheet, so it matches the build. Classes in variables, ternaries, class maps and `className`-named properties are checked too; slugs, ids and properties like `classification` are not. On Tailwind 3 the verdict says the check was skipped.
- **`scripts/design-check.mjs`, written by `coherent init`.** One self-contained file built from the same source as the edit check, using the project's own `typescript` and Tailwind. Run `node scripts/design-check.mjs`: it checks what changed since the last commit (or the files given, or `--all`), exits 1 on dead classes and lists hardcoded values the change adds. It keeps working after Coherent is removed. Written only when the project has `typescript`, and never over a `scripts/design-check.mjs` of your own (the managed file carries a marker).
- **A "Design system" section in AGENTS.md and CLAUDE.md**, managed by `coherent init` with its own markers: where the tokens live, reuse before writing, renamed tokens update their classes, run the checker before finishing. Written to stay valid without Coherent.

### Not shipped, by measurement
- A full exported design kit (tokens.md + components.md + SKILL.md). In a 90-turn experiment it did not beat a one-line pointer; see `docs/plans/2026-11-18-design-kit-export.md` and IDEAS_BACKLOG K1.

## [0.32.1] — 2026-11-05 — fix: a bad page load no longer fails an edit

### Fixed
- **A second render before blaming the edit.** Some pages do not render the same way on every load: on getcoherent.design the WebGL hero came out plain white on one load in about eight, and a metadata-only refactor failed with "4.85% changed". When a page that must stay unchanged differs, the failing routes are now rendered again from scratch. If the second render matches the original pixel for pixel, the first was a bad load: the route passes, the verdict carries a warning, and the good render replaces the bad one in the cache. If two renders of the same code differ from each other, the edit still fails, but the verdict says the page does not render the same way twice instead of blaming the edit. Clean edits pay nothing; the second render only runs after a mismatch.
- **Screenshots wait for the page to stop moving.** Each shot is retaken until two consecutive captures are identical (up to four). JavaScript entrance animations are not stopped by reduced motion or the animation freeze, so fixed waits could catch a hero mid-fade. A page that never settles is marked unstable in the verdict. The render version is bumped, so shots from the old capture are not reused.

### Known limit
- A bad load in the "before" render cannot be retaken, because the code it showed is no longer on disk. That case still fails as a change.

## [0.32.0] — 2026-10-22 — feat: verification that survives a running dev server, both themes, Safari errors

### Fixed
- **A running `next dev` no longer corrupts verification.** Before Next 16, `next dev` and `next build` share `.next`; a verification build while the dev server ran rendered every page as an error ("100% changed" on controls) and could break the dev server. Next 15 and earlier now build in a temporary copy of the app (of its whole workspace in a monorepo, preserving paths) with every `node_modules` linked in; the user's `.next` is never touched. Next 16 builds in place as before (its dev output lives in `.next/dev`). An app whose config reaches outside it without a workspace still builds in place.
- **Interrupted renders are never cached.** Screenshots go to a scratch directory and move into the per-tree cache only when every shot was taken.

### Added
- **Both colour themes.** When the app defines `.dark` tokens, desktop renders also cover the other theme (`desktop, other theme` in verdicts), on a fresh page with the theme chosen before load (class, colour scheme, `localStorage.theme` for next-themes). A light-only token edit is no longer "no visible change".
- **Safari errors.** When Playwright's WebKit is installed and launches, every rendered route is also loaded in WebKit and its browser errors are compared before and after like Chromium's (no screenshot diff). Decided once per edit. It found `calc()` in SVG attributes on getcoherent.design, which Chromium accepts and Safari rejects. `COHERENT_WEBKIT=0` skips it.
- **Previews for files with several components.** `<name>.preview.tsx` can export a named `<Name>Preview` for each component of the file; single-component files keep the default export. The agent template and `coherent_ds_sync` say so.

## [0.31.2] — 2026-10-22 — fix: renders see below the fold

### Fixed
- **Scroll-triggered content is rendered.** A full-page screenshot does not scroll, so sections that reveal on scroll (`whileInView`, IntersectionObserver) rendered blank and an edit there looked like no change at all (observed on getcoherent.design). Renders now scroll through the page before the screenshot, and smooth scrolling is turned off while they do.
- **Cached renders are versioned.** Screenshots are cached per source tree; the cache key now includes the render version, so shots from an older capture are never compared with new ones.
- **Readable swatch labels.** On the Colors page the "light"/"dark" labels use black or white, whichever reads better on the swatch, at full opacity; only the "Aa" specimen shows the token pair. Some mid-tone swatches had labels under 3:1.

### Known
- Renders use the app's default theme. A change that only affects the other theme (e.g. light tokens on a dark-by-default site) shows no visual change; declare it as a refactor and check that theme separately.

## [0.31.1] — 2026-10-22 — fix: design-system footer links

### Fixed
- The `/design-system` footer shows a GitHub icon next to the GitHub link, and its line starts with a capital: "Design system read from this app's code". Run `coherent_ds_sync` (or any edit) to regenerate the viewer.

## [0.31.0] — 2026-10-21 — feat: refactors proven to change nothing; Tailwind v3 tokens; renders you can trust on real sites

Found by moving getcoherent.design itself onto Coherent: 403 hardcoded values to tokens and a 1,000-line page split into components, every step a governed edit.
- **Refactor edits.** `coherent_begin_edit` takes `refactor: true` for changes that must not show: splitting a page into components, replacing hardcoded values with equal tokens, renames. Every affected page is compared pixel by pixel and must not change; a pass is `verified`. Before, such an edit failed ("did not visibly change any affected page"), so a safe restructuring could not go through Coherent at all. The first run caught a real regression: new tokens named like Tailwind defaults (`tracking-tight`, `leading-snug`) silently overrode them across the site.
- **The build is checked even when renders are unavailable.** When the "before" renders could not be taken (no browser, a page that never settles), final verification still runs the production build; a broken build no longer passes as `verified_without_visual`.
- **Tailwind v3 projects:** a token edit may change `tailwind.config.*`, where v3 keeps its theme scale, and such an edit is treated as touching every page (no file imports the config).
- **The viewer renders any component.** Generated primitive previews live in a client module, so primitives that use hooks without their own `'use client'` (older shadcn copies) no longer break the build; authored previews stay on the server (Codex review: a client detail page would have broken server-only components).
- **Typography from the project's own scale.** `/design-system/tokens/typography` shows `--text-*` size tokens (with where each is used) and a line height & tracking panel, instead of always Tailwind's default scale. Token reach now counts size tokens (`text-micro`), `leading-*`, `tracking-*` and custom radii (`rounded-control`); `text-*` sizes were never matched before.
- **`displayName` in package.json** names the app in the viewer when the package name is a slug.
- Wide previews (a page header, a full section) scroll inside their panel instead of widening the page.
- **Local renders stub Vercel's `/_vercel/*` endpoints** (Web Analytics, Speed Insights): a local preview answered 404 on every page and downgraded verdicts to `partially_verified` for an error no user sees.
- Agent template: when to pass `refactor: true`.

## [0.30.1] — 2026-10-20 — fix: the design system builds in new Next 16 apps

Found by building a new app (Orbit) end to end with `coherent init` and `coherent ds sync`.
- **`/design-system` builds with `cacheComponents`.** New apps from `coherent init` use Next 16 with `cacheComponents: true`, which refuses to prerender a server page that reads the current time; the activity heatmap did, so the build failed and `ds sync` rolled back on every new app. The heatmap now ends on the day the viewer was written.
- **Primitives declared as `const Select = SelectPrimitive.Root`** (current shadcn) are named after their file again (Select, not SelectGroup). An ID already written above another export of the file is kept: a primitive's ID belongs to its file.
- Recommendations no longer suggest replacing hardcoded values in `components/ui` when your own code has none.

## [0.30.0] — 2026-10-19 — feat: see which components use each token

- **Token reach in `/design-system`.** Each colour card, font, radius and shadow token shows "used by N components · on M pages"; open it to see the components (linked) and the pages. Each component page lists the tokens it uses, linked to their cards. Counted from static references in the code (`bg-primary`, `rounded-lg`, `var(--brand)`): stylesheet rules can reach further, so a token edit still re-renders every page.
- **`coherent_inventory` returns `usedBy` and `pages` for every token**, so the agent knows how far "make the primary warmer" spreads before asking.
- **Hardcoded values stay warnings**, by measurement on 8 apps: failing on them would block brand logo colours and the UI library's own values. Recommendations now list the values inside `components/ui` (mostly shadcn defaults) apart, collapsed, and count only yours.
- **Fix: agent tool state no longer disturbs verification.** Claude Code's local permissions file (`.claude/settings.local.json`) and the gstack browser's state (`.gstack/`) change while an edit runs and are not part of the app; before, they could fail an edit as an undeclared change or skip its visual check. Committed agent configuration (`.claude/agents`, `.cursor/rules`) stays governed.

## [0.29.0] — 2026-10-19 — feat: hardcoded values flagged; the design-system viewer is always current

- **Hardcoded values.** Every edit's verification returns `warnings` for colours, type sizes, spacing, radius and shadows it writes as literals instead of tokens: `bg-[#3b82f6]`, `text-blue-500`, `text-[15px]`, `rounded-[10px]`, colours in `style={{…}}` or svg `fill`. Only what the edit adds counts; the theme scale (`p-4`, `text-sm`, `rounded-lg`) and `var(--…)` are tokens; layout sizes like `w-[280px]` are not flagged. Warnings never fail an edit. `coherent edit` prints them; the agent replaces them unless you asked for that value.
- **`/design-system` → Recommendations** lists hardcoded values across the app by file, and values repeated 3+ times as candidates for a token.
- **The viewer is always current.** It now joins every edit once it exists, page edits included, and the edit being committed lands in Recent changes, the heatmap and the component's history with its verdict. Before, a page edit left them one edit behind.

## [0.28.2] — 2026-10-19 — fix: scope rules hold through amends; ds sync never left half-applied

Found by a Codex review of 0.28.
- **Amends are held to the edit's scope.** Adding files to an open edit (`amend`) skipped the scope rules, so a page edit could take in a shared component or a stylesheet, and a design-system edit any file. An amend now runs the same checks as the start of the edit, keeps an addressed target (`CID-…`, `--token`), and treats a "create" of a file that already existed as a modification.
- **A token edit may create only stylesheets.** New component files were not checked against the token scope. A page edit may still create new components (component-first).
- **`coherent ds sync` rolls back on errors**, not just on a failed verdict: if syncing or verification throws, the sync it opened is undone; if that undo fails too, both errors are reported and the command exits nonzero.

## [0.28.1] — 2026-10-19 — fix: icons in the design-system viewer

- **Icon search finds renamed icons.** Lucide renamed some icons (Home is now House) and keeps the old name as an alias; the library search matched only current names, so "home" found nothing. It now matches aliases too and says when nothing matches.
- **Click an icon to copy its name**, in the icons in use and in the library.
- **Any icon library, and your own icons.** The viewer recognises Lucide, Tabler, Heroicons, Phosphor, Radix, Remix and React Icons, shows which ones the app uses and warns when sets are mixed. Components under `components/icons/` that render an svg show as "your icons" with their IDs. The agent template: one library per app (Lucide by default), a switch moves every icon in one edit, own icons are components in `components/icons/`.
- Viewer footer links to the GitHub repository.

## [0.28.0] — 2026-10-19 — feat: a design system you can address, read from the code

Agent mode now builds a design system alongside the app ([ADR-0013](./wiki/ADR/0013-design-system-from-code.md)). Every component carries an ID in its source, tokens are read from the stylesheets, and `/design-system` shows all of it. "CID-008: bigger number" changes that component only, and every page using it follows.

- **IDs in the source.** Each exported component gets a `/** @coherent-id CID-NNN */` comment. Renames, moves and edits keep it; nothing is stored outside the code. A `components/ui` file is one entry (Select), its other exports are parts (SelectItem). Kinds by reach: primitive, shared (2+ pages), block.
- **`coherent_ds_sync` / `coherent ds sync`.** One verified, undoable edit writes the IDs and the viewer; every page must render pixel-identically.
- **Edit by target.** `coherent_begin_edit` takes `target`: `CID-007`, `@KpiCard`, `--radius`. Exact match only. The scope is enforced: a page edit cannot restyle components or tokens; an addressed component edit touches only that file. New components without an ID, or with a taken one, fail verification with the next free ID.
- **Ask before changing shared things for one page.** The agent asks: a new component or token for that page, or update it everywhere.
- **`/design-system` viewer**, regenerated inside every edit before the build, so it is verified and undone with the edit:
  - Overview: counts, a GitHub-style activity heatmap, quick links, recent edits with verdicts.
  - Color: palette strip (click a colour to jump to it); each colour paired with its text colour in light and dark, with WCAG contrast. Typography, Spacing & radius.
  - Icons: Lucide is the standard set; the icons the app uses, and a search over the whole library.
  - Base and Shared components with live previews (generated for primitives, authored `<name>.preview.tsx` for the rest), cva variants rendered live, props, parts, pages, a real usage example taken from the app, and the component's edit history.
  - Sitemap grouped by section with the components each page uses; Documentation; Recommendations (missing IDs or previews, unused components, low-contrast text colours, the rules enforced on every edit).
  - IDs, token names and colour values copy on click.
- **Agent template**: component-first, IDs for new components, Lucide icons only unless the user picks another set, the user's own colours, fonts and radius win over any design direction, components named in words are resolved to their ID (the agent asks when it is ambiguous).

**Fixed:** after a page was deleted, typecheck and `next build` failed on stale Next.js route types under `.next/`. Typecheck now ignores errors inside `.next/`, and the verification build clears `.next/dev/types`.

## [0.27.1] — 2026-10-19 — chore: describe Coherent as what it now is

- The CLI banner still said "AI-powered design system generator" (retired before 0.27.0). It now reads "the model designs, Coherent governs" with the canonical definition.
- npm descriptions and keywords for `@getcoherent/cli` and `@getcoherent/core` describe the governance platform instead of "CLI interface" / "design system engine".
- Publishing moved to npm trusted publishing (OIDC) from `publish.yml`, with provenance; no npm token in CI.

No behaviour changes.

## [0.27.0] — 2026-10-18 — feat: agent mode — the model designs, Coherent governs

**Breaking: `coherent init` now sets up agent mode.** An A/B on the same spec and model (plain Claude Code vs the `coherent chat` pipeline) went to plain Claude Code on all 8 matched screens, and every pipeline defect traced to a Coherent authoring step: template Header/Footer on app pages, keyword-category component reuse (an AI creator suggestion rendered as an AI review flag), per-page fragmentation. Coherent stops authoring design ([ADR-0011](./wiki/ADR/0011-governance-not-authorship.md)). The coding agent designs; Coherent governs each edit ([ADR-0012](./wiki/ADR/0012-agent-mode-adapter.md)).

**Governance core** (`governance/`, host-neutral `session.ts`):
- **Code-derived graph** from the TypeScript AST on every run: nodes, exports, props, client boundaries, import edges. Impact is transitive and layout-scoped. No stored registry.
- **Scoped edits** with an enforced write set: scope `tokens` | `component` | `variant` | `page` | `new-component`; the apply step may write only declared files. Paths are normalized and symlink-checked.
- **Transactions**: snapshot before the edit, rollback restores only the edit's own files (concurrent hand edits survive), created files and empty dirs are removed, secrets are never snapshotted. One open transaction per project, state persisted so a restarted server recovers it.
- **Verification before commit**: type errors against a baseline, production build, desktop + mobile renders, exact pixel diff with ±1 per channel tolerance (anti-aliasing), new console/page/hydration errors (baseline-relative), identity leaks (`git config` name/email pasted into mock UI). The verification browser runs in `Pacific/Kiritimati` + `de-DE` so SSR/client mismatches surface.
- **Honest verdicts**: `verified`, `partially_verified` (an affected route went unrendered), `verified_without_visual`, `blocked_by_preexisting_failure`, `failed`. A failed edit is never committed: the agent fixes it or rolls it back; `coherent edit` rolls it back by default (nonzero exit).

**Adapters**:
- **`coherent mcp --profile agent`** — four tools: `coherent_inventory` (graph, open edit, `changedOutsideCoherent`, protocol handshake), `coherent_begin_edit` (impact folded in; `amend` adds files), `coherent_verify_edit` (`fast` | `final`), `coherent_rollback_edit`. No authoring tools. The agent cannot turn renders off; opting out stays a human CLI flag.
- **`coherent hook pre-write`** — Claude Code `PreToolUse` hook that denies Edit/Write/MultiEdit/NotebookEdit outside the open edit's write set. Fast feedback only: verification diffs the whole tree, so Bash and IDE writes are caught there.
- **`coherent edit "<request>"`** — the same session from the CLI with Coherent's own model routing the request; `--dry-run`, `--keep`, `--undo [id]` (`--force`), `--url`, `--no-visual`.

**`coherent init`** (replaces the generator scaffold):
- Empty folder → official `create-next-app --empty` + `shadcn init` + a welcome page (fixed platform content and the Coherent mark, no styling; init draws one of six big-tech design directions for the agent to restyle it in). Existing Next.js app → agent files only. Re-run → update in place. Anything else → refused.
- Writes `.claude/agents/coherent.md`, `.mcp.json`, `.claude/settings.json` (default agent + hook, merged; keeps a user's own default agent), a managed `AGENTS.md` section for Codex, `.gitignore` entries; pins `@getcoherent/cli` + `playwright` as dev dependencies using the project's own package manager (`packageManager` → lockfile → npm). Yarn Plug'n'Play is refused.
- `--link` uses the local CLI build (development); `--skip-install` writes files only. The old init is `--classic` (deprecated; `--skill-mode` / `--api-mode` / `--both` apply only with it).

**Packaging**: `typescript` moved to `dependencies` of `@getcoherent/cli` (the graph needs the compiler at runtime; `edit` and the hook load it lazily).

Verified live on a real app (project A): six-edit go/no-go (routing 6/6, write set held, controls 0.00% changed, byte-exact undo); headless `claude -p --agent coherent` edit `verified` in 57s; desktop-app session with the project-default agent; an injected hydration mismatch failed `final` and rolled back; `init` in an empty folder in 53s. Not yet verified: installs through a published npm version (only `--link` was run live), Windows, greenfield whole-app builds. Tests: 2639 passing.


## [0.26.0] — 2026-07-23 — feat(extract): broad DOM harvest — real-site token breadth

`coherent extract` captured 20 token categories in its schema but populated only 6-7 on real sites: shadows, gradients, borders, z-index and glassmorphism came back empty, and the type scale collapsed to two steps. Root cause: the sampler read exactly one element per semantic role (`<h1>`, `<section>`, `[class*="card"]`, …), and modern sites (Stripe, Vercel, Linear) render `<div>` + utility classes, so those anchors find one heading and no cards. Every value-based extractor was starved.

Adds a **broad DOM harvest** (`sampleBroadElementsInPage`) that walks the visible DOM (capped at 5000 scanned / 600 kept) and feeds the value-based extractors every element carrying a visual signal (shadow, gradient, border, radius, backdrop-blur, positive z-index) or its own text. Measured on live stripe.com: **7 → 13 sections** — shadows (the signature `rgba(50,50,93,0.12) 0 16px 32px` elevation set), 10 brand gradients, 7 border styles, the z-index ladder, `backdrop-filter: blur(12px)`, and a full 7-step type ramp (display → body → small) instead of h1+body.

Deliberately scoped to avoid regressions:
- **Colours, brand-salience, and link/form/icon/container extractors stay on the curated anchors** — flooding the palette with hundreds of harvested elements would wreck the tuned brand-color logic (v0.22.4). The harvest carries a distinct `element` role those extractors ignore.
- **Type ramp uses the modal (most-repeated) rendered size as `body`**, not the anchor `<p>` — on real sites the first paragraph is often a large lead, which would push the whole ramp down. One-off text sizes (< 2 occurrences) are dropped as decorative noise.
- **Spacing stays on anchors** — padding/margin/gap across the whole DOM is mostly 1-2px incidental values that swamp the real 8/16/24 rhythm.
- **Every value category is capped** (shadows/backgrounds/borders/radius 12, gradients/patterns 10, z-index 16, motion 14) so a busy page can't flood the output.

Anchor-only callers (the fixture suite, any consumer passing curated samples) are byte-identical — the harvest engages only when live capture supplies `element` samples. Colour role labels (brand vs accent) still need the `--semantic` LLM pass; this release is about deterministic breadth. 16 new tests.

## [0.25.0] — 2026-07-23 — feat(export): conformant W3C DTCG 2025.10 object-value tokens

The DTCG output shipped in v0.23.8 used the bare-string value forms (`$value: "#3b82f6"`, `$value: "1rem"`). Those are **not conformant** to the now-stable **2025.10** spec (published 2025-10-28), which makes both `color` and `dimension` normative MUST-be-object types. A strict validator (Style Dictionary v5, Tokens Studio, Figma variables import) rejects the string forms. This makes the output conformant.

- **color** `$value` is now the sRGB object `{ colorSpace: "srgb", components: [r,g,b], hex, alpha? }` — components in `[0,1]`, `hex` kept as a fallback for tools that haven't adopted the components form, `alpha` emitted only when the color isn't fully opaque. Matches the Color-module worked example exactly (`#635bff` → `[0.3882, 0.3569, 1]`).
- **dimension** (`spacing`, `radius`, `fontSize`) `$value` is now `{ value, unit }` with `unit` restricted to `px | rem`. Unitless `0` becomes `{ value: 0, unit: "px" }` — the spec requires a unit even at zero.
- **fontFamily** (name or array) and **fontWeight** (number) were already conformant and are unchanged.
- Anything the converters can't faithfully represent (an exotic color function, a `vh`/`%` dimension) falls back to its raw string `$value` for that one token — lossless, never dropped. In practice this never triggers: Coherent stores hex colors and px/rem dimensions.

**This changes the shape of `--format dtcg` output**, and of the DTCG tokens embedded in `coherent manifest` and returned by the `coherent_tokens` MCP tool. The previous shape was non-conformant, so this is a correctness fix, not a feature toggle — there is no flag to re-emit the broken string form. Consumers reading the `hex` field get the same value as before; consumers reading `$value` as a string need to read `$value.hex` (color) or `$value.value`+`$value.unit` (dimension).

Verified: the real exported file passes an independent validator written straight from the 2025.10 normative text (43/43 color+dimension tokens conform), plus 45 new unit tests including the spec's own worked example.

## [0.24.1] — 2026-07-22 — test: `coherent_extract` coverage + capture-timing parity

Closes the one untested surface left by v0.24.0. `coherent_extract` is the only browser-bound MCP tool, so it shipped covered by manual e2e only — a regression in the SSRF gate or the driver lifecycle would have reached a user before it reached CI.

- **The capture pipeline is now tested in-process.** The headless browser and the LLM call are the only mocked boundaries; the SSRF gate, Chromium resolver pinning, deterministic token extraction, semantic-output validation and the driver lifecycle all run for real. 26 new tests cover: loopback / localhost / RFC1918 / cloud-metadata / non-http refusals **before** any browser launch, the browser being closed on every path (including capture failure and semantic failure), the missing-Playwright hint, and the degrade-to-`semantic: null` behavior when the LLM output fails schema validation.
- **`coherent_extract` gains `timeoutMs` and `settleMs`** — parity with the CLI's `--timeout` / `--settle-ms`. Without `settleMs` an agent had no lever on animation-heavy sites whose hero text is still at `opacity: 0` when the network goes quiet; it just got an empty hero. Both are bounded in the schema (120s / 30s) — the CLI can trust a human not to pass an absurd timeout, an MCP client is a model.

- **A tripwire for the 2026-07-28 spec revision.** That revision removes the `initialize` handshake outright (the protocol goes stateless), so servers built for `2025-11-25` will not interoperate with clients speaking it. Nothing in this server depends on the handshake — it is a tool-only stdio server with no sessions, no Tasks, no MCP Apps — so the migration is expected to be a pure SDK bump. But it is an SDK bump that moves the wire protocol underneath us, and the dependency range is `^1.29.0`, so it can arrive on its own. The suite now pins `LATEST_PROTOCOL_VERSION`: an SDK release carrying the new revision turns CI red with a pointer to the out-of-band e2e that has to be re-run first, instead of silently breaking someone's editor. Full assessment in ADR-0010.
- **SEP-986 is Final** — tool names are 1-64 characters from `[A-Za-z0-9_./-]`. The registration test now asserts the normative rule instead of a looser stand-in. All six names conform.

- **`pnpm test:mcp-e2e`** — the live e2e is now a committed script (`packages/cli/tests/mcp-e2e.mjs`) rather than something reproduced by hand. It spawns the real stdio server as a subprocess (the only way to prove JSON-RPC framing survives a stray `console.log`) and captures example.com, linear.app and stripe.com with a real Chromium. Out of CI by design: slow, networked, browser-bound. `playwright` is now a CLI devDependency so the script runs off `pnpm install`.

No behavior change to the CLI.

## [0.24.0] — 2026-07-21 — feat: `coherent mcp` — MCP server (agent-contract P3)

`coherent mcp` starts a stdio [Model Context Protocol](https://modelcontextprotocol.io) server so any MCP client (Cursor, Claude Code, Copilot, v0) gets a design-identity **contract** it can call, not a `--help` page to scrape. Third and final step of the agent-contract strategy (after `export tokens --format dtcg` and `coherent manifest`). A thin wrapper over Coherent's existing exports — no new engine, no `design-constraints.ts` touch. Six tools, [SEP-986](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/986)-named:

- **`coherent_validate`** ⭐ — validate a TSX code blob against the constraint system (raw colors, semantic tokens, a11y, anti-patterns). The generate → validate → fix loop, applied to design identity. The one tool the other design MCPs don't have.
- **`coherent_extract`** — extract design tokens from a **live URL** (headless Chromium; SSRF-guarded; needs the optional `playwright` peer dep).
- **`coherent_constraints`** — the tiered constraint bundle for an intent (the `coherent prompt --format json` payload).
- **`coherent_manifest`** — the static design contract (the `coherent manifest` document).
- **`coherent_apply_design`** — map an external DESIGN.md onto the project's tokens (dry-run by default; `apply=true` writes, with a backup revertible by `coherent undo`).
- **`coherent_tokens`** — the project's tokens in W3C DTCG format.

Register with, e.g., Claude Code: `claude mcp add coherent -- coherent mcp`. Project-scoped tools (`coherent_tokens`, `coherent_apply_design`) require running from a Coherent project and return a clean error otherwise. The stdio JSON-RPC channel is kept clean (stray logs rerouted to stderr).

Internally, the `prompt`, `manifest`, and `extract` command actions were refactored to expose pure builder functions (`buildPromptPayload`, `buildManifestDoc`, `captureExtraction`) now shared by the CLI and the MCP tools — observable CLI behavior is unchanged. Adds `@modelcontextprotocol/sdk` (first runtime MCP dependency; Node ≥18 already required). See ADR-0010.

## [0.23.9] — 2026-07-21 — feat: `coherent manifest` — the agent-contract surface

`coherent manifest` emits a single machine-readable **design contract** as JSON so an AI agent has a contract instead of guessing (the "agent-ready" pattern Meta's astryx popularized). Composes:

- **tokens** — the project's design system in W3C DTCG format,
- **designContract** — page types, the available design identities (10 atmospheres, with descriptions), and how to fetch the full tiered constraint bundle (`coherent prompt --format json …`),
- **components** — the 50 available shadcn primitives + the project's shared CID-XXX registry,
- **cli** — a self-description of every command + its flags, so an agent can *drive* `coherent` without scraping `--help`.

Works outside a project too (emits the static contract: atmospheres + CLI + primitives); inside a project it adds tokens + the shared registry. Defaults to stdout (agent-friendly), `--out <file>` writes a file. Second step of the agent-contract strategy (P2, after `export tokens --format dtcg`).

## [0.23.8] — 2026-07-21 — feat(export): W3C DTCG token format (`--format dtcg`)

`coherent export tokens --format dtcg` emits `design-system.tokens.json` in the **W3C Design Tokens Community Group** format — the emerging cross-tool standard (first stable spec 2025.10) consumed by Figma, Style Dictionary, Tokens Studio, Framer, and others. Groups are nested objects; each leaf token is `{ $type, $value }` (color → hex, spacing/radius/fontSize → dimension, fontWeight → number, fontFamily → name or array). Derived from the same normalized `config.tokens` as every other format, so it can't drift.

First step of the agent-contract strategy (`docs/research/agent-contract-strategy.md`): speak the ecosystem's formats so a Coherent-extracted design system drops into any DTCG-aware tool. (Shipped the string-value forms; hardened to conformant 2025.10 object-value forms in v0.25.0.)

## [0.23.7] — 2026-07-20 — fix(extract): drop spacing outliers + collapse breakpoint spam

`coherent extract` deduped spacing but never sorted or outlier-filtered it, and had no breakpoint normalizer — so a real site's computed CSS produced a thin/noisy DESIGN.md: a lone `208px` hero-margin sitting in an otherwise `4–40px` spacing ramp, and a 23-row breakpoints table dumping every declared media-query width (including scraped one-offs named `2300px`).

- **`normalizeSpacing`** now sorts ascending and trims **trailing** values that jump >4× their predecessor (keeping ≥4 values, tail-only). Calibrated against all gallery specimens: trims vercel's `208px` and neon's `160px` section-gap outliers while preserving clerk's legitimately wide `8→272px` scale.
- **`normalizeBreakpoints`** (new) drops width-named one-offs, collapses multiple widths per bucket to the smallest (the entry point), and sorts — a 23-row table becomes `sm/md/lg/xl`.

Result: extracted DESIGN.md files show the *intended* system, not the raw-CSS firehose. See `docs/wiki/PATTERNS_JOURNAL.md` PJ-019.

## [0.23.6] — 2026-07-20 — fix: `import design` overridden on Tailwind v4 + clipped pricing badge

Two rendering bugs found while dogfooding the DESIGN.md gallery showcase — both made a *correct* import/generation *look* broken.

### `coherent import design` was silently overridden on Tailwind v4 projects

An import wrote the new palette to both `design-system.config.ts` and `globals.css`, reported success — and the page still rendered in the **default blue**. Cause: the scaffold leaves an inline `<style>` critical-theme block (default palette) in `app/layout.tsx`; in `<head>` after the linked stylesheet, it overrides every imported token at equal `:root` specificity. `applyPlan` only ran the block-stripping regenerator (`fixGlobalsCss`) for Tailwind **v3** (`if (!plan.isV4)`), so v4 projects kept the stale block. Now called for both versions — v4 strips the inline block so `@theme inline` in `globals.css` is the single source of truth. This restores `import design` fidelity on every v4 project (empower/stripe worked before only because they were v3). Regression test added.

### Clipped "Most popular" pricing badge

The `RULES_CONTENT` pricing block modeled the popular badge as `absolute -top-3` — which is clipped by the card's rounded corners / `overflow-hidden`, and directly contradicted the `RULES_CARDS_LAYOUT` rule *"never position Badge with absolute — always inline in flow."* When both blocks co-load the concrete example wins, so the model shipped the clipped badge. Rewrote the pricing badge to sit **inline at the top of the highlighted `CardHeader`** (normal flow, never clips), now consistent with the badge-placement rule.

See `docs/wiki/PATTERNS_JOURNAL.md` PJ-017 (badge) and PJ-018 (v4 import).

## [0.23.5] — 2026-07-19 — feat(chat): experimental model tiering for architecture planning

### Opt-in cheaper model for the low-creativity planning step

`COHERENT_PLAN_MODEL` (e.g. `claude-haiku-4-5`) routes **only** the Phase 2 architecture-grouping call to a cheaper/faster model. Phase 2 groups already-decided pages by layout — a structural, low-creativity step where a smaller model is a safe cost lever. Page **code** generation (Phase 3/6) and page **planning** (Phase 1, which decides *which* pages exist) deliberately stay on the main model.

Unset by default → no behavior change. Verified functional on a live multi-page app (Phase 2 on Haiku → valid architecture, 12 shared components, **7/7 pages with full code, 85/100**). Not yet benchmarked for plan *quality* vs the main model, so it stays opt-in; enabling by default needs a supervised A/B.

Also refreshed the `QUICK_REFERENCE.md` env-var table (the timeout default was stale at 180s — it's 300s since v0.22.8 — and `COHERENT_NO_CACHE` was undocumented).

## [0.23.4] — 2026-07-19 — feat(import): carry body size + spacing rhythm

### `import design` round-trip is now nearly complete

Building on v0.23.1 (radius + heading weight), the importer now also reads and applies:
- **Body font size** → `fontSize.base` (the one unambiguous size token — body text *is* the base; heading steps map fuzzily and are left alone). px → rem against the 16px root.
- **Spacing scale** → each px step maps to the nearest config slot (xs/sm/md/lg/xl/2xl/3xl), so a site's spatial rhythm carries over.

With colors, font families, radius, weight, base size, and spacing all flowing through, `extract → DESIGN.md → import` now transfers the substance of a design system. Only the heading-size *scale* (role→name mapping is genuinely fuzzy) and motion (the config has no motion tokens to hold it) remain out of scope.

Verified on live empower.com: the import maps `fontSize.base ← 16px` and the full spacing scale (`spacing.xs ← 4px` … `spacing.3xl ← 64px`) alongside the brand blue, navy, and heavy Open-Sans headings. 4 new unit tests. Suite 2502 green.

## [0.23.3] — 2026-07-19 — fix(check): stop counting repaired links as broken

### `check` reported broken links that were already fixed

When the auto-fixer repairs a dead link it rewrites the live `href` to `"#"` and preserves the original in `data-stale-href="/whatever"` so it stays reviewable. But `check`'s link scanner used a `href=` regex with no left boundary, so it matched the `-href="/whatever"` **inside `data-stale-href`** and counted each already-repaired link as a *live broken link*. A page whose dead links were all handled still reported "7 broken links" and lost score for work that was already done.

The scanner now uses `(?<![\w-])href` (matching the auto-fixer's own regex), so repair markers are ignored. Verified: a generated project that reported 7 broken links now reports **0 (score 90)**; another went 3 → 0 (score 80).

Also: `coherent fix` now sources its known-routes from the page files that actually exist on disk (via `fileToRoute`), not from config. A page whose generation failed leaves a config route with no file; keying off config kept links to it "valid" so `fix` never repaired them, even though `check` (which keys off real files) flagged them. The two commands now agree.

3 new unit tests lock the repair + the marker-exclusion. Suite 2498 green.

## [0.23.2] — 2026-07-19 — fix(check): honest quality score (broken links no longer zero a good app)

### `coherent check` reported 0/100 on fully-generated apps

The score charged **15 points per broken link, uncapped** — so ~7 links to routes that didn't generate dropped a project with 7/7 clean, full-code pages to **0/100 "Critical"**. A misleading zero on a good app erodes trust in the tool. Worse, the console and `--json` paths computed the score with *different* weights (JSON had no dead-route term), so they disagreed.

Both paths now share one `computeQualityScore()` with **per-category caps**: page-level errors (broken code) weigh most and cap at 40; links and dead routes (fixable by regenerating a page) weigh 6 each and saturate at 24. A genuinely broken project can still reach 0 (the caps sum to 125), but a good-pages-bad-links app now lands in the 70s–80s.

Verified: a real generated project that scored 0/100 (6 broken links, full pages) now scores **80/100 (Good)** — same code, honest number. 6 new unit tests lock the calibration and the regression case. Suite 2495 green.

## [0.23.1] — 2026-07-18 — feat(import): carry radius + heading weight, not just colors + font

### `coherent import design` was lossy — it only applied colors and font family

An extracted `DESIGN.md` captures 12 sections (color, typography scale, spacing, radius, shadows, motion, …), but the importer consumed only the color table and the font families. A site's corner style and heading weight — both strong identity signals — were captured and then dropped on import.

The importer now also reads and applies:
- **Radius** — each px in the `## Radius` scale maps to the nearest config radius slot (none/sm/md/lg/xl/full), so sharp-vs-rounded-vs-pill carries over.
- **Font weight** — the heaviest weight in the `## Typography` scale table → `fontWeight.bold`, the body-range weight → `fontWeight.normal`. The ambiguous middle slots are left at defaults.

Verified on live empower.com: the round-trip now imports **6 changes** (was 4), including `fontWeight.bold 700 → 800` — Empower's heavy Open-Sans headings now come through, not just the brand blue. 10 new unit tests; suite 2480 green.

Still on the roadmap for a fuller round-trip: the typography size *scale* (role→name mapping is fuzzy), spacing rhythm, and motion.

## [0.23.0] — 2026-07-18 — perf(chat): prompt caching for the design-constraint preamble (~85K tokens/run saved)

### Multi-page generation now reuses a cached constraint block instead of re-sending it every page

Every page-generation call re-sent the same ~19K-token invariant design-constraint preamble (DESIGN_THINKING + CORE_CONSTRAINTS + per-type design quality + VISUAL_DEPTH + INTERACTION_PATTERNS). That block is byte-stable per page type across a run, so it's now sent once as an Anthropic **prompt-cache** system block (`cache_control: ephemeral`) and read at ~10% cost on every subsequent same-type page. The message-dependent blocks (contextual rules, golden patterns, wiki retrieval) stay in the user prompt so they don't poison the cache prefix.

Measured on a fresh multi-page run: cache **writes** on the first page of each type, then **reads** of ~18–20K tokens on each following same-type page — ~85K cached-token reads across a small app, billed at ~10%. On a bigger app the saving scales with page count.

**Quality-neutral**, verified by A/B (2 runs cache-on, 1 cache-off, same prompt): identical page-generation counts (7/7, 7/7, 8/9) and overlapping quality scores — the preamble is content-identical, just relocated to the cached system prefix. Default on; opt out with `COHERENT_NO_CACHE=1`. On the OpenAI rail the preamble folds into the system message (OpenAI auto-caches long prefixes). 3 new unit tests; suite 2473 green.

## [0.22.9] — 2026-07-18 — fix(chat): harden response parsing (fewer empty-page fallbacks)

### Tolerate more of Sonnet 5's response variations

Follow-up to v0.22.8. The fenced-TSX parser was strict — it required the response to be exactly `{header}` + a ` ```tsx ` fence, anchored start-to-end. Sonnet 5 varies: it sometimes tags the fence ` ```jsx ` / ` ```typescript `, prepends a sentence ("Here is the page:"), or appends a closing note. Those valid pages were dropped to an empty template. The parser now finds the fence anywhere, accepts jsx/ts/js tags, tolerates surrounding prose, and rejects a mis-fenced non-TSX body (so a fenced JSON header block doesn't get mistaken for page code).

Also: when the model returns a **bare single request object** (`{ "type": "add-page", ... }`) instead of the `{ "requests": [...] }` wrapper, both provider rails now wrap it instead of throwing "Expected requests array" and discarding the page.

Verified live: a 5-page marketing site generated 6/6 pages with full code. Larger apps (11+ pages generated in parallel) still see occasional `no pageCode` fallbacks — that's the model under heavy concurrent load, not a parse failure; the template fallback + `coherent chat "regenerate X"` cover it. 6 new unit tests; suite 2470 green.

## [0.22.8] — 2026-07-18 — fix(chat): repair Sonnet 5 generation (fresh multi-page chat produced empty pages)

### P0: `coherent chat` produced empty pages on fresh projects since the Sonnet 5 migration

Since v0.22.2 swapped the retired `claude-sonnet-4-20250514` for `claude-sonnet-5`, every fresh multi-page `coherent chat` silently produced empty pages — the flagship command was broken for a month. Root cause was **five** distinct behavioral differences between Sonnet 5 and the retired Sonnet 4, each of which alone yielded a blank page, compounding to hide one another:

1. **Adaptive thinking eats the token budget.** Sonnet 5 runs extended thinking ON when the `thinking` field is omitted; the thinking block and the emitted page share one `max_tokens`. `16384` fit Sonnet 4 (no thinking) but truncated the anchor page. Raised the full-file generators to `32000` / `16384`.
2. **Slower generation.** A rich anchor page with thinking takes ~140–200s; the 180s request timeout aborted valid generations mid-flight. Raised to 300s.
3. **Flattened request shape.** Sonnet 4 nested page fields under `changes`; Sonnet 5 flattens them onto the request (`{type, id, name, route, pageCode}`), so `request.changes.pageCode` read undefined even with a full page present. Added a shape normalizer.
4. **Trailing content after JSON.** Sonnet 5 often appends a code block or prose after a valid JSON value; strict `JSON.parse` then discarded the whole response. Replaced fence-only extraction with a balanced-JSON scanner that tolerates trailing content.
5. **JSON-string fragility.** Cramming a 15KB TSX file into an escaped JSON string is unreliable. The anchor and page prompts now use the **fenced-TSX protocol** (a JSON header + a real ```tsx code fence) that skill-mode already used — the durable fix.

Verified live on fresh projects: both anchor page types generate reliably (was ~1/3 failure), pages land 14/15 with full code (was ~60–70%), `coherent check` scores 87/100 (Good) on a generated landing page. A hardened truncation guard and `changes?.sections` crash guard round out the fix. 21 new unit tests; suite 2467 green.

## [0.22.7] — 2026-07-17 — fix(check): detect dead routes (config route with no page file)

### `coherent check` now catches config routes that have no backing page.tsx

Audit finding: `check` built its valid-route set from config, so a route whose page generation was dropped (a double-failed page still gets a config + nav entry) passed link validation — and links to it looked valid — even though there was no `page.tsx`, shipping a runtime 404. The command's own diagnostic literally couldn't see it.

`check` now maps each scanned page file to its route, flags config routes with no file as **dead routes** (a distinct `🚫 Dead Routes` section), removes them from the valid-link set so links pointing at them also flag, penalizes them in the score, and fails the exit code. Verified live: an orphaned config route drops the score 90→75 and prints the 404 warning + the regenerate hint.

## [0.22.6] — 2026-07-17 — perf(chat): stop double-injecting the design-quality block

### The per-type design-quality block was sent twice on every generated page

Audit finding (efficiency): the 6-phase generator computed `getDesignQualityForType(pageType)` and injected it into each page's prompt, and then `buildModificationPrompt` — which the same prompt flows through — injected it *again*. The measured APP block is ~1.5K tokens, so every generated page paid for it twice (and marketing/auth pages could get the wrong second copy, since the two sites inferred page type independently).

Fix: thread the explicit `pageType` through `parseModification` → `buildModificationPrompt` (which already supported it), and drop the split-generator's manual injection. The block is now injected once, with the correct type — smaller prompt and more correct type selection.

First of the audit's efficiency batch. The larger lever — prompt-caching the invariant constraint prefix — is a separate change (it requires reordering the generation prompt and content-block restructuring, done carefully with live cache-hit verification rather than rushed onto the just-stabilized generation path).

## [0.22.5] — 2026-07-17 — fix: audit P1 cluster (truncation guard, SSRF redirect, no-swallow, unified send)

Three P1 findings from the 2026-07-17 platform audit (`docs/reviews/2026-07-17-platform-audit.md`) — all live-API behaviors the unit tests never exercised.

- **Unified `ClaudeClient.send()`** — every Anthropic call now routes through one path applying model-retirement self-heal + a `max_tokens` truncation guard. This caught that the v0.22.2 fix (`withModelFallback`) wrapped only `generateConfig`, not the chat/edit path — so the flagship command was unprotected; and four code-edit methods never checked `stop_reason`, so a rewrite hitting `max_tokens` wrote truncated, unparseable TSX straight into the user's page. Both closed for all methods.
- **`extractSharedComponents` no longer swallows errors** — a 429/timeout/truncation was indistinguishable from "no reusable patterns" (shipping every page with duplicated inline blocks and a green log). Now warns loudly.
- **SSRF** — the `robots.txt` fetch used the default `redirect: 'follow'`; a hostile server could `302` it into `169.254.169.254`/internal hosts. Now `redirect: 'manual'`.

Regression tests for the truncation guard and the redirect control.

## [0.22.4] — 2026-07-17 — feat(extract): `--semantic` now correctly identifies the brand color

### The brand color is now the brand color

`extract --semantic` was computing color roles but they were being discarded, and the role definition was frequency-based. Two changes make the semantic pass actually identify a site's signature color:

- **Semantic roles are now authoritative** (`design-md-serializer.ts`): when `--semantic` ran, the LLM's per-color role overrides the deterministic role in the `## Color` table. Role inference from raw CSS is exactly what the LLM beats the deterministic extractor at (that is the semantic pass's whole purpose), but the serializer was preferring the deterministic role and only filling blanks — so the paid pass changed nothing. When `--semantic` did not run, the deterministic role is used unchanged (the free path is untouched).
- **Brand-role prompt is salience-based, not frequency-based** (`semantic-inference.ts`): `brand` is now defined as the single most saturated/distinctive signature hue chosen by salience, not "the dominant color in CTAs" — a vivid color used only in the logo or link accents outranks a high-frequency neutral. Plus an explicit rule that a saturated chromatic color is **never** a background even when CSS uses it as a link-hover fill.

Verified end-to-end on stripe.com: `#533afd` (Stripe's indigo) now resolves to `brand` → imports as `primary`, `#ffffff` as `background` (was: indigo mislabeled as the page background, black as primary). The full chain `extract --semantic` → `import design` now produces a faithful palette.

This unblocks the M1 gallery pipeline (E1): brand colors were the blocker, not generation.

## [0.22.3] — 2026-07-17 — fix(extract): `--semantic` silently produced no semantic output

### Fixed — `coherent extract --semantic` degraded to deterministic-only, silently

The semantic LLM pass read `response.content[0]` as the text block. Under adaptive thinking (Claude Sonnet 5 / Fable 5 emit a `thinking` block first when `thinking` is omitted — the default) the text sits at index 1+, so the call threw "returned no text block", was caught by the fail-soft wrapper, and the run printed `⚠ Semantic pass failed — continuing without`. Roles, voice, and density silently fell back to the deterministic layer.

This is the same class of bug as the v0.22.2 `content[0]` fix in `coherent chat` — a third copy, on the extract path. Combined with the retired-model 404 (v0.22.2), `extract --semantic` had been non-functional for over a month (first a hard 404, then this silent degrade). Parsing now scans for the text block by type, matching the generation path.

Verified: `extract --semantic` now completes the LLM pass (`✔ Semantic pass: …`) and writes inferred voice/density/roles.

## [0.22.2] — 2026-07-17 — fix(model): `coherent chat` was 404ing on every API-rail run (retired model)

### Fixed — the flagship generation command was dead on the API rail for ~a month

`coherent chat` (and `extract --semantic`) hardcoded `claude-sonnet-4-20250514` as the default model. Anthropic retired that model on 2026-06-15 on its published schedule, so every generation on the API rail returned a 404 `not_found_error` unless the user had set `CLAUDE_MODEL` by hand. It went unnoticed because the model ID was hardcoded in four separate places — Tool 2's copy was updated to a live model during the R10 saga while `coherent chat`'s was forgotten. The dead-end error message even told users to `export CLAUDE_MODEL=claude-sonnet-4-20250514` — the retired model.

Found by dogfooding the M1 gallery pipeline (`chat` is how the 12 gallery pages get generated).

- **New default: `claude-sonnet-5`** — the direct successor to the retired Sonnet 4, same price tier. Override with `CLAUDE_MODEL` as before.
- **Single source of truth** (`utils/model.ts`): all generation call sites resolve the model through one `DEFAULT_MODEL`/`resolveModel()`. Tool 2's labeler keeps its own eval-calibrated pin (`scan/cluster/constants.ts`) — deliberately separate.
- **Self-healing**: if the configured model 404s (retired, or a bad `CLAUDE_MODEL`), the CLI now queries `/v1/models`, falls back to a live model on the account (preference-ordered, never a silent upgrade to a pricier tier), warns loudly, and retries once — instead of failing the run. The error message now lists how to see what your key can use.
- **Guard test**: a unit test fails CI if `DEFAULT_MODEL` is a retired ID, or if any model literal is hardcoded outside `utils/model.ts` and the two documented exceptions — so this exact divergence cannot silently return.

### Fixed — `Unexpected response type from Claude API` after the model swap

Response parsing assumed `response.content[0]` is the text block. Claude Sonnet 5 (and Fable 5) emit a `thinking` block first when adaptive thinking is on — which is the default when the `thinking` field is omitted — so the text was at index 1 and every generation threw. Parsing now scans for the text block regardless of position, which works across all models (rather than pinning `thinking: disabled`, which would 400 on Fable 5 if a user selected it via `CLAUDE_MODEL`).

Verified end-to-end: `coherent chat` runs a real generation against the live API again (config saved, files regenerated, modifications applied).

## [0.22.1] — 2026-07-16 — fix(extract): sites whose network never settles are extractable again

### Fixed — `coherent extract` could not extract stripe.com or figma.com at all

Navigation used `page.goto(url, { waitUntil: 'networkidle' })` with no fallback. A site with persistent background chatter (analytics beacons, websockets, polling) never reaches `networkidle`, so `goto` rejected with `NAVIGATION_TIMEOUT` and the extraction failed — even though the document had been fully rendered seconds earlier. `--settle-ms` did not help: it waits *after* networkidle, which never arrived.

Found by dogfooding the M1 gallery candidate list: **2 of 12 sites failed, including stripe.com** — the most canonical design system of the set. Both failed for this one reason.

Navigation now waits for `load`, then reaches for `networkidle` with whatever remains of the timeout budget. If the network never goes quiet, the capture proceeds on the loaded document instead of throwing. Same total time budget; only the failure path changed — from an error to a usable capture.

The outcome is surfaced, not silent: `CapturedSnapshot.networkSettled` is `false` in that case and the CLI prints `— network never settled, captured on load`. Verified: stripe.com and figma.com now extract (Stripe yields its real `sohne-var` font and `#533afd` indigo); sites that do settle (linear.app, 3.7s) are unchanged, no regression.

**Known limitation this surfaced (not a bug):** figma.com extracts poorly regardless — its landing page carries almost no CSS color tokens (the brand colors live in images/canvas), so the deterministic extractor yields near-black/white. Tool 1 extracts CSS tokens, not pixels.

## [0.22.0] — 2026-07-16 — `coherent export tokens` (E3: one token model → framework-ready files)

### Added — export your design system to framework-ready token files

New subcommand **`coherent export tokens [--format css|tailwind|json] [--out <dir>]`**. Promotes the internal E3 gallery artifact generator to a public command (TODOS T5): any user exports THEIR design system to files that drop into any stack, self-serve.

- **One normalized token model → three outputs**, all derived from the project's `design-system.config.ts` `tokens`:
  - `design-tokens.json` — the canonical machine-readable model (colors light/dark, typography, spacing, radius).
  - `css-variables.css` — framework-agnostic `:root` / `.dark` custom properties.
  - `tailwind-v4.css` — `@import "tailwindcss"` + `@theme inline` + variables.
- **CI equivalence gate.** The three formats cannot silently drift: a test locks the nine pure-passthrough color tokens (`background`, `foreground`, `primary`, `secondary`, `muted`, `border`, `success`, `warning`, `error`) to identical values across the model, `css-variables.css`, and `tailwind-v4.css`. If a future edit makes one generator diverge, CI fails. Derived vars (`--primary-foreground`, `--muted-foreground`, `--accent`, `--info`) carry generator-specific logic and are intentionally outside the contract.
- Defaults to all three formats into `.coherent/tokens/`; `--format` selects one, `--out` picks the directory. The command also self-checks equivalence at runtime and warns if the outputs disagree.

This is the same plumbing the getcoherent.design gallery ships per page (E3), now exposed as product surface.

## [0.21.0] — 2026-07-16 — `coherent import design` (F14: DESIGN.md as INPUT)

### Added — import an external DESIGN.md into a project's tokens

New command `coherent import design <file>`. v0.18 (ADR-0008) shipped DESIGN.md as OUTPUT only; input was URL-only via `coherent extract`. F14 closes the loop: parse an external DESIGN.md into Coherent tokens.

- **Two grammars, priority-ordered.** The Coherent extract (Atmosphere) serializer output comes first (gallery M1 files depend on it), then Google Stitch / `voltagent/awesome-design-md`. Grammar is auto-detected (extract marker/H1 suffix, config `| Token | Light | Dark |` table, or Stitch YAML frontmatter). A `source:` frontmatter token is read for gallery attribution.
- **Colors + font-family only (v1).** Spacing, radius, status colors, and the dark theme are kept unless the file explicitly carries them. No dark-mode synthesis, no lossy role-scale typography mapping — deferred by the codex pre-implementation gate.
- **Dedicated `ImportedDesignSeed` schema**, not a reuse of `ExtractedDesignTokensSchema` (which requires ~18 always-present categories a DESIGN.md lacks). New adapter code maps external names/roles to the Coherent vocabulary (`ink`→foreground, `canvas`→background, `hairline`→border; semantic colors classified by usage keyword then hue) — `token-normalizer.ts` only dedupes, it never mapped names.
- **Mandatory mapping/repair report.** Every token is accounted for as imported / mapped / repaired / kept / dropped, with a before→after diff. A minimum-usable-fields floor fails the import (E010) rather than reporting success after importing nothing.
- **Contrast is accept-with-warning.** A real WCAG contrast function (the first in the codebase) flags failing foreground/background pairs; the imported palette is never mutated (fidelity wins), and the recommendation is persisted to `.coherent/import-recommendations.md`.
- **Safe by construction.** Frontmatter is parsed by a restricted YAML reader that rejects anchors/aliases/tags/merge keys (alias-expansion bombs are structurally impossible) with byte/line/depth caps. The command resolves + verifies the project explicitly and refuses to fall back to cwd (unlike the Figma importer). Writes are atomic (`batchWriteFiles`, restore-on-failure) with an automatic backup; `coherent undo` reverts. `--dry-run` previews, `--yes` skips the confirm, `--json` emits the report.

New error codes: `COHERENT_E009` (unparseable/unsafe file), `COHERENT_E010` (no usable tokens).

## [0.20.0] — 2026-07-15 — Tool 2 v0 (coherent scan/cluster: labeler, drift report, eval gate)

### Changed — cost banner shows an honest range, not a floor sold as the total

The `--llm` cost banner quoted a single number (e.g. `$2.29`) that was really the CLEAN-PASS floor. Real runs cost 2.6-3x that (`$6.08`) because the repair ladder re-calls dropped-id chunks and every re-call re-sends the full DESIGN.md. The banner now shows a range — `$2.31–$6.93 (clean pass → with repair retries)` — plus a note that retries re-send DESIGN.md and `--eval-judge` adds a few cents. The floor is exact (computed from the actual chunk payloads and scales with project size); the ceiling is a measured `REPAIR_COST_CEILING_FACTOR` (run-variance, not size). Spend is still gated by TTY-confirm / `--yes`; this only stops the quote from under-selling.

### Changed — free deterministic label is now the clean class signature

The default (no-`--llm`) label was `<token>-cluster-<hash>` — e.g. `lb-label-cluster-1f1e1d12` — which is noise (the stable id already prints on its own line). It is now the cluster's clean class signature with pure spacing/sizing utilities dropped:

- `lb-label-cluster-1f1e1d12` → `lb-label`
- `container mx-auto px-5 lg:px-30 pt-4 lg:pt-6 pb-1 text-sm` → `container text-sm`
- `grid grid-cols-a1a` unchanged; `mb-6 text-grey` → `text-grey`

Margin / padding / gap / width / height tokens carry almost no label signal, so `salientTokens` filters them (falling back to the full list for a pure-dimensional cluster like `pr-4 py-2`). This makes the FREE default genuinely reviewable, so `--llm` stays an opt-in polish (semantic names like "Subtle Text") rather than something you need on by default. No cost, no eval, no hallucination on the default path.

### Fixed — a malformed optional role no longer discards a perfect label (R12.2)

The real root cause behind the stubborn `grid grid-cols-a1a` fallback (and ~100 other silent fallbacks in the labeler-v4 run). A single-cluster diagnostic showed the model returned an ideal label — `human_label: "Label Dotted Value Row"` — but reconcile threw the whole output away because the OPTIONAL `suggested_role` was `layout.label-value-row`: kebab-case inside a segment, which fails the dot.case regex. The cluster then fell to a deterministic fallback (a raw cluster id).

`suggested_role` is optional; a malformed one now DROPS the role and keeps the label, instead of invalidating the required fields alongside it. Required-field validation (human_label, confidence) is unchanged. This recovers ~100 good labels per run and is the fix that takes the pilot gate's hard cases to 3/3. No prompt change — cache stays valid.

### Fixed — singleton retry defeats chunk poisoning (R12.1)

The labeler-v4 validation run passed the representative suite at 12% major but stayed gate-BLOCKED on ONE hard case: `grid grid-cols-a1a` kept landing on a deterministic fallback (a raw cluster id, which the judge correctly calls "wrong"). Root cause is not labeling — it is chunk poisoning: a couple of junk-token clusters (parsed `@class` fragments like `$profit 0 >= ?`) in a chunk make the model drop OTHER ids from its response, and subset-repair re-drops them together (a 24-id subset came back 24-unresolved, unchanged across attempts). 

Adds a 4th ladder stage: any cluster still unresolved after subset-repair is re-called ALONE. A chunk-of-one has nothing to poison it. No prompt change, so the 1077 cached v4 labels stay valid — the next run only re-calls the stragglers.

### Changed — labeler prompt v4: token-nature `generic_utility` flag (F13.2)

The R12 judge confirmed the remaining gate failures were REAL labeler over-specialization, and pointed at the fix: the #120 `high_spread` flag keyed off occurrence/file COUNTS, which cannot separate a widespread generic utility from a widespread structural recipe. Both pilot hard cases are widespread:

- `text-grey_light_text` (47 uses / 25 files) → wants general **"Subtle Text"**
- `container mx-auto px-5 …` (23 uses / 23 files) → wants specific **"Breadcrumb Nav"**

`high_spread` would have forced the breadcrumb recipe to a generic name — a hard-case regression. v4 replaces it with `generic_utility`, computed from the token NATURE (a small set of bare styling utilities vs a structural recipe or semantic component class), plus a prompt rule that names the visual/structural ROLE, never the observed page/element. New `token-class.ts` classifier, validated offline at **0/28 mismatches** on the pilot eval set. It also catches the one failure spread missed entirely (`mb-6 text-grey`, generic but in a single file). `PROMPT_VERSION` → `labeler-v4` (full cache invalidation).

### Added — eval LLM-judge lane (R12, `--eval-judge`)

Optional rescue-only re-scoring of eval failures for MEANING, not string overlap. After three rounds of matcher patching (dashes → stemming → …) the 2026-07-14 run still failed labels like "Detail Label Term" vs accepted "Definition Term Label" — same meaning, different wording. The judge grades those against the human `acceptable_labels`, looking at the same code samples the labeler saw.

Deliberately weak, so it cannot flatter the gate (reverses the 2026-07-13 codex "no judge" verdict, on evidence — but keeps its bias concern):
- **Rescue-only:** only sees cases the string matcher already FAILED. Cannot fail a passing case.
- **Cannot rescue a meaning error:** verdicts are `adequate | too_narrow | wrong`; only `adequate` rescues. F13 over-specialization comes back `too_narrow` and keeps blocking.
- **Anchored on human labels,** not asked to invent truth. Every verdict recorded on the case for audit.

Dry-run on the real 2026-07-14 labels was the proof: of 6 string-match failures the judge rescued exactly 1 (a word-order variant) and CONFIRMED the other 4 as genuine `too_narrow` over-specializations — vindicating the gate against a matcher-loosening fix. ~1 API call per failed case (cents per run).

### Changed — labeler prompt v3: deterministic `high_spread` flag (F13.1)

`labeler-v2` handed the model two numbers (`occurrences`, `distinct_files`) and a threshold rule to apply itself. It complied on the headline case (the 47×/25-file subtle-text token now labels as "Subtle Text", not "Breadcrumb Separator") but not consistently — a 48×/9-file `block` utility still came back as "Block Label Wrapper". v3 computes the verdict in code and hands the model a boolean it only has to obey.

- `CompactCluster.high_spread` — precomputed (`>=15` occurrences AND `>=8` files), exported thresholds.
- Prompt keys off the flag, names the exact failure labels as forbidden, hard-caps labels at 4 words.
- `PROMPT_VERSION` → `labeler-v3`.

### Fixed — eval matcher: plural stemming; provider: truncation with a parseable body

- Matcher stems English plurals: "Footer Legal Link List" vs accepted "Footer Legal Links" was scored a major failure on `link` vs `links` alone.
- A truncated response whose `tool_use` block still PARSES now surfaces as a provider error. The 2026-07-14 run lost 93 labels to under-delivered chunks with zero errors logged — the R11 check only fired when the block was absent entirely.

### Changed — labeler prompt v2: spread-aware scope rule (F13)

The 2026-07-14 eval run isolated the labeler's one systematic error: naming high-spread generic utilities after the single usage its 3 samples happened to show ("Breadcrumb Separator" for a subtle-text color used 47× across 25 files). `labeler-v2` fixes the input, not just the instruction:

- Cluster payload now carries **`occurrences` + `distinct_files`** — previously the model had no way to tell a utility from a component.
- System prompt: explicit scope rule (high spread → general role, never observed usage) + prefer 2-4-word labels.
- Third exemplar demonstrates the rule on a neutral case (not an eval case).
- `PROMPT_VERSION` → `labeler-v2`: full cache invalidation by design.

### Fixed — LLM run observability (R11 postmortem)

First R10-gated run lost 49% of clusters to silent whole-chunk failures. Three fixes:

- Provider errors are recorded and surfaced (`providerErrors[]`, live CLI warnings, end-of-run summary) — never swallowed.
- `max_tokens` scales with chunk size (fixed 4096 truncated 50-label tool_use JSON → self-inflicted whole-chunk failure); `stop_reason` included in diagnostics. Verified: the re-run had zero provider errors and fallbacks dropped 533 → 69.
- Eval matching treats hyphens/en/em dashes as spaces (a semantically correct hard-case answer failed on punctuation).

### Changed — eval harness v2: context-authored ground truth support (R10)

The `--eval` gate that decides whether `--llm` can ever become default was miscalibrated (see B-2b notes below). R10 rebuilds the measurement, per a codex consult (6 verdicts, 3 P1 catches):

- **Split gate.** `expected.json` now carries two suites: a representative set (seeded stratified sample; gate = major ≤ 20%) and a zero-tolerance hard-case suite (`hard_case: true`; ANY major blocks the flip). Previously all known-hard cases could fail inside a passing 20% budget.
- **`must_be_generic` (F13 measurement).** High-spread generic utility clusters can demand asymmetric matching: "Breadcrumb Muted Text" vs acceptable "Muted Text" now FAILS (extra qualifiers = over-specialization) where the symmetric fuzzy match accepted it.
- **`max_confidence`** per case — inflated confidence now actually counts as minor (the docstring claimed this; the code never checked it).
- **`meta {corpus, eval_version, seed}`** — the eval is a versioned pilot gate, not a permanent benchmark; the report echoes provenance.
- **Authoring workflow.** New dev-only tool (`node packages/cli/dist/eval-authoring-cards.js` — deliberately NOT a CLI command) emits authoring cards showing the SAME context the labeler sees (tokens, `pickSamples` code snippets, occurrence + file-spread, DESIGN.md pointer), from a seeded stratified sample plus forced hard-case IDs. It refuses to write inside the public repo: cards and expected.json embed pilot-project code, and cluster_ids themselves are dictionary-recoverable content hashes — both stay private, referenced via absolute `--eval` path.

Schema is backward-compatible: existing expected.json files evaluate exactly as before (all-representative, no hard cases). 25 new tests.

### Added — DRIFT-REPORT.md emitter (Tool 2 beta, B-2c)

When `coherent cluster` finds a project `DESIGN.md` (auto-detected at project root, or passed via `--design <file>`), it now additionally writes `DRIFT-REPORT.md` next to the main output:

- States where DESIGN.md was detected.
- Lists the top 20 detected code clusters by occurrence count (stable IDs, safe to reference in issues).
- Explicitly defers semantic comparison: **"Semantic comparison deferred — manual review required."**

**Conservative by design (codex consult 2026-05-11, Q6 — locked):** v0 does NO automated matching of clusters against free-form DESIGN.md prose. Mixed-language design docs vs class strings is too fragile; a wrong "covered / not covered" verdict is worse than no verdict. "No false-confidence claims" is a tested invariant. Closes the B-2 arc (B-2a #112 → B-2b #113 → B-2c); subsystem ADR: `docs/wiki/ADR/0009-coherent-scan-subsystem.md`.

### Added — `coherent cluster --llm` (Tool 2 beta, B-2b)

Sonnet 4.6 labels cluster signatures into human-readable, design-system-style names. Drops into the producer slot of the existing serializer — deterministic and LLM paths emit the same `LabeledCluster[]` shape.

```bash
coherent scan ~/code/some-laravel-app
coherent cluster B1-EVIDENCE.json                          # deterministic (default)
coherent cluster B1-EVIDENCE.json --llm                    # LLM labeling (opt-in, paid)
coherent cluster B1-EVIDENCE.json --llm --yes              # skip cost prompt (required in CI)
coherent cluster B1-EVIDENCE.json --llm --strict-llm       # fail if any cluster falls back
coherent cluster B1-EVIDENCE.json --llm --eval expected.json  # rerunnable QA gate
```

> **LLM labeling is OPT-IN (`--llm`), not default.** Reverted from default-on after the
> first real eval run (2026-07-11, 109-file Blade app, 1077 clusters, ~$2.26): the gate
> came back `BLOCKED` (2/23 pass). On inspection the labels were mostly *correct* — the
> failure was a **miscalibrated eval**, not bad labeling: `acceptable_labels` were authored
> from token signatures alone while the LLM labels from code context, and exact-string match
> punished benign phrasing variance. `eval.ts` match is now fuzzy (superset + token-Jaccard
> ≥ 0.6), but the gate stays conceptually blocked until ground truth is authored from the
> same context the LLM sees. Separately, an on-by-default *paid* operation is a cost footgun —
> opt-in is the right CLI default regardless. Flip back to default-on only once a valid eval
> passes major ≤ 20%. See IDEAS_BACKLOG (eval-methodology + label over-specialization findings).

**Codex pre-implementation consult (10 Qs + 4 add-ons) drove the design:**

- **Stateless chunked calls** with 2 inline exemplars. No conversation state — every chunk is independently retryable and cacheable.
- **Token-budget chunking** (50 clusters soft cap, 45K input tokens / chunk, 60K hard cap). Fixed-count splits broke when an `inline_classes` cluster had 80+ tokens × 3 long snippet samples.
- **3-attempt repair ladder** per chunk: full → full-repair (with itemized missing/extra/dup/invalid sub-context) → subset-repair on the still-unresolved IDs → deterministic fallback at confidence 0.35.
- **Project-local cache** at `.coherent/cache/labels.json`. Key = `{cluster_id, signature_hash, prompt_version, model_id, design_hash}`. Any drift invalidates. No global cache — labels are project-contextual.
- **Cost banner** before the first SDK call: cache hit/miss split, chunk count, estimated input/output tokens, dollar estimate using Sonnet pricing ($3/$15 per MTok). CI without `--yes` fails loudly; never spend money silently.
- **Strict output schema** via Anthropic tool_use. `human_label` (required, 2-60 chars, no trailing period), `confidence` (required, [0,1]), `suggested_role` (optional, lowercase `dot.case`). No controlled vocabulary in v0 — not enough taxonomy evidence.
- **`temperature: 0`, exact `MODEL_ID = 'claude-sonnet-4-6'` pin.** Cache stability beats prettier labels. Provenance lives in cache sidecar + summary line; the `LabeledCluster` interface stays locked.
- **Thin provider seam.** `LabelProvider` interface + single Anthropic implementation.
- **Privacy preflight (Q11).** Detect-and-warn for obvious secrets/PII (emails, JWT, AWS keys, `api_key=...`) before sending. No auto-redaction — silently mangling context degrades label quality without a loud signal.
- **Stability test (Q13).** Two cache-disabled runs over the same evidence produce identical labels.
- **Mixed-source on partial failure (Q12).** Deterministic fallback at 0.35 confidence for clusters the LLM cannot label, unless `--strict-llm` is set.
- **Rerunnable eval (Q10).** `--eval <expected.json>` scores major (wrong label) vs minor (wrong role only). Gate: major >20% blocks flipping `--llm` to default; major+minor >35% requires prompt revision.

**Cost anchor:** ~1000 clusters → 20 calls × ~37K input each ≈ $2.20 input + $0.75 output → **~$3 per full run** on a 100-file Blade codebase.

**99 new tests, 2276 total passing.** Covers all three repair attempts, cache hit/miss, design-hash invalidation, strict-llm path, and SDK-throws recovery.

**Deferred to follow-ups:**

- Promotion of cluster errors to `CoherentError` slots E009/E010.
- `coherent scan --cluster` flag piping scan → cluster in one command.
- Global cache, controlled role vocabulary, majority voting, Anthropic token-counting API, multi-provider config (codex Q-cuts).
- ~~ADR-0009~~ — shipped with B-2c (`docs/wiki/ADR/0009-coherent-scan-subsystem.md`).
- ~~B-2c DRIFT-REPORT.md emitter~~ — shipped (see above).

---

## [0.19.0] — 2026-05-07

### Added — `coherent extract` (Tool 1, beta) + F11 click-guard validator

This release closes Week 1 of the URL-extract initiative (Tool 1) and ships F11, the highest-confidence next item from the 2026-05-06 anti-slop benchmark gap-analysis.

**1. `coherent extract <url>` — Tool 1 beta (PRs #90 → #102)**

Extract atmosphere from any live URL into DESIGN.md tokens. Three-tier hero detection, deterministic token normalizer, optional semantic LLM pass.

```bash
coherent extract https://stripe.com
coherent extract https://larevoltosa.es --settle-ms 1500
coherent extract https://figma.com --semantic --out design.md
```

- **Bootstrap (#90):** url-extract package + 3-tier hero scoring + Zod schema + design-md serializer + 5 codex review iterations on SSRF hardening (DNS resolve guard, redirect interception, IPv6 v4-mapped, subresource block, host-resolver-rules pin against DNS-rebind, IANA IPv4 special-range coverage, h1 visibility).
- **Token normalizer (#91):** OKLCH ΔE merge + px/ms canonicalization. Collapses near-duplicate colors and nearly-identical durations into single canonical tokens.
- **HTML fixtures (#92):** hand-crafted regression coverage so structural changes can't silently regress hero detection.
- **robots.txt (#93):** honored before navigation. Override flag for tests.
- **Semantic LLM pass (#94):** optional `--semantic` flag adds role inference + voice + density via Claude. ANTHROPIC_API_KEY required.
- **UX polish (#95):** `--out -` writes JSON to stdout, `.md`/`.markdown` extension auto-renders DESIGN.md, hero text truncated in human summary.
- **Tier 2 hero refinement (#99-#102):** topmost bias for Tier 2 candidates, z-N labels for non-layer roles, dedup heading scale entries that match body size, DOM-depth penalty for deeper candidates. Net: hero detection stable across 5-site dogfood gate.
- **`--settle-ms <ms>` flag (came in via #104 squash):** opt-in extra wait after `networkidle` for Lottie/fade-in heavy sites where animations kick off opacity:0→1 transitions AFTER networkidle. Default 0 = no behavior change. Recommended 1000-2000 for animation-heavy targets. Includes `parseSettleMs` helper with strict integer parse (codex P3 fix).

**2. F11 — `BUTTON_NO_DISABLED_ON_MUTATING` validator (#108)**

New validator rule at `severity: 'error'` (gen-time AI fix loop kicks in via the PR #106 promotion pattern). Detects mutating buttons missing `disabled={...}`:

- **Signal A:** inline async onClick — `<Button onClick={async () => ...}>`
- **Signal B:** submit button in a form-onSubmit page — `<Button type="submit">` + page contains `onSubmit={...}`

Skip rules: `variant="link"`, `asChild`, already-disabled, explicit `data-no-disable-needed` opt-out. Tag scanner walks brace/string depth so JSX expressions like `onClick={() => x > 0}` don't truncate captured attrs (the v0.13.10 corruption hazard documented in `quality-validator.ts:2455`).

`INTERACTION_PATTERNS` LOADING STATES section rewritten from soft prose to HARD RULE with two canonical patterns (`useTransition` + local pending flag). Empirical driver: 2026-05-06 stratified n=3 benchmark scan found **0 instances** of `disabled={...}` across 171 .tsx files in 3 generated apps — every form submit, every async-onClick action shipped without click-guard. Pure prose constraint didn't override AI's bias toward concise output; validator enforcement is the proven mechanism.

11 unit tests cover both signals + each skip case + lowercase `<button>` + balance-guard edge case.

### Fixed

- **Multi-page rail routing (#105):** `isMultiPageRequest` now matches domain-specific app types (dispatcher, scheduler, tracker, manager, monitor, etc.) and structural founder-brief signals (`Core entities:`, `Primary workflows:`). Pre-fix: 2/4 stratified benchmark prompts (logistics + clinic) routed to single-page modification rail and produced 1 dashboard instead of full multi-page workflow apps. Post-fix: same logistics prompt produces 17-20 pages.
- **Severity promotion (#106):** `NO_EMPTY_STATE`, `NO_H1`, `STUCK_ON_SELECTION` promoted from warning to error. Validator detected; generation ignored. Empirical proof on fresh 20-page logistics-dispatch generation: NO_EMPTY_STATE 12 pages → 0, NO_H1 7 pages → 0, STUCK_ON_SELECTION 3 pages → 0. 22 retry-fixes triggered, all succeeded.
- **Banned-names regex shape (#104):** Pre-fix `BANNED_NAMES_RE` required entire quoted string to BE the name. JSX text like `<p>Product Manager, TechCorp</p>` slipped through (TechCorp inside text content, not a quoted prop). Now matches anywhere with word boundaries. Expanded list: DataCorp, CloudCorp, CloudCo, TechFlow, TechCo, ProSync, Acme Inc/Co variants.

### Wiki

- **PJ-013** (multi-page bug), **PJ-014** (severity promotion), **PJ-015** (F11 click-guard) added to PATTERNS_JOURNAL.
- **R7, R8, R9** (anti-slop benchmark harness, structured anchor contract, reference retrieval), **F11, F12, M18** added to IDEAS_BACKLOG. F11 marked resolved this release.
- New memory entry `feedback_benchmark_methodology.md` codifies the n≥3 stratified + codex challenge pattern that surfaced PJ-013 / PJ-014 / F11.

### Test count

- v0.18.0: 2078 passing.
- v0.19.0: 2124 passing (+46 across the release: +13 settle-ms setup, +4 banned-names, +15 multi-page, +3 severity, +11 F11).

## [0.18.0] — 2026-05-03

### Added — DESIGN.md output artifact + @-syntax for explicit shared-component reference

Two competitive-positioning gaps closed in one cycle. See [ADR-0008](../docs/wiki/ADR/0008-design-md-output-artifact.md) for the strategic context (CDM vs Aura.build + Refero Styles).

**1. DESIGN.md** — every successful `coherent chat` now writes a `DESIGN.md` file in the project root. Human-readable markdown summary of the project's design system: atmosphere, color tokens (light + dark), typography scale, spacing, radius, voice profile, shared components, pages.

Why: a dev opening the repo three months later can grasp the system in one read instead of cross-referencing `coherent.config.ts` + `globals.css` + `coherent.components.json`. The file is portable — paste it into any AI tool as a design seed (the pattern Refero ships their curated brand exports as).

```markdown
# My App — Design System

> Generated by Coherent Design Method v0.18.0.

## Atmosphere
**Editorial calm — serif headlines, generous whitespace**
| Aspect | Value |
| Background | warm-stone |
...

## Shared Components
| ID | Name | Type | Description |
| CID-001 | Header | layout | Top header with logo + nav |
| CID-002 | PricingTable | section | Three-tier pricing card grid |
```

Best-effort write — never blocks the chat flow if it fails.

**2. `@-syntax`** — `coherent chat` now recognises `@<component-name>` and `@CID-XXX` references in the user message and pins those shared components with a stronger "MUST USE" directive in the AI prompt.

```bash
coherent chat "build a pricing page using @PricingTable + @TestimonialGrid"
coherent chat "regenerate landing with @CID-001 header"
```

Resolution priority: exact CID match (case-insensitive) → exact name match (case-insensitive) → fall back to existing keyword-match behaviour with an inline warning. The infrastructure (`SharedComponentsRegistry.findSharedComponent` already accepted CID + name) was already in place — this surfaces it to the prompt layer.

### Files changed

```
packages/cli/src/utils/design-md.ts          NEW
packages/cli/src/utils/design-md.test.ts     NEW   15 tests
packages/cli/src/utils/at-syntax.ts          NEW
packages/cli/src/utils/at-syntax.test.ts     NEW   23 tests
packages/cli/src/commands/chat.ts            wired both
docs/wiki/ADR/0008-design-md-output-artifact.md  NEW
TODOS.md                                     T9 added (URL import deferred)
packages/{core,cli}/package.json             0.17.19 → 0.18.0
docs/CHANGELOG.md
QUICK_REFERENCE.md
```

### Verified

- 1784 tests passing (was 1746 + 38 new)
- TypeScript clean (cli + core)
- Prettier clean
- Build clean (`npm run build`)
- Wiki audit: 0 errors
- Smoke-tested rendered DESIGN.md output (~2KB markdown for example config)
- Smoke-tested @-syntax resolution + unresolved fallback

### Strategic context

This release closes two of three "Selective Competitive Close" cherry-picks from the 2026-05-03 CEO plan vs Aura.build (166k users, multi-page AI builder) and Refero Styles. The third (atmosphere visual gallery) lives in the landing repo (`getcoherent.design`) and ships separately. The fourth (URL import for style seeding) is deferred to TODOS.md as T9 pending dogfood signal on the first three.

Explicit non-goals for this cycle: visual editor, community marketplace, multi-editor adapter parity. See ADR-0001 for the full strategic frame.

---

## [0.17.8] — 2026-04-29

### Fixed — `coherent update` now force-regenerates overlay on same version

Previously `coherent update` bailed early with "Project is already up to date" when project version equaled CLI version. This broke a real workflow: between patch publishes within the same SemVer version (e.g., v0.17.5 → v0.17.6 → v0.17.7), templates change but project versions stay aligned with CLI versions, so users had no way to pull template fixes without manually editing the version field.

Now: when versions match, `coherent update` still regenerates the platform overlay (layout, viewer pages, docs, recommendations, API routes) and refreshes `.cursorrules` / `CLAUDE.md`. Migrations and the version stamp are skipped (nothing to migrate to). Version-mismatch path unchanged.

Success message reflects state:
- Versions differ → `Project updated: vX → vY`
- Versions match → `Project refreshed at vX`

### Files changed

```
packages/cli/src/commands/update.ts   ─ remove same-version bail-early, conditional migration step
docs/CHANGELOG.md
packages/{core,cli}/package.json   ─ 0.17.7 → 0.17.8
```

### Verified

- 1746 tests passing
- TypeScript clean
- Landing repo: `coherent update` from v0.17.7 → v0.17.8 ran end-to-end, regenerated 20 overlay files, layout now has correct centered attribution

---

## [0.17.7] — 2026-04-29

### Tightened — attribution footer cramped vertically and centered

User feedback on v0.17.6: bottom padding too large, attribution should be centered, GitHub chip should sit inline with author name (not justify-between).

Fixes:
- **Padding**: `pb-8 lg:pb-10` → `pb-4 lg:pb-5`
- **Top spacing**: `pt-5` → `pt-4`
- **Layout**: `justify-between` → `justify-center`, all elements (Coherent Design Method · by Sergei Kovtun + GitHub chip) on one centered row
- GitHub chip: smaller (`px-2 py-1` from `px-3 py-1.5`, 12px Octicon from 13px)

Bottom of every viewer page now reads tight and balanced.

### Files changed

```
packages/core/src/generators/templates/design-system/design-system-layout.ts
docs/CHANGELOG.md
packages/{core,cli}/package.json   ─ 0.17.6 → 0.17.7
```

---

## [0.17.6] — 2026-04-29

### Moved — viewer attribution from sidebar to content footer

v0.17.5 placed the attribution block ("Coherent Design Method · by Sergei Kovtun" + GitHub chip) inside the sidebar footer, below version and generated metadata. User feedback: it competed with the existing meta block and felt cramped.

Moved to the bottom of the main content column instead. Now sits in a horizontal layout below `children`, with a top border separating it from page content:

- **Left**: "Coherent Design Method · by [Sergei Kovtun](https://github.com/skovtun)"
- **Right**: GitHub chip with proper Octicon (replaces the success-dot indicator) and external-link arrow → links to the repository

This placement gives the attribution proper breathing room and a logical reading order — the user finishes the page content, then sees who built the tool.

### Files changed

```
packages/core/src/generators/templates/design-system/design-system-layout.ts   ─ moved attribution block
docs/CHANGELOG.md
packages/{core,cli}/package.json   ─ 0.17.5 → 0.17.6
```

### Verified

- 1746 tests passing
- Smoke regen: attribution renders in main column footer, sidebar back to clean version + generated only

---

## [0.17.5] — 2026-04-29

### Fixed — viewer feedback after v0.17.4 ship (4 user-reported issues)

#### 1. Footer attribution restored

Earlier viewer versions credited the author + linked the GitHub repo. v0.17.0 redesign dropped both. Restored in the sidebar footer below version/generated metadata:

```
Coherent Design Method
by Sergei Kovtun
[● github · coherent-design-method]
```

The chip uses the `success` token for its status dot and links to the GitHub repository.

#### 2. Shared Components — Name primary, ID secondary, description full

In v0.17.4 the table had Name in muted gray and ID in primary color, even though Name was the actual click target. Inverted hierarchy. Now:

- **Name** uses `font-medium text-primary` — the link styling matches the action
- **ID** uses `text-muted-foreground/70` mono — quiet identifier
- **Name moved to first column** so the click target leads
- **Description column no longer truncates** (`max-w-xs truncate` dropped) — full text visible

#### 3. Shared component detail — section header heights fixed

`shared-components-pages.ts` was missed in the v0.17.3 `SectionLabel` `mb-2` strip — its `SectionLabel` definition still carried the bottom margin, so `USED IN` and `SOURCE` headers sat unusually tall (extra 8px below the label inside an already-padded wrapper). Stripped here, headers now match every other Card in the viewer.

#### 4. Shared component detail — visual preview added

The detail page previously showed only `USED IN` + `SOURCE` blocks — no rendered preview of the actual component. Now adds a `PREVIEW · IN CONTEXT` block at the top: a 420px iframe rendering one of the pages where the component is used (auto-picks the first non-layout, non-dynamic route from `usedIn`). Layout components like Header/Footer appear on whatever page is embedded; widgets like StatCard appear on their host page.

The header includes an "open in new tab" link to view full-screen.

### Files changed

```
packages/core/src/generators/templates/design-system/design-system-layout.ts        ─ footer attribution
packages/core/src/generators/templates/design-system/shared-components-pages.ts      ─ ID/Name swap + mb-2 strip + iframe preview
docs/CHANGELOG.md
packages/{core,cli}/package.json   ─ 0.17.4 → 0.17.5
```

### Verified

- 1746 tests passing
- TypeScript clean
- Smoke regen: all DS routes 200, shared detail pages render iframe preview cleanly

---

## [0.17.4] — 2026-04-29

### Polished — viewer feedback after v0.17.3 ship (3 user-reported issues)

#### 1. Color page — dark cells get a dark surface

In v0.17.3 the dark hex column lived on the same light card surface as the light column, with only the swatch itself being dark. Felt off — the dark column should READ as dark.

Fix: dark hex buttons now wrap in `.dark bg-background` with their own border, so each row visually communicates "this side is the dark theme." Light/dark column visual contrast restored.

#### 2. Sidebar — icons + subtle bg + counts everywhere applicable

Three changes to the left rail:

- **Subtle muted/30 background** — sidebar now sits on `bg-muted/30` instead of `bg-background`, so it differentiates from the white content area without going to inverted-rail.
- **Icons on all 6 main groups** — Lucide-style 14px stroke-1.5 SVG icons:
  - Foundations → stack/layers
  - Base Components → box
  - Shared Components → blocks
  - Sitemap → network/page-tree
  - Documentation → open book
  - Recommendations → lightbulb
- **Counts on every group where it's meaningful** — Foundations shows child count (4: Color, Typography, Spacing, Voice), Base/Shared Components show live counts, Sitemap shows page count from config. Documentation and Recommendations don't show counts (single-page references).

#### 3. Documentation + Recommendations rewritten — purpose-explicit, useful

Honest assessment first: in v0.17.3, both pages were written in the legacy `text-2xl font-bold` style and had unclear purpose. Documentation re-rendered tokens already on the live viewer. Recommendations had a one-line empty state that didn't explain when or how recommendations get added.

**Documentation page (rewritten):**

- **Purpose explicit**: "A print-ready snapshot of every component and token in this design system. Use to hand off to a designer, attach to a PR, or archive a release."
- **Print button** at top-right that calls `window.print()`. ⌘P also works.
- **Project meta header** — name / version / component count / token count in a 4-column dl block.
- **v0.17 typography** — `SectionLabel` pattern, `text-[28px] font-medium`, semantic spacing. Matches the rest of the viewer.
- **Components table** uses the same column style as the live viewer.
- **Color tokens** with dark column wrapped in `.dark bg-background` (consistent with the Color page redesign).
- **Footer cross-links** to Live viewer + Sitemap.
- **Print-only header** with project name + version + date for the PDF cover.
- Dropped: "How to work" + "Project structure" sections — those are CLI-onboarding info that belongs in README/docs site, not in the project's design-system docs.

**Recommendations page (rewritten):**

- **Better empty-state** explains exactly what gets added here, when, and what kinds of issues:
  - 4-category grid (Accessibility / Layout / Consistency / Copy) with one-line hint per category.
  - Numbered "How recommendations appear" — 4 steps from `coherent check` → markdown file → page renders.
  - Dashed-border sample card showing what real output looks like (3 sample H2 sections + bullets).
- **Live state** shows count + last-updated date in the header.
- **Better markdown renderer** — handles \\\`\\\`\\\` code blocks (was skipped), \\\`inline code\\\`, **bold**, and groups consecutive bullets into proper `<ul>` lists.
- **v0.17 typography** matched throughout.
- Source filepath surfaced (\`recommendations.md\` in project root) so users know where to edit/delete entries.

### Wiring fix

`coherent update` now also runs `ProjectScaffolder.generateDocsPages()` so docs + recommendations templates refresh on every update (previously only `regenerate-docs` command did this — meaning docs/recs pages stayed stale until users explicitly ran that subcommand).

### Files changed

```
packages/core/src/generators/templates/design-system/design-system-layout.ts   ─ icons + counts + bg-muted/30
packages/core/src/generators/DesignSystemGenerator.ts                          ─ Color page dark surface
packages/core/src/generators/ProjectScaffolder.ts                              ─ Docs + Recommendations rewrites
packages/cli/src/commands/update.ts                                            ─ wire generateDocsPages into update
docs/CHANGELOG.md
packages/{core,cli}/package.json   ─ 0.17.3 → 0.17.4
```

### Verified

- 1746 tests passing
- TypeScript clean
- Smoke project regenerated (via `regenerate-docs`): all 6 DS routes 200, no client errors

---

## [0.17.3] — 2026-04-29

### Fixed — viewer feedback after v0.17.2 ship (8 user-reported issues)

User reviewed v0.17.2 live and surfaced 8 issues. All addressed in this patch.

#### Bugs

**1. Foundations group collapsed when on Voice page.** Voice lives at `/design-system/voice` but is a child of Foundations (whose `routePrefix` is `/design-system/tokens`). `isGroupActive` only checked the prefix, so the group didn't auto-expand. Fix: `isGroupActive` now also returns true if any child link in the group matches the current pathname.

**2. "All components" always selected when viewing a specific component.** The overview link `/design-system/components` was matched via `startsWith`, so on `/design-system/components/badge` both "All components" AND "Badge" lit up. Fix: nav children now use **exact** path match, not prefix match. Overview links are only active on their exact route.

**3. Dropdowns/Selects clipped inside Preview blocks.** Component showcase Preview/Variants/Sizes blocks used `overflow-hidden` to clip the rounded card corners. That also clipped any dropdown menu, popover, or select content that opened beyond the block. Fix: dropped `overflow-hidden` on those blocks; rounded corners preserved via `rounded-t-md` on the inner header instead.

#### UX consistency

**4. Inner content padding still too wide.** `max-w-[1024px]` left big horizontal margins on wide displays. Bumped to `max-w-[1280px]` — content area is now 256px wider, less empty air on the sides without losing the readable column constraint.

**5. Inconsistent section header heights.** Some headers (Card-rendered) sat taller than others (inline-rendered) because the `SectionLabel` component had a `mb-2` margin-bottom that added 8px inside Card headers. Stripped `mb-2` from all `SectionLabel` definitions — parent containers control spacing now.

#### Polish

**6. Voice page unclear "what is this code, how to control it?"** Replaced the empty-state with a 3-section explainer:

- **What is Voice?** — concept ("the writing style your product uses everywhere") with a concrete example of what drifts without it ("Get Started Today!" / "Amazing Features").
- **How to set Voice** — numbered 3 steps: (1) add `voice` block to `design-system.config.ts`, (2) run `coherent update`, (3) generate copy.
- **What each field does** — definition list for `tone` / `ctaStyle` / `copyRules` / `avoidWords` / `transparencyRules` with examples.

Plus a copy-paste-ready config card with the example.

**7. Sidebar count badges.** Base Components and Shared Components groups now show the live count (e.g., `BASE COMPONENTS  14`) right-aligned in the group label. Subtle, mono, low-contrast — quick scan of size without clutter.

**8. Color page redesign.** Was: two flat alphabetical lists side by side (light + dark), no semantic structure. Now:

- **Grouped by role**: Brand / Surface / Accent & UI / Status / Other. Each group has a one-line hint explaining when to use it ("Status — convey state: success, warning, error, info").
- **Side-by-side L+D in one row per token**: compare the same token across themes immediately.
- **Click-to-copy**: click any swatch to copy the hex; click the variable name to copy `var(--token-name)`. Visual feedback ("copied!") for 1.2s.
- **Bigger swatches** with subtle shadow.
- **Token counts in headers** (`brand · 4 tokens`).

### Files changed

```
packages/core/src/generators/templates/design-system/design-system-layout.ts   ─ active-state logic + counts + max-w
packages/core/src/generators/templates/design-system/component-dynamic.ts      ─ overflow fix
packages/core/src/generators/DesignSystemGenerator.ts                          ─ Voice empty-state + Color redesign + SectionLabel fix
docs/CHANGELOG.md
packages/{core,cli}/package.json   ─ 0.17.2 → 0.17.3
```

### Verified

- 1746 tests passing
- TypeScript clean
- Smoke project regenerated via `coherent update`: all DS routes 200, no client-side errors

---

## [0.17.2] — 2026-04-29

### Fixed — viewer feedback after v0.17.1 ship (4 user-reported issues)

User reviewed v0.17.1 live and surfaced 4 more issues. All addressed in this patch.

#### 1. Sidebar header reordered — brand top, Back to App below

v0.17.1 had Back to App ABOVE the brand block. User feedback: project name should sit at the top (it's the page anchor), Back to App is chrome and belongs below.

New order: brand block (project name + "Design System" subtitle) → divider → Back to App link → divider → nav.

#### 2. IA restructure — flat groups, no numbering, Voice inside Foundations

v0.17.0/v0.17.1 used 4 numbered groups (01 Foundations, 02 Components, 03 Patterns, 04 Voice). User found the numbering noisy and wanted a flatter, more semantic IA.

New structure:

```
Foundations
├── Color
├── Typography
├── Spacing
└── Voice                ← moved INTO Foundations
Base Components            ← was "Components"
└── <dynamic shadcn list>
Shared Components          ← was "Patterns"
└── <dynamic generated list>
─────────────────────       ← soft divider
Sitemap                    ← flat, no children
Documentation              ← flat
Recommendations            ← flat
```

Reasons:

- **Voice is a foundation primitive.** It governs every CTA, empty state, and copy line — same conceptual layer as Color and Typography. Material and Carbon both put Writing/Voice inside Foundations.
- **Flat tail (Sitemap/Docs/Recs)** without children — single-page references shouldn't pretend to be expandable groups. Tail sits below a soft divider for visual hierarchy without the numbering noise.
- **"Base Components" / "Shared Components"** clearer than "Components / Patterns" — describes what they actually are.

Crumbs and home page quick-links updated to match the new IA.

#### 3. Sidebar dark-mode color rethink — quiet panel, both modes

v0.17.1 used `#0a0a0a` inverted black rail in light mode and `bg-card` (project dark blue) in dark mode. User feedback: black + dark blue clash visually.

New approach: sidebar uses `bg-background` in BOTH modes with a single `border-r border-border` divider. Quiet panel, not inverted rail. Matches Geist, Primer, and Atlassian DS viewers — they all keep the sidebar in the project palette rather than fighting it with an inverted block.

Side benefit: nav items use semantic tokens (`text-muted-foreground` / `text-foreground` / `bg-muted`) instead of `text-white/55` style overrides. Cleaner CSS, theme-correct in both modes automatically.

#### 4. Reduced inner content padding

v0.17.1 used `px-5 py-8 lg:px-8 lg:py-10` on the main content wrapper. v0.17.2 tightens to `px-4 py-6 lg:px-6 lg:py-8` — less air around blocks, more density on viewer pages where users scan reference material.

### Files changed

```
packages/core/src/generators/templates/design-system/design-system-layout.ts   ─ rewrite
packages/core/src/generators/DesignSystemGenerator.ts                          ─ home cards/links + voice eyebrow
docs/CHANGELOG.md
packages/{core,cli}/package.json   ─ 0.17.1 → 0.17.2
```

### Verified

- 1746 tests passing
- TypeScript clean
- Smoke project regenerated via `coherent update`: all DS routes 200, new IA visible, sidebar uses neutral panel in both themes
- Codex pre-impl consult on sidebar color strategy + IA shape (Voice-inside-Foundations)

---

## [0.17.1] — 2026-04-29

### Fixed — viewer feedback after v0.17.0 ship (7 user-reported issues)

User reviewed v0.17.0 live and surfaced 7 issues. All addressed in this hotfix.

#### 1. Two-level navigation with dynamic component lists

v0.17.0 had only one nav level (top groups + flat subitems). Restored two-level structure:

- Top-level groups (01 Foundations, 02 Components, 03 Patterns, 04 Voice) act as headers — clickable to overview pages.
- **Active group auto-expands** to show its children. Other groups stay collapsed (no hover-only behavior — codex consult flagged that as bad discoverability).
- **Components list dynamically fetched** from `/api/design-system/config` and alphabetized — same pattern the v0.16 layout used. So `02 Components` expands to "All components" + Button, Input, Card, etc.
- **Shared blocks list** dynamically fetched from `/api/design-system/shared-components` for `03 Patterns`.
- Foundations gets static children (Color, Typography, Spacing, All tokens).
- Voice gets static children (Principles, Recommendations, Documentation).

Codex pre-impl gate quote: *"Make expansion deterministic, not hover-only. Active group should auto-expand. Every group has overview route."*

#### 2. Theme toggle moved to top-right of main content

Was buried in sidebar footer. Now lives in a sticky top header bar (right-aligned, 8×8 button with subtle border). Mobile keeps it in the same right spot alongside the menu hamburger.

#### 3. "C" logo letter removed

Brand block now shows project name + "Design System" subtitle only. The placeholder `C` letter wasn't actual branding — felt like a stub.

#### 4. "Back to App" link in sidebar

Top of sidebar, above brand, with a divider below. Subtle text-muted treatment — chrome, not part of the IA. Mobile drawer also surfaces it at top.

#### 5. Reduced content padding

`px-6 py-12 lg:px-10 lg:py-16` → `px-5 py-8 lg:px-8 lg:py-10` (~40% vertical reduction). Content breathes less; less wasted scroll on quick tasks.

#### 6. Reduced mono font usage (font-laconic pass)

Mono was scattered across nav labels, group headers, breadcrumbs, brand subtitle. Now mono is only on:
- Number prefixes (`01`, `02`)
- Version/date metadata in sidebar footer
- Code snippets in component pages

Everything else uses the project sans font: nav labels, group names, headings, breadcrumbs, brand subtitle. Codex consult: *"That directly addresses 'mixed fonts confuse' without removing the useful technical tone entirely."*

#### 7. Sidebar harmonizes with dark theme

v0.17.0 hard-coded `bg-[#0a0a0a]` for the sidebar in both modes. In dark theme this clashed with the project's actual dark `bg-background` / `bg-card` tokens (which can be any shade per project).

Hybrid strategy per codex consult:

- **Light mode**: sidebar stays `#0a0a0a` (inverted rail — distinctive, signals "design system meta-shell").
- **Dark mode**: sidebar uses `bg-card` token + project border, so it belongs to the same palette as the content area.

`dark:bg-card dark:border-r dark:border-border dark:text-foreground` does the work via Tailwind's dark-mode classes.

### Codex pre-implementation gate

Verdict: aligned with all 7 fixes. Concrete refinements applied:
- Sidebar hybrid strategy (light=raw, dark=token) instead of always-token or always-raw
- Auto-expand active group (no hover-only)
- Every group has an overview route (Foundations → /tokens, Components → /components, Patterns → /shared, Voice → /voice)
- Sort components alphabetically in dynamic list
- Back to App as chrome above the brand block, not inside the IA

### Known limitation (deferred to v0.17.2)

Font consistency across the **dynamic home page** and **tokens pages** wasn't touched in this hotfix — those routes still have heavy mono usage (eyebrows, stat labels). Sidebar layout is the chrome the user spends most time in; that's now consistent. Per-page polish ships next.

### Internal

- Tests: 1746 passing (no test changes — viewer is template content).
- Affected file: `packages/core/src/generators/templates/design-system/design-system-layout.ts` (rewritten end-to-end).

---

## [0.17.0] — 2026-04-29

### Added — `/design-system/` viewer redesign per direction doc

The viewer in every generated project gets a foundational redesign aimed at the brief: **confident, professional, comfortable, clear, easy to read.** Implementation follows the direction document at `~/.gstack/projects/skovtun-coherent-design-method/design-system-viewer-direction-2026-04-29.md` (Primer + Atlassian + Geist references).

**Layout** (`design-system-layout.ts` rewritten):
- **Permanent left sidebar** (260px) replaces the top nav. Dark even in light mode — inverted rail because it's Coherent's meta-shell, not the project's own surface.
- **Section-level numbering** in the sidebar: `01 Foundations`, `02 Components`, `03 Patterns`, `04 Voice`. Subsections alphabetized, not numbered (Cmd-F friendly).
- **Sidebar footer** carries metadata: project name, version, generated date, theme toggle. Quiet, mono, secondary text.
- **Light by default** — `bg-background` reads `#fafafa`-ish via project tokens. Dark is a toggle, not the brand.
- Mobile: sidebar collapses into a top header + slide-down menu (preserves the dark rail aesthetic).

**Home page** (`design-system-home.ts` rewritten):
- **Editorial-first**: opens with a paragraph of prose ("A working reference, not a sketch") before any preview.
- **Four section cards** matching the new IA — each card teases a top-level group with one stat and a "see ___" link.
- Component grid kept (top 9), simplified visually — one card per component with mono variant/size counts.

**Voice page** (new — `/design-system/voice`):
- Reads `config.voice` from v0.16.0 schema and renders it as a real reference page.
- **No voice configured**: shows an opt-in empty state with a copy-paste config snippet so users can configure voice in 30 seconds.
- **Voice configured**: renders tone + ctaStyle as eyebrow facts, copyRules + transparencyRules as numbered directive lists, avoidWords as red-circled chips, and a "How this reaches the AI" wiring section explaining the prompt injection.
- Coherent's superpower made visible: the voice rules shown on the page are the exact rules being injected into every `coherent chat` run.

### Three things this is NOT

Direction doc explicit "do nots", followed:
- **No default-dark mode.** Light is hospitable; dark is impressive. Reference docs need to be readable in daylight.
- **No subsection numbering.** Top-level sections numbered for orientation only; subsections alphabetized to keep Cmd-F sharp.
- **No purple gradients, glassmorphism, or AI flourishes.** The viewer is the calmest UI in any generated app — by design, this is the look Coherent exists to make impossible elsewhere.

### Wiring

- New `generateLayout()` method substitutes `{{PROJECT_NAME}}`, `{{PROJECT_VERSION}}`, `{{GENERATED_AT}}` placeholders.
- New `generateVoicePage()` method emits the voice page with the project's actual `config.voice` JSON inlined.
- Existing dynamic home (`generateDynamicHome`) preserved for runtime data fetching — left as-is for v0.17.0; full editorial replacement deferred to v0.17.1 if needed.

### Internal

- Tests: 1746 passing (no new — viewer redesign is template content, validated via build + manual review).
- Affected files: `packages/core/src/generators/templates/design-system/design-system-layout.ts`, `design-system-home.ts`, `packages/core/src/generators/DesignSystemGenerator.ts`.

### Not breaking

- Layout API surface unchanged — same routes, same children prop.
- `coherent update` regenerates layout + voice page on existing projects without touching user pages or components.
- Sidebar's inverted dark rail in light mode is opinionated visual choice; can be re-themed in a future config option if users push back.

### What ships next

Direction doc identifies open scoping questions for v0.17.x:
- Geist font: ship directly or fall back to Inter and let users opt in?
- Sidebar dark rail in light mode: visually striking but tensions "calmest UI" rule — A/B before next release.
- Pattern pages (forms, empty states): defer to v0.18.

---

## [0.16.1] — 2026-04-29

### Added — Semantic color usage notes (Rollur borrow #2)

Coherent already enforces semantic tokens (38 validators reject raw Tailwind colors). v0.16.1 closes the next gap: telling the AI **WHERE** each token belongs.

```ts
// design-system.config.ts
tokenUsage: {
  colors: {
    primary: 'Primary actions, active nav, focus rings, key links',
    muted: 'Subtle section backgrounds, inactive states, placeholders',
    border: 'Card borders, dividers, input outlines',
    // ...
  },
}
```

Surfaces:
- **Prompt injection** — appended to the color tokens block in modification prompts as `COLOR USAGE — where each token belongs:`. AI sees both hex AND intended role.
- **Token summary** in `harness-context.ts` (used by `/coherent-chat` skill rail) appends `· use for: <hint>` per color line.
- **Defaults seeded** in `minimal-config.ts` so every fresh `coherent init` ships with sensible usage notes.

Without this, AI knows "use bg-primary" but doesn't know if that's a CTA color or a hero background. Codex pre-impl gate quote: *"Validators already force semantic tokens; usage notes tell the model where to use them."*

### Codex pre-implementation gate

Pick #2 from Rollur. 0.5-1d. Spec followed:
- New `TokenUsageSchema` in `packages/core/src/types/design-system.ts` (sidecar — does NOT modify token values)
- Optional `tokenUsage` field on `DesignSystemConfig`
- Defaults seeded at `minimal-config.ts:101`
- Injected into `harness-context.ts:97` token summary
- Injected into `modification.ts` prompt builder

### Internal

- Tests: 1746 passing (+4 new — buildDesignTokensSummary with/without tokenUsage, partial usage, empty colors map).
- Sidecar metadata pattern: tokenUsage is optional and additive. Token *values* (the hex strings) are unchanged — codex was explicit: "current colors are strict hex strings, that should stay stable."

### Not breaking

- `tokenUsage` is optional on `DesignSystemConfig`. Existing projects load identically.
- Empty/absent tokenUsage produces empty prompt block — zero token cost.
- Validators behave identically — no change to Tailwind color enforcement.

### What ships next (v0.16.2 + v0.17.0)

- **v0.16.2** — surface hidden code snippets in `/design-system/components/[id]` (audit found `usageCode` generated but never rendered). 30-min quick win.
- **v0.17.0** — `/design-system/` viewer redesign per direction doc (`~/.gstack/projects/skovtun-coherent-design-method/design-system-viewer-direction-2026-04-29.md`). 3-5d. Editorial-first, Primer + Atlassian + Geist references.

---

## [0.16.0] — 2026-04-29

### Added — Voice Profile (first-class generation constraint for COPY)

Coherent had `--atmosphere` controlling visual style across pages. v0.16.0 adds the parallel for **copy**: a `voice` field on `DesignSystemConfig` that shapes every CTA label, empty state, error message, pricing line, and FAQ answer the AI generates.

```ts
// design-system.config.ts
voice: {
  tone: "confident-direct",
  ctaStyle: "imperative-action",
  copyRules: [
    "Plain English. No hedging.",
    "Numbers, dates, timelines — never 'starting from'.",
  ],
  avoidWords: ["amazing", "revolutionary", "delve", "leverage"],
  transparencyRules: [
    "Show the cost upfront. No 'request a demo'.",
    "Quiet confidence over hype.",
  ],
}
```

Injected into the modification prompt as a `## VOICE DIRECTIVE` block, sitting between `CORE_CONSTRAINTS` and design-quality rules so the AI treats it as a constraint, not flavor text. Empty/absent voice = zero token cost, AI uses its defaults.

### Why this matters

Most "AI slop" complaints don't trace to broken layouts — they trace to generic copy. "Welcome to your dashboard!" "Click here to get started." "Empower your workflow." No validator catches that today, no atmosphere constrains it.

Voice profile is borrowed from the Atlassian Design pattern (and recently surfaced in claude.ai/design's "Rollur" output): name the tone, list the rules, ban the words. Treat copy as a first-class artifact, not an afterthought.

### Codex pre-implementation gate

Verdict: **Pick #1 from Rollur** — highest leverage among 5 candidates. Quote: "Affects every generated page's copy, CTAs, labels, empty states, pricing language, and 'AI slop' feel." Codex specified the schema fields and file layout; v0.16.0 ships per spec.

### Internal

- New schema: `VoiceProfileSchema` in `packages/core/src/types/design-system.ts` (z.object, all fields optional)
- New renderer: `packages/cli/src/phase-engine/prompt-builders/voice-directive.ts` (`renderVoiceDirective(voice)`)
- Wired into `modification.ts` prompt builder between user-prefs and design-quality blocks
- Tests: 1742 passing (+11 new — empty/single-field/multi-field/edge cases for voice directive renderer)

### Not breaking

- `voice` is optional on `DesignSystemConfig`. Existing projects load with `voice: undefined` and behave identically.
- Empty voice produces empty prompt block — no token cost or behavior change for users who haven't opted in.

### What ships next (v0.16.x roadmap)

- **v0.16.1** — semantic color usage notes (Rollur borrow #2). Sidecar `tokenUsage.colors` mapping ("primary: Primary actions, active nav, focus rings"). 0.5-1d.
- **v0.16.2** — surface hidden code snippets in `/design-system/components/[id]` viewer. ~30 min quick win flagged by audit (`usageCode` exists in showcase but never renders).
- **v0.17.x** — `/design-system/` viewer redesign. Direction document at `~/.gstack/projects/skovtun-coherent-design-method/design-system-viewer-direction-2026-04-29.md`. References: Primer (anatomy), Atlassian (voice), Geist (typography). 3-5d.

---

## [0.15.5] — 2026-04-29

### Fixed — three deferred codex findings from v0.15.0-v0.15.3 review

Codex's post-ship review flagged three issues we deferred for verification. All three resolved in this release.

#### 1. agentskills.io `metadata` spec violation (v0.15.2 ship was non-compliant)

After spec verification, codex was correct. The agentskills.io specification literally states:

> The optional `metadata` field:
> * **A map from string keys to string values**

v0.15.2's nested shape `metadata.coherent.phase_engine_protocol: 2` violated this twice: nested object instead of flat map, number instead of string. Now flattened:

```diff
 metadata:
-  coherent:
-    phase_engine_protocol: 2
+  coherent_phase_engine_protocol: "2"
```

`readSkillProtocol()` now reads three locations in priority order:
1. **v0.15.5+:** flat `metadata.coherent_phase_engine_protocol: "N"` (spec-compliant)
2. **v0.15.2-v0.15.4:** nested `metadata.coherent.phase_engine_protocol: N` (legacy, non-compliant but readable)
3. **≤v0.15.1:** top-level `phase_engine_protocol: N` (pre-spec-alignment)

Existing installed skills keep working until next `coherent update` regenerates them.

#### 2. `COHERENT_HOME` → `COHERENT_TEST_HOME` rename

Codex flagged that `COHERENT_HOME=/x` resolving to `/x/.coherent` (parent + `.coherent` appendix) is the kind of semantics users would not expect — `COHERENT_HOME` reads like "the data dir". Renamed to `COHERENT_TEST_HOME` (clearly internal) so we can reserve `COHERENT_HOME` for a future user-facing override that points directly at the data dir.

Internal-only rename. No public API consumed `COHERENT_HOME`.

#### 3. Unknown `design.*` prefs keys now actually inject into the prompt

`coherent prefs set design.tone editorial` was previously stored, displayed by `prefs show`, but **silently NOT** injected into the AI prompt — only the four hardcoded keys (`style`, `density`, `avoid`, `notes`) made it through. Codex called this an accept-don't-render disconnect.

Fixed: `renderPreferencesBlock()` now iterates all `design.*` keys, rendering string values as-is and string arrays joined by commas. Non-string scalars and nested objects are still skipped (avoid leaking malformed config into prompts). Forward-compatible for fields we add later — set `coherent prefs set design.typefaces "inter, serif"` today and it appears in the next chat run.

### Internal

- Tests: 1731 passing (+5 new — flat-string metadata reader, legacy nested reader, legacy top-level reader, unknown-string-key render, unknown-array-key render, malformed-value skip).
- Affected files: `packages/cli/src/utils/claude-code.ts` (flat metadata + triple-location reader), `packages/cli/src/utils/preferences.ts` (env rename + generic render), corresponding tests.

### Not breaking

- `metadata` shape is breaking *for the spec*, not for users — installed v0.15.2-v0.15.4 skills still parse via the legacy reader. The change makes us spec-compliant where we weren't.
- `COHERENT_TEST_HOME` rename: env var was never publicly documented, only used internally for test isolation.
- Unknown `design.*` keys: behavior change is additive (more fields now reach the prompt), no existing config breaks.

---

## [0.15.4] — 2026-04-29

### Fixed — three correctness bugs flagged by codex review of v0.15.x

After shipping v0.15.0 → v0.15.3 a `/codex consult` review caught real correctness issues:

**1. Per-validator retry resolution was wrong.** `coherent journal aggregate` reported every initial validator as resolved/unresolved using the page-level `retry.resolved` flag. If a page started with `A+B` errors and ended with only `B`, the old code reported A as unresolved too — polluting the "AI failed to self-fix" list with already-fixed validators. Fixed by checking each initial type against `finalErrors`: a validator is resolved when its type no longer appears post-retry.

**2. `coherent prefs set` falsely reported success on write failure.** `writePreferences()` returns `false` on permission denied / disk full / read-only home, but `setPreference()` and `clearPreferences()` ignored the return value, and the CLI command printed "Set" regardless. Now the helpers return `{ prefs, written }` and the CLI surfaces a red error message + exit code 1 when the write fails.

**3. Missing tests for v0.15.1 + v0.15.0 edge cases.** v0.15.1 explicitly shipped with manual smoke only (per its CHANGELOG entry — codex called this out as exactly where a regression test should have been added). Extracted `aggregateRetries(retries)` from `journalAggregateCommand` to a pure exported function, then added unit tests covering the codex-flagged scenarios:
- `aggregateRetries` with empty input
- Single resolved retry
- Single unresolved retry
- **Mixed initial/final** — A+B initial, only B final → A resolved, B unresolved (the exact codex-described case the v0.15.4 fix targets)
- Same validator across multiple pages
- Deduplication of same type within one retry entry

### Codex review highlights (deferred to v0.15.5)

Codex also flagged three issues we'll address in a follow-up release:

- **agentskills.io spec strictness on `metadata`.** Our `metadata.coherent.phase_engine_protocol: 2` may violate the spec's "string-to-string map" rule. Need to verify the spec literally before changing — the v0.15.2 path is the documented Hermes/Anthropic interpretation, but a pure spec read may require flattening to `coherent_phase_engine_protocol: "2"`.
- **`COHERENT_HOME` env var semantics.** Currently `COHERENT_HOME=/x` resolves to `/x/.coherent`. Users would expect `COHERENT_HOME` = the data dir directly. Rename to `COHERENT_TEST_HOME` or centralize as `getCoherentHome()`.
- **Unknown `design.*` keys accept-don't-render.** `coherent prefs set design.tone editorial` is stored and shown but silently NOT injected into the prompt. Either restrict accepted keys to the supported set, or render unknown scalars generically in the prompt block.

Plus a data-shape concern: `qualityRetries.page` is a display name — should also include `route`, `operation` (`add-page`/`update-page`) for collision-free aggregation.

### Internal

- Tests: 1726 passing (+7 new — 6 aggregateRetries scenarios + 1 setPreference write-failure surfacing).
- Affected files: `packages/cli/src/commands/journal.ts` (extract aggregateRetries, fix per-validator resolution), `packages/cli/src/utils/preferences.ts` (return write-success bool), `packages/cli/src/commands/prefs.ts` (surface write failure), corresponding tests.

### Not breaking

- Public `journal.aggregateRetries` is new (additive).
- `setPreference` / `clearPreferences` return type changed `Preferences` → `{ prefs, written }`. Callers in this repo were the only consumers; external callers would notice — but these helpers were undocumented, so the practical risk is zero.
- `RetryAggRow` interface exported for unit-test inspection.

---

## [0.15.3] — 2026-04-29

### Added — `coherent prefs` user design preferences

Local preference store at `~/.coherent/preferences.json`. Auto-injected into every `coherent chat` AI prompt as a "USER DESIGN PREFERENCES" block, so AI generation respects your taste across runs without re-stating them every prompt.

```bash
coherent prefs set design.style "minimalist, monochrome, editorial"
coherent prefs set design.density compact
coherent prefs set design.avoid "purple gradients, marketing hero layouts"
coherent prefs set design.notes "lean toward serif body type"
coherent prefs show
coherent prefs clear design.density
coherent prefs clear  # wipe all
```

The injection is unconditional but empty when no prefs are set — zero token cost for users who haven't configured anything. Block lives between CORE_CONSTRAINTS and DESIGN_QUALITY in the prompt, so user preferences override the defaults but stay subordinate to the foundational rules.

### Codex pre-implementation gate

Codex consult (2026-04-29) recommended this simpler local store **instead of** integrating Honcho (the dialectic user-modeling service from plastic-labs). Honcho is heavier than the use case warrants: hosted Postgres+pgvector dependency, AGPL-licensed server, and a privacy concern (user prompts → hosted unless self-hosted). For "remember Sergei prefers minimalist + monochrome" a local JSON file solves 80%+ of the value with zero infrastructure.

Honcho remains a candidate for v0.16+ if implicit cross-session preference discovery becomes important.

### Forward compatibility

Schema is `{ version: 1, design: { style?, density?, avoid?, notes?, ...other } }`. Unknown `design.*` keys round-trip unchanged so future fields land without a migration. Comma-separated values for `style` and `avoid` parse into arrays automatically.

### Internal

- Tests: 1719 passing (+15 new — store r/w, parsing, clear-by-key, render-to-prompt-block, forward-compat unknown keys, malformed-JSON tolerance, env override for test isolation).
- New files: `packages/cli/src/utils/preferences.ts`, `packages/cli/src/commands/prefs.ts`, `packages/cli/src/utils/preferences.test.ts`.
- Affected: `packages/cli/src/index.ts` (command registration), `packages/cli/src/phase-engine/prompt-builders/modification.ts` (prompt injection).

### Not breaking

Net-new feature. Existing projects unaffected. `coherent chat` runs identically when no preferences are configured.

---

## [0.15.2] — 2026-04-29

### Added — agentskills.io format compliance for `coherent-chat` skill

Coherent's `/coherent-chat` skill now follows the [agentskills.io](https://agentskills.io/specification) Agent Skills standard. The standard is supported by Claude Code, GitHub Copilot, Hermes Agent, and OpenAI's Skills (beta) — meaning a properly-formatted skill is portable across tools instead of Claude-Code-specific.

**SKILL.md frontmatter changes:**

```diff
 ---
 name: coherent-chat
-description: Coherent Design Method skill — generate multi-page UI from a prompt inside Claude Code.
-phase_engine_protocol: 2
+description: Generate and modify Coherent Design Method Next.js UIs by driving the Coherent CLI phase rail. Use in a Coherent project when asked to build, generate, add, update, or remove pages/components without a direct API key.
+license: MIT
+compatibility: Requires coherent CLI on PATH, Node 18+, filesystem read/write, shell or terminal execution, and a Coherent project root. Optimized for Claude Code; portable to other agents that follow the agentskills.io standard with equivalent shell/file tools.
+metadata:
+  coherent:
+    phase_engine_protocol: 2
 ---
```

Top-level unknown keys (like the old `phase_engine_protocol:`) violate strict agentskills.io validators. Moving the field under `metadata.coherent.*` is the spec-clean home for vendor-specific extensions. `description` was expanded to include "when to use it" guidance per the spec recommendation.

### Backwards compatibility

`readSkillProtocol()` now reads both locations: prefers `metadata.coherent.phase_engine_protocol` (new) but falls back to top-level `phase_engine_protocol:` (legacy ≤v0.15.1) for one release. Existing installed skills keep working until the next `coherent update` regenerates them in the new shape.

### Codex pre-implementation gate

Codex consult verdict: **Align Now** — the skill was already 90% compliant, format compliance is 0.5-1d work. Concrete distribution upside:
- **Claude Code:** already works.
- **GitHub Copilot:** explicitly supports `.claude/skills` and `.agents/skills`.
- **Hermes Agent:** advertises agentskills.io compatibility, scans external dirs.
- **OpenAI / ChatGPT Skills:** beta support follows Agent Skills.

### Internal

- Tests: 1704 passing (+5 new — metadata.coherent location, legacy backwards compat, license/compatibility/description/name spec-required fields).
- Affected files: `packages/cli/src/utils/claude-code.ts`.

### Not breaking

The frontmatter shape changed but the dual-location reader keeps installed skills working. The new shape is what fresh `coherent init` / `coherent update` writes; old installed skills auto-upgrade on next `coherent update` or are read in legacy mode.

---

## [0.15.1] — 2026-04-29

### Fixed — `coherent journal aggregate` now renders retry telemetry on chat-only projects

v0.15.0 shipped quality retry telemetry but the new `coherent journal aggregate` retry section was hidden on projects that had only run `coherent chat` (no `coherent fix --journal` sessions). The command early-returned on missing fix-sessions before reaching the retry rendering at the bottom.

Fixed by reorganizing the function to read both data sources upfront, then bail only when BOTH are empty. Fix-sessions section now skips silently when empty; retry section always runs if `.coherent/runs/*.yaml` has any `qualityRetries` data.

### Verified

End-to-end on `/tmp/coh-v14.4-smoke/smoke` after fresh `coherent chat`:
- `.coherent/runs/2026-04-29T17-12-57Z.yaml` populated with `qualityRetries: [Comments page, BUTTON_AS_CELL_NO_VERTICAL_LAYOUT, attempts: 1, resolved: false]` ✓
- Confirmed AI failed-to-self-fix signal — exactly the highest-value insight codex predicted

### Internal

Tests: 1699 passing (no new tests — 4-line fix verified by manual smoke). Affected file: `packages/cli/src/commands/journal.ts`.

---

## [0.15.0] — 2026-04-29

### Added — Quality retry telemetry (Phase 1 of self-improving loop)

The `coherent chat` retry loop already pressures the AI to fix validator errors before write. Until v0.15.0 that pressure left no trace — we knew the final validator state but not the retry dynamics that produced it. v0.15.0 captures the missing signal: which validators triggered retries, how many attempts each took, which pages converged cleanly, which shipped with residual errors.

**New `RunRecord.qualityRetries` block** (written to `.coherent/runs/<timestamp>.yaml`):

```yaml
qualityRetries:
  - page: "calendar"
    pageType: "app"
    attempts: 2
    resolved: false
    initialErrors:
      - type: "BUTTON_AS_CELL_NO_VERTICAL_LAYOUT"
        count: 2
    finalErrors:
      - type: "BUTTON_AS_CELL_NO_VERTICAL_LAYOUT"
        count: 1
```

Captured in both retry sites (`add-page` + `update-page`) inside `applyModificationRequest`. Only emitted when initial errors existed (clean-from-the-start pages produce no entry).

**Extended `coherent journal aggregate`** to surface retry signal alongside the existing `fix-sessions` analysis:

- **Top validators needing AI retry** — sorted by page count, with average attempts and resolution rate
- **Validators AI failed to self-fix** — pages where retry maxed out without resolving (highest-signal PJ candidates: AI knows the rule but cannot apply it)

### Codex pre-implementation gate

Plan went through `/codex consult` before any code change. Verdict: **GO with scope tightening**. Codex pushed back on three things:

1. **Phase 1 = capture only, no re-injection.** Auto-editing CORE_CONSTRAINTS is risky. Building the data layer first means we can review patterns before deciding if/how to feed them back into prompts.
2. **No raw snippet capture.** Privacy-conscious default — we record validator type + count + page type, not user prompts or generated code excerpts.
3. **Per-project storage only.** No `~/.coherent/learnings.jsonl` global file in v1. Reuse existing `.coherent/runs/*.yaml` as the storage substrate.

Estimate: 6-8 hours. Actual: ~1 hour, primarily because the telemetry hooks slot into existing retry loops cleanly.

### Not included (deferred to Phase 2)

- Auto-editing CORE_CONSTRAINTS or generating a `learned-constraints.ts` sibling file
- Prompt re-injection of captured patterns
- Global cross-project storage
- `coherent journal reflect` — convert retry telemetry into PJ-NNN draft skeletons

These ship after Phase 1 produces enough captured data to evaluate which patterns are worth re-injecting.

### Internal

- Tests: 1699 passing (+8 new — 3 run-record YAML rendering, 5 parseRunRetries cases including unresolved + multi-entry)
- Affected files: `packages/cli/src/utils/run-record.ts`, `packages/cli/src/commands/chat/modification-handler.ts`, `packages/cli/src/commands/chat.ts`, `packages/cli/src/commands/journal.ts`, `packages/cli/src/apply-requests/types.ts`

### Not breaking

`qualityRetries` is an optional field on `RunRecord`. Older readers tolerate missing fields per the existing additive-evolution policy. New runs include the block; old runs do not — `coherent journal aggregate` skips runs that lack it without complaining.

---

## [0.14.4] — 2026-04-28

### Added — Button-as-container detection (calendar bleed + notifications stacking)

v0.14.3 left two visual bugs unfixed in dogfood-v13: notifications page items stacked on top of each other (avatar + multi-line content overflowing the default `h-9` shadcn Button), and calendar event labels bleeding across grid columns (cell built as a `<Button>` without `flex-col`). Both are CVA inheritance: shadcn `Button` defaults to `inline-flex items-center justify-center gap-2 whitespace-nowrap h-9`. When AI generates row/cell wrappers as `<Button>` and forgets the override, content collapses into a 36px row.

Two new validators (severity: error):

- **`BUTTON_AS_ROW_NO_HEIGHT_OVERRIDE`** — `<Button>` inside `.map()` with avatar/img/`size-10`/`items-start`/`py-3-6`/`p-3-6` signals but no `h-auto` / `min-h-*` / `size-*` / `h-[*]` override. Notifications, comments, search-results pattern.
- **`BUTTON_AS_CELL_NO_VERTICAL_LAYOUT`** — `<Button>` inside `.map()` with `min-h-[*]` and 2+ direct child divs OR `events.map(...)` but no `flex-col`. Calendar/grid cell pattern.

One new conservative auto-fix:

- **`BUTTON_AS_CELL_NO_VERTICAL_LAYOUT`** auto-fix — only fires when calendar markers (`calendar` / `isToday` / `setMonth` / `days.map` / `events.map`) are present. Inserts `flex-col items-start justify-start min-w-0 text-left` into the existing className. Mutates inline className strings only — `className={varName}` arrays need manual fix.

CORE_CONSTRAINTS gained a "BUTTON AS CONTAINER RULES" section: use domain primitives (`SidebarMenuButton`, `TabsTrigger`) for nav; if you must use `Button` as a row/cell wrapper, override the CVA defaults explicitly (`h-auto`, `flex-col items-start`, `min-w-0`, `whitespace-normal`).

The earlier sidebar guidance in CORE that said `Button variant="ghost"` was reframed to `SidebarMenuButton` — it had been silently contradicting `shadcn-provider.ts:153` which already said never to use `Button` for sidebar nav.

### Codex pre-implementation gate

Plan went through `/codex consult` before writing any validator. Codex caught the contradiction with native-button rules at `design-constraints.ts:149/191`, tightened the validator scope (don't key on broad "multi-line content"; key on Avatar/img/size-10/items-start/py-3-6 for row, `min-h-[*]` + 2+ child divs OR `events.map` for cell), and recommended detection-first with conservative auto-fix only. Verdict: **Go, With Scope Tightening**.

### Verified

End-to-end on `/tmp/dogfood-v13/`:
- `calendar/page.tsx:204` — fires `BUTTON_AS_CELL_NO_VERTICAL_LAYOUT` ✓
- `notifications/page.tsx:266` — fires `BUTTON_AS_ROW_NO_HEIGHT_OVERRIDE` ✓
- `tasks/page.tsx:232` — fires `BUTTON_AS_CELL_NO_VERTICAL_LAYOUT` ✓

Initial regression: validator missed the calendar case because the page built `cellClasses` as a const array and passed `className={cellClasses}`. Tag-only scan didn't see `min-h-[92px]`. Fixed by scanning the whole `.map()` block scope (bounded by `</Button>`), not just the Button tag.

### Internal

- Tests: 1691 passing (+15 new — 5 row, 4 cell, 3 autofix, 2 CORE_CONSTRAINTS, 1 const-array regression).
- Affected files: `packages/cli/src/utils/quality-validator.ts`, `packages/cli/src/agents/design-constraints.ts`.

### Not breaking

Two new validators fire on real bugs that were previously silent. Existing projects may surface new errors — intended behavior, fix per the validator message.

---

## [0.14.3] — 2026-04-28

### Fixed — false positive in `BUTTON_NO_VARIANT_IN_MAP`

Real dogfood after v0.14.2 surfaced a false positive: `landing/page.tsx` flagged with `BUTTON_NO_VARIANT_IN_MAP` at line 139. Investigation showed the `<Button>` at line 139 was a single CTA, NOT inside any `.map()` callback. The `.map()` block in landing was at line 50 and ended at line 60 — 79 lines before the flagged Button.

Root cause: v0.14.1's validator regex was unbounded — `[\s\S]*?<Button` is lazy but has no end-anchor, so it captured the nearest `<Button>` after the `.map(` keyword regardless of whether the Button was actually inside the callback body.

```regex
# v0.14.1 (broken):
.map\s*\(\s*(?:\([^)]*\)|[a-zA-Z_$][\w$]*)\s*=>\s*[\s\S]*?<Button\b[^>]*?>

# v0.14.3 (bounded):
.map\s*\(\s*(?:\([^)]*\)|[a-zA-Z_$][\w$]*)\s*=>\s*[\s\S]*?(?=<\/Button>|<\/li>|<\/div>|\)\s*[},])
```

The v0.14.2 autofix already used the bounded approach — that's why it correctly skipped landing while v0.14.1 validator still complained. v0.14.3 unifies validator with autofix logic.

### Verified

End-to-end on actual `/tmp/dogfood-v13/` pages:
- `calendar/page.tsx` — silent (was autofixed by v0.14.2)
- `notifications/page.tsx` — silent (was autofixed by v0.14.2)
- `settings/page.tsx` — silent (was autofixed by v0.14.2)
- `landing/page.tsx` — silent ✓ (v0.14.1 false positive fixed)

After upgrading to v0.14.3, `coherent check` should show 0 `BUTTON_NO_VARIANT_IN_MAP` errors on this project.

### Internal

- Tests: 1676 passing (+1 new — regression test reproducing the landing/page.tsx false positive pattern: .map() block followed by separate `<Button>` CTA in different section).
- Affected file: `packages/cli/src/utils/quality-validator.ts` (validator regex tightened with bounded lookahead).

### Not breaking

Validator becomes MORE accurate — strictly fewer false positives. Real violations still caught. Users seeing fewer errors after upgrade is the intended behavior.

---

## [0.14.2] — 2026-04-28

### Added — auto-fix for `BUTTON_NO_VARIANT_IN_MAP`

v0.14.1 added the validator (severity: error) but no auto-fix. v0.14.2 dogfood found the bug class wider than expected — 4 violations across calendar, notifications, settings, landing pages in one project. Manual fix per page is mechanical busywork.

`coherent fix` (and the post-generation auto-fix step that runs inside `coherent chat` / `/coherent-chat`) now inserts `variant="ghost"` after `<Button` when the validator's pattern matches:

```diff
- <Button onClick={...} className="hover:bg-muted">
+ <Button variant="ghost" onClick={...} className="hover:bg-muted">
```

Verified end-to-end:
- Calendar (line 204) — validator fires before, autofix inserts variant, validator silent after.
- Notifications (line 266) — same.

### Why `variant="ghost"` (not "outline" or "default")

Most mapped Button usage is list rows / cell wrappers (calendar cells, sidebar nav, notification items). For that context, `ghost` is the correct base: hover-only feedback, transparent default, conditional `bg-accent` for active state. The remaining ~20% of cases (filter toggles wanting `variant={isActive ? 'default' : 'outline'}`) need manual review after autofix — they're rare enough that biasing to `ghost` is the right default.

### Internal

- Tests: 1675 passing (+5 new — autofix unit tests covering bare insertion, existing-variant skip, standalone Button skip, attr preservation, validator-after-autofix-silent).
- Affected file: `packages/cli/src/utils/quality-validator.ts` (autofix step 7b in `autoFixCode`).
- End-to-end real-page verification continues to be standard practice for visual sanity layer changes.

### Not breaking

Auto-fix is additive — runs as part of existing `autoFixCode` flow, only fires when the v0.14.1 validator pattern matches. Users who deliberately set `variant="default"` on mapped buttons (rare — usually unintended) keep their explicit choice.

---

## [0.14.1] — 2026-04-28

### Fixed — caught the actual #1 visual bug class (post-v0.14.0 dogfood)

User ran `coherent check` after upgrading to v0.14.0. The three new validators (STUCK_ON_SELECTION, CALENDAR_OVER_SELECTED, CELL_OVERFLOW_NO_CONTAIN) were **silent on the broken Calendar and Notifications pages** that v0.13.x dogfood reproduced. Investigation revealed the actual broken pattern was different from what the v0.14.0 heuristics modeled:

```jsx
{items.map(item => (
  <li>
    <Button
      type="button"
      onClick={...}
      className="hover:bg-muted/40 flex w-full ..."
    >
      {item.content}
    </Button>
  </li>
))}
```

shadcn `<Button>` defaults to `variant="default"` which sets `bg-primary text-primary-foreground`. The className doesn't override the variant — it only appends. So every mapped Button renders solid brand color (Calendar: 35 day cells solid blue; Notifications: every list item solid blue). The constraint at `design-constraints.ts:218` already says "NEVER use Button without variant='ghost'" but AI ignored it.

v0.14.0 STUCK_ON_SELECTION searched for literal `bg-primary` strings in className — finds nothing because the bg comes from the variant DEFAULT (invisible to text matching).

### Added

- **NEW validator `BUTTON_NO_VARIANT_IN_MAP`** (severity: **error**) at `packages/cli/src/utils/quality-validator.ts`. Flags `<Button>` inside `.map()` callbacks without an explicit `variant=` prop. Verified to fire on both reproduction pages: Calendar/page.tsx line 204, Notifications/page.tsx line 266.
- **CORE_CONSTRAINTS rule strengthened** — explicit example of the broken pattern + explicit good patterns (`variant="ghost"` for list rows / cell wrappers, `variant={isActive ? 'default' : 'outline'}` for toggles). Also flagged as "the #1 generated-app visual bug class" with specific dogfood evidence.

### Why severity = error (not warning)

The other v0.14.0 validators emit warnings because false positives are possible (heuristic-based). `BUTTON_NO_VARIANT_IN_MAP` is structurally tight — finding `<Button` (uppercase, shadcn) inside `.map()` without `variant=` is a high-signal pattern with low false-positive risk. The bug class is also user-facing severe (page renders unusable). Promoting to error means `coherent check` exits non-zero, blocking flow until the user fixes — appropriate for "page is visually broken."

### Internal

- Tests: 1670 passing (+6 new — Calendar reproduction, Notifications reproduction, variant="ghost" passes, dynamic variant passes, standalone Button passes, native button passes).
- Affected files: `packages/cli/src/utils/quality-validator.ts` (1 new validator), `packages/cli/src/agents/design-constraints.ts` (1 strengthened rule), respective tests.
- Verified end-to-end: ran new validator against actual broken `/tmp/dogfood-v13/app/(app)/calendar/page.tsx` and `notifications/page.tsx` files — fired on both. Real-world dogfood validation, not just unit-test fixtures.

### Not breaking

Validator is additive — emits new error type but doesn't change existing validator behavior. Users with existing pages that violate this pattern will see new errors on `coherent check`. This is the intended behavior — those pages ARE visually broken.

### Migration note for v0.14.0 → v0.14.1 users

If `coherent check` now flags `BUTTON_NO_VARIANT_IN_MAP` on existing pages, the fix is mechanical:

```diff
- <Button onClick={...} className="hover:bg-muted">
+ <Button variant="ghost" onClick={...} className="hover:bg-muted">
```

Or via `/coherent-chat`: `add variant="ghost" to the Button inside <pageName>.tsx mapping`.

---

## [0.14.0] — 2026-04-28

### Added — Visual Sanity Layer v1

After 2026-04-27/28 dogfood revealed that AI-generated pages can compile cleanly, pass tests, pass lint — and still be visually unusable, this release adds the missing layer between code-correctness validation and user-perceived quality. Two reproducible bugs drove the design:

- **Notifications page** had every list item rendered with `bg-primary` parent. Text contrast collapsed to unreadable. Avatars rendered outside the blue blocks.
- **Calendar page** rendered half the days (5-25) solid-blue selected, with events overflowing day cells and "+2 more" labels misplaced.

Both passed every existing CI gate. v0.14.0 closes the gap with **rules + deterministic validators**.

### Constraint additions (CORE_CONSTRAINTS)

Five new layout-sanity rules in the always-injected constraint block (`packages/cli/src/agents/design-constraints.ts`):

- **Selection state scope** — highlight EXACTLY ONE item at a time. Never apply selection background to a parent that wraps a list of items.
- **Calendar today/selected cardinality** — at most ONE day cell carries today/selected styling. Conditional via `cn(isToday(day) && "bg-primary")` on the cell only.
- **Grid overflow containment** — calendar/kanban/dashboard cells must use `overflow-hidden` + `truncate` (or line-clamp) on text children.
- **Background/text contrast pairing** — `bg-primary` requires `text-primary-foreground` on children; never inherit default text colors on a colored bg.
- **List item active state** — in mapped lists, the selection indicator goes on ONE child at most; default state is "not selected"; conditional `isActive && "bg-accent"` for selection.

The rules are PROBABILISTIC prevention — AI may still violate. Three deterministic validators below catch what escapes.

### Validators added to `coherent check`

Three static validators in `packages/cli/src/utils/quality-validator.ts`. All three emit `severity: 'warning'` (additive — does not promote `coherent check` to non-zero exit, does not break user CI):

- **STUCK_ON_SELECTION** — flags unconditional `bg-primary` / `bg-accent` / `bg-secondary` / `bg-destructive` inside `.map()` callbacks where className is not threaded through `cn()` or a template literal. Catches the Notifications-style pattern where every list item ends up looking selected.
- **CALENDAR_OVER_SELECTED** — flags calendar/day-grid files (heuristic: contains `calendar` / `generateDays` / `isToday` / `days.map(`) with ≥4 unconditional `bg-primary`/`bg-accent` className occurrences inside any 60-line window. Catches the Calendar-style pattern where today-highlighting misfired.
- **CELL_OVERFLOW_NO_CONTAIN** — flags calendar/grid files that map an `events` / `appointments` / `sessions` array into cell children but never use `truncate` / `overflow-hidden` / `line-clamp-N` anywhere. Catches event-title overflow.

Heuristics are intentionally conservative (false positives acceptable as warnings, false negatives expensive). Exact patterns documented inline in `quality-validator.ts`.

### Why rules + validators, not one or the other

Codex pre-impl gate (2026-04-28) challenged the "rules first, validators later" framing: failure mode already escaped compile/lint, so probabilistic prevention alone is insufficient. v0.14.0 ships both in the same release — rules at AI-prompt time, validators at file-write time. Belt + suspenders.

### Internal

- Tests: 1664 passing (+12 new — 11 in `quality-validator.test.ts` covering STUCK_ON_SELECTION, CALENDAR_OVER_SELECTED, CELL_OVERFLOW_NO_CONTAIN positive + negative cases, plus 1 parity test verifying CORE_CONSTRAINTS contains the LAYOUT SANITY block).
- Affected files: `packages/cli/src/agents/design-constraints.ts` (5 new rules), `packages/cli/src/utils/quality-validator.ts` (3 new validators).
- Both rails (API + Skill) inherit the constraint additions automatically — `CORE_CONSTRAINTS` is shared.

### Not breaking

All three validators emit warnings, not errors — `coherent check` exit code is unchanged unless it was already failing on errors. New validator type strings are additive (downstream consumers parsing output may see new types but old types are unchanged). Constraint additions extend the AI-prompt token budget by ~600 chars / ~150 tokens (within the soft warn threshold per `scripts/check-constraint-budget.mjs`).

### Out of scope (deferred)

- framer-motion integration (Codex confirmed motion ≠ visual fix; defer until structure sanity verified)
- Atmosphere UX polish (no proven user gap; needs P5 signal)
- Auto-linking implementation (duplicates v0.13.7 hint)
- Community remix gallery (v1.0+ scope, not next-cycle)

### Parallel track

User running 5-user dogfood survey to validate P1 ("visual quality is the #1 gap"). Survey asks: last `/coherent-chat` prompt + screenshot + forced-choice "what made this unusable: visual/layout / missing functionality / wrong routing / setup friction / unclear value". Results inform v0.15.0 priority.

---

## [0.13.10] — 2026-04-27

### Fixed — two pre-existing dogfood bugs

**Bug B (HIGH severity — code corruption):** `coherent fix` step 7 (SMALL_TOUCH_TARGET auto-fix for `size="icon"` Buttons) corrupted JSX when the button had an arrow-function `onClick`. Reproduced 2026-04-27 dogfood:

```
Before: <Button size="icon" onClick={() => stepMonth(-1)}>
After:  <Button size="icon" onClick={() = className="..." > stepMonth(-1)}>
```

The regex `<...size="icon"[^>]*>` stops at the first `>`, including the `>` inside `() =>`. The className insertion landed inside the arrow body. **Wrote invalid TSX to user files** — caught by user manual edit.

Mitigation: added a brace/paren balance check on the captured `attrs` slice. If `{`/`}` or `(`/`)` are unbalanced — meaning the regex truncated mid-expression — the fix bails (returns the element untouched). The validator still flags the issue; user can fix manually. Better than corrupted output.

Tests: 2 new in `quality-validator.test.ts` pinning the corruption pattern + bail behavior.

**Bug A (medium severity — mid-flow crash):** Skill body told AI to call `coherent _phase prep page:<id>` for every plan'd page. For 1-page plans (anchor IS the only page), `pages-input.json` is absent — the prep call fails with `missing required artifact "pages-input.json"`. Reproduced in dogfood adding a single calendar page.

Mitigation: skill body markdown now explicitly states the skip rule:

> Page phase — only if `shape.hasAddPage` AND `pages-input.json` exists with non-empty `pages[]`.
> Skip rule (v0.13.10): When the plan contained ONLY the anchor page (1 add-page total), `pages-input.json` is either absent OR has empty `pages[]`. The anchor was generated in step 3 — there is nothing left to generate per-page. Do NOT run `coherent _phase prep page:<id>` in this case; it will fail with `missing required artifact "pages-input.json"`. Move directly to step 7.

Both skill body locations (slash command + `SKILL_COHERENT_CHAT` constant) updated. Test pinning the new wording.

### Internal

- Tests: 1652 passing (+3 new — 2 quality-validator, 1 claude-code).
- Affected files: `packages/cli/src/utils/quality-validator.ts` (balance check in tap-target fix), `packages/cli/src/utils/claude-code.ts` (skill body skip rule), respective tests.
- Bug B is a code-corruption fix — high priority, no debate.
- Bug A is markdown-only skill body change — soft fix, AI follows instruction.

### Not breaking

Both fixes are bug fixes — strictly safer behavior. Existing flows unchanged.

---

## [0.13.9] — 2026-04-27

### Fixed — dev server detection actually works now (v0.13.8 was a false-negative)

v0.13.8 added dev-server detection to `coherent fix` so the cache clear is skipped when `coherent preview` is running. The detection used `net.createServer().listen(port, '127.0.0.1')` and checked for `EADDRINUSE`. Reproducible miss in real dogfood: Next.js dev server binds to `::` (IPv6 wildcard) or `0.0.0.0` (IPv4 wildcard). On macOS those are different address families from the probe's `127.0.0.1`, so the bind succeeded, no EADDRINUSE, false negative — `coherent fix` cleared the cache anyway and broke the running preview.

v0.13.9 switches to a `net.connect()` probe: try to OPEN a TCP connection to `localhost:<port>`. If connect succeeds, something is listening (regardless of address family — `localhost` resolves to both 127.0.0.1 and ::1, Node tries them in order). If connect refuses (`ECONNREFUSED`), nothing is there.

- **Connect-based probe** at `packages/cli/src/utils/dev-server-running.ts`. 300ms per-port timeout. Bias to false positives still applies — timeout or non-ECONNREFUSED error treated as "in use."
- **Manual verification:** spun up `net.createServer().listen(3000, '0.0.0.0')` and confirmed connect-probe sees it. v0.13.8's listen-probe missed exactly this case.

### Internal

- Tests: 1649 passing (existing test updated to use a real listening socket — connect needs something to actually accept the SYN, not just a bound port).
- Files affected: `packages/cli/src/utils/dev-server-running.ts` rewrite.

### Not breaking

Same external surface as v0.13.8 (`--force-cache-clear` flag, warning text). Just makes the detection actually work.

---

## [0.13.8] — 2026-04-27

### Fixed — `coherent fix` no longer corrupts running dev server

Recurring bug reproduced twice in v0.13.5 + v0.13.7 dogfood: after `/coherent-chat <intent>` runs `coherent fix` as its post-apply step, the next page load on `coherent preview` (`http://localhost:3000`) returned **500 Internal Server Error**. Manual `Ctrl+C` + restart of the preview was the only recovery.

Root cause: `coherent fix` step 1 (`Cleared build cache`) does `rmSync('.next/', { recursive: true, force: true })` unconditionally. When a Next.js dev server is running, turbopack's in-memory bundler state still references files on disk; wiping `.next/` mid-run triggers ENOENT spam in the dev log AND breaks the next page load until manual restart.

- **NEW: dev-server detection** at `packages/cli/src/utils/dev-server-running.ts`. Tries to bind to ports 3000-3010 via `net.createServer().listen()`. If any is bound (EADDRINUSE), assumes a dev server is running and `coherent fix` skips the cache clear with a yellow warning.
- **`--force-cache-clear` opt-out flag** for users who really want the clear (e.g., "my cache is genuinely corrupted, restart preview after"). Documented inline in the warning message.
- **Output examples:**
  ```
  # Without dev server running (default behavior, unchanged):
    ✔ Cleared build cache

  # With dev server running on :3000:
    ⚠ Skipped cache clear — dev server detected on :3000
       turbopack rebuilds incrementally on next request. To force clear, stop the server (Ctrl+C) or pass --force-cache-clear.
  ```

### Internal

- Tests: 1649 passing (+2 new in `dev-server-running.test.ts`).
- New file: `packages/cli/src/utils/dev-server-running.ts` (38 lines).
- New flag: `--force-cache-clear` on `coherent fix`.
- Bias: false positives (skip clear unnecessarily when no server is up but port is bound by something else) over false negatives (clear while server is up). Cost of skipping when no server is running is zero — turbopack rebuilds on next request anyway.

### Not breaking

`coherent fix` default behavior is now safer when a dev server is running. Direct CLI users without a dev server see no change. The `--no-cache` flag (skip clear entirely) is unchanged. The new `--force-cache-clear` flag is opt-in.

---

## [0.13.7] — 2026-04-27

### Added — discoverability hint in skill-rail completion card

User feedback from v0.13.6 dogfood: after `/coherent-chat add a profile page`, the page existed at `/profile` but **nothing in the UI linked to it** — user had to know the URL or peek at the sitemap. Coherent's nav-items aren't append-on-add, so newly-added pages are stranded by default.

This release adds a 📍 line to the completion card that classifies the new page and emits ONE concrete next-step command. Three categories with their own template:

- **TOP-LEVEL** (single-segment route, common page name): suggests `coherent chat "add <Name> to the main nav"`
- **INTERNAL** (sub-page of an existing parent route): suggests `coherent chat "add a <Name> link to the <parent> page"`
- **DETAIL** (Next.js dynamic `[id]` / `[slug]` route): suggests `coherent chat "in <parent-list>, make each item's name link to <route>"`

The 📍 line is **skipped** when:
- No `add-page` in applied (delete, update-token, modify-component)
- User intent already specifies linking ("add a Profile page linked from /home")

For multi-page generation, the hint covers the anchor page only; the other pages get nav regen automatically.

Example for top-level:

```
Coherent · add a profile page

  ✅ Applied: 1 page (Profile) at /profile

  📍 Profile looks like a top-level page. To add it to the main nav:
     coherent chat "add Profile to the main nav"

  Preview · coherent preview (or open localhost:3000 if already running)
  Undo    · coherent undo
  Debug   · session 4f2adb (full uuid: 4f2adb4a-bec4-4760-a5b5-e67e1bc447b7)
```

### Internal

- Tests: 1647 passing (+1 new claude-code test pinning the 3 templates).
- Affected file: `packages/cli/src/utils/claude-code.ts` (skill body constants only — slash command + installed SKILL.md).
- Implementation is markdown-only (skill body instruction). AI does the classification at completion-signal time. Soft suggestion — if AI miscategorizes, user can ignore the hint and run any other command.

### Not breaking

Cosmetic skill body change. Existing flows unchanged. Stale skill bodies (no `coherent update` after upgrade) keep showing the v0.13.6 card without 📍.

### Out of scope (deferred)

Auto-linking implementation — i.e. `add-page` automatically modifies parent page or nav config to insert the link. Requires extending `ModificationRequest` schema with `linkFrom: 'nav' | 'page:home' | 'none'` field + dispatch logic. Not v0.13.7 scope. Today's hint shifts the work to the user as a one-command follow-up; future v0.14+ may auto-execute.

---

## [0.13.6] — 2026-04-27

### Changed — clarify Preview line in skill-rail completion card

The Variant E completion card (v0.13.3) shows three action rows: Preview / Undo / Debug. The "Preview · coherent preview" line was ambiguous when `coherent preview` was already running in the background — users wondered if they needed to restart it. (They don't — Next.js dev server picks up new files via HMR.)

- **Before:** `Preview · coherent preview`
- **After:** `Preview · coherent preview (or open localhost:3000 if already running)`

Both packages of skill body markdown updated (slash command + installed SKILL.md). Six total occurrences replaced via replace_all. Existing test pattern (`Preview · coherent preview` substring match) still satisfied.

### Internal

- Tests: 1646 passing.
- Affected file: `packages/cli/src/utils/claude-code.ts` (skill body constants only).

### Not breaking

Cosmetic skill body change. Existing skill rail flow unchanged. Stale skill bodies (no `coherent update` after upgrade) keep showing the old shorter line.

---

## [0.13.5] — 2026-04-27

### Changed — internal cleanup (PR2 step 1: zombie deterministic case bodies removed)

`packages/cli/src/commands/chat/modification-handler.ts` lost 6 deterministic case bodies that became unreachable after v0.12.0's apply-requests extraction. Per v0.12.0 CHANGELOG's "deferred to PR2" note, these are zombie code: the canonical path goes through `apply-requests/dispatch.ts:dispatchDeterministic`, and `applyModification` is now only reached for AI types via `dispatchAi:152`.

- **Deleted bodies:** `update-token`, `add-component`, `modify-component`, `update-navigation`, `delete-page`, `delete-component` (~180 lines).
- **Replaced with explicit throws:** each deterministic case now throws `Error("Deterministic type X reached applyModification — should route through dispatchDeterministic. Bug in dispatch routing.")`. If a future caller bypasses `applyRequests` and reaches `applyModification` with a deterministic type, the error fires loudly instead of silently running stale code.
- **Default arm preserved unchanged.** `add-layout-block` (AI type with no case body in this file) still hits the default and returns the structured "Unknown modification type" result — codex pre-impl gate caught the original blanket-default plan would have changed `add-layout-block` behavior.

File: 1344 → 1165 lines. Risk: zero by construction — the deleted bodies were unreachable per the v0.12.0 dispatch routing audit; no test referenced them.

### Internal

- Tests: 1646 passing (zero added, zero removed — confirms zombie status).
- tsc + prettier + build clean.
- This is step 1 of the PR2 structural collapse plan (`docs/plans/2026-04-27-v0.14.0-pr2-collapse-spike.md`). Steps 2-12 (helper relocation, AI-case body moves, chat.ts facade collapse, modification-handler.ts deletion) remain pending.

### Not breaking

`@getcoherent/cli` exports map (added v0.13.2) blocks deep imports into `dist/`, so internal moves are non-breaking for downstream consumers. The `applyModification` function remains exported with its same signature; only its dead code paths are gone.

---

## [0.13.4] — 2026-04-27

### Added — AI-dispatch boundary parity gate (Item 3)

Closes the parity coverage gap from v0.12.0 adversarial review. The existing `parity-gate.test.ts` covered the 6 deterministic ModificationRequest types end-to-end (on-disk + config). The 5 AI-dependent types (add-page, update-page, modify-layout-block, link-shared, promote-and-link) had no equivalent gate — meaning a future regression in `dispatchAi`'s pre-population enforcement could quietly reintroduce the v0.11.x silent-drop bug class.

- **NEW: `parity-gate-ai.test.ts` + 3 boundary fixtures.** Pin the contract for the v0.12.0 structural fix: when `applyMode === 'no-new-ai'` (skill rail), AI-dependent requests MUST throw `CoherentError E007` if the request lacks pre-populated output. Fixtures cover:
  - `add-page` without `pageCode` → E007
  - `link-shared` (NEVER pre-populatable per `dispatch-ai.ts:81-82`) → E007 always
  - `promote-and-link` (NEVER pre-populatable per `dispatch-ai.ts:84-85`) → E007 always
- **Why boundary tests, not happy-path on-disk tests.** Happy-path AI parity (e.g. `add-page` WITH pageCode → file written + manifest updated) goes through legacy `applyModification` which has heavy downstream side effects (component install, plan loading, route mapping, auto-fix, layout stripping, globals.css sync). Testing on-disk byte equivalence requires fake-AI-provider scaffolding + manifest setup. That's bigger scope and the deterministic types in `parity-gate.test.ts` already cover on-disk parity for the 6 types that don't need AI. The 3 boundary tests close the **regression-risk** part of the gap (silent drop) without that scaffolding.

### Internal

- Tests: 1646 passing (+4 in `parity-gate-ai.test.ts`).
- 3 new fixture files under `packages/cli/src/apply-requests/__tests__/fixtures/ai/`.

### Out of scope (deferred to v0.14+)

- Happy-path AI on-disk parity (add-page WITH pageCode, update-page WITH pageCode, modify-layout-block) — needs fake-AI-provider scaffolding. Will land naturally when PR2 commit #10 moves the 5 AI-case bodies into `dispatch-ai.ts` and they become self-contained.
- Real-AI corpus capture / VCR live-provider — defer until parser-drift becomes an observed problem.

---

## [0.13.3] — 2026-04-27

### Changed — skill rail log cleanup

User-visible noise reduction for `/coherent-chat` runs in Claude Code. ~30 lines of mixed UUID echoes / "Plan-only shape confirmed" / `▸ [N/M]` progress chatter / verbose `Applied:` block → clean preamble + final summary card.

- **`coherent session start --quiet`** (new flag). Stdout still emits the bare UUID; informational stderr block ("Session UUID started at TIMESTAMP", session dir, started-at) is suppressed. Errors remain on stderr. Default behavior unchanged for direct CLI users.
- **`coherent session end --quiet`** (new flag). Stdout becomes a single line `✔ Session <short> ended (<N> applied)` instead of the multi-line `Applied:` block. Run record still written under `.coherent/runs/`. Default behavior unchanged for direct CLI users.
- **Skill body (`SKILL_COHERENT_CHAT`) rewritten.** Drops the `▸ [N/M] Planning…` / `▸ [N/M] Applying delete-page to disk…` instructions — the Bash boxes themselves show what's running, the chatter was redundant. Final completion signal is now a structured card:
  ```
  Coherent · delete the Activity page

    ✅ Applied: delete-page Profile

    Preview · coherent preview
    Undo    · coherent undo
    Debug   · session 4f2adb (full uuid: 4f2adb4a-bec4-4760-a5b5-e67e1bc447b7)
  ```
  Failure path uses `❌ Failed:` and skips Preview/Undo.

### Behavior matrix

| Surface | Before | After |
|---|---|---|
| Direct `coherent session start` | UUID + verbose stderr | unchanged |
| Direct `coherent session end` | verbose `Applied:` list | unchanged |
| Skill rail (`/coherent-chat`) | ~30 lines noise + `✅ Done. Applied: ...` one-liner | tight `Bash(...)` boxes + structured card at end |

### Internal

- Tests: 1642 passing (+4 new in `session.test.ts` for `--quiet` flag, +existing `claude-code.test.ts` updated for new card format).
- New file: `packages/cli/src/commands/session.test.ts`.
- Test hook: added `_projectRoot` to `SessionStartCliOptions` and `SessionEndCliOptions` for sandboxed unit tests.

### Out of scope

The full Variant D′ design (per-phase `_phase ingest` ✓-lines, `<phase>-result.json` artifacts, `coherent session card` read-only renderer, `sessionEndMutate` vs `sessionEndRender` split, `coherentReleaseFlags.breaking` for v0.14, MIGRATION-v0.14.md) was descoped after 4 rounds of codex+adversarial pre-impl gates surfaced 14+ infrastructure issues unrelated to the actual user need (cleaner logs). The minimal v0.13.3 covers the user-facing intent; the deferred infrastructure work waits until it has its own demand.

### Not breaking

`session start` and `session end` flags are additive. Stale skill bodies (no `--quiet`) keep working with verbose output. Direct CLI users see no change. Downstream parsers of skill-rail output may need to update — see CHANGELOG entry for v0.12.0 for the same migration shape (the `▸ [N/M]` and `✅ Done. Applied:` strings are gone from the new skill body).

---

## [0.13.2] — 2026-04-27

### Fixed — three latent v0.14.0 prerequisites caught by adversarial review

After picking Variant D for skill-rail UX (Item 4), an adversarial pre-impl gate (per ADR-0007) caught three issues that would have surfaced as user-visible regressions during v0.14.0. Shipped as a patch to clear the runway before v0.14 starts.

- **`coherent update` no longer destroys customized skill bodies.** Pre-v0.13.2, `writeClaudeSkills()` unconditionally overwrote `.claude/skills/coherent-chat/SKILL.md` and `.claude/skills/frontend-ux/SKILL.md`. Anyone who customized either file lost their changes silently on every `coherent update`. v0.13.2 introduces a hash-chain lock at `.coherent/skills.lock.json` — when the file on disk matches the last canonical hash we wrote, we safely overwrite. When it doesn't match, the existing file is preserved as `.coherent/backups/skills/<skill>-SKILL-<timestamp>.md` and the new canonical is written with a warning. First `coherent update` after upgrading from v0.13.0/v0.13.1 emits one cosmetic backup notice (no lock yet exists), then is silent thereafter.
- **`package.json` exports map for `@getcoherent/cli`.** Pre-v0.13.2 there was no `exports` field, so any deep import path into `dist/` resolved by file lookup. Removing or renaming any internal module would silently break downstream consumers — even though the CLI exposes no library API. v0.13.2 adds `exports: { ".": "./dist/index.js", "./package.json": "./package.json" }` matching `@getcoherent/core`. PR2's planned commands/chat/ flatten in v0.14.0 is now technically non-breaking. **Note for downstream consumers:** if you were doing `import 'unstable/path' from '@getcoherent/cli/dist/utils/...'`, that path is now blocked. There is no public library API; use `@getcoherent/core` instead.
- **`coherentReleaseFlags` end-to-end publish path verified + documented.** Pre-v0.13.2 the v0.13.0 update-notifier expected `coherentReleaseFlags.breaking` to ship in the published package.json, but the maintainer step to add it was undocumented and unenforced — the field was missing from both v0.13.0 and v0.13.1 published tarballs (verified by inspecting the npm tarball). v0.13.2 (a) confirms `pnpm pack` preserves arbitrary top-level fields when present, (b) documents the manual injection step in `docs/runbooks/cut-release.md` Step 3a, and (c) adds a CI guard test (`packages/cli/src/utils/release-flags-schema.test.ts`) that validates schema if the field is present and enforces cli/core consistency.

### Internal

- Tests: 1638 passing (claude-code +4 lock/backup tests, release-flags-schema +6). tsc clean. Build clean.
- New file: `packages/cli/src/utils/release-flags-schema.test.ts`.
- Documentation: `docs/runbooks/cut-release.md` Step 3a (BREAKING releases only).

### Out of scope (deferred to v0.14.0)

- Skill rail Variant D streaming format. The adversarial gate also caught two non-trivial concerns about Variant D itself: (1) the runtime opt-out env var as originally written is incoherent (skill body is markdown, not code), (2) the streaming format depends on Claude Code's Bash-box rendering which has not been validated against the mockup. v0.13.2 is the prerequisites; Variant D ships in v0.14.0 alongside PR2 only after the rendering check (`/tmp/coherent-rendering-check-plan.md`) confirms feasibility.

---

## [0.13.1] — 2026-04-27

### Fixed — version-mismatch UX (E008)

Pre-v0.13.1 the CLI printed a soft warning when running `coherent chat` on a project whose `coherentVersion` was older than the CLI, then continued anyway. If the schemas differed, downstream code crashed with a cryptic generic `TypeError: Cannot read properties of undefined (reading 'sections')` mid-generation. Reproduced 2026-04-27 during real-AI manual test.

v0.13.1 makes this a hard stop at config-load time:

- **New code:** `COHERENT_E008_PROJECT_OLDER_THAN_CLI`. Throws via `CoherentError` so the v0.13.0 boundary helper renders the actionable Fix line: `Run \`coherent update\` in the project to apply the new CLI's rules and templates, then re-run \`coherent chat\``.
- **Hard stop at boundary:** error fires BEFORE any state mutation, instead of crashing partway through generation when files have already been written.
- **Docs:** entry in `docs/error-codes.md` + the `coherentReleaseFlags`-aware `update-notifier` from v0.13.0 already links typed errors to their docs page (E008 docs synced to getcoherent.design/errors/E008).

### Internal

- Tests: 1628 passing (E008 added to error registry test). tsc clean. Build clean.
- The known-issue note in v0.13.0 CHANGELOG is now closed by this patch.

---

## [0.13.0] — 2026-04-27

First published as `0.13.0-rc.1` to the `next` dist-tag for canary validation. End-to-end manual test (`coherent chat "fitness studio app..."`) on a real project under live Anthropic API succeeded: 4 pages generated, 6 shadcn primitives auto-installed, AI quality auto-fix worked (Classes: 4 errors → 0 + 9 TS errors fixed), backup saved, preview server rendered OK. Promoted to `0.13.0` stable.

### Pre-manual-testing cleanup release

Closes infrastructure gaps from v0.12.0's "known limitations" CHANGELOG section before users start manual testing. No breaking changes for end users; downstream consumers parsing skill-rail output already migrated in v0.12.0.

### Added

- **Centralized `renderCliError(err, {debug, isTty})` helper** at `packages/cli/src/utils/render-cli-error.ts`. Single rendering boundary for typed `CoherentError` errors (E001-E007) and generic Errors. Handles 4 branches: CoherentError fast-path (instanceof), CoherentError structural (cross-package boundary), generic Error (with optional stack via `COHERENT_DEBUG=1`), unknown shape (string/null/object thrown as error).
- **Wired CoherentError surfacing at 4 boundary sites**: top-level CLI catch (`index.ts` global `uncaughtException` + `unhandledRejection` traps with recursive-failure fallback), `chat.ts` chat command catch, `_phase.ts` outer catch, `phase-engine/session-lifecycle.ts:206` applier wrapper (no longer destroys typed-error context).
- **`isCoherentError()` is now actually structural** — not just instanceof. Pre-v0.13.0 the docblock claimed "structural marker" but the implementation was `instanceof CoherentError`. v0.13.0 implements an actual structural check (`name === 'CoherentError'` + code matches `/^COHERENT_E\d{3}$/` + fix is string + docsUrl is string) that survives cross-package boundaries (dependency hoisting, dual install, IPC serialization). The `instanceof` check is preserved as a fast-path for the common single-package case.
- **`docs/MIGRATION-v0.12.md`** — explicit migration doc for users upgrading from v0.11.x to v0.12.0+. Documents 6 BREAKING skill-rail message format changes with old → new regex examples. Cross-referenced from CHANGELOG top.
- **`coherentReleaseFlags` registry-metadata field** (consumed by update-notifier). Allows future releases to flag themselves as breaking + provide a domain-allowlisted migration URL. The auto-update banner uses this to differentiate non-breaking updates from breaking ones — louder formatting + migration link for breaking releases. URL allowlist pinned to `https://github.com/skovtun/coherent-design-method/` and `https://getcoherent.design/` to defeat supply-chain phishing via compromised registry record.
- **Update-notifier banner routes to STDERR on non-TTY** (CI logs, redirected output, automation pipes). Pre-v0.13.0 it always went to stdout, polluting structured-stdout contracts. TTY mode unchanged — banner stays inline above command output where users see it.

### Changed

- **`publish.yml` workflow** — added dist-tag detection. Pre-release tags (`vX.Y.Z-rc.N`, `-beta.N`, `-alpha.N`) publish to `next` dist-tag instead of `latest`. Without this, RC validation strategy was structurally impossible — every published version overwrote `latest` and broke users on the previous stable.
- **Update-notifier cache write is now atomic** — `writeFileSync(tmp) + renameSync(tmp, final)` instead of direct `writeFileSync`. Pre-v0.13.0, parallel `coherent` invocations could corrupt the cache JSON (interleaved writes), causing the banner to silently stop appearing for ~24h until next refresh.

### Internal

- **Adversarial-review pattern proven AGAIN.** The plan went through codex consult (caught Item 5 scope-creep, renamed "real-AI smoke", split items), then a fresh-context adversarial subagent caught 7 critical issues codex missed: existing `update-notifier.ts` (Item 1 was reinventing existing code), `publish.yml` workflow gap (RC strategy was impossible), 3 CoherentError destruction sites, cache write race, supply-chain attack surface in registry-sourced URLs, npm unpublish 72h policy is wrong (`download_count > 1` cannot be unpublished after 24h). All 7 either fixed or deferred to user-supervised work with explicit rationale.
- **Tests:** 1627 passing + 9 todo (up from 1612 in v0.12.0). New: 13 render-cli-error tests + 4 update-notifier tests for breaking-flag handling.
- **Carried forward to v0.14.0:** PR2 structural collapse (delete zombie deterministic case bodies in `modification-handler.ts`, move 5 AI-case bodies to `dispatch-ai.ts`, chat.ts facade collapse). Codex flagged Item 5 as 8-12h scope on its own — split out of v0.13.0 cleanly.
- **Deferred to user-supervised next session:** chat pipeline smoke with real-AI corpus (needs `ANTHROPIC_API_KEY_CANARY`), skill-rail UX polish (BREAKING for downstream — needs visual review of prototypes).

### Known issues — flagged for v0.13.x patch

- **Project version mismatch shows warning, not hard stop.** When `coherent chat` runs on a project created with an older CLI version, the CLI prints `⚠ Project is older than CLI` and continues. If the project's config schema diverged, downstream code crashes with a cryptic generic `TypeError: Cannot read properties of undefined (reading 'sections')`. Should be a `CoherentError` (e.g., `E008_PROJECT_OLDER_THAN_CLI`) with `fix: 'coherent update'` and immediate exit so v0.13.0's surfacing helper renders the actionable Fix line. Reproduced 2026-04-27 during manual end-to-end test. Workaround: run `coherent update` whenever you see the warning.

---

## [0.12.0] — 2026-04-26

### apply-requests extraction — both rails now share one dispatch path

The v0.11 line shipped 6 hotfixes (0.11.0 → 0.11.5) over 24 hours, every one patching a different symptom of the same architectural drift: the skill rail (`/coherent-chat`) and the API rail (`coherent chat`) had diverged implementations of how to apply `ModificationRequest` types. Every dogfood session uncovered another place where the skill rail handled a subset of cases differently — silent drops, missing destructive guards, divergent error messages, format inconsistencies. Codex audit (2026-04-25) confirmed it was a parity-drift CLASS, not a bug list.

v0.12.0 fixes the class structurally. `packages/cli/src/apply-requests/` is a new top-level peer service that owns the `ModificationRequest` dispatch contract for BOTH rails. The 6 deterministic request types route through one shared `dispatchDeterministic`. The 5 AI-dependent types route through `dispatchAi` with an enforced `applyMode: 'with-ai' | 'no-new-ai'` contract — the skill rail's no-AI mode now throws `COHERENT_E007` on un-pre-populated AI requests instead of silently dropping them (the v0.11.3 bug class).

This is the long-deferred ADR-0005 delivery. Originally accepted in v0.9.0, never finished. The 6 v0.11.x hotfixes were what motivated finishing it.

### Added

- **`packages/cli/src/apply-requests/`** (~2700 LoC, 7 source files + 5 test files + 6 fixture JSONs):
  - `types.ts` — `ApplyMode`, `ApplyRequestsContext`, `ApplyResult` interfaces
  - `managers.ts` — ported `applyManagerResult` (was duplicated across both rails)
  - `pre.ts` — pre-apply helpers: `runGlobalsCssPreflight`, `loadProjectHashes`, `createPreApplyBackup`, `resolveKnownRoutes` (codex F-pattern fix for known-routes drift)
  - `parse.ts` — `parseRequests` pipeline: `applyDefaults` + PJ-009 destructive-intent guard + per-request normalize-and-coerce-refusal in one structured-result helper
  - `dispatch.ts` — `dispatchDeterministic` for 6 types: `update-token`, `add-component`, `modify-component`, `update-navigation`, `delete-page`, `delete-component`
  - `dispatch-ai.ts` — `dispatchAi` for 5 types with `applyMode` gate: throws `COHERENT_E007` in `'no-new-ai'` mode when an AI-dependent request lacks pre-populated `pageCode` / `layoutBlock`
  - `post.ts` — post-apply helpers: `updateFileHashes`, `syncManifestMetadata`, `createPostApplyBackup`
  - `index.ts` — `applyRequests(requests, ctx, mode)` entry point; per-request routing through `dispatchDeterministic` / `dispatchAi`
- **`COHERENT_E007_NO_AI_REQUIRES_PREPOPULATION`** in `errors/codes.ts` — fires when skill rail (`'no-new-ai'`) gets an AI-dependent request without pre-populated output. Structurally kills the v0.11.3 silent-drop bug class. Documented in `docs/error-codes.md`.
- **6 deterministic fixtures** under `apply-requests/__tests__/fixtures/deterministic/*.json` — JSON I/O contracts the parity-gate test asserts against. Add a fixture when you add a request type.
- **Integration + parity-gate tests** — `integration.test.ts` (4 tests) covers multi-request orchestration; `parity-gate.test.ts` (7 tests) loads each fixture and runs through `applyRequests`. Pinned contract that future changes can't drift from.
- **84 new tests** across the apply-requests test suite. Total: 1611 passing + 9 todo (1620). Up 84 from v0.11.5.

### Changed

- **API rail (`commands/chat.ts:980-983`)** now calls `applyRequests(normalizedRequests, ctx, 'with-ai')` instead of inline `for (req of ...) await applyModification(...)`. Result shape unchanged so all surrounding result handling needs zero changes. Same for the linked-page auto-scaffold loop at `chat.ts:1156` — `applyModification` import dropped from `chat.ts` entirely; only `apply-requests/index.ts` calls it now (transitively through `dispatchAi`).
- **Skill rail (`phase-engine/appliers.ts:createModificationApplier`)** now calls `applyRequests(handled, ctx, 'no-new-ai')` instead of running its own inline 5-case switch (lines 215-262 — gone). Removed 110 lines of skill-private duplicates: `applyManagerResult`, `applyDeletePage`, `applyDeleteComponent`. The applier function body collapses from ~140 lines to ~25 lines.
- **5 message-format assertions** in `phase-engine/__tests__/appliers.test.ts` updated to match the shared `dispatchDeterministic` format. Skill rail's old `delete-page: Transactions ✓` → API rail's `Deleted page "Transactions" (/transactions). ...`. Behavioral equivalence preserved, just the message strings reformatted to one canonical shape.

### ⚠ BREAKING — skill-rail message format

The skill rail's `createModificationApplier` (used by `/coherent-chat` via Claude Code) previously emitted concise `<verb>-<type>: <name> ✓` strings. Post-v0.12.0 it emits the full canonical `dispatchDeterministic` strings, which match the API rail format. If any downstream skill consumer (custom Claude Code skill, automation that parses CLI output) regex-matches the old shape, it will silently stop matching:

| Operation | Old skill format | New shared format |
|---|---|---|
| delete-page | `delete-page: Transactions ✓` | `Deleted page "Transactions" (/transactions). Nav updated. Run \`coherent undo\` to restore.` |
| delete-component | `delete-component: CID-009 ✓` | `Deleted shared component "FeatureCard" (CID-009). Pages importing it will break — regenerate them with \`coherent chat --page X "remove FeatureCard usage"\`.` |
| update-token | `update-token: colors.light.primary ✓` | `Updated token colors.light.primary from #X to #Y` |
| add-component | `add-component: CtaButton ✓` | `Registered component CtaButton (cta-button)` |
| modify-component | `modify-component: <id> ✓` | `Updated component <name> (<id>)` (or specific failure message) |
| delete-page (root refusal) | `refusing to delete root page` | `Refusing to delete the root page (/). If you really want this, edit design-system.config.ts manually.` |

If you parse these strings, update your patterns. The new format is canonical and stable going forward — both rails produce it.

### Drift class killed

Six codex audit drifts collapsed:
1. **Destructive pre-parser drift** — both rails now share `parse.ts:parseRequests` (PJ-009 guard runs identically)
2. **Normalization drift** — same `normalizeRequest` for both rails through `parse.ts`
3. **Validation/autofix divergence** — moved to dispatch layer; rails behave identically
4. **Known-routes drift** — `resolveKnownRoutes(dsm)` reads full config; skill rail no longer misses routes from prior chats
5. **Manual-edit hash protection drift** — both rails will share `pre.ts:loadProjectHashes` (call-site migration is PR2)
6. **Backup parity** — both rails have access to `pre.ts:createPreApplyBackup` + `post.ts:createPostApplyBackup`

The structural fix for the silent-drop bug class:
- Pre-v0.12.0 skill rail: AI-dependent request with no pre-populated output → silently dropped (no signal)
- v0.12.0 skill rail: same input → throws `COHERENT_E007` immediately. Producer-side bug surfaces loudly at the first phase that fails to fill in deterministic output.

### For Maintainers

- `commands/chat/modification-handler.ts` (1344 lines) stays intact this release as the AI-case delegation target. PR2 (`chat.ts` facade extraction) physically moves the 5 AI-case bodies (~880 lines) into `dispatch-ai.ts` and reduces modification-handler to a re-export. Held back from v0.12.0 to keep the surface area reviewable.
- Bisect-friendly: 11 commits, each with vitest green at HEAD. Each commit independently revertable.

### Adversarial review — known limitations carried into v0.12.0

A pre-merge adversarial subagent review (2026-04-26) caught 3 INFORMATIONAL gaps and 5 CRITICAL findings beyond what `/plan-eng-review` and `/codex consult` had identified at planning stage. The cheap fixes shipped in this release; the structural ones are queued for PR2:

**Shipped in v0.12.0 (post-review fixes):**
- `add-layout-block` was in the type union but in NEITHER `DETERMINISTIC_TYPES` nor `AI_TYPES` — would silently produce `{success:false}` instead of throwing E007 in `'no-new-ai'` mode. Added to `AI_TYPES` as never-pre-populatable so the gate fires loudly even on this unimplemented type. Test added.
- `modify-component` parity-gate fixture had a too-loose regex (`"not found|Component"`) that would match hypothetical regression messages containing the literal English word "Component". Tightened to the canonical `"Component <id> not found"` shape.
- This BREAKING CHANGE callout for the skill-rail message format change.

**Deferred to PR2 (with rationale):**
1. **Zombie deterministic case bodies in `modification-handler.ts`.** The 6 deterministic cases still live there as a second copy alongside `dispatch.ts`. Current call sites only hit `applyModification` for AI types, but no compile-time check enforces "only AI types reach me." Risk: future contributor adding a new caller of `applyModification` gets the legacy bodies, not the shared ones. PR2 will physically delete the 6 deterministic case bodies + replace with `default: throw new Error('only AI types post-v0.12.0')`.
2. **Test coverage gaps.** No integration test exercises (a) the API rail loop with `parseModification`-produced requests, (b) skill-rail E007 boundary (currently caught by partition guard before applyRequests sees AI-type), (c) the second `applyModification` call site at `chat.ts:1156`, (d) `CoherentError` propagation (no `instanceof CoherentError` branches in any caller — `.fix` and `.docsUrl` are silently lost).
3. **No end-to-end smoke test with a real AI provider.** Only unit/integration tests pin behavior; the `coherent chat "build me X"` E2E path is unverified post-extraction. Smoke test for the API rail's full delegation chain requires a fake AI provider in tests — queued for PR2.
4. **`anySuccess` heuristic for `dsm.save()` in skill rail applier.** Works today; latent footgun if a future deterministic case returns `success:true` but shouldn't trigger persistence. Documenting now; revisiting in PR2.

These limitations do NOT block v0.12.0 — they trace to the deliberate "wrap-now / move-later" split the GSTACK eng-review accepted. The structural extraction lands now; the layer-hygiene completion is PR2.
- Drift-gate fixtures (`apply-requests/__tests__/fixtures/deterministic/*.json`) are the canonical contract for the 6 deterministic types. When you change `dispatchDeterministic`, expect to update fixtures. When you add a request type, add a fixture in the same commit.
- ADR-0005 (chat.ts as facade over runPipeline) — `shipped_in` field in the ADR header now lists `[0.9.0, 0.12.0]`. PR1 of the ADR landed; PR2 (chat.ts collapse to ~150 lines) is in flight.

## [0.11.5] — 2026-04-26

### Two skill-rail UX paper-cuts: invisible "Done" + opaque stale-lock recovery

v0.11.4 dogfood (`/coherent-chat delete the Activity page`) shipped the right-shape orchestration but exposed two visible UX issues:

1. **Completion signal unreadable.** The skill body emitted `✅ Done. Applied: delete-page Activity. Run \`coherent preview\` to see it.` Claude Code renders inline-code (text wrapped in backticks) as gray-on-light. On the highlighted ✅ Done plate that styling collapses to invisible — user could not see the recovery command in the very moment they needed it.
2. **Stale-lock recovery opaque.** When a session crashed mid-flow (permission gate, network hiccup, agent abandon) the lock persisted and the next `coherent session start` failed with `❌ Another coherent session is active (lock age: 145s)` and a fix message saying `coherent session end <uuid>` — literal `<uuid>` placeholder. The dogfood agent recovered by manually `ls .coherent/session/` to find the right UUID. v0.11.5 puts the actual UUID in the error.

### Fixed

- **Both skill bodies (`packages/cli/src/utils/claude-code.ts`)** — completion signal section rewritten to mandate plain text (no backticks) on the ✅ Done line. Claude Code's inline-code styling on a highlighted plate is unreadable; the signal carries the recovery command at the exact moment the user needs it. Plain text wins. Examples updated to use `Preview: coherent preview` instead of `Run \`coherent preview\` to see it.`
- **`acquirePersistentLock` (`packages/cli/src/utils/files.ts`)** — when the persistent lock is held, the error's `fix` field now embeds the active session UUID looked up from `.coherent/session/<uuid>/`. Pre-v0.11.5 the message said `coherent session end <uuid>` literally; v0.11.5 says `coherent session end 4f2adb4a-bec4-4760-a5b5-e67e1bc447b7 --keep` — copy-pasteable. Most-recent dir wins on ties (the one most likely blocking right now). Falls back to `<uuid>` placeholder + `ls .coherent/session` hint when no session dirs exist (orphan lock).

### For Maintainers

- 3 new tests in `files.test.ts`: UUID embedded when one session dir exists; most-recent-mtime wins on multiple; placeholder fallback on orphan lock. Total: 1530 passing + 9 todo (1539). Up 3 from v0.11.4.
- Both UX paper-cuts caught in the same dogfood session that proved v0.11.4 worked. Pattern: each iteration finds smaller and smaller drifts. The v0.11 line is now 5 hotfixes deep — we're in the long tail of polish.
- The deeper architectural question (`/plan-eng-review` of Option A/B/C: continue parity-engine pattern vs collapse skill rail to thin wrapper) is in flight independently. v0.11.5 fixes don't presume which option wins — both work regardless.

## [0.11.4] — 2026-04-25

### Skill-rail orchestration drift — `[1/6]` lies + spurious "Error" lines

v0.11.3 dogfood (`/coherent-chat delete the Profile page`) showed three UX problems even though the underlying applier worked correctly:

1. The skill body printed `▸ [1/6] Planning…` — but plan-only ops only need 2 phases (plan + apply). The hardcoded counter was lying about the workflow shape.
2. Anchor prep ran unconditionally and exited code 1 with `❌ anchor prep failed: anchor: missing required artifact "anchor-input.json"`. The skill agent then guessed at runtime to skip anchor / extract-style / components — correct guess but it shouldn't be a guess.
3. No structured "done" signal. Long log, user uncertain if it's safe to run `coherent preview`.

Codex `/codex consult` audit (572k tokens, 2026-04-25) confirmed the same parity-drift class as v0.11.3 — applied to phase-execution coverage instead of request-type coverage. The skill body was hardcoded for the v0.9 full-add-page workflow; nothing communicated session shape from plan ingest down to the orchestrator.

### Added

- **`SessionShape` interface + `computeSessionShape` pure helper (`packages/cli/src/phase-engine/phases/plan.ts`)** — explicit orchestration shape with fields:
  - `requestTypes: string[]` — sorted unique list (diagnostics + tests)
  - `hasAddPage: boolean` — gates anchor / extract-style / components / page phases
  - `hasOnlyNoAiRequests: boolean` — true when every request is in `{delete-page, delete-component, update-token, add-component, modify-component}`; the modification applier handles them deterministically without AI
  - `phases: SessionPhaseName[]` — explicit ordered list, drives the dynamic `[N/M]` counter
  - `needsFix: boolean` — gates the post-apply `coherent fix` invocation; for plan-only ops fix is noisy and risks mutating unrelated state
- **`session-shape.json` artifact** — plan ingest writes it after the requests artifact. Single source of truth for the skill body's branching decisions. Codex audit explicitly recommended a separate artifact (rather than overloading `modification-requests.json`) so applier input and orchestrator input stay cleanly separated.

### Changed

- **Both skill bodies (`packages/cli/src/utils/claude-code.ts`)** updated — slash command body (`COMMANDS['coherent-chat.md']`) and installed body (`COHERENT_CHAT_SKILL_BODY`) now share identical conditional flow:
  - Read `session-shape.json` after plan ingest (new "Step 2.5" section).
  - Steps 3–6 (anchor / extract-style / components / page) marked "only if `shape.hasAddPage`".
  - Step 8 (`coherent fix`) marked "only if `shape.needsFix`".
  - Progress reporting uses `shape.phases.length` for the `[N/M]` counter, not hardcoded `/6`.
  - New "Completion signal" section: `✅ Done. Applied: <summary>. Run \`coherent preview\` to see it.` Sourced from session end's `Applied:` block. Failure branch (`❌ Session end failed`) explicitly documented.
- **Anchor phase (`packages/cli/src/phase-engine/phases/anchor.ts`)** — `prep()` now emits `PHASE_SKIP_SENTINEL` when `anchor-input.json` is missing instead of throwing. CLI exits 0; user no longer sees `❌ anchor prep failed` for what is a benign plan-only flow. Mirrors the components phase pattern from M14.
- **Extract-style phase (`packages/cli/src/phase-engine/phases/extract-style.ts`)** — `run()` gracefully no-ops when `anchor.json` is missing instead of throwing. Defense-in-depth alongside the new skill body gate.
- **Components phase (`packages/cli/src/phase-engine/phases/components.ts`)** — `prep()` and `ingest()` tolerate missing `components-input.json` (returns sentinel / no-ops). Same plan-only-flow defense as above.

### For Maintainers

- 19 new tests across `plan.phase.test.ts` (15) and `claude-code.test.ts` (7): SessionShape semantics for empty / plan-only / add-page / hybrid / multi-no-AI / update-navigation / unknown types; plan ingest writes the artifact under custom names + suppression; both skill bodies contain session-shape gating language. Updated 3 existing tests that asserted "throws on missing input" → now "returns sentinel / no-ops". Total: 1527 passing + 9 todo (1536). Up 19 from v0.11.3.
- The codex audit explicitly flagged that this fix does NOT close the deeper architectural question (continue parity-engine pattern vs collapse skill rail to a thin wrapper over `applyModification`). That question is captured in `docs/plans/2026-04-25-skill-rail-architecture-review.md` for `/plan-eng-review` to evaluate independently.

### Codex audit — what this DOESN'T fix

Per codex's CHANGELOG_HONESTY recommendation:

- AI-dependent request types (`update-page`, `modify-layout-block`, `link-shared`, `promote-and-link`) still hard-fail in skill rail. Need new skill phases to bridge.
- Shared-component generation in skill mode is still mostly theatrical — `extract-style` seeds `sharedComponents: []` unconditionally so `components` phase rarely produces real output. Full chat-rail parity is M16+ scope.
- `update-navigation` item-level reorder is still ambiguous (only `nav.type` mutates via `config-delta`).
- Full add-page post-processing (component install, TS fix-loop, pageAnalysis, duplicate audit) still depends on `coherent fix` running afterward.
- `coherent fix` itself can mutate unrelated project state (layout files, globals.css). The `needsFix` gate reduces invocation count but doesn't prevent the mutation surface when fix DOES run.
- 6 architectural drifts from the v0.11.3 codex audit remain open: destructive pre-parser, normalization, validation/autofix coverage, known-routes, manual-edit hash protection, full backup parity.

## [0.11.3] — 2026-04-25

### Skill-rail parity audit + modification applier (kills silent partial-apply class)

v0.11.2 dogfood (`/coherent-chat rename Transactions to Activity`) caught the second instance of a wider class of bug: the planner correctly emitted `[delete-page transactions, add-page activity]` but the skill rail silently dropped delete-page and only the add executed. This is the same shape as v0.11.0's nav.items wipe — skill rail handling a SUBSET of what API rail handles.

A codex `/codex consult` audit (1.4M tokens, 2026-04-25) mapped EVERY ModificationRequest type the API rail handles against the skill rail, producing a 12-row matrix. Result: only `add-page` had real coverage. Nine other types were silently dropped at `phases/plan.ts:152` where `derivePageNames` filtered to add-page and the rest evaporated. v0.11.3 ships a single `createModificationApplier` mirroring API rail's `applyModification` switch + a hard-fail guard on AI-dependent / unknown types.

### Added

- **`createModificationApplier` (`packages/cli/src/phase-engine/appliers.ts`)** — single switch over `request.type`, intentionally mirroring API rail's `applyModification`. Handles five no-AI types end-to-end:
  - `delete-page` — removes from `config.pages`, drops matching `navigation.items` entry, deletes `.tsx` file (mirrors `modification-handler.ts:1111`). Refuses to delete the root `/` page.
  - `delete-component` — removes manifest entry, deletes shared component file (mirrors `modification-handler.ts:1213`).
  - `update-token` — calls `dsm.updateToken(path, value)`, mirrors `modification-handler.ts:468`.
  - `add-component` — calls `cm.register(componentDef)`, mirrors `modification-handler.ts:479`.
  - `modify-component` — calls `cm.update(id, changes)`, mirrors `modification-handler.ts:518`.
- **Hard-fail guard** — when the planner emits a request type the skill rail can't handle (`update-page`, `modify-layout-block`, `link-shared`, `promote-and-link`, `add-layout-block`, or anything unknown), the applier throws BEFORE any other applier writes to disk. The error message lists every unsupported type and points the user at the API rail. This kills the v0.11.2 silent-partial-apply bug class: `[delete X, link-shared Y]` no longer ends with X deleted and Y dropped — it ends with the whole session aborted, the user surfaced a clear "use coherent chat for these" message, and the project untouched.
- **Pre-apply backup for destructive ops** — when any `delete-page` or `delete-component` is in the queue, the applier calls `createBackup(projectRoot)` once at the start. Mirrors API rail's pre-apply backup at `chat.ts:915`. Restored via `coherent undo`.
- **`modification-requests.json` artifact (`packages/cli/src/phase-engine/phases/plan.ts`)** — plan ingest now persists the FULL list of normalized requests, not just the derived `pageNames`. This is the single source of truth `createModificationApplier` reads from, plus future appliers can extend without touching the plan parser.

### Changed

- **`defaultAppliers()` order** — `config-delta → modification → components → pages → replace-welcome → layout → fix-globals-css`. The new modification applier sits at position 2, BEFORE pages. Rationale: deletes happen first so the rename pattern `[delete X, add Y]` ends with only Y, never both. The guard fires before AI-generated pages land on disk so a half-applied session is impossible. `update-token` lands before pages so downstream CSS regen sees the new token values.

### Codex consult — full audit attached

The audit identified **6 OTHER architectural drifts** between rails beyond the request-type-coverage class. Filed for M16:

1. Destructive safety drift — API rail has `messageHasDestructiveIntent` pre-parser + safety guard; skill rail bypasses both.
2. Normalization drift — API runs `applyDefaults`/`normalizeRequest` on every request; skill rail does not.
3. Validation/autofix drift — skill rail's pages applier runs `autoFixCode` only; API also does component install, TS fix-loop, wrapper normalization, layout stripping, pageAnalysis, duplicate audit, quality loops.
4. Known-routes drift — skill autofix sees only the current session's routes; API includes the full config.
5. Manual-edit protection drift — skill `regenerateLayout` runs without stored hashes, can overwrite manually-edited shared files.
6. Backup drift — API creates backups before AND after apply (`chat.ts:915` + `:1430`); skill's session-end has none. v0.11.3 adds the pre-apply hook for destructive ops only — full parity is M16.

### For Maintainers

- 11 new tests in `appliers.test.ts` covering: artifact-absent no-op, add-page-only deferred, delete-page (success / root-guard / target-not-found), delete-component file+manifest removal, rename pattern (the v0.11.2 bug repro), guard rejecting unsupported types BEFORE applying anything, guard surfacing all unsupported types in the error, malformed JSON tolerated, update-token mutates DSM correctly. Total: 1508 passing + 9 todo (1517). Up 11 from v0.11.2.
- Manual cleanup of `~/test-skill` (Transactions page artifact left over from the v0.11.2 dogfood) — removed from `config.pages`, `navigation.items`, and `app/(app)/transactions/`. Project is now in a coherent state ready for chat #4 (delete-page) dogfood test.
- Audit memory — codex pre-implementation gate has now caught real bugs in M14, M15, v0.11.1, and v0.11.3. The pattern is load-bearing for cross-rail refactors. See `~/.claude/projects/-Users-sergeipro-coherent-design-method/memory/feedback_codex_pre_implementation.md`.

## [0.11.2] — 2026-04-25

### Update-notifier ordering fix + opt-outs

The pre-v0.11.2 update-check fired AFTER `program.parse()`, which meant the "newer version available" banner printed mid-command — interleaved with a chat spinner, generation status, or AI streaming output. Functional but visually disruptive. v0.11.2 splits the check into two phases: synchronous cache read BEFORE `program.parse()` (banner lands above command output) + fire-and-forget background refresh that writes the cache for next time. The current command never blocks on a network call.

This is also the first release where users on v0.11.0 (with the multi-turn nav.items P1 fixed in v0.11.1) get an actionable in-CLI signal that an upgrade exists.

### Added

- **`maybePrintUpdateBanner` (`packages/cli/src/utils/update-notifier.ts`)** — synchronous cache read + banner print. No network. Called BEFORE `program.parse()`. Returns `false` (no banner) when the cache is missing, the cached version isn't newer, or the user opted out.
- **`refreshUpdateCacheAsync`** — fire-and-forget npm registry fetch when the 24h cache is stale. Writes to `~/.coherent/update-check.json` for next invocation. Never awaits, never blocks the current command.
- **`shouldSkipUpdateCheck`** — central skip logic. Skips on `_phase` (skill-rail stdout contract), `--version` / `-V`, `--help` / `-h`, `COHERENT_NO_UPDATE_CHECK=1` env, and `--no-update-check` flag.
- **`--no-update-check` global flag** — registered at the program level so it's accepted on every subcommand. Per-invocation opt-out; for permanent suppression use the env var.
- **`isNewer` (exported)** — semver-ish comparison restricted to plain numeric `MAJOR.MINOR.PATCH`. Prerelease tags / suffixes return `false` to avoid bogus downgrade prompts on RC builds.

### Changed

- **`checkForUpdates` (legacy entry point)** — now a thin wrapper that calls `maybePrintUpdateBanner` + `refreshUpdateCacheAsync`. Backward-compatible for any external import that referenced it.
- **`packages/cli/src/index.ts`** — banner check moved BEFORE `program.parse()` so the notice prints first. Refresh fires in parallel.

### For Maintainers

- 20 new tests in `update-notifier.test.ts` covering: `isNewer` positive/negative/prerelease cases, `shouldSkipUpdateCheck` argv + env detection, banner cache-read scenarios (no cache, current, newer, dismissed, malformed JSON), and the env opt-out path. Total: 1497 passing + 9 todo (1506). Up 20 from v0.11.1.
- Disk cache shape: `{ latest: string, checkedAt: number, dismissedFor?: string }`. The `dismissedFor` field is reserved for a future "stop telling me about this version" UX (currently always undefined).
- Smoke verified: synthetic cache claiming v99.0.0 → banner printed correctly on `coherent status`; `--no-update-check` and `COHERENT_NO_UPDATE_CHECK=1` both suppressed it; `--help` skipped it without manual flag.

## [0.11.1] — 2026-04-25

### Multi-turn skill-rail nav.items hotfix

v0.11.0 dogfood multi-turn caught a P1 regression in less than an hour. When a user ran a second `/coherent-chat` request on a sidebar-nav project, the skill rail's pages applier read sidebar routes from the current session's page artifacts only — not from the registered `config.pages`. Result: chat #1's sidebar entries (Dashboard, Transactions, Settings, Profile) vanished after chat #2, leaving only the new route plus the init-seeded Home. Pages on disk were intact; only `navigation.items` lost the prior chats' entries. Codex `/codex consult` pinpointed the line: `appliers.ts:250` was filtering `pagesQueue` instead of `finalConfig.pages`.

### Fixed

- **`createPagesApplier` sources sidebar routes from `finalConfig.pages` (`packages/cli/src/phase-engine/appliers.ts:250`).** Filter is now `requiresAuth` (the existing on-disk proxy for "app page": app pages get `requiresAuth: true`, marketing/auth/init-Home get `false`). `buildSidebarNavItems` is append-only + idempotent, so multi-turn chats now correctly accumulate sidebar entries across sessions, and re-running on a fully populated project is a no-op.

### Added

- **`coherent update` Step 9 — sidebar nav.items backfill (`packages/cli/src/commands/update.ts`).** Existing v0.11.0 projects whose nav.items were dropped now self-heal on `coherent update`. Walks every `config.pages` entry tagged `requiresAuth`, runs through `buildSidebarNavItems`, append-only and idempotent. Report line: `✔ Recovered N dropped sidebar nav entries (v0.11.1 backfill)`. Gated on `navigation.type ∈ {sidebar, both}`.

### For Maintainers

- Three new regression tests in `appliers.test.ts`: (1) multi-turn — chat #2 preserves chat #1 sidebar items, (2) idempotency on a fully-populated project, (3) self-heals dropped chat-#1 items on next chat. All would have caught v0.11.0's bug pre-ship. Tests: 1477 passing + 9 todo (1486). Up 3 from v0.11.0.
- Codex `/codex consult` pre-fix diagnosis attached: 443k tokens, ran git diff `v0.10.0..v0.11.0` to confirm `PageGenerator.ts` was unchanged across the bump (the bug was always at the applier level, not the generator). Same pattern as M14 + M15 cycles — codex caught a P1 fast.
- Verified end-to-end against the user's actual broken project (`~/test-skill`): `coherent update` reported `Recovered 4 dropped sidebar nav entries (v0.11.1 backfill)` and rebuilt the sidebar with all 6 expected routes.

## [0.11.0] — 2026-04-25

### Welcome-scaffold replacement + skill-rail layout parity (M15)

v0.10.0 dogfood surfaced a real-world break: when the user's first chat plan does not include a `/` route, the init-scaffolded `app/page.tsx` (the marketing-toggle "Describe an app" landing page) survives. The user asked for a dashboard app — but `/` still served the welcome page, and in skill rail the Header/Footer of that scaffold rendered on top of the generated dashboard / settings / transactions pages too. M15 ships a shared replacement helper plus two new appliers so both rails retire the scaffold and redraw layouts the same way.

Also addresses a long-standing skill-rail gap: `navigation.items` was never populated from generated routes, so `<SidebarContent />` rendered empty for sidebar-nav projects. And cleans up `coherent.components.json` so Coherent's own platform widgets (DSButton, AppSidebar) no longer show up in the user's design-system viewer alongside their actual components.

### Added

- **`WELCOME_MARKER` first-line marker (`packages/cli/src/utils/welcome-content.ts`).** Init-scaffolded `app/page.tsx` now starts with `/* @coherent-welcome: v1 */` so detection is exact. Backward-compat substring signatures (`Describe an app.`, `useState<Mode>`, etc.) remain for v0.9–v0.10 backfill.
- **`replaceWelcomeWithPrimary` helper (`packages/cli/src/utils/welcome-replacement.ts`).** Pure utility shared by both rails. `pickPrimaryRoute` is fed the *generated* pages — never `dsm.config.pages` — so it cannot be short-circuited by the init-seeded `/` Home (codex `/codex consult` P1 #1). `isWelcomeScaffold` is fail-closed: marker OR signature match required, so user-edited home pages are never trampled.
- **`createReplaceWelcomeApplier` (`packages/cli/src/phase-engine/appliers.ts`).** Reads generated `page-<id>.json` artifacts from the session, picks the primary route, replaces the on-disk scaffold with a `redirect()`, flips `settings.homePagePlaceholder` to `false`. Runs AFTER pages applier, BEFORE layout applier — so when sidebar-nav's route-group movement copies `app/page.tsx` → `app/(public)/page.tsx`, it carries the redirect, not the scaffold (codex P1 #2).
- **`createLayoutApplier` (`packages/cli/src/phase-engine/appliers.ts`).** Skill rail now redraws Header / Footer / Sidebar / route-group layouts to match the post-applier `navigation` shape. Pre-M15 skill rail skipped this entirely; the welcome scaffold's Header/Footer survived first chat. `navChanged` is computed from `config-snapshot.json` plus the homePagePlaceholder-was-true override so first chats always regenerate.
- **`buildSidebarNavItems` helper (`packages/cli/src/utils/nav-items.ts`).** Extracted from API rail's `commands/chat/split-generator.ts:580` so the skill rail's pages applier shares the same labelize + append logic. Append-only — preserves user-renamed labels and manual entries. Dynamic routes (`[id]`, `[...slug]`) and auth/marketing pages are filtered (sidebar lives behind app-shell layouts only).
- **`isPlatformInternalEntry` helper (`packages/cli/src/utils/component-integrity.ts`).** Flags Coherent's platform widgets (DSButton, AppSidebar) in the shared-components manifest. Used by the manifest scanner and `coherent update` backfill.
- **`coherent update` Steps 7 + 8: lazy backfill for v0.9–v0.10 projects.** Step 7 detects + replaces a leftover welcome scaffold in projects whose first chat predates M15 — only fires when `homePagePlaceholder === true` AND on-disk file passes `isWelcomeScaffold` AND `pickPrimaryRoute(config.pages.filter(p => p.route !== '/'))` returns a route. Step 8 scrubs auto-registered platform widgets from the manifest (only entries with `source: 'extracted'` — user-curated DSButton entries are left alone).

### Changed

- **`defaultAppliers()` order: config-delta → components → pages → replace-welcome → layout → fix-globals-css.** `replace-welcome` runs AFTER pages so it can read generated routes from session artifacts; BEFORE layout so the redirect (not the scaffold) is what sidebar-nav's route-group movement carries.
- **`createPagesApplier` populates sidebar `navigation.items` after page registration.** Gated on `navigation.type ∈ {sidebar, both}`. App pages only — auth and marketing pages have their own layout chrome.
- **API rail `chat.ts` welcome-replacement block (was the inline `homePagePlaceholder` flip at chat.ts:984).** Replaced with a call into the shared helper, mirroring the skill-rail applier exactly. Two paths now retire the placeholder: (A) user generated `/` with pageCode (pre-M15 behavior); (B) generated only non-`/` pages, scaffold replaced with redirect.
- **`findUnregisteredComponents` (`packages/cli/src/utils/component-integrity.ts`).** Filters `PLATFORM_INTERNAL_FILES` and `PLATFORM_INTERNAL_NAMES` (currently `ds-button.tsx` + `DSButton`) so step-6c of `coherent fix` never auto-registers platform widgets in the user's manifest. Keeps the `/design-system` viewer focused on the user's actual components.

### For Maintainers

- New tests: `welcome-replacement.test.ts` (18), `nav-items.test.ts` (12), `component-integrity.test.ts` extensions (5), `appliers.test.ts` extensions (8). Total: 1474 passing + 9 todo (1483). Up 19 from v0.10.0. TypeScript clean. Prettier clean. Build green.
- Codex `/codex consult` was run on the M15 plan BEFORE implementation (same gate that caught a P1 in the M14 cycle). Two P1 findings landed in the code as written: (1) `pickPrimaryRoute` filters the init-seed `/` Home; (2) explicit regression test for sidebar `app/page.tsx` ↔ `app/(public)/page.tsx` movement. Two P2 findings deferred per codex recommendation: layer-leak between phase-engine and command layer (existing — not new), welcome scaffold strings frozen for v0.11 rollout window.

## [0.10.0] — 2026-04-25

### Skill-mode rail — token cost + UX optimization (M14)

v0.9.0 dogfood baseline: 4-page generation took 7m42s with 17+ visible Bash calls and a 106-line `page-settings-response.md` rewrite when the AI double-escaped `\\n` inside a JSON-string `pageCode`. M14 ships four targeted fixes validated against `/codex` consult and `/ultraplan`.

**Bumps `PHASE_ENGINE_PROTOCOL` 1 → 2.** Existing projects need `coherent update` to refresh `.claude/skills/coherent-chat/SKILL.md` so the skill markdown matches the CLI's protocol. Mismatch surfaces as `[COHERENT_E004]` on first `_phase ingest`. Legacy JSON-with-pageCode still ingests via fallback for one release; will be removed in v0.11.

### Added

- **Fenced ```tsx response schema for anchor + page phases (`packages/cli/src/phase-engine/phases/anchor.ts`, `packages/cli/src/phase-engine/phases/page.ts`).** Anchor and page responses are now JSON header + ```tsx fenced block. The TSX is read verbatim — no JSON escaping. This kills the failure class observed in v0.9.0 dogfood where Claude wrote `\\\\n` (double-backslash) instead of `\\n` (single-backslash) inside a 106-line `pageCode` string and broke `JSON.parse` on the entire response. The fenced parser anchors on a closing ` ``` ` line at end of input, so embedded backticks inside template literals or JSX are fine.
- **`PHASE_SKIP_SENTINEL` (`packages/cli/src/phase-engine/phase.ts`).** When an `AiPhase`'s `prep()` has no AI work to do, it can write its output artifact deterministically and return `__COHERENT_PHASE_SKIPPED__` on stdout. The skill orchestrator detects the sentinel and skips the Write+ingest pair entirely. Currently fires on the components phase when `sharedComponents.length === 0` (the typical "no shared components needed" case). Saves 3 visible tool calls per skill run.
- **Parallel page batching in skill body (`packages/cli/src/utils/claude-code.ts`).** `SKILL_COHERENT_CHAT` and `coherent-chat.md` now tell Claude to fire N parallel Bash tool calls per phase batch instead of strictly sequential. 12 turns (4 pages × 3 steps) → 3 batches. CLI is already idempotent per-id, so this is a doc-only change with no logic impact.
- **Progress lines in skill body.** Mini-section telling Claude to print `▸ [N/6] …` before each phase, replacing the v0.9.0 "Plan ingested. Anchor prep." machine-speak with concrete user-readable progress.
- **`docs/wiki/IDEAS_BACKLOG.md` M14 entry retained as historical record.** Source of truth for what shipped in 0.10.0.

### Changed

- **Components phase `prep()` writes artifacts in the empty-shared-components fast path (`packages/cli/src/phase-engine/phases/components.ts`).** When the plan declared zero shared components, `prep()` now writes empty `components-generated.json` AND seeds `pages-input.json` directly, then returns `PHASE_SKIP_SENTINEL`. `ingest()` tolerates the sentinel as input for back-compat with v0.9.0 skill markdown that doesn't yet detect it.
- **Anchor phase `prep()` appends fenced ```tsx output-format override (`packages/cli/src/phase-engine/phases/anchor.ts`).** Same trick page builder uses — JSON header + ```tsx body. Ingest uses `parseAnchorOrPageResponse` (also exported and reused by `phases/page.ts`) which tries fenced first, falls back to legacy JSON-with-pageCode.
- **Page builder appends fenced ```tsx output-format override (`packages/cli/src/phase-engine/prompt-builders/page.ts`).** Same pattern as anchor. Override appears AFTER the `buildModificationPrompt` wrapper so it supersedes the wrapper's pageCode-as-JSON-string instructions.
- **Skill markdown response-format section unified (`packages/cli/src/utils/claude-code.ts`).** v0.9.0's "JSON escape rules" section is replaced by "Response format per phase" with explicit rules: plan and components stay JSON-only; anchor and page use JSON header + fenced ```tsx body.

### Fixed

- **`parseAnchorOrPageResponse` swallows `parsePlanResponse` syntax errors (`packages/cli/src/phase-engine/phases/anchor.ts`).** Garbage input no longer bubbles `SyntaxError` up to the runner — falls through to `null` so the runner can re-prompt.

### For Maintainers

- New tests: `page.phase.test.ts` "M14 fenced ```tsx response schema" describe block — 5 tests covering header + fence stitching, embedded backticks, legacy fallback, malformed-fence fallback, and null on garbage. `components.phase.test.ts` "M14 PHASE_SKIP_SENTINEL fast path" describe block — 3 tests covering sentinel emission, ingest tolerance, and full-prep no-sentinel.
- Tests: 1431 passing + 9 todo (1440 total). Up 8 from v0.9.0. TypeScript clean. Prettier clean.
- Codex review on the v0.9.0 baseline (recorded in M14 IDEAS_BACKLOG entry) flagged "drop the `> *-prompt.md` redirect" as token-saving but risky — Bash stdout truncates large outputs and anchor prompts run 1245+ lines after the buildModificationPrompt wrap. NOT in this milestone; file-based artifacts stay.

## [0.9.0] — 2026-04-24

### Skill-mode parity — phase engine, shared lifecycle, error codes

Coherent now ships two rails that enter and exit through the same code: the classic `coherent chat` CLI path and the new Claude Code skill (`/coherent-chat`). Both acquire the same persistent lock, drive the same phase sequence, write the same session artifacts, and emit the same run record. This is the foundation the canonical v0.9.0 design doc calls "parity by code-share, not by duplication."

**Why this matters:** before v0.9.0, skill users paying a Claude Code subscription ran a parallel implementation of Coherent's generation pipeline — any drift between the two rails would show up as silent behavioral divergence ("chat produced X but skill produced Y"). v0.9.0 collapses both rails onto one shared phase engine so a new phase, prompt fix, or applier lands for both paths simultaneously.

**What's not in this release:** the Tier 1 parity harness exists (`packages/cli/src/phase-engine/__tests__/parity.test.ts`) with infrastructure ready but fixtures unrecorded — 9 `test.todo` placeholders remain. Full byte-identical verification against canonical intents ships in a follow-up once the fixtures are recorded against live Anthropic responses. Until then, parity is a shared-lifecycle claim, not a byte-for-byte proof.

### Added

- **Phase engine (`packages/cli/src/phase-engine/`)** — the shared generation pipeline. Contract in `phase.ts` (AiPhase / DeterministicPhase), registry in `phase-registry.ts`, orchestrator in `run-pipeline.ts` with hook contract for spinner / heartbeat / retry UX. Six phases ship: `plan` (architecture), `extract-style` (consistency contract), `components` (shared-component generation), `page` (per-page generation with manifest filter), `anchor` (shared-component anchor consolidation), `log-run` (run record composition). Each phase reads its inputs from the session dir and writes its outputs back — strictly disk-backed so skill-rail multi-process invocations can pick up where the previous `_phase` left off.
- **Session lifecycle (`phase-engine/session-lifecycle.ts`)** — `sessionStart` acquires the persistent project lock, creates a session dir under `.coherent/session/<uuid>/`, snapshots `design-system.config.ts` + file hashes + intent + options + plan-input. `sessionEnd` runs pluggable appliers, writes the run record (or skips on dry-run via `skipRunRecord`), releases the lock, and deletes the session dir. Outer `try/finally` guarantees lock release on every exit path including applier throws (closes codex R3 P1 #8).
- **Pluggable appliers (`phase-engine/appliers.ts`)** — `createConfigDeltaApplier` / `createComponentsApplier` / `createPagesApplier` / `createFixGlobalsCssApplier`. Each reads its own session artifact, mutates project state, returns a human-readable change list. `defaultAppliers()` composes the skill-rail default set; the chat rail passes explicit appliers so both rails run equivalent post-AI stacks. Pages and components both run `autoFixCode` (codex R2 P2 + R3 P2 #9).
- **Skill rail entry point (`/coherent-chat`)** — Claude Code slash command that drives `coherent session start` → `coherent _phase <name> prep/ingest` per phase → `coherent session end`. Markdown orchestrator lives in `skills/coherent-chat.md`; hidden `_phase` subcommand in `packages/cli/src/commands/_phase.ts`.
- **Protocol guard (`_phase --protocol <major>`)** — every `_phase` invocation carries a protocol version that must match `PHASE_ENGINE_PROTOCOL`. Mismatch throws `[COHERENT_E004]` with a refresh instruction so a stale skill markdown can't silently speak to a new CLI (or vice versa).
- **`coherent auth set-key` / `unset-key`** — top-level auth command. Writes `ANTHROPIC_API_KEY` / `OPENAI_API_KEY` to the project's `.env`. Lane A output so skill users without shell env vars can authenticate through a first-class CLI path.
- **Editor + mode auto-detection in `coherent init`** — detects Claude Code, Cursor, VS Code, and others; picks skill mode vs subscription mode before the API-key prompt. Codex R2 P1 #4 + #5.
- **CoherentError base class + registry (E001-E006)** — stable error codes for user-facing failures. Every error carries `code` / `message` / `fix` / `cause` / `docsUrl`. Registry in `packages/cli/src/errors/codes.ts`, reference page in `docs/error-codes.md`. Allocated slots:
  - `E001_NO_API_KEY` — `coherent chat` has no API credentials.
  - `E002_SESSION_LOCKED` — `coherent session start` hit an active lock.
  - `E003_PHASE_INGEST_MALFORMED` — `_phase <name> ingest` got empty / unparseable stdin.
  - `E004_PROTOCOL_MISMATCH` — `_phase --protocol` version mismatch.
  - `E005_SESSION_SCHEMA_MISMATCH` — `session.json.schemaVersion` incompatible with the current CLI build.
  - `E006_SESSION_ARTIFACT_MISSING` — skill auto-resume expected an artifact that isn't there.
- **ADR 0005 — chat.ts as facade over runPipeline** (`docs/wiki/ADR/0005-chat-ts-as-facade-over-runpipeline.md`) — the migration blueprint. Locks the final shape (`sessionStart` → `runPipeline` → `sessionEnd`) as the integration point both rails converge on.
- **Skill-mode dogfood runbook** (`docs/runbooks/skill-mode-dogfood.md`) — step-by-step walkthrough for re-running the skill path end-to-end on a clean project.

### Changed

- **`coherent init` output redesigned for modern CLI aesthetic** — Vite/Bun/Astro-style compact layout. One hero banner (`🎨 Coherent v0.9.0`) at the top instead of a narrative opener. A `✓`-checklist of what landed (`Next.js scaffolded`, `Design system configured`, `Shared components`, `Design System viewer`, `AI context`) replaces the previous 40-line "What was created / What is Coherent / How it works / Questions or issues" block. A `Ready in 32s` timing line and a single bold `Next:` command replaces the multi-step "Get Started" list. The marketing content moves to README where users who want it can find it.
- **Removed the interactive "Auto-create linked pages?" prompt from `coherent init`** — the prompt set `settings.autoScaffold`, a chat-rail-only feature that lets `coherent chat "add login"` auto-expand to "add login + sign-up + forgot-password" via a hardcoded `AUTH_FLOW_PATTERNS` map. Asking a first-run user about a chat-only setting they may never use (skill-mode users never see it), while also triggering hidden follow-up AI calls ($) if they pick Yes, was confusing UX. Setting default remains `autoScaffold: false`. Users who want the behavior flip it in `design-system.config.ts`; the feature code in `chat.ts` is unchanged.
- **`coherent chat` enters via the shared lifecycle frame** — `sessionStart` replaces the inline `acquirePersistentLock` call at the top of the `chatCommand` try; `sessionEnd` replaces the finally's `writeRunRecordRel` + `releasePersistentLock` pair. The rich chat run record is seeded into the session dir as `run-record.json` before `sessionEnd`, so `sessionEnd` writes it to `.coherent/runs/<timestamp>.yaml` via the same path the skill rail uses. No observable behavior change on success; on error the session dir is preserved for post-mortem (matching skill-rail semantics). `--dry-run` skips the run-record write via the new `skipRunRecord` flag.
- **Chat-rail persistent lock parity** — `acquireProjectLock` (closure-release, chat-only) → `acquirePersistentLock` / `releasePersistentLock` (shared with skill rail). Same `.coherent.lock` file, same API. Closes a latent SIGINT TDZ edge case that could fire early on Ctrl+C.
- **Post-generation globals.css resync runs as an applier** — previously inline in `chat.ts`, now `createFixGlobalsCssApplier()` passed to `sessionEnd`. Idempotent; re-derives CSS tokens from current config state.
- **README reframed around skill mode as the default path** — mode selection is auto-detected; subscription path is surfaced equally but not gated.
- **Skill renamed: `/coherent-generate` → `/coherent-chat`** — mirrors the CLI (`coherent chat`) 1:1. The legacy `/coherent-project` conventions skill is retired; its rules were redundant with the constraint bundle already injected into every phase prompt by the phase engine. Run `coherent update` to refresh `.claude/` — it deletes stale `skills/coherent-project/`, `skills/coherent-generate/`, and `commands/coherent-generate.md`, then writes `skills/coherent-chat/SKILL.md` + `commands/coherent-chat.md`.

### Fixed

- **Scaffolded projects no longer 500 on first `coherent preview`** — `toSharedFileName` kebab-casing was broken for acronym-led component names. `DSButton` kebab-cased to `dsbutton` instead of `ds-button`, so the scaffolder wrote `components/shared/dsbutton.tsx` while the layout integrator imported `@/components/shared/ds-button`. Every fresh project threw `Module not found` on first render. Pre-existing bug since v0.7.12 (when DSButton was introduced) — caught during v0.9.0 dogfood. Fix: standard camel-case-to-kebab algorithm that splits consecutive-uppercase runs (`DS` + `Button` → `DS-Button` → `ds-button`). 6 regression tests added.
- **Next.js pinned to 15.5.15, not 15.2.4** — the scaffolder command was using `create-next-app@15.2.4`, which pulled `next@15.2.4` containing CVE-2025-66478 (critical severity). Every fresh `coherent init` printed `npm warn deprecated next@15.2.4: This version has a security vulnerability` and `1 critical severity vulnerability`. Bumped to 15.5.15 (patched release in the same minor line).
- **`coherent init` output is no longer buried in npm noise** — `runCreateNextApp` now runs create-next-app with `npm_config_fund=false`, `npm_config_audit=false`, `npm_config_update_notifier=false`, `npm_config_loglevel=error` so the user no longer sees "137 packages are looking for funding" / "1 critical severity vulnerability, run `npm audit fix --force`" / the update-notifier banner on every init. create-next-app's own output is preserved; only the npm-layer advertisement noise is silenced.
- **Persistent lock no longer self-destructs on ESRCH** (codex P1 #3). The stale-lock sweep used to delete `.coherent.lock` whenever the owning PID no longer existed, which meant any second process checking during an interrupted session could sweep away the first process's lock mid-run. Now we only sweep when the lock is both PID-stale AND older than the 60-minute wall-clock threshold.
- **Session-end always releases the lock** (codex R3 P1 #8). Applier throws used to leave `.coherent.lock` on disk indefinitely, wedging the project for every subsequent `coherent session start`. Outer `try/finally` guarantees release.
- **Skill-rail appliers run autoFixCode on pages + components** (codex R2 P2 + R3 P2 #9). Without this pass, skill-generated pages could ship with missing `"use client"`, invalid lucide-react icon renders, HTML entities in JSX, or raw Tailwind colors. Same `autoFixCode` function the chat rail uses via `modification-handler`.
- **Session-end composes the run record when a phase didn't seed one** (codex R2 P1 #6). Skill rail previously produced an empty `.coherent/runs/` entry; now `composeRunRecord` assembles the record from session artifacts.
- **Phase chaining writes the right input artifact for each consumer** (codex P1 #1, parts 1-4) — `plan` seeds `anchor-input.json`, `anchor` writes `components-input.json` via `extract-style`, `components` writes `pages-input.json`. Prevents `"missing required artifact"` errors mid-pipeline.
- **`coherent init` detects editors before writing harness files** (codex P2). Previously the editor detector ran after the harness write, which meant an IDE-specific layout was never applied on fresh init.
- **Slash command drives the phase-engine rail** (codex R3 P1 #7). `/coherent-chat` no longer routes to the old inline path.
- **`warnIfVolatile` writes to stderr, not stdout** (`packages/cli/src/utils/find-config.ts`). The tmp-directory warning used `console.log`, which poisoned `coherent session start`'s stdout with multi-line text. `UUID=$(coherent session start ...)` in the skill orchestrator captured the warning banner as the UUID on any /tmp-hosted project, and every subsequent `_phase --session "$UUID"` died with "Session not found." Caught during hands-on smoke testing before release.
- **`coherent chat` outer catch no longer leaks the persistent lock** (`packages/cli/src/commands/chat.ts`). The catch ended with `process.exit(1)`, which terminated the Node event loop synchronously and abandoned the finally's `await store.writeArtifact` + `await sessionEnd`. Every chat error left `.coherent.lock` on disk for the full 60-minute stale-sweep window. Fix: `process.exitCode = 1` + let finally drain. The four narrower `process.exit(1)` sites inside the chat try block (lines 246 / 595 / 618 / 673) share the same root cause and are tracked for v0.9.1 — the outer-catch fix covers the hot path where every uncaught error lands.
- **Skill orchestrator stores prep / response files in the session dir** (`packages/cli/src/utils/claude-code.ts`). Earlier the `/coherent-chat` skill markdown piped prompts/responses through fixed paths like `/tmp/plan-prompt.md` (later `/tmp/coherent-$UUID-<phase>-<direction>.md`). Two concurrent runs would cross-contaminate, AND `/tmp` files were never cleaned up because `Bash(coherent *)` permission can't `rm`. Fix: `.coherent/session/<UUID>/<phase>-<direction>.md`. The session dir is owned by the session lifecycle — `coherent session end` deletes it, so prep/response artifacts vanish with the session instead of accumulating across runs.
- **`defaultAppliers()` now includes `createFixGlobalsCssApplier`** (`packages/cli/src/phase-engine/appliers.ts`). Skill-rail sessions previously never resynced `app/globals.css` against the applied config-delta. Latent today (delta only carries `name` and `navigationType`), but a landmine the moment a future delta carries token changes. Fix: append the globals-css applier to the default list so both rails produce equivalent CSS on disk.
- **`exitNotCoherent()` writes to stderr, not stdout** (`packages/cli/src/utils/find-config.ts`). Same bug class as `warnIfVolatile`: three `console.log` calls in the "not a Coherent project" exit path wrote human-readable help text to stdout, poisoning machine-contract subcommands (`session start`, `_phase prep`) when invoked outside a Coherent project. Fix: flip all three to `console.error`.

### For Maintainers

- **Parity harness infrastructure shipped; fixtures pending.** `packages/cli/src/phase-engine/__tests__/parity-harness.ts` has `snapshotTree` / `normalizeTree` / `diffTrees` / `mkScratchRoot` wired. `runRailA` and `runRailB` drivers are stubs awaiting fixture recording against live Anthropic. Recording protocol in `packages/cli/src/phase-engine/__tests__/fixtures/parity/README.md`.
- **chat.ts facade refactor is partial.** ADR 0005 locks the full migration blueprint; v0.9.0 ships the session-lifecycle bootstrap and one applier (`fix-globals-css` post-gen). Remaining migrations (`createBackup` pre/post, `autoScaffold`, `manifest-auto-sync`) land incrementally across v0.9.x. chat.ts is ~1560 lines today; target per ADR 0005 is ~100-150. Not a release blocker — each migration stands alone, each lands commit-by-commit with the full test suite green.
- **Tests: 1415 passing + 9 `test.todo` (1424 total).** All `.todo` are parity-fixture placeholders. TypeScript clean. Prettier clean.

## [0.8.3] — 2026-04-23

### Codex health audit — five findings closed + v0.8.2 follow-ups shipped

Fresh-context codex review of the repo surfaced five concrete issues (1 false positive, 4 real). This release lands fixes plus the v0.8.2 follow-up work that was still in flight: validator-outcome telemetry in run records, user accept/reject signals, and integration-test coverage for the v0.8.x surfaces.

**Why this matters:** v0.8.2 made memory inspectable; v0.8.3 makes the *telemetry* inside that memory actually useful, and closes drift between what the docs promise and what the code does. Skill-mode users (subscription path) now see the same context-engineering layers that `coherent chat` uses.

### Added

- **`--mark-kept` / `--mark-rejected` flags on `coherent chat`** — retroactively transitions the latest `.coherent/runs/<timestamp>.yaml` from `outcome: success` (pending verdict) to `outcome: kept` / `rejected`. Enables "did memory help?" analysis over time. Skips generation when passed. Idempotent.
- **Validator outcomes in run records** — every `coherent chat` now runs `validatePageQuality` on each written page post-generation and records per-page findings (type + severity + count) under `validators:` in the YAML, plus an aggregate `validatorSummary:` block. Inline in run record, no separate file. Answers "which rules actually fired on this run?" for every invocation.
- **Project-context injection in `coherent prompt`** (codex #4 — prompt parity with `coherent chat`). When run inside a Coherent project, the emitted bundle now also includes: design memory from `.coherent/wiki/decisions.md`, shared-components registry summary from `coherent.components.json`, existing-routes note, and the context-free alignment rule. Stateless behavior preserved outside a project (skill mode, portable use).
- **`mergeAtmosphere` exported pure function** — extracted from `splitGeneratePages` so the `--atmosphere <preset>` override branch and the deterministic/AI merge branch are directly unit-testable. 4 new tests. Behavior identical.
- **New test files:** `packages/cli/src/commands/memory.test.ts` (10 tests — decisions.md, shared components from `coherent.components.json`, runs/, diff), project-context injection suite in `prompt.test.ts` (+6 tests). Total suite: 1111 → 1146 passing.

### Changed

- **`coherent memory show` reads `coherent.components.json` (not `design-system.config.ts`)** — codex #2. Previously `memory.ts:50` loaded `config.components` via `loadConfig()` and cast to a `usedBy` field that doesn't exist in the schema, producing unreliable usage counts. Now reads `coherent.components.json` via `loadManifest()` (the authoritative manifest per docs) and displays the real `usedIn` array length. Column labels updated: `category` → `type`, matching `SharedComponentEntry`.
- **Phase 6 partial-success visibility** — codex #3. Per-page generation failures are now logged inline (`⚠ "<name>" (<route>) generation failed: <reason>`) instead of silently returning an empty add-page stub. Retry failures are also surfaced. When some-but-not-all pages have full code, the Phase 6 spinner uses `.warn` with explicit empty count (`… 7 with full code, 3 empty / template fallback`) instead of `.succeed`. No more silent degradation to success.
- **Design constraint on hardcoded dates** — codex #5. `design-constraints.ts:51` previously banned literal years `2023/2024/2025`, which went stale on the rolling calendar. Rewritten as a principle-based rule: "never hardcode a year more than one year in the past" plus a nudge to compute via `new Date()` or relative formatting. Self-updating, no rot.

### Fixed

- **False positive on codex #1** (stale manifest in Phase 6) — investigated and closed without code changes. Traced: `generateSharedComponentsFromPlan` awaits `saveManifest` sequentially; Phase 5 block awaits that completion; `currentManifest = await loadManifest()` at `split-generator.ts:964` reads post-Phase-5 disk state; Phase 6 only mutates `usedIn` per-entry via `updateManifestSafe` (never `shared` array). Added a clarifying comment at the load site so the invariant is explicit for future readers.

### Dogfooded

- **`/coherent-generate` end-to-end verified on real Claude Code subscription session.** Generated a 361-line CRM dashboard in 3:24, with `coherent check` going 2 errors/4 warnings → 0 errors/0 warnings via the auto-fix loop. Validator caught an inline `Intl.NumberFormat({style:'currency'})` used to format percentages and refactored into a dedicated `percent()` helper — floor-raising moat confirmed in the wild.
- **Known gap (tracked as R6 in IDEAS_BACKLOG):** skill-mode path (`coherent prompt` + Claude Code writes files) bypasses `.coherent/runs/*.yaml` — subscription users get zero run-record telemetry. Options: append in `coherent prompt`, add `coherent log-run` subcommand for skills, or leave stateless by design.

### Infrastructure

- **PR #31 (F9 deterministic StatsChart) closed as superseded** — PJ-002 mitigations across v0.7.17–v0.8.2 (rules + cosmetic autofix + skeleton fallback) cover the placeholder bug in practice. Deterministic-before-LLM pattern (ADR-0004 + `deterministic-templates.ts`) preserved on `feat/f9-deterministic-statschart` for future revival if a new class of vetted shapes emerges.

## [0.8.2] — 2026-04-23

### Generation outcome records + auditable memory (codex recommendations)

v0.8.1 docs reorg surfaced two unmet product needs from the codex review. This release lands both.

**Why this matters:** memory that influences generation output must be inspectable, and "did memory help?" must be answerable with data. Until now both were black-box. After this release: every `coherent chat` invocation leaves a YAML trace, and `coherent memory show` prints the full per-project state in one command.

### Added

- **`.coherent/runs/<timestamp>.yaml`** — per-invocation run record, written automatically after every `coherent chat` (skipped on `--dry-run`). Captures:
  - timestamp, Coherent version
  - intent (user's message), options (atmosphere, atmosphereOverride, page/component/newComponent, dryRun)
  - final atmosphere tuple (after merge / preset override)
  - pages written + shared components written (TSX paths)
  - durationMs, outcome (`success` / `error`), error message on failure
  - Consistent convention with `.coherent/fix-sessions/*.yaml` from v0.7.18.
- **`coherent memory show`** — one-command view of per-project memory:
  - `.coherent/wiki/decisions.md` (design decisions log)
  - `coherent.components.json` (shared components registry with id/name/category/usage count)
  - Last 5 run records (outcome badge, intent, atmosphere background, duration)
- **`coherent memory diff [ref]`** — `git diff` of `decisions.md` vs ref (default `HEAD`). Shows exactly how memory changed between the last commit and working tree. Requires git repo; errors helpfully otherwise.
- **`packages/cli/src/utils/run-record.ts`** — new module: `RunRecord` interface, `renderRunRecordYaml`, `writeRunRecord`, `writeRunRecordRel`. 13 unit tests covering YAML escaping, atmosphere block, empty/populated lists, error outcome formatting, timestamp-to-filename mapping.
- **`packages/cli/src/commands/memory.ts`** — new module: `memoryShowCommand`, `memoryDiffCommand`. Wired into CLI under `coherent memory show|diff`.

### Changed

- **`packages/cli/src/commands/chat.ts`** — instrumented to populate `runRecord` at key points:
  - Run start (timestamp, CLI_VERSION, intent, options) before entering `try`.
  - Plan-resolved atmosphere captured from `splitResult.plan.atmosphere` after `splitGeneratePages`.
  - Files written captured after `regenerateFiles` (heuristic: paths matching `app/*/page.tsx` → `pagesWritten`, paths under `components/shared/` → `sharedComponentsWritten`).
  - Outcome set to `error` in catch block; `durationMs` set in finally.
  - Record written in finally via `writeRunRecordRel`, with a `📝 Run journaled → <path>` hint on success.
- **`packages/cli/src/index.ts`** — new `memory` command group.
- **QUICK_REFERENCE.md** — two new rows (`coherent memory show`, `coherent memory diff`).

### Not changed (yet)

The run record captures input/output/outcome but not the rich signal codex flagged as the eventual target:
- **Which validators fired during generation** — would require inline `coherent check` after generation, a bigger instrumentation. Still on the roadmap.
- **User accept/reject signal** — no post-hoc mark-kept / mark-rejected API yet. Future addition; for now, treat every non-error run as pending.
- **Distilled accepted patterns corpus** — premature until we have outcome signal.

### Notes

- Run records are `.gitignore`d by default in existing projects (they live under `.coherent/`, which is fully ignored via `.coherent/.gitignore` shipped by `coherent init`).
- Failure to write a run record is never fatal — `coherent chat` exits with its normal code regardless.

---

## [0.8.1] — 2026-04-23

### Docs memory layering reorg (no code behavior change)

Codex review of our memory architecture flagged two issues: `PATTERNS_JOURNAL.md` living at `docs/` while the rest of the wiki lives at `docs/wiki/` (pointless path split), and missing a bucket for operational runbooks distinct from retrieval-indexed wiki content. Also addressed a user-facing issue: user Q&A had nowhere to go — the wiki is retrieval-indexed, so support prose would have polluted code-generation prompts.

### Added

- **`docs/FAQ.md`** — user-facing answers, explicitly out of wiki retrieval. First entries cover: why the CLI needs an API key (ToS constraint), how Coherent differs from v0/bolt/lovable/tasteui, how design decisions are stored per-project, Next.js-only limitation, contributing.
- **`docs/runbooks/`** — operational how-tos for developing Coherent. Not retrieval-indexed. Initial runbooks: `cut-release.md`, `validate-retrieval.md`, `debug-indexing.md`, plus a `README.md` explaining the memory-layering rule.
- **README** — "FAQ" section pointing at `docs/FAQ.md`.
- **CLAUDE.md** — added "Not in the wiki, on purpose" subsection pointing at FAQ + runbooks and the layering rule.

### Changed

- **`docs/PATTERNS_JOURNAL.md` → `docs/wiki/PATTERNS_JOURNAL.md`** — conceptually it's wiki content; the path split was pointless. Updated all references: `CLAUDE.md` start-of-session reading list, `packages/cli/src/commands/wiki.ts` (ctx.journalPath + user-facing strings), `packages/cli/src/utils/wiki-index.ts` doc comments, `packages/cli/src/utils/wiki-index.test.ts` fixture paths, `packages/cli/src/index.ts` comments + subcommand description, `docs/wiki/README.md` link, `docs/wiki/ADR/0001-*.md` + `0003-*.md` reference path.
- **`docs/wiki/README.md`** — fixed `PATTERNS_JOURNAL.md` link (was `../PATTERNS_JOURNAL.md`, now `./PATTERNS_JOURNAL.md`).

### Not changed

- Code behavior: `coherent chat`, `coherent check`, `coherent fix`, `coherent prompt`, `coherent wiki *` — all unchanged. This is a docs + paths reorg.
- `.coherent/wiki-index.json` retrieval cache: regenerated on `coherent wiki index` with the new path. Old cached paths in built artifacts refresh on next build.

### Memory-architecture decisions recorded

Codex consult surfaced two unmet needs that didn't land in this release but are on the roadmap:
- **Product-side:** generation outcome records (per-run provenance — what was generated, what memory was injected, which validators fired, user kept/regenerated/rejected). Enables "did memory help?" measurement.
- **Product-side:** `coherent memory show` / `diff` — make per-project memory auditable instead of black-box.

Both are tracked in the backlog for a future release.

---

## [0.8.0] — 2026-04-23

### Skill-mode distribution — use Coherent with a Claude Code subscription, no API key

Users with Claude Code Free / Pro / Max subscriptions reported they couldn't run Coherent: our CLI called the Anthropic API directly and required `ANTHROPIC_API_KEY`, which subscription-only users don't have. Piggybacking on the subscription's OAuth token would violate Anthropic's Terms of Service (see [code.claude.com/docs/en/authentication](https://code.claude.com/docs/en/authentication)).

**The fix:** a second, legally sanctioned path. Run `/coherent-generate "..."` inside your Claude Code session — your session does the generation on your subscription, Coherent contributes constraints and validation. No API key, no ToS issue.

Minor version bump (0.7.31 → 0.8.0) because this adds a new distribution mode, not just a feature.

### Added

- **`coherent prompt <intent>`** — emits the structured constraint bundle (TIER 0 design thinking, TIER 1 core, TIER 2 contextual rules, golden patterns, atmosphere directive, interaction patterns) for an intent — **no API call**. Three output formats: `--format markdown` (default, human + LLM readable), `--format json` (structured), `--format plain` (flat text). Supports `--atmosphere <preset>`, `--page-type`, and `--list-atmospheres`.
- **`inferPageTypeFromIntent(intent)`** — new helper that maps natural-language intents to `marketing | app | auth`. Complementary to `inferPageTypeFromRoute` which parses URL slugs.
- **`/coherent-generate` slash command** — new `.claude/commands/coherent-generate.md`. Orchestrates the skill-mode loop: `coherent prompt` → Claude generates TSX with Write tool → `coherent check` → `coherent fix` → iterate until clean. Works with your Claude Code subscription; no API key on Coherent's side.
- **13 unit tests** for `coherent prompt` + `inferPageTypeFromIntent` across all three output formats, atmosphere handling, and page-type inference.

### Changed

- **README** — "AI Provider Setup" section reorganized around a dual-mode table (standalone CLI vs Claude Code skill). New FAQ row explaining the ToS constraint + link to Anthropic's docs.
- **QUICK_REFERENCE.md** — `coherent prompt` documented alongside `coherent chat`.
- **`.claude/commands/add-page.md`** — clarified it requires an API key; suggests `/coherent-generate` as the subscription-compatible alternative.

### Migration for existing users

Existing projects on 0.7.31 or earlier: run `coherent update` in the project root to refresh `.claude/commands/` with the new `/coherent-generate` skill. Version pins bump to 0.8.0 on next `npm install -g @getcoherent/cli@latest`.

---

## [0.7.31] — 2026-04-23

### `coherent wiki adr create` — scaffold next ADR with skeleton (W3)

Every ADR until now was hand-written. That friction meant occasional ADR-worthy decisions never got recorded. `coherent wiki adr create <slug>` scans `docs/wiki/ADR/` for the highest existing number, writes `NNNN-<slug>.md` with today's date and the canonical skeleton (Context / Decision / Consequences / Why not alternatives / References).

Used it to dogfood itself: **ADR-0004 — Atmosphere preset catalog** recording the v0.7.29 + v0.7.30 decisions.

### Added

- **`coherent wiki adr create <slug> [--title <title>]`** — new subcommand. Auto-creates `docs/wiki/ADR/` if missing. Rejects non-kebab slugs and slug collisions with existing ADRs.
- **`docs/wiki/ADR/0004-atmosphere-preset-catalog.md`** — full ADR covering the atmosphere-preset decision, alternatives considered, and consequences.
- **10 unit tests** across `nextAdrNumber` (empty/missing dir, gaps, non-ADR file skip, zero-padding past 99) and `renderAdrTemplate` (frontmatter shape, canonical sections, title rendering, trailing newline).

### Changed

- **`IDEAS_BACKLOG.md` → W3** — marked `shipped_in: 0.7.31`.
- **QUICK_REFERENCE.md** — new command documented.

---

## [0.7.30] — 2026-04-23

### `--atmosphere <name>` flag for `coherent chat`

Wires the v0.7.29 preset catalog into the generation pipeline. A user who runs `coherent chat "build a CRM" --atmosphere premium-focused` now gets a hard-override on `plan.atmosphere` — the preset wins over both the AI plan-generator's inference and the deterministic `extractAtmosphereFromMessage` fallback. No more fighting the model to get dark + tight + monochrome when that's exactly what was asked for.

### Added

- **`coherent chat --atmosphere <name>`** — override atmosphere with a named preset. Unknown names error with the full list.
- **`coherent chat --list-atmospheres`** — print the preset catalog with mood phrases and exit.
- **`SplitGenerateParseOpts.atmosphereOverride`** — new field; when set, `splitGeneratePages` skips the AI/deterministic merge and uses the override directly.
- **QUICK_REFERENCE.md** — flag documented.

### Changed

- **`packages/cli/src/commands/chat/split-generator.ts`** — atmosphere assembly wrapped in an `if (parseOpts.atmosphereOverride) { … } else { merge path }` branch. Merge logic preserved verbatim for the default path.
- **`packages/cli/src/commands/chat.ts`** — early-exit for `--list-atmospheres`, preset lookup + validation before entering the pipeline.
- **`packages/cli/src/index.ts`** — new `--atmosphere` / `--list-atmospheres` options on the `chat` command.

### Not changed (yet)

Atmosphere is still a flat 7-enum tuple. The full F9/Atmosphere pivot (typed `typography_pair` / `color_system.palette[5-7]` / `motion_signature` / `layout_archetype`) remains a separate workstream — this PR only makes the existing shape addressable by name.

---

## [0.7.29] — 2026-04-23

### Atmosphere preset catalog — seed for F9/Atmosphere pivot (R5 pre-MVP)

Ships **10 named atmosphere presets** (structured `Atmosphere` values) as a ceiling-setting alternative to ad-hoc mood inference. Pre-work for the F9/Atmosphere pivot: before the pipeline can consume named atmospheres, the catalog has to exist.

Each preset passes `AtmosphereSchema.parse` and covers a point on the aesthetic spectrum — `swiss-grid`, `paper-editorial`, `neo-brutalist`, `dark-terminal`, `obsidian-neon`, `premium-focused`, `warm-industrial`, `solar-saas`, `wabi-sabi`, `luxury-editorial`.

Inspired by public design movements (Swiss, brutalism, wabi-sabi, editorial, industrial, paper) — not derived from any proprietary source. See IDEAS_BACKLOG **R5** for the strategic rationale and the survey of adjacent tools that motivated this.

### Added

- **`packages/cli/src/commands/chat/atmosphere-presets.ts`** — exports `ATMOSPHERE_PRESETS` (10 named tuples), `getAtmospherePreset(name)`, `listAtmospherePresets()`, and type `AtmospherePresetName`.
- **`packages/cli/src/commands/chat/atmosphere-presets.test.ts`** — 7 tests: schema-parse coverage on every preset, mood/primary-hint non-empty, kebab-case names, lookup round-trip.

### Not changed (yet)

Generation pipeline still uses `extractAtmosphereFromMessage` for implicit mood inference. Wiring a `coherent chat --atmosphere <name>` override onto the preset catalog is the next step and will ship in a follow-up.

---

## [0.7.28] — 2026-04-23

### `coherent` CLI binary — rename to `.js` so Node ESM can resolve it

Fresh `npm install -g @getcoherent/cli` on Node 19+ died with `ERR_UNKNOWN_FILE_EXTENSION` when running `coherent init` — Node's strict ESM resolver refuses to load an extensionless file from a `"type": "module"` package. Reported from the wild by a user on Node 19.8 / macOS (see **PJ-011**). The bin file worked through local `pnpm link` in development because symlinked exec paths bypass the same resolution path, so CI + my workflow never caught it.

### Changed

- **`packages/cli/bin/coherent`** — renamed to `packages/cli/bin/coherent.js`. Exec bit and shebang preserved. Body unchanged (`#!/usr/bin/env node` + dynamic `import('../dist/index.js')`).
- **`packages/cli/package.json`** — `"bin": { "coherent": "./bin/coherent.js" }` matches the renamed file. Added `"engines": { "node": ">=18" }` so npm warns future users on older Node instead of half-installing.

### Not added

- No rule / constraint changes. Bin-resolution fix only.
- No ADR — packaging fix, not architectural.

### Release note for consumers

Anyone who hit `ERR_UNKNOWN_FILE_EXTENSION` should `npm install -g @getcoherent/cli@latest` (or `@0.7.28`) and retry.

## [0.7.27] — 2026-04-22

### Scaffolder favicon — transparent background, optimal fit

`public/favicon.svg` no longer ships on a dark plate. Drops the `#0a0a0a` backdrop that rendered as a small dark-green square in browser tabs (accent stroke + dark bg blended together at 16–24px). Mark now sits on transparent, scaled from 22×22 to 28.5×28.5 within the 32×32 viewBox — reads as a clean rounded frame + 2×2 token grid on any tab theme. `public/coherent-logo.svg` scaled to match (21.5×21.5 in 24×24).

### Changed

- **`ProjectScaffolder.generateFavicon()`** — `favicon.svg` removes fill backdrop (`fill="none"` on root), enlarges frame (x=1.75, 28.5 side, rx=4, stroke-width=2.5), enlarges inner quadrants (8×8 at 7.25/16.75 positions). `coherent-logo.svg` rescaled to 21.5×21.5 frame with 6×6 quadrants for visual parity.

### Not added

- No rule or constraint changes. Asset-only refresh.
- No ADR — follow-up to 0.7.26.

## [0.7.26] — 2026-04-22

### Scaffolder favicon refresh — MarkG 2×2 token grid

`coherent init` now emits the current Coherent brand mark for `public/favicon.svg` and `public/coherent-logo.svg`. Previously the scaffolder hardcoded an old bracket-triangle path on a `#3B82F6` blue background — visually unrelated to Coherent's current identity and out of step with the landing site. New SVGs mirror the `CoherentMark` component: outer rounded square frame, 2×2 inner token grid (top-left + bottom-right full opacity, top-right + bottom-left at 0.45α), accent `#3ecf8e` on `#0a0a0a`.

### Changed

- **`ProjectScaffolder.generateFavicon()`** — both emitted SVGs replaced. `public/coherent-logo.svg` ships transparent-background MarkG (accent on any surface). `public/favicon.svg` ships dark-background variant for tab display contrast. No API change; regenerates on every `coherent init`.

### Not added

- No rule or constraint changes. Template-level asset refresh only.
- No ADR — brand asset update, not architectural.

## [0.7.25] — 2026-04-22

### Console-skin Design System — portable through shadcn tokens

`coherent init` now generates a Design System page set that reads natively inside any downstream atmosphere. Identity comes from rhythm (mono uppercase section labels, rounded-square accent markers, border-first treatment, `tabular-nums` on every numeric), not from fixed colors. `--primary`, `--card`, `--muted-foreground`, `--border` drive surfaces and accents — the same layout reads as Console (emerald on near-black), Warm (terracotta on cream), or Editorial (ink on parchment) without template forks.

### Changed

- **`DesignSystemGenerator`** — every inline template rewritten to use shadcn tokens directly: `bg-card`, `text-muted-foreground/70`, `text-primary`, `font-mono`. Removed hardcoded `--surface` / `--elevated` references so generated DS pages theme-adapt through host atmosphere.
- **`PageGenerator` floating DS button** — contextual affordance. On app routes: "Design System →". On `/design-system/*` routes: "← Back to App". Same element, location, glass + border-first styling; `pathname.startsWith('/design-system')` decides. Test updated to assert both branches.
- **Design System layout + pages** (`design-system-layout.ts`, `design-system-home.ts`, `component-dynamic.ts`, `shared-components-pages.ts`) — uniform Console skin: simplified headers (no logo + wordmark + pill combo, just `• design system` mono anchor), activity heatmap uses `hsl(var(--border))` (visible on both light and dark), SectionLabel marker switched from circle to rounded square (`rounded-[2px]`) to echo CoherentMark.

### Rules asserted (the skin, 7 invariants)

1. Surface hierarchy from host tokens (`--bg / --card / --muted / --border`)
2. Mono uppercase section labels + rounded-square accent marker
3. Sans body / mono meta (numbers, IDs, paths)
4. `tabular-nums` on every numeric value
5. Border-first, shadow-last (1px `--border`, no soft drop shadows)
6. Accent = host `--primary` token
7. Zero decorative icons — lucide line icons only, 2pt stroke

### Not added

- No new rules in `design-constraints.ts`. This release changes the generator's DS page templates, not the prompts. Per Rule 2 of the constraint architecture (no new exports), these are template edits inside existing files.
- No ADR — architecture unchanged; this is template polish delivering a portable DS skin via existing shadcn-token mapping.

## [0.7.24] — 2026-04-22

### F11 interface-details + F12 Nielsen heuristic subset

Nine new rules added to always-on blocks — floor-raising polish and safety. Origin: jakub.kr/writing/details-that-make-interfaces-feel-better + Nielsen 10 usability heuristics. No new subsystem, no breaking changes, no new exports — all inlined into existing `DESIGN_QUALITY_COMMON` / `INTERACTION_PATTERNS` / `RULES_COMPONENTS_MISC` blocks per Rule 2 of the constraint architecture.

### Added — F11 (interface details)

- **R012 Two sizes max per component.** Contrast between primary and secondary text comes from weight (font-medium vs font-normal) or color (text-foreground vs text-muted-foreground), NOT from a third size step. Three sizes in one card reads as noise.
- **R013 Concentric border radius formula.** Nested radii satisfy `outer = inner + padding`. A Card rounded-xl with p-4 gets children rounded-md/rounded-lg — not the same rounded-xl as the parent. Matching radii on nested elements read as mismatched corners.
- **R014 Exit motion subtler than entrance.** If an entering element translates from 24px, the exiting version translates only ~8px before fading. Blur + opacity still carry the directional cue. Full-magnitude exit movement competes with the content replacing it.
- **R015 Grayscale antialiasing.** html/body gets `-webkit-font-smoothing: antialiased` + `-moz-osx-font-smoothing: grayscale`. Tailwind: `antialiased` class. Without it, light text on dark renders heavy on macOS.
- **R016 Tabular numerals.** Any UI element with changing digits (stats, timers, counters, table cells with prices / durations / percentages) uses `font-variant-numeric: tabular-nums`. Prevents width-jitter on rerender — a common AI-slop tell.
- **R024 Image outline overlay.** Every content image gets `outline outline-1 -outline-offset-1 outline-black/10` (dark: `outline-white/10`). Handles the edge case where the image's own background matches the page background and the image edge would otherwise disappear.

### Added — F12 (Nielsen heuristic subset)

- **R017 Focus return to trigger element.** When a Dialog/Sheet/Popover closes, focus MUST return to the element that opened it. shadcn Radix primitives handle this by default; custom overlays often don't. Critical for keyboard and screen-reader users (Nielsen #3 user control).
- **R018 Back-button compatibility with modals.** Use `onOpenChange` to keep modal state in sync with URL. Router back closes the modal instead of navigating away from a trapped page (Nielsen #3).
- **R019 Tiered destructive confirmation.** HIGH-RISK destructive (delete account, drop project, charge > threshold) requires typing the resource name or "DELETE" to unlock the confirm button. Reversible destructive (archive, mark-read, hide) prefers optimistic + Gmail-style undo toast over a blocking dialog. Friction is the feature for irreversible; cheap interaction preserves safety for reversible (Nielsen #5 error prevention).

### Updated

- `docs/wiki/RULES_MAP.md` — 9 new rows (R012-R019 always-on, R024 contextual). Auto-generated block refreshed via `scripts/generate-rules-map.mjs`.
- `docs/wiki/IDEAS_BACKLOG.md` — F11 + F12 entries marked `status: resolved, shipped_in: [0.7.24]`, plus v0.7.24 entry under Shipped section.
- `CLAUDE.md` — stale version marker bumped to reflect current state.

### Not added

- No new validators for these rules yet. They are prompt-level only. If an F11 rule turns out to be frequently violated despite CORE injection (measurable via `coherent journal aggregate` over several releases), promote to a validator in a follow-up PR.
- No ADR — no new subsystem, no breaking change, existing tier architecture unchanged.

## [0.7.22] — 2026-04-20

### `coherent wiki audit` — extended checks (PR 2 from v0.7.x wiki refactor)

Three new audit passes, one bug fix. All platform-wiki housekeeping — no user-facing behavior change.

### Added

- **ADR schema audit.** Every `docs/wiki/ADR/*.md` must have frontmatter with `id`, `status`, `date`, `confidence`. `id` must match `ADR-NNNN` (four-digit zero-padded). `confidence` must be one of hypothesis/observed/verified/established. Catches ADRs added without frontmatter (would break wiki retrieval).
- **Version consistency audit.** `@getcoherent/core.version` must equal `@getcoherent/cli.version` (published together). CHANGELOG top entry must match. Mismatch is `error` for pkg/pkg, `warning` for pkg/CHANGELOG. Catches the "forgot to bump one package" drift that bit PR #28.

### Fixed

- **Evidence false-positive (PJ-001, PJ-009).** Audit now reads `evidence:` from frontmatter before falling back to body prose scan. Entries with evidence only in frontmatter (the canonical place per v0.7.3 schema) no longer get flagged. Previously `wiki audit` always printed 2 info lines against clean journal.

### Tests

- `packages/cli/src/commands/wiki.test.ts` — 9 new tests covering `extractFrontmatterAtTop`, `auditVersionConsistency` (match / cli-core mismatch / CHANGELOG drift / missing CHANGELOG / unbracketed heading).
- Full suite: 1068 passing (was 1059).

### Migration

No migration required. Existing wikis will get new warnings only if their ADRs are actually missing frontmatter fields, or if their versions are drifted.

## [0.7.21] — 2026-04-20

### `coherent check` — first cross-page validator (INCONSISTENT_CARD)

`coherent check` used to evaluate every page in isolation. A page could pass every rule individually while the **set of pages** still looked inconsistent — Reports had plain stat cards, Investments had tinted-square + Badge stat cards, everything passed, and the inconsistency only surfaced at smoke-test time. PJ-007 captured this exact failure.

v0.7.21 adds a cross-page consistency pass.

### Added

- **New validator: `INCONSISTENT_CARD`** (severity: warning). Scans all `app/**/page.tsx` files, extracts a structural signature for every stat card found (`<Card>` with icon + numeric-emphasized value), clusters by signature, and warns on any minority cluster. Signature dimensions:
  - `icon_wrapper` — `plain` (icon direct in CardHeader) vs `tinted-square` (icon inside `rounded + bg-tint/N + padding` wrapper).
  - `trend` — `none` / `inline-text` / `badge` / `arrow-icon`.
  - `value_size` — `text-2xl` / `text-3xl` / `other`.
- **New section in `coherent check` output: "Cross-Page Consistency".** Shows one issue per minority cluster with file names and both signatures. Only runs on multi-page scans (skipped when `--page X` is used).

### Rationale

- Minority-reports model: if 3 pages use signature A and 1 page uses signature B, B is the outlier. Tied clusters don't emit issues — the validator only picks a side when the majority is clear.
- Regex-based, not AST-based. Keeps zero new deps, runs in ms. AST would catch more edge cases but is overkill for the 95% of AI-generated cards that follow predictable shadcn patterns.
- Sample-size guard: needs ≥3 stat cards total across all pages before it flags anything. Two cards is noise.

### New module
`packages/cli/src/utils/cross-page-validator.ts` + 10 tests. Exports `validateCrossPage(pages)` and `extractStatCardSignature(cardBlock)` for reuse by future cross-page checks (INCONSISTENT_FILTER_BAR, INCONSISTENT_EMPTY_STATE — v0.8.x candidates).

### Tests
1047 passing (+10).

## [0.7.20] — 2026-04-20

### `coherent chat --page X` — surgical edits (M7)

Previously `--page X` took a long path: `resolveTargetFlags` wrapped the user message with the full embedded page code and a "return the full updated component code" directive, then `parseModification` made one big LLM call that regenerated the whole page. Two side effects: a cold extra LLM round-trip for intent parsing, and — per MODEL_PROFILE — Claude often "improves" parts of the page the user didn't ask to change.

### Changed

- **`--page X` bypasses `parseModification`.** When the flag is set and the target resolves, chat.ts builds an `update-page` request locally from the original (unmutated) user message: `{ type: 'update-page', target: page.id, changes: { instruction: message } }`. `applyModification.update-page` reads the file from disk and calls `ai.editPageCode(currentCode, instruction, pageName, rules)` — a single focused LLM call with the minimal-diff enforcement already shipped in v0.6.77.
- **New helper: `resolveExplicitPageTarget(options, pages)`** in `commands/chat/utils.ts`. Returns the resolved page without mutating the message (contrast with `resolveTargetFlags`, which embeds the code). Unit-tested against the same fuzzy-match pages fixture.
- **Escape hatch.** `COHERENT_DISABLE_SURGICAL_EDITS=1` forces the legacy full-regen path for the rare case surgical editing misbehaves.

### Added

- **`coherent journal prune` (J2).** Deletes fix-session YAMLs older than `--keep-days N` (default 30). Supports `--dry-run`. Closes the retention loose end from v0.7.18 (`.coherent/fix-sessions/` was previously unbounded). Uses the filename timestamp — `stat mtime` wouldn't survive git clones or archive restores. Files whose names don't parse as timestamps are conservatively kept.

### Not covered by surgical path
`--component` and `--token` targets still go through `resolveTargetFlags` + `parseModification`. They have different cascading side effects (component changes → multiple page updates; token changes → globals.css + theme regeneration) that benefit from the full intent parse.

### Tests
1037 passing (+13):
- 7 new tests for `pruneJournalSessions` (cutoff boundary, unparseable names, dry-run, non-yaml files, missing dir, hyphenated timestamp format).
- 6 new tests for `resolveExplicitPageTarget` (component/token exclusion, fuzzy-match passthrough, missing-page null).

### Rationale
From PATTERNS_JOURNAL curator notes and MODEL_PROFILE: full-page regen is the class of behaviour where Claude tweaks badge variants, adds empty states the user didn't ask for, or reformats unrelated sections. Surgical edit caps the blast radius. Planned since v0.7.2 (backlog M7) — now shipped.

## [0.7.19] — 2026-04-20

### `coherent journal` — read side of the memory feedback loop

0.7.18 captured fix sessions to `.coherent/fix-sessions/*.yaml`. 0.7.19 makes that data actionable.

### Added

- **`coherent journal list`** — lists all captured sessions chronologically with a one-line summary per session (error/warning/info totals + filename).
- **`coherent journal aggregate`** — reads every session, ranks validators by total recurrence, shows top-10 per severity with:
  - total occurrence count across all sessions
  - number of sessions the validator appeared in
  - deduplicated sample file paths
- Flags validators that recurred in 3+ sessions as PATTERNS_JOURNAL.md candidates — the curator has prioritized raw material instead of a blank page.

### Parser
The YAML shape is emitted by `fix --journal` in a narrow, stable format owned by this repo. A handwritten state-machine parser (no YAML library dep) covers it — if the format ever evolves beyond what the parser handles, we change both sides in the same commit.

### Full feedback loop now
```
coherent fix --journal           →  .coherent/fix-sessions/TIMESTAMP.yaml
coherent journal aggregate       →  ranked validators across all sessions
[human curator drafts PJ-NNN]    →  docs/PATTERNS_JOURNAL.md
coherent wiki index              →  updated retrieval index (future)
coherent chat "build X"          →  benefits from indexed lessons
```

## [0.7.18] — 2026-04-20

### `coherent fix --journal` — feedback loop between fix runs and memory

Fix output carries a lot of signal: which validators fired, on which files, at which rate across sessions. Previously that signal evaporated after each run — every smoke test forced a fresh "what's left" analysis. Now it's captured for later wiki curation.

### Added

- **`coherent fix --journal`** (opt-in flag). After running the normal fix pipeline, writes a YAML summary to `.coherent/fix-sessions/YYYY-MM-DDTHHMMSSZ.yaml` with:
  - Timestamp + coherent version in project.
  - What auto-fixers fired this run.
  - Totals: error/warning/info counts.
  - Per-severity grouping of remaining issues: validator type, count, up to 5 sample `{ path, line }` pairs.
  - File format is wiki-friendly YAML — future `coherent wiki` tooling can aggregate across many sessions to surface recurring patterns worth a `PATTERNS_JOURNAL.md` entry.
- **Discovery hint.** Default `coherent fix` runs now print `ℹ Run with --journal to capture this session for later review.` when there are remaining issues, so the feature is discoverable.

### Rationale
The single biggest gap in the memory system (rated 6.5/10 as of 0.7.8) was that smoke-test feedback didn't feed back. Every session started by re-deriving the remaining-issue analysis. This flag closes that loop at its narrowest point: persist the raw data, defer the human-judgment synthesis to separate wiki tooling.

### Next
`coherent journal aggregate` (0.7.19+) — read `.coherent/fix-sessions/*`, rank validators by recurrence, produce `hypothesis`-tagged draft entries for `PATTERNS_JOURNAL.md`. Right now captured data sits until a human reviewer or future tooling digests it.

## [0.7.17] — 2026-04-20

### CHART_PLACEHOLDER autofix — animated bar skeleton

The last remaining error class in `coherent fix` that we hadn't auto-fixed was `CHART_PLACEHOLDER` — the pattern where AI writes `<div>Chart visualization would go here</div>` instead of a real chart. A real recharts/shadcn Chart needs design intent (shape, data, axes) that a regex can't infer. But the placeholder text is objectively worse than showing something. Ship a visual skeleton.

### Added

- **`CHART_PLACEHOLDER` autofix.** Replaces the placeholder div with 7 animated bars using semantic tokens:
  ```tsx
  <div className="h-[200px] flex items-end gap-2 px-4 pb-4">
    <div style={{ height: "40%" }} className="flex-1 bg-primary/30 rounded-t-sm transition-colors hover:bg-primary/60" aria-hidden />
    ... 6 more bars with varying heights ...
  </div>
  ```
  - Explicit bars (no `.map`) — avoids false-firing `NO_EMPTY_STATE` which looks for any `.map(`.
  - `transition-colors` not `transition-all` — keeps `TRANSITION_ALL` quiet.
  - `aria-hidden` — decorative, not semantic data.
  - `bg-primary/30` + hover state — theme-adaptive, looks like a chart loading rather than dead text.

### Impact on the smoke-test project
- Errors: 3 → 1 (both `CHART_PLACEHOLDER` entries auto-fixed).
- Only remaining error is a genuine `DOUBLE_SIGN` code bug in `transactions/tx-004`.
- Realistic floor reached: every auto-fixable validator now has an autofix.

### Tests
1024 passing (+3).

## [0.7.16] — 2026-04-20

### Hotfix: CI flakiness in plan-generator tests

`generateSharedComponentsFromPlan` tests passed `'/tmp'` as projectRoot. Each test writes `coherent.components.json` + component files to that shared location. Cross-run pollution on the GitHub Actions runner caused two tests to fail intermittently — one timed out (5s limit hit), another parsed a leftover manifest with stale content ("Unexpected non-whitespace character after JSON at position 322"). Locally 55/55 passed; on CI the same code failed 2/55.

### Fixed

- Per-test `mkdtempSync(tmpdir() + '/coherent-plan-gen-')` + `afterEach` cleanup. Tests are now hermetic — no shared state between cases or runs.
- Suite-level `timeout: 15000`. The filesystem-heavy cases run ~4s locally; CI runners are 2-3× slower so the default 5s timeout left zero margin.

No runtime code changes — tests only.

## [0.7.15] — 2026-04-20

### Compact fix report + regex fixes for BROKEN_INTERNAL_LINK / HEAVY_SHADOW

> 📹 **Demo video:** [Watch on YouTube](https://youtu.be/A-rCpn6O3SI) · [Download MP4](https://github.com/skovtun/coherent-design-method/releases/download/v0.7.15/Coherent.Design.Method.DEMO.mp4) · [View in README](https://github.com/skovtun/coherent-design-method#demo)


Smoke-test on 0.7.14 showed two regressions and one UX problem:

1. `coherent fix` correctly rewrote `<Link href="/accounts">` to `<Link href="#" data-stale-href="/accounts">` — but then the validator re-flagged it as BROKEN_INTERNAL_LINK because the regex matched `data-stale-href="/accounts"` as if it were a real href. Fixed.
2. The regenerated `components/shared/ds-button.tsx` fires HEAVY_SHADOW on its `shadow-lg` class — but that shadow is the FAB affordance, not a mistake. Validator was context-blind.
3. Report output was 80+ lines for a project with 14 real issues. Dense, hard to scan, info-level noise dominated errors.

### Fixed

- **BROKEN_INTERNAL_LINK regex.** Both the validator and the autofix now use negative lookbehind `(?<![\w-])href` to avoid matching `data-stale-href` or any other `data-*-href` attribute. Autofix output no longer re-triggers the warning.
- **HEAVY_SHADOW exempts floating elements.** `fixed|absolute|sticky` in the same className → no warning. Matches design intent for FABs, pinned toolbars, popovers.
- **Shadow autofix: greedy regex bug.** Old implementation used `[^"]*\bshadow-(md|lg|xl|2xl)\b[^"]*` with greedy `[^"]*` — only the LAST shadow-* per className was replaced. `shadow-lg … hover:shadow-xl` became `shadow-lg … hover:shadow-sm` instead of both demoted. Now iterates every match per className and skips floating elements entirely.

### Changed

- **`coherent fix` report overhauled — compact by default.** The old per-file dump is now behind `--verbose`. Default view groups issues by type with counts and sample files:
  ```
  Errors (3):
    CHART_PLACEHOLDER     ×2  dashboard:255, dashboard:264
      Chart placeholder text detected
    DOUBLE_SIGN           ×1  transactions/tx-004:105
      Manual +/- prefix

  Warnings (9):
    NO_EMPTY_STATE        ×5  budgets, reports, transactions/[id], +2 more
    NO_LOADING_STATE      ×1  budgets
    NO_H1                 ×1  profile
    ...

  ℹ 22 info hints hidden. Use --verbose to see all.
  ```
  Typical output drops from 80+ lines to ~20. Info-level issues are now suppressed by default (most are `SM_BREAKPOINT`, `INLINE_MOCK_DATA`, `FORM_NO_FEEDBACK` — not actionable without taste). File paths also shorten: `app/(app)/dashboard/page.tsx` → `dashboard`.

### Tests
1021 passing (+6 cases: data-stale-href validator × 2, HEAVY_SHADOW context × 2, shadow autofix × 2).

## [0.7.14] — 2026-04-20

### BROKEN_INTERNAL_LINK — dynamic-route awareness + autofix

Previous versions of the `BROKEN_INTERNAL_LINK` validator did a flat `Set.has(href)` check against `config.pages[*].route`. That false-fired on every concrete link to a dynamic route: `<Link href="/transactions/tx-002">` was flagged even though `/transactions/[id]` exists and Next.js would happily render tx-002 at runtime.

### Fixed

- **Dynamic route matching.** `validatePageQuality(code, validRoutes)` now pre-compiles every route containing `[param]` into a regex and checks the href against those patterns before flagging. `/transactions/tx-002` ↔ `/transactions/[id]` no longer trips the validator.

### Added

- **`BROKEN_INTERNAL_LINK` autofix.** For hrefs that truly have no covering route (dynamic or otherwise), `autoFixCode` now rewrites:
  ```tsx
  <Link href="/accounts">View All</Link>
  ```
  to
  ```tsx
  <Link href="#" data-stale-href="/accounts">View All</Link>
  ```
  No more 404 on click; reviewers can grep `data-stale-href` to find dead links. The autofix needs `knownRoutes` in the `AutoFixContext` — fix.ts now passes it from `config.pages[*].route`.

### Tests
1015 passing (+5 cases: dynamic-route validator × 2, autofix × 3).

## [0.7.13] — 2026-04-20

### CLI help cleanup + RAW_IMG_TAG autofix + SM_BREAKPOINT noise roll-up

### Changed

- **`coherent --help` surface reduced from 22 to 15 commands.** Contributor-only and niche commands are now hidden but still invokable:
  - `wiki` — "Coherent source repo only — NOT for generated projects" (its own description said so, we finally acted on it).
  - `regenerate-docs` — narrower subset of `ds regenerate`; kept as hidden alias with deprecation note.
  - `baseline` — structural regression snapshot tool for platform contributors.
  - `import` — experimental Figma importer; hidden until feature stabilizes.

  Visible surface now: `init`, `chat`, `preview`, `check`, `fix`, `export`, `sync`, `rules`, `update`, `undo`, `migrate`, `components`, `ds`, `status`, `report-issue`.

- **`SM_BREAKPOINT` rolls up to a single summary.** Previously every `sm:` utility produced its own info-level entry, drowning real issues under `L19, L27, L37, L101…`. Now reported once per file as `sm: breakpoint — consider if md:/lg: is sufficient (N occurrences)`. On a typical landing page this collapses 9 lines of output into 1.

### Added

- **`RAW_IMG_TAG` autofix.** `<img src="..." width="..." height="..." />` → `<Image src="..." width="..." height="..." />` from `next/image`, adding the import if missing. Only fires when width AND height are explicit — without them Next throws at render time, so the validator would just fire again.

### Tests
1010 passing (+5 cases: SM roll-up × 2, RAW_IMG_TAG × 3).

## [0.7.12] — 2026-04-20

### DSButton client component: hides on /design-system + much more expressive

Smoke-test on a real project showed the floating "Design System" pill still rendered ON `/design-system/*` pages — the pages it's meant to jump to. Reason: the button lived as an inline `<Link>` in `app/layout.tsx`, which is a Server Component, so it couldn't check `usePathname()` to self-hide. It also looked weak: `border-border/20 bg-background/80 backdrop-blur-md` is nearly invisible on a light background.

### Added

- **`DSButton` client component** at `components/shared/ds-button.tsx`. Self-hides via `usePathname().startsWith('/design-system')`. Visual redesign:
  - Solid `bg-foreground text-background` — theme-adaptive maximum contrast.
  - Sparkles icon that rotates 12° on hover.
  - `shadow-lg shadow-foreground/25` + `ring-1 ring-foreground/10` — stands out without noise.
  - `hover:scale-[1.02] active:scale-[0.98]` — feels like an affordance, not a sticker.
- **`PageGenerator.generateDSButtonCode()`** — new generator method. Referenced by root layout template and emitted as a shared component during `coherent init`.

### Fixed

- **Root layout no longer emits inline FAB.** `generateNextJSLayout` now imports `DSButton` from `@/components/shared/ds-button` and renders `<DSButton />` before `</body>`.
- **Legacy scaffold FAB removed from `generateInitialHeaderCode`** (ProjectScaffolder) — the root-layout-level DSButton covers it; having two was noisy.
- **`coherent fix` Step 4e: auto-migrate existing projects.** Detects the old inline `<Link ... Design System>` in `app/layout.tsx`, writes `components/shared/ds-button.tsx`, replaces the inline link with `<DSButton />`, adds the import, and drops `next/link` if no other `<Link>` remains. Idempotent.

### Tests
1005 passing (+1: DSButton generator).

## [0.7.11] — 2026-04-20

### Hotfix: stale config reference in Step 4d + DOUBLE_SIGN Math.abs context

Smoke-testing 0.7.10 caught one critical bug and one remaining false-positive class:

### Fixed

- **Header regen used stale config after prune.** Step 4d captured `config = dsm.getConfig()` once, then pruned stale `navigation.items` via `dsm.updateConfig({...config, navigation: {...}})`. That creates a new config object, but the local `config` const still pointed at the old one. `new PageGenerator(config)` then emitted Header with the pruned items still present, putting the stale links right back. Fix: re-read `dsm.getConfig()` after the prune.

  Observable before: `✔ Pruned stale nav items from config: /account` then `⚠ Link to "/account" — route does not exist`. Nonsensical. After: stale href actually gone from generated Header.

- **`DOUBLE_SIGN` still fired on Math.abs-guarded formatters.** Pattern like:
  ```ts
  const abs = Math.abs(amount)
  const sign = amount < 0 ? '-' : '+'
  return `${sign}$${abs.toFixed(2)}`
  ```
  was flagged as error even though the sign is driven separately from an unsigned formatter — correct by construction. Fix: if `Math.abs(...)`, `.abs(...)`, or `signDisplay` appears within 5 lines of the ternary, demote from error to info.

### Tests
1004 passing (+2).

## [0.7.10] — 2026-04-19

### Nav cleanup hardening + DOUBLE_SIGN tiering + currency autofix

Three gaps surfaced by smoke-testing 0.7.9 on a real project:

### Fixed

- **Stale `config.navigation.items` survive old delete-page calls.** 0.7.9 introduced nav cleanup on `delete-page`, but users who deleted pages on 0.7.8 or earlier ended up with `config.navigation.items` still holding the dead route. `coherent fix` Step 4d then regenerated Header from a stale config, so the "/account" link came back. Fixed: Step 4d now prunes any `navigation.items` whose route is neither in `config.pages` nor in the auth allowlist (login/signup/reset), persists via `dsm.save()`, **then** regenerates the shared Header. Self-heal, not just surface-patch.

- **"Missing default export" false-positive on regenerated Header.** `verifyIncrementalEdit` was surfacing the default-export check on `components/shared/header.tsx` after our own regen wrote it with a named export (as it should — shared components aren't pages). `coherent fix` now skips that specific check for files under `components/shared/` and `components/ui/`.

- **`DOUBLE_SIGN` was over-firing as error.** The validator regex matched `? '+' : '-'` unconditionally, but many AI-generated patterns look like `{transaction.type === 'credit' ? '+' : '-'}{formatCurrency(amount)}` — where `amount` is unsigned and the sign comes from the type field. That's a style preference (Intl.NumberFormat is still cleaner), not a runtime bug. Split into two tiers: numeric comparison on money-domain identifiers (`amount|value|total|balance|change|delta|…`) stays **error**; type-string comparison demotes to **warning**.

### Added

- **`RAW_NUMBER_FORMAT` autofix.** `$\`${amount.toFixed(2)}\`` and `$${amount.toFixed(2)}` in JSX now rewrite to `new Intl.NumberFormat("en-US", { style: "currency", currency: "USD", minimumFractionDigits: N, maximumFractionDigits: N }).format(amount)`. One more error class `coherent fix` handles deterministically.

### Tests
1002 passing (+3 new: RAW_NUMBER_FORMAT autofix, DOUBLE_SIGN error tier, DOUBLE_SIGN warning tier).

## [0.7.9] — 2026-04-19

### Nav cleanup on delete-page + broader auto-fix coverage

Triggered by live testing: user deleted `/account` page via `coherent chat "delete account page"`. The page file vanished, config.pages was updated — but the "Account" link stayed in the Header menu. Clicking it 404'd.

Root cause was a three-way gap:
1. `delete-page` handler removed from `config.pages` but not from `config.navigation.items`.
2. Shared `components/shared/header.tsx` / `sidebar.tsx` were not regenerated after the delete.
3. `coherent fix` called `validatePageQuality()` WITHOUT `validRoutes`, so the existing `BROKEN_INTERNAL_LINK` validator never fired against stale hrefs.

### Fixed

- **`delete-page` handler now updates navigation + regens shared Header/Sidebar.** After dropping the page from `config.pages` and `config.navigation.items` in one pass, imports `PageGenerator` and rewrites `components/shared/header.tsx` (or `sidebar.tsx`, per nav type) using the updated config. Stale link can't survive a delete.
- **`coherent fix` Step 4d: stale nav link sweep.** Scans `components/shared/header.tsx` and `sidebar.tsx` for hrefs, cross-references against `config.pages` routes. Any stale href triggers regen of that file from the current config. Safe under `--dry-run` — reports what it would regen.
- **`coherent fix` Step 6 now passes `validRoutes` to `validatePageQuality()`.** `BROKEN_INTERNAL_LINK` warnings finally surface during `fix`. Previously they only fired in `check`.

### Added — broader quality auto-fix coverage

User reported 10+ error classes surviving `coherent fix`. Highest-frequency error patterns are now auto-fixed rather than merely reported:

- **`DIALOG_FULL_WIDTH` auto-fix.** `<DialogContent>` / `<AlertDialogContent>` without a `max-w-*` class gets `max-w-lg` injected. `<SheetContent>` gets `sm:max-w-md`. Existing `max-w-*` is preserved.
- **`SMALL_TOUCH_TARGET` auto-fix.** `<Button size="icon">` without explicit sizing gets `min-h-[44px] min-w-[44px]` appended, unless padding/height classes already satisfy 44px.
- **`MISSING_ARIA_LABEL` auto-fix.** Icon-only `<Button>/<button>` with a lucide-style icon child gets an inferred `aria-label`. Icon→label map handles the common set (`X`→Close, `Trash`→Delete, `Menu`→Open menu, `Pencil/Edit`→Edit, `Chevron*`→Expand/Collapse/Previous/Next, …). Buttons with visible text or an existing aria-label are left untouched.
- **`DOUBLE_SIGN` auto-fix (narrow, high-confidence).** The common AI pattern `{amount > 0 ? '+' : ''}{amount.toFixed(2)}` on an already-signed value gets rewritten to `new Intl.NumberFormat({ signDisplay: "always", ... }).format(amount)`. Fix only applies when sign var === value var — broader patterns stay reported-only, since the transformation is risky.

### Tests
999 passing (+13 new cases: autofix + Sheet width exemption).

### Also fixed
- **Generated `components/shared/header.tsx` tripping its own validators.** The `generateSharedHeaderCode` Design-System FAB used raw `bg-black/60 text-white border-white/20` → now `bg-foreground/80 text-background border-foreground/20`. Mobile `SheetContent` used plain `w-72` without `max-w-*` → validator now recognizes `w-*` on Sheet as a valid width cap (it's a side drawer, not a centered modal).

### Memory quality score
Unchanged at ~6.5/10. This release is product polish, not retrieval quality.

## [0.7.8] — 2026-04-20

### Compound delete + synonym expansion + prompt-injection guard

Three improvements triggered by live testing after 0.7.7:

**1. Compound delete** — `coherent chat "delete the account page and the delete-account page"` failed after 0.7.7 because the greedy regex captured both page names as a single target. Fixed: split compound targets by `and` / `&` / `,`, emit one `delete-page` per resolvable target. Unresolvable parts are reported as warnings. When NO target resolves, fall back to LLM (regex probably over-matched).

**2. Synonym query expansion** — curated domain synonym map (`modal↔dialog`, `sheet↔drawer`, `chart↔graph`, `stat↔kpi↔metric`, `delete↔remove↔drop`, etc.). Expanded tokens get 0.5x weight so real terms still dominate ranking, but "popup dialog too wide" now correctly finds PJ-008 (which describes "modal"). Bridges keyword→semantic gap without loading an embedding model.

**3. Prompt-injection sanitization** — new `src/utils/wiki-sanitizer.ts` strips known LLM-jailbreak patterns from wiki entries before injection: "ignore previous instructions", `system:` role rebinding, ChatML/Llama special tokens, env-var exfiltration prompts, role re-binding. Also truncates over-long entries (>4KB). Wraps context in explicit "DATA, not instructions" boundary. Finally closes the 0/10 prompt-injection criterion.

### Added
- `docs/wiki/BENCH.yaml` gained 3 synonym cases (popup→modal, kpi→stat, remove→delete). All at 100% precision@1.
- `src/utils/wiki-sanitizer.ts` + 9 tests covering injection patterns.

### Tests
986 passing (+8 new).

### Memory quality score
5.8/10 → **~6.5/10**. Prompt-injection: 0→6. Retrieval: 5→6. Next: opt-in semantic embeddings (0.7.9 optional, OpenAI API).

## [0.7.7] — 2026-04-20

### Destructive pre-parser + wiki improvements (PJ-009 regression fix + memory quality bump)

**Root-causes two layers of failure seen in the user's retry after 0.7.6:**
1. AI misinterpreted "delete account page" as `add-page` (despite RULE 4 in prompt). Even with rule text, Claude at t=0.3 sometimes missed it.
2. The normalizer silently coerced `add-page` → `update-page` when target route existed, hiding the AI's misinterpretation.

### Added — fix the delete-page regression
- **`src/agents/destructive-preparser.ts`** — deterministic pattern match for `delete|remove|drop|trash|get rid of X page|component`. Runs BEFORE LLM, emits delete-page/delete-component directly. Bypasses AI ambiguity entirely.
- **"create a delete-X page" disambiguation** — `add a delete account page` (feature) does NOT match the destructive pattern.
- **Normalizer destructive-intent guard** — if user's message contains destructive verbs but no delete-* request was emitted, refuse instead of silently creating/updating.
- **`chat.ts` fail-fast** — destructive user intent without delete-* request → clear error, no silent coercion.

### Added — wiki retrieval quality
- **Confidence-weighted ranking.** `verified` entries +20%, `established` +30%, `hypothesis` -30%. Old entries with no confidence default to 1.0x. Finally uses the YAML confidence tags shipped in 0.7.3.
- **Freshness decay.** Entries with `date:` frontmatter get a gentle linear decay: 0-180 days = 1.0x, 180-720 days = 1.0x → 0.7x. Foundational ADRs not buried.
- **`coherent wiki bench`** — deterministic retrieval benchmark against `docs/wiki/BENCH.yaml` (10 hand-curated query/expected pairs). Reports precision@1 and @3. Exits non-zero if p@1 < 0.8. Current: **100% @1 and @3**.
- **`docs/wiki/BENCH.yaml`** — benchmark test cases covering all 9 PJ entries + the 0001 ADR.

### Tests
978 passing (+14 for destructive pre-parser). 66 test files.

### Memory quality score
5.0/10 → **~5.8/10**. Confidence tags now affect ranking, freshness shapes retrieval, bench catches regressions, destructive intent is deterministic. Next: prompt-injection safety (0), semantic embeddings (0.7.8).

## [0.7.6] — 2026-04-20

### Hotfix for 0.7.5 — request-parser VALID_TYPES missed delete-page/delete-component

0.7.5 added `delete-page` / `delete-component` to the `ModificationRequest` union type, handler, and prompt training. But **request-parser.ts had its own runtime VALID_TYPES allowlist** that wasn't updated — so the AI's `delete-page` output was rejected with `Unknown action "delete-page"` before reaching the handler.

Runtime behavior now matches compile-time types. `coherent chat "delete account page"` emits `delete-page`, passes validation, hits handler, removes file. Caught by live smoke test immediately after publishing 0.7.5.

### Meta
- **MODEL_PROFILE note:** when introducing a new ModificationRequest type, four places need updating in lock-step:
  1. `packages/core/src/types/design-system.ts` — union member
  2. `packages/cli/src/commands/chat/modification-handler.ts` — switch case
  3. `packages/cli/src/commands/chat/request-parser.ts` — VALID_TYPES allowlist
  4. `packages/cli/src/agents/modifier.ts` — prompt training (if AI-detectable)
- Audit: these four locations could be derived from one source-of-truth enum. Logged as an idea.

## [0.7.5] — 2026-04-20

### Delete-page / delete-component (PJ-009)

User reported: `coherent chat "delete account page"` created a new Delete Account feature instead of removing the Account page. Root cause: no deletion type existed in the `ModificationRequest` schema — AI had nowhere to route the request, fell back to feature interpretation.

### Added
- **`delete-page`** — new `ModificationRequest` type in `@getcoherent/core`. Handler in `modification-handler.ts`:
  - Resolves target by id/name/route (same fuzzy match as `--page`)
  - Refuses to delete the root page (`/`) — too destructive, too easy to trigger by accident
  - Deletes the matching `app/<route>/page.tsx` (checks all route groups)
  - Cleans up the empty route directory
  - Removes the page from `design-system.config.pages[]`
  - Backup created automatically (via existing chat-command backup), `coherent undo` restores
- **`delete-component`** — same for shared components. Removes file + manifest entry. Warns about dangling imports on pages.

### Added — parser training
- **RULE 4 in modifier prompt** — explicit DELETE/REMOVE intent block teaching the AI:
  - "delete X page" / "remove X page" / "get rid of X page" → `delete-page`
  - Disambiguation: "add a delete-account page" = feature, "delete the account page" = removal
  - "the" / specific reference → deletion; "a" / "feature to" → feature page

### Tests
964 passing. Type-level coverage of delete-page / delete-component via new `ModificationRequest` union members.

## [0.7.4] — 2026-04-20

### Wiki retrieval (TF-IDF) — AI reads platform memory at chat-time

Memory quality 4.7 → 6.5. AI now receives top-3 most relevant wiki entries (PATTERNS_JOURNAL, ADR, MODEL_PROFILE) injected into every chat prompt, ranked by TF-IDF against the user's message. Past lessons compound without manual effort.

### Added
- **`src/utils/wiki-index.ts`** — TF-IDF index builder. Scans `docs/PATTERNS_JOURNAL.md` (by PJ-NNN heading), `docs/wiki/ADR/*.md` (each ADR as one doc), `docs/wiki/MODEL_PROFILE.md` + `docs/wiki/IDEAS_BACKLOG.md` (by ### section), with YAML frontmatter + code-fence awareness. Tokenizer preserves kebab-case identifiers (Tailwind classes, React components).
- **`scripts/build-wiki-index.mjs`** — standalone postbuild script that emits `dist/wiki-index.json` bundled with the published package. No external deps.
- **`coherent wiki index`** — rebuild retrieval index on demand.
- **`coherent wiki search <query>`** — query the index from CLI. Returns top-N matches with score.
- **Modifier integration** — `modifier.ts` loads the packaged index at chat-time, retrieves top-3 entries for the user's message, injects as "WIKI CONTEXT" in the LLM prompt. Graceful no-op when index absent.

### Why TF-IDF not embeddings (yet)
- Zero dependencies (no Xenova 100MB model, no OpenAI API cost).
- Works offline, testable in CI, instant first-run.
- Captures ~80% of the value — kebab-case identifiers (`bg-primary`, `CardHeader`) already carry high signal for this corpus.
- Upgrade path: `retrieve()` interface is swappable to embeddings in 0.8.x without touching callers.

### Fixed in wiki parser
- Code fences (```yaml) no longer confuse the YAML frontmatter detector.
- Markdown horizontal rules (`---` without key:value following) no longer mistaken for frontmatter delimiters.

### Journal
- **PJ-009** added — `coherent chat "delete account page"` creates a Delete Account feature instead of removing the Account page. Root cause: no `delete-page` type in ModificationRequest schema. Fix planned for 0.7.5.

### Tests
964 passing (+12 for wiki index: tokenizer, scanner, TF-IDF, persistence, frontmatter, code fences). 65 test files.

## [0.7.3] — 2026-04-20

### Wiki W6/W7 + targeted auto-heal guidance

Strengthens the wiki with structured confidence and supersession, and makes auto-heal meaningfully targeted per validator type (not just a generic "fix these" prompt).

### Added — wiki structure
- **YAML frontmatter on journal entries.** `coherent wiki reflect` now emits `--- id/type/confidence/status/date ---` frontmatter above each appended entry.
- **Confidence levels.** `hypothesis | observed | verified | established`. Template asks for it explicitly; audit flags entries missing it.
- **Supersession check in audit.** RULES_MAP rows with `superseded_by: RXXX` must reference real IDs; audit flags orphans.
- Retrofitted all existing PJ-001 … PJ-008 entries with frontmatter + confidence tags.

### Added — auto-heal guidance map
- **`src/utils/auto-heal-guidance.ts`** — per-validator fix guidance for 30+ issue types. When the auto-fix loop calls `ai.editPageCode()`, it now sends targeted remediation pattern for EACH issue type instead of a generic "fix these" prompt.
- Covers all new 0.7.x validators (DIALOG_FULL_WIDTH, SEARCH_ICON_MISPLACED, FILTER_DUPLICATE, CHART_PLACEHOLDER, TABLE_COLUMN_MISMATCH, DOUBLE_SIGN, etc.) plus long-standing ones (RAW_COLOR, TEXT_BASE, NESTED_INTERACTIVE).
- `buildFixInstruction()` groups issues by type, renders per-type sections, appends scope-limit ("fix ONLY the listed issues; do not refactor unrelated code").

### Tests
952 passing (+5 new). 64 test files.

## [0.7.2] — 2026-04-20

### Wiki infrastructure — auto-generated rules map, reflection CLI, audit command

Makes the platform-level LLM wiki semi-automatic. Rules map now derives from code (no more hand-sync drift). Reflection CLI lowers the friction for appending new bug/model/idea entries. Audit command flags wiki rot.

### Added
- **`scripts/generate-rules-map.mjs`** — parses `design-constraints.ts` (rule block names + first-line descriptions) + `quality-validator.ts` (issue types + messages) + `templates/patterns/*.tsx` → emits an auto-generated section in `docs/wiki/RULES_MAP.md`. Runs as part of `npm run build` (postbuild hook) and via `pnpm --filter @getcoherent/cli generate-rules-map`.
- **`coherent wiki reflect`** — opens a reflection template in `$EDITOR` with three sections (bug / model behavior / idea). Filled sections append as structured entries to `PATTERNS_JOURNAL.md`, `MODEL_PROFILE.md`, `IDEAS_BACKLOG.md`. Only runs inside the Coherent source repo.
- **`coherent wiki audit`** — sanity-checks the wiki: missing top-level headers, stub files, PATTERNS_JOURNAL entries without evidence (SHA/screenshot) or fix version, missing AUTO-GENERATED markers, CLAUDE.md not referencing the wiki. Exits non-zero on errors, warnings/info are advisory.

### Tests
947 passing (unchanged — tests added in 0.7.3).

## [0.7.1] — 2026-04-19

### Patterns expansion + platform wiki

Directly prompted by user bugs on Reports/Investments (inconsistent stat-cards) and Create New Budget dialog (full-width modal). Adds 5 more golden patterns and the meta-infrastructure for platform-level decision tracking.

### Added — golden patterns (5 new)
- `templates/patterns/dialog.tsx` — canonical shadcn Dialog with max-w-lg default.
- `templates/patterns/dropdown-menu.tsx` — row actions / context menu (destructive items bottom, with Separator).
- `templates/patterns/alert-dialog.tsx` — destructive confirmations only. Non-destructive prompts use regular Dialog.
- `templates/patterns/sheet.tsx` — side drawer with side="right" default, sm:max-w-md width.
- `templates/patterns/pagination.tsx` — shadcn Pagination with 5-page window + ellipsis.

`pickGoldenPatterns()` now returns 9 total patterns (keyword-scoped).

### Added — validators (3 new)
- `DIALOG_FULL_WIDTH` — flags `<DialogContent|AlertDialogContent|SheetContent>` without a `max-w-*` class.
- `DIALOG_CUSTOM_OVERLAY` — flags `<div className="fixed inset-0 bg-black/...">` when no shadcn Dialog imports are present (tells user to use shadcn primitives).
- `ALERT_DIALOG_NON_DESTRUCTIVE` — flags AlertDialogAction labels that don't match destructive verbs (delete, remove, cancel, logout, etc.).

### Added — CORE constraint
- **OVERLAYS section** — Dialog / AlertDialog / Sheet / Popover / DropdownMenu rules: shadcn primitives only, explicit max-w, AlertDialog only for destructive actions.

### Added — platform wiki
- `docs/PATTERNS_JOURNAL.md` — append-only log of AI-output failure patterns we've observed, root causes, and responses. Format: bug → cause → rule/validator/pattern → version.
- `docs/wiki/README.md` — index and usage guide.
- `docs/wiki/ADR/0001-golden-patterns-over-word-rules.md` — first architectural decision record documenting the v0.7.0 philosophical shift.
- `docs/wiki/MODEL_PROFILE.md` — empirical notes on Claude Sonnet 4's systematic behaviors (what it favours, where it breaks, how prompts respond).
- `docs/wiki/RULES_MAP.md` — living index of every rule in design-constraints.ts with origin bug, validator, golden pattern, version history.

### Tests
947 passing (+14 new for dialog/dropdown/alert-dialog/sheet/pagination + 3 overlay validators). 63 test files.

## [0.7.0] — 2026-04-19

### Foundation: golden patterns, CLI strict mode, change summary, surgical edit guard, table schema rule

Shifts Coherent from "word-based rules interpreted by AI" toward "golden pattern references copied verbatim". The three filter-bar failures in two days prompted this direction.

### Added — golden patterns library
- **`packages/cli/templates/patterns/`** — complete reference implementations for filter-bar, stat-card, empty-state, chart-card. These are documentation for humans AND the AI.
- **`pickGoldenPatterns()`** in `src/agents/golden-patterns.ts` — injects the relevant pattern source into every chat prompt based on keyword match. Only the patterns that match the request ride along, keeping token cost scoped.
- Design constraints now point AI to golden patterns as ground truth, not prose descriptions.

### Added — CLI ergonomics
- **`--allowExcessArguments(false)` on `coherent chat`.** Commander now errors on stray positional args. Fixes the silent-drop bug where \`coherent chat "msg1" --page X "msg2"\` dropped the second message without warning.
- **Post-chat change summary.** After every \`coherent chat\`, shows per-page line-count delta + added/removed imports. Concrete sanity check beyond \`✅ Success!\`.
- **Target-modified verification.** When \`--page X\` is used, compares file content before/after apply. If unchanged → warns the user their instruction may have been misunderstood.
- **Skip-architecture-plan guard.** When \`--page X\` is used and the LLM hits \`RESPONSE_TRUNCATED\`, the CLI no longer falls through to full-project \`splitGeneratePages\` (which would regenerate 15 pages). Instead it surfaces a clear error: "response too large for a single-page edit; be more specific or drop --page".

### Added — design constraint
- **Table column schema rule** in RULES_DATA_DISPLAY — mandates a single \`columns: ColumnDef[]\` array mapped over both header and body. Structurally prevents the TABLE_COLUMN_MISMATCH bug (headers defined, cells forgotten).

### Tests
933 passing (+7 new for golden patterns). 63 test files.

## [0.6.101] — 2026-04-19

### `coherent check --page <name>` — scope check to a single page

### Added
- **`--page <name>` flag on `coherent check`.** Filters the scan to one specific page file using the same `resolvePageByFuzzyMatch` resolver as `coherent chat --page` — so `coherent check --page accounts` (plural) correctly picks up `/account`. Useful for tight feedback loops when iterating on a single page without wading through whole-project output.

### Why
User ran `coherent check --page transactions` (reasonable intuition) and hit `error: unknown option '--page'`. The flag existed on `chat` but not `check`, making parity between commands inconsistent. Fixed.

## [0.6.100] — 2026-04-19

### Filter-bar discipline: rule + 3 validators

Third filter-bar failure from the same user in two days. Root cause: CORE had no explicit layout recipe for toolbars (search + selects + date range), so AI freelanced — produced duplicate filters, uneven heights, and sibling-placed search icons.

### Added — constraint
- **FILTER BAR / TOOLBAR rule in CORE_CONSTRAINTS.** Specifies one row on desktop, flex-wrap layout, ordering (search first, flex-1 widest), uniform h-10 heights, no-Card wrapper, no duplicates, and the canonical search-icon-inside-relative-wrapper pattern. Full example in RULES_FORMS.

### Added — validators (3 new)
- **FILTER_DUPLICATE** — flags when the same filter dimension is rendered as both a `<Select>` and a `<Button>` in a toolbar (e.g., "All Categories" dropdown + "Categories" button).
- **FILTER_HEIGHT_MISMATCH** — flags when filter controls in the same block use different `h-N` classes (mix of h-8/h-9/h-10).
- **SEARCH_ICON_MISPLACED** — flags when `<Search />` / `<MagnifyingGlass />` is rendered as a sibling of `<Input>` (icon ends up above/below the field) instead of absolute-positioned inside a relative wrapper with `pl-9` on the Input.

### Tests
926 passing (+9 new). 62 test files.

## [0.6.99] — 2026-04-19

### Charts, nested-containers ban, number-format discipline, plan-level chart injection, baseline regression detection, report-issue CLI

### Added — constraints & validators
- **No nested bordered containers** (CORE + RULES_CARDS_LAYOUT). Catches the "card-in-card" AI-slop where the section header already sits in a Card and children add another border/shadow. BAD/GOOD examples included in prompt.
- **Chart rules** (CORE + RULES_DATA_DISPLAY). Full pattern: shadcn Chart install, recharts imports, chart-type picking (AreaChart/BarChart/LineChart/PieChart), `var(--chart-1..5)` colors only, fixed heights (h-[200/300/400]), CartesianGrid usage, ChartTooltip/ChartLegend, empty-state pattern, complete example block.
- **Number formatting** (CORE). `Intl.NumberFormat` for money/percent/counts. Ban `toFixed` concat with currency symbols.
- **Mock data location** (CORE). Arrays with 5+ elements must live in `src/data/*.ts`, not inline.
- **Chart placeholder validator** (`CHART_PLACEHOLDER`) — flags "Chart visualization would go here" family of stubs.
- **Empty-box-as-chart validator** (`CHART_EMPTY_BOX`) — flags `<div className="h-[300px] bg-muted"/>` alone.
- **Raw number-format validator** (`RAW_NUMBER_FORMAT`) — flags `${value.toFixed(2)}` next to `$`.
- **Inline mock data validator** (`INLINE_MOCK_DATA`) — flags 5+ element object arrays in app/.
- **Double-sign validator** (`DOUBLE_SIGN`) — flags `${x < 0 ? '-' : '+'}$...` patterns that render as `--` / `++` in UI.
- **TableHead/TableCell mismatch validator** (`TABLE_COLUMN_MISMATCH`) — flags tables with empty-column bug (headers defined, cells forgotten).

### Added — pipeline
- **Plan-level chart auto-injection.** `ensureChartComponentInPlan()` adds a `StatsChart` shared component to `plan.sharedComponents` when the plan has dashboard/analytics/reports pages OR section notes mention chart/graph/trend keywords. Skipped if plan already has a chart component or sharedComponents is at the 12-item cap.
- **Fuzzy page match in `--page` flag.** `resolvePageByFuzzyMatch()` handles plural↔singular (`accounts` → `/account`), prefix (`dash` → `/dashboard`), and route-segment fallback. Fixes the bug where `--page accounts` fell through to full-project regeneration.

### Added — commands & infra
- **`coherent baseline`** — structural regression check. Fingerprints every page by (validator issues, UI imports, shared imports, LOC). Saves to `.coherent/visuals/baseline-YYYY-MM-DD-N.json`. On re-run, compares against latest and reports deltas (new issues, dropped components, significant line-count shrink).
- **`coherent report-issue`** — opens a pre-filled GitHub issue with CLI/project versions, page path, pages list, OS, node version. Options: `--page`, `--screenshot`, `--title`, `--body`, `--no-open`.
- **`check-constraint-budget` postbuild script** — tracks tokens in always-sent rule bundle (CORE_CONSTRAINTS + DESIGN_QUALITY_COMMON + VISUAL_DEPTH + INTERACTION_PATTERNS). Current baseline ~5400 tokens. Warns above 6500, flags 7500+. Informational; never fails CI.

### Tests
917 passing (+64 new for charts/nested-cards/fuzzy match/table mismatch/double sign/baseline/report-issue). 62 test files.

## [0.6.98] — 2026-04-19

### Real cancellation + experimental parallel phases

### Added
- **AbortSignal in `AIProviderInterface`.** Both Claude (Anthropic SDK) and OpenAI providers now accept `{ signal }` on `parseModification()`. When `COHERENT_REQUEST_TIMEOUT_MS` fires (or the user hits Ctrl+C) the in-flight HTTP request is actually aborted instead of running to completion in the background and burning tokens.
- **`withAbortableTimeout()`.** Factory-based helper that creates an `AbortController`, passes the signal to the caller, and aborts on timeout. Used by single-path + Phase 1/3/6 `parseModification` call sites. Phase 2/5 still race-only (follow-up: extend signal to `generateArchitecturePlan` / `generateSharedComponentsFromPlan`).
- **Experimental Phase 3 ∥ Phase 5 parallelization** behind `COHERENT_EXPERIMENTAL_PARALLEL_PHASES=1`. When enabled, shared-component generation starts concurrently with home-page generation using an atmosphere-derived style hint (`renderAtmosphereStyleHint(plan.atmosphere)`) instead of waiting for home-page `styleContext`. Saves ~20-30s on multi-page runs. Default OFF until visual regression benchmark confirms no quality drop.
- **`renderAtmosphereStyleHint()`** — compact style hint (background + accents + spacing + fonts + primary) derived from `plan.atmosphere`. Used as Phase 5 `styleContext` fallback when Phase 3 hasn't finished yet.

### Tests
853 passing (+4 new for `withAbortableTimeout`, `renderAtmosphereStyleHint`). 60 test files.

## [0.6.97] — 2026-04-19

### Progress feedback, request timeouts, clean Ctrl+C

Broad prompts like `coherent chat "create me ui for a financial app"` used to sit on `Parsing your request...` for 30–90s with no visible progress, and a hung LLM would freeze the CLI indefinitely. All fixed.

### Added
- **Broad-intent detection.** `hasBroadAppIntent()` promotes prompts like "create/build/generate … app/website/platform/saas" to the staged `splitGeneratePages` pipeline so the user sees `Phase 1/6…6/6` instead of one frozen spinner. Exposed via `isMultiPageRequest()` — single source of truth for the "is this multi-page?" decision.
- **Spinner heartbeat.** `startSpinnerHeartbeat()` rotates spinner text through time-based stages during any single blocking LLM call. Active in:
  - single-path `parseModification` (Planning → Generating → Writing → Finalizing → Still working @ 150s)
  - Phase 2/6 architecture plan (Grouping → Planning shared components → Still thinking)
  - Phase 3/6 home page (Drafting → Filling sections → Polishing)
  - Phase 5/6 shared components (Building → Writing → Finalizing)
- **Request timeouts.** `withRequestTimeout()` wraps every LLM call. Default 180s, override with `COHERENT_REQUEST_TIMEOUT_MS`. Fails with a clean `RequestTimeoutError` and a tip instead of an infinite hang.
- **SIGINT handler.** Ctrl+C now stops the spinner, releases the project lock, and exits 130 cleanly — no more orphaned spinner frames or stale `.coherent/.lock` files.
- **DEBUG phase timings.** `COHERENT_DEBUG=1` prints per-phase elapsed time (e.g. `[timing] Phase 3 Home page: 38.2s`) so bottlenecks are visible.
- **Non-TTY progress.** In CI or piped output, heartbeat stages mirror to stderr as `… Planning page structure...` lines — progress reaches logs even when the spinner frame is invisible.

### Changed
- **Multi-page keyword threshold 4 → 3.** Three mentioned page names (e.g. "dashboard, settings, pricing") is already enough output to risk JSON truncation in a single-shot call; route them through the split pipeline.

### Fixed
- **Heartbeat respects `spinner.isSpinning`** — won't overwrite text on a spinner the caller has already failed/succeeded.
- **Stale test for public layout width** — test asserted `max-w-7xl` but the layout was intentionally changed to full-width in v0.6.96.

### Tests
845 passing (+32 new for heartbeat, broad-intent, multi-page detection, timeout, debug timer). 60 test files.

## [0.6.96] — 2026-04-18

### Design recommendations engine + DS Quick Links consistency

### Added
- **`design-recommendations.ts`** — deterministic project analyzer. Runs automatically at the end of `coherent check` and writes `recommendations.md`. 10 checks: color system, empty states, layout variety, component reuse, spacing consistency, typography hierarchy, dark mode, interaction states, responsive breakpoints, accessibility.

### Fixed
- **Quick Links counters unified** — all counters in title, arrow always `→` (scannable right-aligned column).
- **Landing/root layout is now full-width** — removed `max-w-7xl` wrapper so marketing pages control their own container widths.
- **DS button placement** — consistent across root layout template and all public pages.

## [0.6.94] — 2026-04-18

### Quality Overhaul — competitive gap closure + 5 bug fixes

Driven by competitive analysis vs ui-ux-pro-max-skill (67K stars, 161 rules). Closes accessibility, interaction, and performance gaps while fixing all 5 known E2E bugs.

### Fixed
- **primaryHint reaches page generation.** `renderAtmosphereDirective()` now emits primary color directive ("Use zinc tones for --primary token").
- **Negative dates "-2341m ago" → clean format.** `formatRelative` helper guards `d < 0` for future-dated mock data.
- **--page refine ~50% failure → graceful handling.** `resolveTargetFlags` sends "generate from scratch" message instead of empty code block when page file missing.
- **FilterBar contract drift.** `filterManifestForPage` overlays plan's authoritative props interface onto stale manifest entries.
- **Plan cap raised 8→12.** Prevents sharedComponents validation failure when existing plan + AI additions exceed old limit.
- **Phase 4.5 → Phase 5.** Renumbered pipeline phases to clean 1-6 sequence (no fractional phases).

### Added
- **9 quality rules** (closes gaps vs ui-ux-pro-max-skill):
  - Pre-gen: aria-label on icon buttons, 44px touch targets, no emoji in UI, loading states for async buttons, escape routes in dialogs, prefers-reduced-motion
  - Post-gen validator: MISSING_ARIA_LABEL, SMALL_TOUCH_TARGET, EMOJI_IN_UI checks
- **Token regeneration from atmosphere.primaryHint.** "zinc" → `--primary: #18181b`. 8 color presets: zinc, emerald, indigo, rose, amber, teal, violet, slate. Buttons, links, focus rings change to match mood.
- **Industry mood presets.** Healthcare → soft-warm/blue, ecommerce → minimal-paper/amber keywords auto-detected by `extractAtmosphereFromMessage`.
- **prefers-reduced-motion** in scaffold globals.css (both v3 and v4 paths).
- **color-presets.ts** — new utility: primaryHint → hex mapping with light/dark variants.

### Tests
813 passing (+22 new). 60 test files.

## [0.6.93] — 2026-04-16

### Fixed
- **Tailwind v4 global border rule leaked onto every element.** Scaffolded `app/globals.css` had `* { border-color: var(--border); }` at the **top level** (outside any `@layer`). Tailwind v4 cascade layers put unlayered rules AFTER all layered utilities — so this rule overrode `.border-transparent` (and similar). Symptom: every shadcn `TabsTrigger` (which uses `border border-transparent` as layout-stability placeholder) showed a visible `--border` outline on inactive tabs. Fix: wrap the `*` + `body` block in `@layer base { ... }` in both `tailwind-version.ts` v4 generator and the existing Projector file.

### Added
- **Metrics-position rule in `DESIGN_QUALITY_APP`.** New section: when a page has BOTH a summary metrics strip AND a detail view (table/list/grid), metrics MUST go ABOVE the detail view. Stops the AI from placing Total/InProgress/Completed/HighPriority cards at the bottom of the Tasks page (observed in v0.6.92 generation) — an anti-pattern that forces users to scroll past all data before seeing the summary.

### Rationale
Two visible UX bugs spotted while reviewing the v0.6.92 Projector screenshots:
1. Settings tabs rendered outlined rectangles for inactive tabs (user: "I've never seen shadcn tabs look like this"). Root cause: cascade-layer leak, fixed at scaffold level.
2. Tasks page stats strip at the bottom, below the table (user: "I've never seen such cards placed at the bottom"). Root cause: no rule enforcing stats-above-detail ordering, added to app-type design quality block.

## [0.6.92] — 2026-04-16

### Added
- **First-class `atmosphere` field on the architecture plan.** New `AtmosphereSchema` captures `moodPhrase`, `background`, `heroLayout`, `spacing`, `accents`, `fontStyle`, and `primaryHint`. The plan AI extracts these from the user message; a deterministic fallback (`extractAtmosphereFromMessage`) catches mood phrases the AI missed (e.g. "premium and focused, Notion meets Linear" → `dark-zinc / split-text-image / tight / monochrome / mono-labels / zinc`). Persisted in `.coherent/plan.json` so refinements inherit it.
- **Atmosphere directive prefixes every page generation.** `renderAtmosphereDirective` produces an imperative block ("Dark sections use bg-zinc-950. NO pure white. NO gradient backgrounds.") that goes FIRST in both anchor-page and per-page Phase-5 prompts. Replaces the previous structure where mood was buried mid-prompt under 6 tiers of constraints — primacy bias was working against atmospheric directives. Block is suppressed when atmosphere is fully default (no token waste).

### Fixed
- **Mood directives ignored in generated output.** Root cause: the `MOOD → CONCRETE CSS` table added in 0.6.91 was inside `DESIGN_THINKING`, ~250 lines into the system prompt — past the AI's primacy window. Even when present, the mood was treated as one constraint among many. New atmosphere block is a single short directive at prompt position #2 (right after page name), with explicit "REJECT these defaults" enumeration of generic-SaaS patterns to avoid.

### Rationale
Three sequential E2E tests (v0.6.88, v0.6.89, v0.6.90) all produced visually identical "AI-generic SaaS" landings despite explicit "premium, Notion meets Linear" in the prompt. Functional rules (typography, semantic tokens, dates) translated cleanly; visual/atmospheric rules did not. This release moves atmosphere from "one rule among many" to "first directive, deterministic fallback, persisted in plan." Tests: +9 (atmosphere extraction + directive rendering).

## [0.6.91] — 2026-04-16

### Added
- **Mood → concrete CSS table in `DESIGN_THINKING`.** Six common mood phrases ("premium / Notion meets Linear", "bold / playful", "minimal / editorial", "dark and focused", "warm / approachable", "technical / developer") now map to specific background, hero treatment, spacing, and accent decisions. Replaces vague "consider the mood" guidance with enforceable directives. Includes priority rules: brand hints ("X meets Y") outweigh generic SaaS defaults; conflicting moods default to the second-mentioned.

### Rationale
End-to-end Projector test confirmed a long-standing concern: rules ARE injected (verified `modifier.ts:281-301` ships all six tiers), but the AI applies functional rules (typography, semantic tokens, dates) far better than visual/atmospheric ones. "Premium and focused — think Notion meets Linear" produced a generic SaaS landing identical to a 2024-era output. Cause: mood phrases were treated as vibes-to-consider, not directives-to-enforce. The new table makes mood translation deterministic — if you say "premium", you get the dark+monochrome+tight treatment, not centered+gradient+3-card.

This is one of several improvements needed for visual quality. Future work: adversarial verification phase ("does this look like generic AI SaaS?"), brand atmosphere templates, and font-pair selection per mood.

## [0.6.90] — 2026-04-16

### Fixed
- **Sidebar nav links rendered empty.** When the plan declared a `sidebar` group, `split-generator.ts` generated `components/shared/sidebar.tsx` immediately — but `config.navigation.items` was still empty (pages hadn't been saved yet) and `config.navigation.type` was still `'header'` (init scaffold default). Result: every app page showed only the "Projector" logo, no nav links. Fix: in the same Phase-2 sidebar block, sync `navigation.type → 'sidebar'` and pre-populate `navigation.items` from `plan.groups[sidebar].pages`. The post-Phase-5 `regenerateLayout` pass then sees real items and re-emits a sidebar with menu entries.
- **Mis-tagged widgets injected into root layout (DataTable crash).** `integrateSharedLayoutIntoRootLayout` injected ANY component with `type === 'layout'` into `<body>`. AI plans sometimes mis-tag DataTable / ProgressBar as `layout`; injecting them blew up at runtime ("Cannot read properties of undefined (reading 'filter')"). Fix: name-based whitelist — only inject components whose name matches `/header|footer|topbar|nav|navbar/`. New test covers DataTable rejection.
- **Plan generator type rules.** Added explicit guidance in the planner system prompt: `"layout"` is RESERVED for site chrome (Header/Footer/Topbar/Navbar). DataTable → `data-display`, FilterBar → `form`, StatCard → `widget`, etc. Reduces mis-tags at the source.

### Added
- **Anti-pattern: raw ISO in JSX.** Strengthened the date rule in `CORE_CONSTRAINTS`: explicit BAD/GOOD examples for `<span>{item.createdAt}</span>` (shows "2026-04-16T07:45:05.094Z" — broken-looking) vs `toLocaleDateString()` / `formatDistanceToNow`. Includes a copy-paste `formatRelative` helper for projects without date-fns.

### Rationale
End-to-end test of the Projector tutorial revealed three runtime/UX bugs the article promises against. Empty sidebar made dashboard screenshots look broken. DataTable injection caused 500 errors on `/`. Raw ISO timestamps appeared in the dashboard activity feed despite the existing date rule. All three were silent in single-component tests.

## [0.6.89] — 2026-04-16

### Fixed
- **`coherent check` reuse warnings — 92% noise reduction** (37 → 3 on Projector test). Two bugs in `reuse-validator.ts` + `check.ts`:
  1. Layout-mounted components (e.g. `AppSidebar` in `app/(app)/layout.tsx`) were warned as "available but not imported" on every page in the group. They live in layout — pages don't need to re-import them. Fixed by skipping components whose `usedIn` array contains a `layout.tsx` path.
  2. `check.ts` did not pass `plannedComponentNames` to `validateReuse`, so every relevant component type was checked against every page regardless of whether the architecture plan said the page should use it. Fixed by loading `.coherent/plan.json` and building a per-route planned-component set.
- **`check.ts` no longer scans `layout.tsx` files for reuse warnings.** Previously, `findTsxFiles()` returned both `page.tsx` and `layout.tsx` files; only pages should be checked for missed component reuse.

### Rationale
The Projector tutorial article promises a clean `coherent check` output, but the real run produced 37 reuse warnings — most of them false positives flagging layout-mounted nav. Two new tests cover the fix (`reuse-validator.test.ts`).

## [0.6.88] — 2026-04-15

### Fixed
- **App name from prompt always takes precedence.** Previously, `extractAppNameFromPrompt` only ran when `config.name === 'My App'`. When `coherent init test-projector-v2` set the folder-based name, "called Projector" in the chat prompt was ignored and every page footer/header said "Test Projector V2". Now the prompt-extracted name overrides any existing name if `"called X"` is present.
- **`lucide-react` pinned to ^1.8.0** in `ProjectScaffolder` (was ^0.460.0). Old version missing Slack/Github/Figma icons caused post-generation fix to silently substitute them with MessageSquare/ExternalLink/Pen — visibly wrong.

### Added
- **Date realism rule** in `CORE_CONSTRAINTS`: no hardcoded 2023/2024/2025 years. Prefer relative phrases ("2 hours ago", "yesterday", "last week"). Prevents "817 days ago" stale-date artifacts when current date drifts past the AI's training cutoff.

### Rationale
Three small fixes driven by artifacts seen in the v0.6.86 E2E screenshots: wrong app name, broken brand icons, dates from 2023 in a 2026 project. All are visible in the first screenshot any user sees, so they undermine the "premium" framing of the tutorial.

## [0.6.87] — 2026-04-15

### Stability pass — "chat actually works end-to-end"

Motivated by an E2E test that exposed several silent failures. Root cause: no
E2E coverage meant version drift, silent catches, and plan/filesystem drift
went unnoticed across many releases.

### Fixed
- **Auto-wire (app)/layout.tsx when plan requires sidebar navigation.** Previously, `coherent chat` generated `components/shared/sidebar.tsx` but left the app layout as a plain wrapper, so pages rendered without a sidebar despite the prompt requesting one. Now `split-generator` rewrites the layout to use `SidebarProvider` + `AppSidebar` when navType is 'sidebar'.
- **Unsilenced critical try/catches in generation pipeline.** `split-generator.ts` sidebar generation and Phase 2 plan generation now log error messages instead of silently swallowing failures.

### Added
- **`layout-integrity.ts`** — `validateLayoutIntegrity(projectRoot, plan)` cross-references the architecture plan against the filesystem. Detects `SIDEBAR_COMPONENT_MISSING`, `APP_LAYOUT_NOT_WIRED`, `HEADER_FOOTER_MISSING`. Runs at end of generation (shows warning) and during `coherent check` (shows as layout integrity section). 10 new tests.
- **`credits-error.ts`** — `classifyAIError()` detects credit exhaustion, rate limits, and other provider issues. `surfaceAIError()` prints prominent red warnings instead of silent "skipped" messages. Wired into `modification-handler.ts` TypeScript auto-fix path. 7 new tests.
- **Hard-error on CLI/project version mismatch** in `coherent chat`. When CLI is *older* than the project, refuses to run with a clear message: "Running an older CLI on a newer project produces stale output". This single check prevents the #1 silent-failure mode where users run a stale global CLI against a fresh project.
- **`prepublishOnly` guard** in both `package.json` files. Blocks `npm publish` (which leaves `workspace:*` unresolved) with a clear message to use `pnpm publish` instead.
- **`scripts/prepublish-check.sh`** — no-API gate run before every publish. Checks version sync across packages, pnpm availability, build, TypeScript, tests, prettier, and CHANGELOG entry for the current version.
- **Enhanced `scripts/e2e-test.sh`** — asserts auth auto-generation (4/4 pages), sidebar wiring, pipeline phase output, layout integrity. Fails fast with a clear reason.
- **Shared component abstraction guidance** in `CORE_CONSTRAINTS` — explicit three-level rule (minimal primitives vs. complete blocks vs. avoid mid-level) to prevent the "avatar + name" extraction that causes duplicate rendering when a page needs richer info.

### Tests
- 788 passing (771 → 788, +17 new).

### Rationale
Shipped after discovering that the previous 4 releases' improvements (Karpathy principles, design memory wiki, Osmani validator rules) were never actually exercised end-to-end because the tested environment kept hitting a stale global CLI. This release makes that mode impossible and adds real assertions to the release gate.

## [0.6.86] — 2026-04-15

### Fixed
- **Critical: `npm install -g @getcoherent/cli` broken** — published with `workspace:*` dependency on `@getcoherent/core` instead of resolved version. Fixed by switching from `npm publish` to `pnpm publish` which auto-resolves workspace protocol. Versions 0.6.82–0.6.85 are affected; 0.6.86 works.

### Changed
- **Tutorial rewrite** (`docs/case-studies/projector-tutorial.md`) — honest framing ("interactive UI prototype" not "deployed SaaS"), corrected Node.js 20+ requirement, real terminal output examples, captions on all screenshots, expanded FAQ.

### Publishing
- **Must use `pnpm publish`** in both package directories. `npm publish` does not resolve `workspace:*` protocol. Added to workflow notes.

## [0.6.85] — 2026-04-15

### Added
- **`COMPONENT_TOO_LONG` validator rule** — flags pages over 300 lines with info-severity suggestion to extract subcomponents. 2 new tests (769 → 771).
- **Component size anti-pattern** in `CORE_CONSTRAINTS` — "Component over 200 lines → extract logical sections into named subcomponents."
- **Mobile-first responsive rule** in `CORE_CONSTRAINTS` LAYOUT PATTERNS — explicit mobile-first wording: default styles for mobile, md: for 768px+, lg: for 1024px+. Test at 320px, 768px, 1024px, 1440px breakpoints.

### Rationale
Final gap-fill from diff of Addy Osmani's `frontend-ui-engineering` SKILL.md against our constraints. Most rules (skip-to-content, color-alone, heading order, next/image) were already present. Two genuine gaps remained: explicit mobile-first guidance and component size ceiling. Both now enforced in constraints (pre-generation) and validator (post-generation).

## [0.6.84] — 2026-04-15

### Added
- **4 new quality validator rules** from Addy Osmani's agent-skills (Chrome DevRel) a11y + web-quality checklists:
  - `CLICKABLE_DIV` — flags `<div onClick>` / `<span onClick>` without `role` and `tabIndex` (keyboard-inaccessible). Severity: warning.
  - `RAW_IMG_TAG` — flags raw `<img>` in Next.js projects, suggests `<Image>` from `next/image` for lazy-loading, format negotiation, and CLS prevention. Severity: info.
  - `IMAGE_MISSING_DIMENSIONS` — flags `<Image>` without `width`/`height` (and no `fill` prop). Causes CLS. Severity: warning.
  - `MISSING_METADATA` — flags marketing pages without `export const metadata` (SEO). Skips `"use client"` pages and non-marketing page types. Severity: warning.
- **11 new tests** (758 → 769): quality-validator.test.ts covers all 4 rules with positive + negative cases.

### Rationale
Cross-referenced Addy Osmani's accessibility-checklist.md and web-quality-skills against existing `coherent check` validator. These 4 rules close the biggest static-analysis gaps: keyboard a11y (CLICKABLE_DIV), image optimization (RAW_IMG_TAG + IMAGE_MISSING_DIMENSIONS), and SEO (MISSING_METADATA).

## [0.6.83] — 2026-04-15

### Added
- **Design Memory** (persistent wiki layer) — `.coherent/wiki/decisions.md` inside generated projects. Append-only markdown log of design decisions extracted from generated code. Inspired by Karpathy's LLM Wiki gist: pages generated in separate `coherent chat` invocations now compound context instead of re-deriving style from scratch each time.
- **`design-memory.ts` utility** — `readDesignMemory`, `appendDecisions`, `extractDecisionsFromCode`, `truncateMemory`, `formatMemoryForPrompt`. Zero extra AI calls — deterministic regex extraction of containers, spacing, typography, palette (semantic tokens only), grids, gaps, and shared-component imports.
- **24 new tests** (734 → 758): `design-memory.test.ts` covers read/append/extract/trim/format paths, idempotency per `(date, pageName)`, creation of missing parent dirs, and handling of empty/raw-color inputs.

### Changed
- **`split-generator.ts` Phase 3** — after anchor page generates, extract decisions and persist to `decisions.md` so Phase 5 can read them.
- **`split-generator.ts` Phase 5** — page-generation prompts now include a `DESIGN MEMORY` block (container width, spacing, palette, grid, shared imports) pulled from the wiki. Each generated page appends its own decisions after generation. File truncated to last 10 date sections at end of pipeline to cap token cost.

### Rationale
Closes the "page 8 forgets what page 1 decided" gap: extracted style context was in-memory-only before, so consistency broke across sessions. Now decisions accumulate across invocations and inform every future `coherent chat` on the same project. Best-effort — wrapped in try/catch so memory failures never break generation.

## [0.6.82] — 2026-04-15

### Added
- **Simplicity discipline** in `DESIGN_THINKING` — anti-overengineering rules. No speculative fields, no hypothetical abstractions, no dead affordances, no unrequested settings panels. "Solve today's problem, not tomorrow's" (Karpathy principle).
- **Self-check verification list** in `DESIGN_THINKING` — six-item pre-return checklist (hierarchy, tokens, real content, page-type fit, slop absence, scope discipline). AI validates output before returning.
- **Surgical edit rules** in `editPageCode` prompt (Claude + OpenAI providers) — minimal-diff enforcement for `coherent chat` modifications. Blocks "while we're here" rewrites, quote-style reformats, and unrequested feature creep.

### Rationale
Applied Andrej Karpathy's four LLM coding principles (Think Before Coding, Simplicity First, Surgical Changes, Goal-Driven Execution) to the generation pipeline. Zero new exports, no architecture change — inline additions to existing prompts and the Tier 0 design-thinking block.

## [0.6.76] — 2026-04-09

### Added
- **`--dry-run` flag** for `coherent chat` — shows planned modifications without applying
- **E2E test script** (`scripts/e2e-test.sh`) — automated init → chat → check → fix → export
- **20 new tests** (711 → 731): modification-handler (19), split-generator fix (1)
- **Banned names/copy validator** — warns on "John Doe", "Acme Corp", "Seamless", "Elevate"
- **`inferPageType` expanded** — forgot-password, features, projects, project-detail

### Changed
- **Async I/O in preview.ts** — parallel file reads via Promise.all (was sequential readFileSync)

## [0.6.74] — 2026-04-09

### Added
- **25 new tests** (686 → 711): export.test.ts (10), check.test.ts (7), quality-validator (8)
- **Banned names validator** — catches "John Doe", "Jane Smith", "Acme Corp", "TechCorp"
- **Banned copy validator** — catches "Seamless", "Elevate", "Unleash", "Next-Gen", "Game-changer"
- **Dynamic component discovery** — `listNames()` scans `components/ui/` on disk, future-proof for new shadcn components

## [0.6.73] — 2026-04-09

### Fixed
- **Export ShowWhenNotAuthRoute** — regex corruption when stripping /design-system from array
- **Export next.config.mjs** — regex now matches `export default {}` (not just `const nextConfig`)
- **ComponentManager null guards** — variants/sizes arrays guarded for old config compatibility
- **Lockfile sync** — pnpm-lock.yaml updated after dependency changes (CI --frozen-lockfile fix)

### Added
- **Dynamic component discovery** — `listNames()` scans `components/ui/` directory, discovers components installed via `npx shadcn add` without CLI update
- **CLAUDE.md** — comprehensive 300-line project guide for Claude Code sessions

### Changed
- **check.ts performance** — file contents cached on first read, eliminating duplicate I/O for quality + link scanning
- **CLAUDE.md version** — updated to reflect 0.6.73, 686 tests

## [0.6.70] — 2026-04-09

### Fixed
- **Export security** — `.env.development`, `.env.production`, `.env.test` now excluded from export (prevents secret leakage)
- **Export cleanup** — `coherent.figma-import.json` and `coherent.figma-component-map.json` excluded from export
- **ESM compliance** — replaced `require('fs')` with static import in update.ts
- **baseUrl deprecation** — removed `baseUrl` from both tsconfig.json files (deprecated in TS 7, unnecessary with moduleResolution: "bundler")

### Added
- **Validator: transition-all** — detects `transition-all` (should use specific transition-colors/transform)
- **Validator: excessive padding** — detects `p-8` through `p-20` (max is p-6 per constraints)
- **QUICK_REFERENCE** — added `update`, `rules`, `migrate` commands

### Changed
- **Removed unused handlebars** from core dependencies
- **Removed dead code** — `logger.ts` (never imported), `setDefaultLightTheme` (never called)

## [0.6.69] — 2026-04-09

### Added
- **Quality score** — `coherent check` shows 0-100 score (Excellent/Good/Needs work/Critical). Available in JSON output for CI.
- **Tailwind v4 auto-detection** — reads package.json for @tailwindcss/postcss, injects v4-specific constraints (CSS-first config, @theme, @utility)
- **Project context** — reads components.json and installed UI components before generation. AI knows what's available.

## [0.6.67] — 2026-04-09

### Added
- **WCAG AA contrast** — minimum 4.5:1 text, 3:1 UI elements, verify muted-on-muted passes
- **Skip link** — sr-only + focus:not-sr-only pattern in root layout
- **Focus trap + tab order** — modal focus trap requirement, no tabIndex > 0
- **Scroll anchoring** — scroll-margin-top: 4rem on [id] for sticky header
- **View Transitions API** — progressive enhancement for page navigation
- **@property animated CSS vars** — enable smooth animation of custom properties
- **Tooltip group pattern** — instant after first open (Radix delayDuration)
- **Drag performance** — direct style.transform, never CSS variable updates

### Changed
- **Removed 84 stale docs** — plans, stories, QA reports, archive, superpowers, old templates (33,571 lines)
- **Updated CHANGELOG** — full log from v0.6.52 through v0.6.67
- **Updated QUICK_REFERENCE** — added --page, --component flags, components list, status

## [0.6.66] — 2026-04-09

### Added
- **Anti-slop design rules** — banned AI aesthetic fingerprints: identical 3-column grids, centered everything, gradient text on metrics, cyan-on-dark, neon accents, generic names/copy
- **Motion system** — exponential easing curves (quart/expo/circ/iOS), hover instant-on/ease-off, blur masking, grid-template-rows height animation, animation-fill-mode:backwards, motion decision framework
- **ARIA accessibility rules** — sr-only for icon buttons, aria-expanded, aria-live, aria-describedby, semantic HTML elements
- **Next.js App Router rules** — "use client" vs Server Component, next/image performance, SEO metadata, loading/error/not-found patterns
- **Context engineering** — per-page component filtering from architecture plan, page-type contextual rule injection, max 3→4 contextual blocks
- **Auto-inject shared component imports** — when plan says use a component but AI doesn't import it, auto-add the import statement
- **Sidebar generated in chat** — AppSidebar + shadcn sidebar UI component created in Phase 2, no separate `coherent fix` needed
- **Layout variety** — 5 alternative dashboard layouts (Overview, Feed, Detail, Kanban, Split) to avoid identical pages
- **Design System FAB on sidebar pages** — floating "Design System" button added to AppSidebar, not just Header
- **Modern CSS** — container queries, CSS has(), text-wrap: balance/pretty, letter-spacing by size
- **Comprehensive design constraints** — atmosphere language, AI slop test, progressive disclosure, optimistic UI, mock data separation, context-dependent animation intensity

### Fixed
- **Container centering** — Tailwind v4 removed default container centering; added `@utility container` with margin-inline, padding-inline, max-width
- **--page flag scoping** — skip multiPageHint when --page or --component explicitly set
- **--component crash** — guard against undefined baseClassName in isSimilarClassName
- **Sidebar install** — `coherent fix` now installs shadcn sidebar UI component before generating AppSidebar
- **Orange accent** — default accent was #F59E0B (amber), changed to muted values matching shadcn defaults
- **Escaped quotes** — handle AI-generated `\'Text'` (escaped opening quotes from JSON serialization)
- **Provider scope** — `provider` variable referenced outside scope in fix command sidebar block
- **Type-specific quality rules** — modifier.ts was always injecting marketing design quality; now uses page-type inference

### Changed
- **Token optimization** — compressed system messages in claude.ts and openai-provider.ts (~240 tokens saved per request)
- **Removed legacy exports** — DESIGN_QUALITY and DESIGN_CONSTRAINTS composites (dead code)
- **Removed unused skills/** — 5 unconnected md files (554 lines of dead content)
- **Removed duplicate docs** — FAQ_AI_PROVIDERS.md, PROVIDER_SELECTION.md merged into AI_PROVIDERS.md
- **Updated case study** — projector-tutorial.md rewritten for beginners, fresh v0.6.66 screenshots

## [Unreleased]

### Added
- **Auto-scaffold linked pages** — when `settings.autoScaffold` is enabled, creating a page (e.g. Login) auto-generates related pages (Sign Up, Forgot Password). Depth-1 only, with cost/time warning. Opt-in via `coherent init` prompt.
- **Fallback component styles** — components beyond the 9 core dedicated generators (Button, Card, Switch, Input, Textarea, Label, Badge, Checkbox, Select) now receive sensible fallback styles even when AI omits `className`. Covers 17 known component types + a universal fallback for unknown types.
- **Atomic file writes** — all file writes now use write-to-temp-then-rename pattern to prevent corruption on crash mid-write.
- **Project-level file lock** — `.coherent.lock` prevents parallel `coherent chat` commands from corrupting the config. Auto-cleans stale locks (>5 min or dead PID).
- **Batch write with rollback** — `batchWriteFiles()` utility backs up files before multi-file operations and restores on failure.
- **Shared component name deduplication** — `resolveUniqueName()` appends numeric suffix (e.g. Header → Header2) when creating shared components with duplicate names.
- **Unit tests** — 20 new tests across `ComponentGenerator.test.ts` (8 tests: dedicated generators + fallback styles) and `quality-validator.test.ts` (12 tests: validator detection + autoFixCode).
- **CI-safe init** — `coherent init` auto-scaffold prompt gracefully skips when stdin is not interactive (CI/CD), defaults to `autoScaffold: true`.

### Fixed
- **Shadowed import** — removed duplicate local `getInstalledPackages()` in `chat.ts` that shadowed the safer import from `self-heal.js` (missing null-safety for `dependencies`/`devDependencies`).
- **Custom component path missing fallbacks** — components with no variants/sizes going through `generateCustomComponent` now get `getFallbackBaseClassName()` instead of rendering with empty styles.
- **Double name deduplication** — removed redundant `resolveUniqueName()` call inside `createEntry()` (generator already deduplicates before building file path; double-call could cause name/path mismatch).
- **Validator false positives** — `<button`, `<select>`, `<table>`, `<input type="checkbox">` checks now skip matches inside single-line comments (`//`), multi-line comments (`/* */`), and string literals.
- **Multi-line comment tracking** — `checkLines()` now tracks `/* ... */` block comment state across lines.

### Changed
- **Next.js upgraded** from `15.0.3` (deprecated, security vulnerability) to `15.2.4`. Updated `create-next-app`, `FRAMEWORK_VERSIONS`, and `eslint-config-next`.
- **autoFixCode expanded** — now also fixes: `text-lg/xl/2xl` in CardTitle (removed), missing `'use client'` when hooks detected, double-space cleanup in className.
- **Auto-scaffold cost warning** — displays number of additional AI calls and how to disable before proceeding.
- **Welcome page v2** — complete redesign with navbar, hero, features grid, 3-step workflow, project examples with hover cards, FAQ accordion, CTA, and full footer. All validator-clean.
- **Self-heal hardening** — input type guard in `extractNpmPackagesFromCode`, package name sanitization to prevent command injection, `readdir` error handling in `collectImportedPackages`, added `async_hooks`/`diagnostics_channel`/`test` to NODE_BUILTINS.
- **Export pipeline robustness** — `ensureReadmeDeploySection` and `countPages` now handle file read errors gracefully.
- **Figma client retry** — 429 rate-limit responses now trigger automatic retry with `Retry-After` header. JSON parsing wrapped in `safeJson()`. `extractFileKey` supports `figma.com/design/` URLs.
- **Figma parser safety** — null guards on `file.components` and `file.styles` entries. Non-FRAME fallback nodes no longer treated as pages.
- **Figma import CLI** — `urlOrKey` validated before processing.
- **Auto-scaffold auth fix** — existence check now also looks in `app/(auth)/` directory to avoid duplicating already-created auth pages.

## [0.1.0] — Initial Release

### Core Features
- `coherent init` — scaffolds Next.js 15 + Tailwind v3 project with design system config
- `coherent chat` — AI-powered page and component generation from natural language
- `coherent validate` — quality checks for generated code (semantic tokens, accessibility, UX rules)
- `coherent preview` — dev server with live reload
- `coherent export` — strip platform overlay for production deployment

### Design System
- 9 dedicated component generators (Button, Card, Switch, Input, Textarea, Label, Badge, Checkbox, Select)
- Design tokens: colors (light/dark), spacing, typography, radius
- Component variants and sizes via `class-variance-authority`
- Design System viewer with interactive component showcase

### AI & Generation
- Modifier agent with design constraints and interaction patterns
- Page templates for common layouts (dashboard, settings, auth, etc.)
- Component reuse detection and auto-installation
- Quality validation with auto-fix for common issues

### Shared Components (Epic 2)
- CID-based manifest system (`coherent.components.json`)
- `promote-and-link`, `link-shared`, `modify-layout-block` operations
- Inline duplicate detection

### Figma Import (Epic 3)
- Figma API integration for token extraction
- Component normalization and page generation from Figma frames

### Self-Healing
- Dependency scanning and auto-installation
- Node.js built-in module exclusion (fs, path, crypto)
- Post-generation validation and auto-fix
- `'use client'` injection for hook-using components
