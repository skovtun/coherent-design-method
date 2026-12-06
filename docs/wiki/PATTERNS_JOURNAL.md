# Patterns Journal

Append-only log of AI-output failure patterns observed in the wild, their root causes, and the rules / validators / patterns we added in response.

Purpose:
- Stay honest about what Coherent's rule system catches vs what slips through.
- Make recurring AI-output failure modes visible so we don't re-derive solutions.
- Show future contributors (and future-me) why a rule exists.

Format: entries in **ID-ascending order** (PJ-001 first). Each entry links the screenshot / transcript if available. Newer entries append at the bottom.

## Entry schema (v0.7.3, revised v0.7.20)

Each entry should have YAML frontmatter directly above its heading:

```yaml
---
id: PJ-NNN
type: bug
confidence: hypothesis | observed | verified | established
status: active | resolved | superseded_by: PJ-MMM
date: YYYY-MM-DD
fixed_in: [versions]
evidence: [sha:abc123, screenshot://...]
---
```

Use `coherent wiki reflect` to add new entries with frontmatter automatically. Pre-0.7.3 entries have been retrofitted with best-effort confidence tags. `date:` field added in v0.7.20 — required going forward so retrieval freshness weighting works (wiki-index.ts `freshnessWeight`).

Confidence levels:
- **hypothesis** — best guess, not verified
- **observed** — seen once in a real session
- **verified** — reproduced or confirmed in code/tests
- **established** — documented fact, cross-referenced

ID scheme: sequential `PJ-NNN` (three-digit zero-padded). Assigned in observation order. Do not renumber when resolving / superseding — mark `status:` instead.

---

## 2026-04-19 → 2026-04-20 · session notes

---
id: PJ-001
type: bug
confidence: observed
status: resolved
date: 2026-04-19
fixed_in: [0.6.99]
evidence: [screenshot://image-cache/c8ef5aa8-.../3.png]
---

### PJ-001 — Nested bordered containers ("card-in-card")

**Observed:** `~/test-app` Budget Progress section rendered three nested border+shadow layers (section card > wrapper div.border.rounded.shadow > individual Card items). Triple visual border, horizontal crowding.

**Root cause:** No explicit anti-pattern in CORE_CONSTRAINTS about nested visual containers. AI saw a parent Card and still wrapped children in another border+shadow div. Wording-only rule "one card per section" didn't cover the "div with card-like classes" case.

**Fix (v0.6.99):** New anti-pattern in CORE with BAD/GOOD example. Targets any element with `border + rounded + shadow-sm`, not only `<Card>`.

**Validator:** none direct (could add `NESTED_CONTAINERS` — deferred, low-severity).

---
id: PJ-002
type: bug
confidence: observed
status: resolved
date: 2026-04-19
fixed_in: [0.6.99]
---

### PJ-002 — Chart placeholders ("Chart visualization would go here")

**Observed:** Dashboard rendered "Chart visualization would go here" text + "Category breakdown chart would go here" placeholder. AI couldn't / wouldn't generate real recharts.

**Root cause:** No chart rule in constraints. No guidance on which library, data shape, colors, heights. AI fell back to text placeholder.

**Fix (v0.6.99):**
- CORE CHARTS anti-placeholder block.
- RULES_DATA_DISPLAY full pattern (shadcn Chart + recharts, chart-1..5 CSS vars, h-[200/300/400], full example).
- Plan-level auto-injection of StatsChart into sharedComponents for dashboard/analytics pages.

**Validators:** `CHART_PLACEHOLDER` (regex on stub text), `CHART_EMPTY_BOX` (empty `<div className="h-[X] bg-muted"/>`).

**v0.7.17 addendum:** `CHART_PLACEHOLDER` autofix ships — replaces placeholder div with animated bar skeleton (7 bars, `bg-primary/30`, `transition-colors`, `aria-hidden`). Cosmetic fallback when prevention layer fails. Root prevention still pending **F9** (deterministic StatsChart template before LLM fallback).

---
id: PJ-003
type: bug
confidence: verified
status: resolved
date: 2026-04-19
fixed_in: [0.6.99]
evidence: [sha:b4994cf]
---

### PJ-003 — Double sign on currency (`--$59.99`, `++$4,850.00`)

**Observed:** Recent Transactions table showed `--$59.99` and `++$4,850.00` for expense/income amounts.

**Root cause:** AI wrote `{amount < 0 ? '-' : '+'}$\{Math.abs(amount).toFixed(2)}` — but `amount` already carried its sign, so prefixing a ternary double-stamped it.

**Fix (v0.6.99):** No constraint change (already had Intl.NumberFormat rule), only validator.

**Validator:** `DOUBLE_SIGN` — regex for `\?\s*['"][+\-]['"]\s*:\s*['"][+\-]['"]` (ternary producing +/- prefix). Flag: use `Intl.NumberFormat({ signDisplay: 'always' })` instead.

**v0.7.10-11 addendum:** DOUBLE_SIGN tiered (warning → error when Math.abs detected nearby) + autofix for simple cases. Covers ~60% of occurrences; taste cases remain for human review.

---
id: PJ-004
type: bug
confidence: verified
status: resolved
date: 2026-04-19
fixed_in: [0.6.99, 0.7.0]
evidence: [sha:b4994cf, sha:163bf30]
---

### PJ-004 — Empty table columns (headers defined, cells forgotten)

**Observed:** Recent Transactions table had 5 column headers (Overview, Account, Category, Amount, Date). Data rows populated only Overview and Amount. Account, Category, Date were blank.

**Root cause:** AI wrote TableHead list and TableCell list independently. No structural guarantee they stayed in sync. Easy off-by-one when generating, especially in long JSX.

**Fix (v0.6.99):** New validator. (v0.7.0 added structural fix via column schema rule.)

**Validator:** `TABLE_COLUMN_MISMATCH` — counts `<TableHead>` inside `<TableHeader>` block vs `<TableCell>` inside first body `<TableRow>`. Mismatch → warn.

**Structural rule (v0.7.0):** Define `columns: ColumnDef[]` once, map over it for header AND body. Makes the mismatch impossible by construction.

---
id: PJ-005
type: bug
confidence: verified
status: resolved
date: 2026-04-19
fixed_in: [0.6.99, 0.7.0]
evidence: [sha:b4994cf, sha:163bf30]
---

### PJ-005 — `--page accounts` regenerates the whole project

**Observed:** `coherent chat --page accounts "fix the table"` triggered full 6-phase pipeline, generated 16 new pages including unrelated /reports, /investments. Took 5+ minutes. The actual accounts page was not updated.

**Root cause (compound):**
1. Fuzzy match missing — "accounts" (plural) didn't find "/account" (singular).
2. `resolveTargetFlags` returned null → message treated as free-text → single-path parseModification → hit RESPONSE_TRUNCATED → fell through to `splitGeneratePages` → full architecture plan.

**Fix:**
- **v0.6.99** `resolvePageByFuzzyMatch` — handles plural↔singular, prefix, route-segment fallback.
- **v0.7.0** `--page X` skip-archplan guard — when explicit page target + RESPONSE_TRUNCATED, print clear error instead of cascading to full-project regen.

---
id: PJ-006
type: bug-cluster
confidence: verified
status: resolved
date: 2026-04-19
fixed_in: [0.6.100, 0.7.0]
evidence: [sha:3408790, sha:163bf30]
---

### PJ-006 — Filter bar: three different failure modes in 48h

**Observed (3 separate incidents):**

**6a.** `/transactions` Filter Transactions section: duplicate "All Categories" Select + "Categories" Button, uneven heights, 2-row layout with random gaps.

**6b.** After retry: search input stretched to ~70% width, search icon rendered BELOW input (sibling placement), Date range floating with empty space, filter funnel icon clipped off-screen.

**6c.** (not observed yet, but predicted) inconsistent filter widths on small viewports.

**Root cause:** Word-based rules ("flex-wrap items-center gap-3") gave AI latitude. Specific pattern — search icon `absolute` inside a `relative` wrapper with `pl-9` on Input — was stated once inline but not enforced.

**Fix:**
- **v0.6.100** FILTER BAR section in CORE_CONSTRAINTS with the canonical pattern and NEVER list. Example in RULES_FORMS.
- **v0.6.100** 3 validators: `FILTER_DUPLICATE`, `FILTER_HEIGHT_MISMATCH`, `SEARCH_ICON_MISPLACED`.
- **v0.7.0** Golden pattern `templates/patterns/filter-bar.tsx` — injected into the chat prompt when filter keyword matches. Complete code the AI can copy verbatim.

**ADR reference:** ADR-0001 (golden patterns over word-based rules) was driven by this cluster.

---
id: PJ-007
type: bug
confidence: verified
status: resolved
date: 2026-04-19
fixed_in: [0.7.21]
evidence: [screenshot://image-cache/c8ef5aa8-.../8.png, screenshot://image-cache/c8ef5aa8-.../9.png, sha:d525d95]
---

### PJ-007 — Inconsistent stat cards across pages

**Observed:** `/reports` stat cards (plain icon, inline trend text) vs `/investments` stat cards (blue-tinted square icon, Badge pill for trend). Same page type, different structure.

**Root cause:** `plan.sharedComponents.StatCard.usedBy` did not include `/reports`. Phase 6 per-page generator for /reports therefore got no "import StatCard" directive → freelanced a fresh card design.

**Deeper issue:** no cross-page consistency check. `coherent check` validates individual pages; does not flag that Page A's stat card differs structurally from Page B's stat card.

**Fix (shipped v0.7.21):** `INCONSISTENT_CARD` cross-page validator — scans all `page.tsx` files, extracts stat-card signatures (has-tinted-square × value-size × has-trend × has-description), clusters by signature, emits warnings for minority variants when ≥3 cards share a majority signature. Includes ReDoS-hardened regex set, position-aware trend detection, self-closing `<Card />` handling, bounded try/catch. 22 tests including ReDoS guard < 2000ms. PR #28, commit `d525d95`. See `packages/cli/src/utils/cross-page-validator.ts` + `.test.ts`.

**Deferred:** plan retrofit (auto-extend `usedBy` in Phase 2) — not shipped in v0.7.21. Validator catches the drift at `coherent check` time; plan-side prevention remains an open improvement (tracked in IDEAS_BACKLOG).

---
id: PJ-008
type: bug
confidence: verified
status: resolved
date: 2026-04-19
fixed_in: [0.7.1]
evidence: [sha:a0c108b, screenshot://image-cache/c8ef5aa8-.../10.png]
---

### PJ-008 — Full-width Create Budget modal

**Observed:** Create New Budget dialog rendered edge-to-edge across a ~2400px screen. Content cramped on left 20%, title centered on full width, huge empty area right.

**Root cause:** AI rendered `<Dialog>` with no `max-w` on `<DialogContent>`, or built a custom `<div className="fixed inset-0">` overlay without the shadcn wrapper that sets defaults.

**Fix (v0.7.1):**
- Golden pattern `templates/patterns/dialog.tsx`.
- OVERLAYS section in CORE_CONSTRAINTS covering Dialog, AlertDialog, Sheet, DropdownMenu.
- Validator `DIALOG_FULL_WIDTH` — `<DialogContent>` without `max-w-*` class → warn.
- Validator `DIALOG_CUSTOM_OVERLAY` — custom fixed+inset-0+bg-black overlay near dialog keywords → warn.

---
id: PJ-009
type: bug
confidence: verified
status: resolved
date: 2026-04-20
fixed_in: [0.7.5, 0.7.7, 0.7.8]
evidence: [transcript://2026-04-20 session — "coherent chat 'delete account page'" created a Delete Account feature page instead of deleting the Account page, sha:4e692c2]
---

### PJ-009 — `delete` interpreted as feature creation instead of removal

**Observed:** `coherent chat "delete account page"` created a new `/settings/delete-account` page (with Dialog + Danger Zone UI) instead of deleting the existing Account page.

**Root cause (compound):**
1. There is no `delete-page` ModificationRequest type in the core schema — the pipeline only supports `add-page`, `update-page`, `add-component`, `modify-component`, `update-token`. Deletion simply isn't wired.
2. AI reads "delete account page" as ambiguous: "a page for deleting accounts" (feature) vs "delete the page called Account" (operation). Without a schema affordance, it falls back to feature interpretation.
3. No validator catches this — the resulting page is structurally valid, just wrong intent.

**Fix shipped:**
- **v0.7.5** — Added `delete-page` / `delete-component` ModificationRequest types in core. `applyModification` handler: rm app/<route>/page.tsx, update design-system.config.pages[], update nav snapshot. Safety: dry-run by default OR require `--force`. Undo: via `.coherent/backups/` — `coherent undo` restores.
- **v0.7.7** — Destructive pre-parser — explicit example in CORE_CONSTRAINTS teaching "delete/remove/get rid of X page" → `type: "delete-page", target: X`. Prompt-injection guard.
- **v0.7.8** — Compound delete + synonym expansion (drop / trash / erase). Prompt-injection guard hardening.
- **v0.7.9-0.7.10** — Nav cleanup on delete-page + broader auto-fix on remaining nav entries.

**ADR reference:** ADR-0003 (destructive operations architecture) — to be written.

---
id: PJ-010
type: bug
confidence: verified
status: active
date: 2026-04-23
fixed_in: []
evidence: [screenshot://2026-04-23 landing DS /design-system/tokens/colors showing generic blue/purple/orange palette while real brand is green, repo://getcoherent/export/design-system.config.ts vs app/layout.tsx inline CSS]
---

### PJ-010 — DS tokens page shows stale palette from config snapshot after CSS-vars brand change

**Observed:** On `getcoherent.design` landing (Coherent-generated), `/design-system/tokens/colors` renders the default scaffolded palette (`primary: #3B82F6` blue, `secondary: #8B5CF6` purple, `accent: #F59E0B` orange). Real brand (`#17a862` light / `#3ecf8e` dark green) is applied via CSS vars in `app/layout.tsx` inline `<style>` and is what the rest of the page actually uses. The DS tokens page contradicts the live UI.

**Root cause (compound):**
1. `design-system.config.ts` is a **JSON snapshot** of tokens at scaffold time. The tokens API route (`/api/design-system/config`) serves this snapshot.
2. The DS tokens page (`/design-system/tokens/colors/page.tsx`) fetches from that API and renders the snapshot.
3. Users who customize brand by editing CSS vars in `globals.css` / `layout.tsx` (common, because CSS vars is the recommended pattern) **do not trigger any sync** to `design-system.config.ts`. No warning, no build-time check.
4. File header says "Do not edit manually - use 'coherent chat' command to modify" — but `coherent chat` has no command to sync tokens from the live CSS vars back into the config snapshot. Drift is silent.

**User impact:** The generated DS page ships as part of the scaffolded project and is publicly reachable (landing site showed it to real visitors). Directly contradicts the value prop — "consistent UI across pages" — while the DS page shows a different palette than the UI.

**Fix shipped (this project only, not in Coherent core yet):**
- **A** — Manually updated `design-system.config.ts` `tokens.colors.light/dark` to real brand values.
- **B** — Rewrote `/design-system/tokens/colors/page.tsx` to read live CSS custom properties directly from `document.styleSheets` (scanning `:root` and `.dark` rules for `--*` props). Config snapshot is now a fallback when stylesheet scan returns empty (e.g. stylesheet behind CORS).

**Platform-level fix (proposed):** See backlog **M13 — DS tokens page: live CSS var reader by default**.

**Validator idea:** `DS_TOKEN_DRIFT` — at `coherent check` time, diff `design-system.config.ts` token values against `:root` / `.dark` rules resolved from `globals.css` + any inline `<style>` in `layout.tsx`. Warn on mismatch.

---
id: PJ-011
type: bug
confidence: verified
status: resolved
date: 2026-04-23
fixed_in: [0.7.28]
evidence: [screenshot://2026-04-23 user terminal — ERR_UNKNOWN_FILE_EXTENSION after npm install -g on Node 19.8 macOS, repo://packages/cli/bin/coherent (pre-rename) + packages/cli/package.json bin field]
---

### PJ-011 — `coherent` CLI bin extensionless file fails Node ESM resolution on fresh global install

**Observed:** User reports `npm install -g @getcoherent/cli` succeeded (after `sudo` for EACCES), but `coherent init rdesign` immediately crashed:

```
TypeError [ERR_UNKNOWN_FILE_EXTENSION]: Unknown file extension ""
for /usr/local/lib/node_modules/@getcoherent/cli/bin/coherent.
Loading extensionless files is not supported inside of
"type":"module" package.json contexts.
```

Node version: 19.8.0 (macOS, Kiboko-AirM1). Also reproduces on Node 20+ — this is strict ESM behavior, not a version-specific regression. Existed since the CLI package shipped with `"type": "module"`.

**Root cause (compound):**
1. `packages/cli/package.json` declares `"type": "module"` (ESM context for every file in the package) and `"bin": { "coherent": "./bin/coherent" }` — a path to an **extensionless file**.
2. `packages/cli/bin/coherent` was a tiny launcher: `#!/usr/bin/env node` + `import('../dist/index.js')`.
3. Under ESM, Node's module resolver refuses extensionless files — it cannot infer whether to parse as ESM or CJS. With `"type": "module"`, there is no fallback path. The shebang lets macOS / Linux find the file, but the moment Node tries to *evaluate* it as a module, resolution fails before the first line runs.
4. **Why it never caught me in dev:** `pnpm link` / local `bin` symlinks route through a different resolution path; extensionless files are tolerated via symlink + direct exec. Only *published* `npm install -g` installs expose the bug — and no one had done a fresh global install on Node 18+ until this user.

**User impact:** install-blocker. Literally the first command in the Getting Started flow (`coherent init`) crashes with an ugly stack trace. Worst possible first impression — the landing says "five commands from empty folder", first command dies.

**Fix shipped (v0.7.28):**
- **Rename** `packages/cli/bin/coherent` → `packages/cli/bin/coherent.js`. Body unchanged (`#!/usr/bin/env node` + `import('../dist/index.js')`). Exec bit preserved via `git mv`.
- **`packages/cli/package.json`** — `"bin": { "coherent": "./bin/coherent.js" }` points at the renamed file. Added `"engines": { "node": ">=18" }` so npm surfaces a readable warning on older Node instead of half-installing.
- **`files` array** already includes `bin` — rename is picked up by the published tarball without further config.

**Validator idea:** `BIN_EXTENSION_CHECK` — at pre-publish (and in CI), assert every entry in `package.json` `bin` resolves to a path ending in `.js` / `.mjs` / `.cjs` when `"type": "module"` is set. One-line check, prevents re-regression if anyone adds another bin shim later.

**Test gap to close:** the `coherent` smoke test suite never did a `npm pack → npm install -g <tgz>` on a clean Node image. Adding that as a release-gate step would have caught PJ-011 pre-publish. Not done in this PR — deferred as a follow-up task.

---
id: PJ-012
type: bug
confidence: verified
status: resolved
date: 2026-04-28
fixed_in: [0.14.4]
evidence: [sha:beaab69, repo:///tmp/dogfood-v13/calendar/page.tsx:204, repo:///tmp/dogfood-v13/notifications/page.tsx:266]
---

### PJ-012 — `<Button>` as row/cell wrapper inherits CVA defaults (notifications stack, calendar bleeds)

**Observed:** Two distinct visual failures in dogfood-v13, same root cause:

1. **Notifications page** — list items rendered as `<Button>` rows. Avatar + multi-line title + timestamp collapsed into a 36px-tall row, content overflowing horizontally and stacking on top of each other. Items unreadable.
2. **Calendar page** — month-grid cells built as `<Button>`. Day number + event chips bled across grid columns horizontally because the cell laid children out as `inline-flex items-center justify-center gap-2 whitespace-nowrap`.

Both look like layout bugs but neither page set the broken classes — they came from the shadcn `Button` CVA defaults: `inline-flex items-center justify-center gap-2 whitespace-nowrap h-9`. Adding container classes (`min-h-[92px]`, `p-3`) on top of `<Button>` doesn't override CVA — the row stays 36px tall and children stay horizontal until you explicitly write `h-auto` + `flex-col items-start`.

**Root cause:** AI uses `<Button>` as a "clickable wrapper" because it gets keyboard handling, focus ring, and hover state for free. But Button's CVA was tuned for actual buttons (single line of text, ~36px tall). When the wrapper holds an Avatar + multi-line content, CVA defaults visibly bleed through — and AI does not realize it because the broken classes are not in the page source.

Two `design-constraints.ts` rules already addressed sidebar nav (`SidebarMenuButton` over `Button variant="ghost"`) and native `<button>` over `<Button>` for icon-only triggers — but neither covered the row/cell wrapper case. Sidebar guidance in CORE was even still recommending `Button variant="ghost"`, silently contradicting `shadcn-provider.ts:153` which had said "never use `Button` for sidebar nav" since v0.6.

**Fix shipped (v0.14.4):**
- New CORE_CONSTRAINTS section "BUTTON AS CONTAINER RULES" — domain primitives (`SidebarMenuButton`, `TabsTrigger`) for nav; if you must use `Button` as a row/cell wrapper, override CVA explicitly (`h-auto`, `flex-col items-start`, `min-w-0`, `whitespace-normal`).
- Sidebar guidance reframed from `Button variant="ghost"` to `SidebarMenuButton` so CORE matches `shadcn-provider.ts`.
- **Validator `BUTTON_AS_ROW_NO_HEIGHT_OVERRIDE`** (severity: error) — `<Button>` inside `.map()` with avatar/img/`size-10`/`items-start`/`py-3-6`/`p-3-6` signals but no `h-auto` / `min-h-*` / `size-*` / `h-[*]` override. Notifications, comments, search-results pattern.
- **Validator `BUTTON_AS_CELL_NO_VERTICAL_LAYOUT`** (severity: error) — `<Button>` inside `.map()` with `min-h-[*]` and 2+ direct child divs OR `events.map(...)` but no `flex-col`. Calendar/grid cell pattern.
- **Conservative auto-fix** for the cell case — only fires when calendar markers (`calendar` / `isToday` / `setMonth` / `days.map` / `events.map`) are present. Mutates inline className strings to insert `flex-col items-start justify-start min-w-0 text-left`. `className={varName}` arrays still need a manual fix — the regression test in this PR pinned that boundary.

**Initial regression caught during dogfood:** validator missed the calendar case because the page built `cellClasses` as a const array and passed `className={cellClasses}`. Tag-only scan didn't see `min-h-[92px]`. Fixed by scanning the whole `.map()` block scope (bounded by `</Button>`), not just the Button tag.

**Codex pre-implementation gate:** plan went through `/codex consult` before any validator code. Codex caught the contradiction with the existing native-button rules at `design-constraints.ts:149/191`, tightened the validator scope (don't key on broad "multi-line content"; key on Avatar/img/size-10/items-start for row, `min-h-[*]` + 2+ child divs OR `events.map` for cell), and recommended detection-first with conservative auto-fix only. Verdict: **Go, With Scope Tightening**.

**Tests:** 15 new (5 row, 4 cell, 3 autofix, 2 CORE_CONSTRAINTS, 1 const-array regression). 1691 total passing.

---
id: PJ-013
type: bug
confidence: verified
status: resolved
date: 2026-05-06
fixed_in: [0.20.0]
evidence: [pr:#105, repo:///tmp/coherent-bench-20260506-161120/logistics-dispatch/]
---

### PJ-013 — Domain-specific app prompts route to single-page modification rail

**Observed:** A founder runs `coherent chat "Build a B2B logistics dispatcher for refrigerated freight carriers..."` on a fresh project. CDM responds with **1 dashboard page + redirect home**, ignoring the four declared workflows (tender acceptance, in-transit tracking, dock scheduling, settlement) and six entity types (loads/lanes/carriers/brokers/drivers/trailers).

Same prompt with "portal" or "platform" instead of "dispatcher" produced full multi-page apps. So the surface symptom — "CDM forgets to plan workflow pages" — was downstream of a routing bug.

**Root cause:** `chat/utils.ts:isMultiPageRequest` had two narrow regexes:
- `BROAD_APP_INTENT_RE` — only matched against generic-SaaS nouns (`app|website|saas|platform|portal|product|tool|system|suite`). Domain-specific app types (`dispatcher`, `scheduler`, `tracker`, `manager`, `monitor`) weren't in the list.
- `MULTI_PAGE_KEYWORD_RE` — required ≥3 generic SaaS nouns (`login|dashboard|settings|pricing|...`). Domain-specific prompts using freight/medical/legal vocabulary scored 0.

When neither regex fired, the message went to the modification rail (`parseModification` → 6 mods → 1 dashboard collapse). The split-generator multi-page pipeline never ran.

**Empirical scope:** Of 4 stratified benchmark prompts (logistics-dispatch / clinic-scheduler / legal-intake / construction-punchlist), **2 fell to the modification rail** — logistics ("dispatcher" missed BROAD_APP) and clinic ("scheduler" missed BROAD_APP, no SaaS keywords).

**Fix shipped (PR #105, v0.20.0):**
- Expand `BROAD_APP_INTENT_RE` noun catalog: `dispatcher | scheduler | tracker | manager | monitor | handler | console | workspace | software | crm | cms | erp | interface | service`. Bump character window 60→80 to fit longer descriptors.
- New `WORKFLOW_INTENT_RE` for structural prompt signals: `Primary workflows | Core entities | Main features | Workflows:`. Founders write these patterns when describing scope.
- Both gates trip → multi-page rail.

**Validation:** End-to-end re-generation of logistics-dispatch with the fix produced **20 pages** spanning all 4 declared workflows + 6 entity types with list+detail routes. Domain vocabulary handled cleanly: "Arctic Express LLC", "TRL-8847", "BOL-9847362", "$2,850 rate", "87 mi deadhead".

**Tests:** 15 new (4 stratified benchmark prompts + 4 trivial-modification controls + 7 expanded-noun cases). Suite 2095 → 2110.

---
id: PJ-014
type: bug
confidence: verified
status: resolved
date: 2026-05-06
fixed_in: [0.20.0]
evidence: [pr:#106, repo:///tmp/coherent-bench-20260506-161120/logistics-dispatch/]
---

### PJ-014 — Validator detects but generation ignores: NO_EMPTY_STATE / NO_H1 / STUCK_ON_SELECTION

**Observed:** Anti-slop benchmark scan on a fresh 20-page logistics-dispatch app (multi-page rail working post-PJ-013) surfaced systemic generation gaps:
- 12 pages with `NO_EMPTY_STATE` warnings — list/grid/table without empty-state markup
- 7 pages with `NO_H1` warnings — page missing semantic top-level heading (validator already gates on `pageType !== 'auth'`)
- 3 pages with `STUCK_ON_SELECTION` warnings — unconditional `bg-primary/accent` inside `.map()` callback (= the #1 generated-app visual bug class per PJ-012 + 2026-04-28 dogfood)

All three already had detection logic in `quality-validator.ts`. Validator caught them. Generation shipped them anyway.

**Root cause:** All three rules emitted at `severity: 'warning'`. The gen-time AI quality-fix retry loop (`modification-handler.ts:742`) is wired to retry on `severity === 'error'` only. Warnings just log + continue. Validator detected the issue, retry loop didn't fire, page shipped with the issue.

**Why these three specifically:**
- `NO_EMPTY_STATE` is gated on `hasTableOrList` — non-list pages won't fire. Pages WITH lists must have empty-state UX (blank screen on no-data is broken).
- `NO_H1` is gated on `pageType !== 'auth'` — auth pages legitimately use `CardTitle`. Every other page should have one h1.
- `STUCK_ON_SELECTION` is the #1 generated-app visual bug per CLAUDE.md item 6 — list where every row looks selected is broken UI, not polish gap.

These three are also at the highest-confidence end of the validator's coverage. Other warnings (e.g. `INLINE_MOCK_DATA`, `MULTIPLE_H1`) have legitimate edge cases where the AI fixer would force an unwanted change — kept at warning intentionally.

**Fix shipped (PR #106, v0.20.0):** Promote severity from `warning` → `error` for the three rules. Existing AI fix loop now retries until rules pass. No new validator infrastructure needed.

**Cost trade-off:** One extra AI retry per affected page when the fixer succeeds (typical), or graceful fallback to ship-with-error-log when it doesn't (no infinite loop). Net: visibly higher quality on generated apps.

**Subtle gotcha caught pre-merge:** Comments placed BETWEEN `type:` and `message:` inside `issues.push({...})` broke the regex in `scripts/generate-rules-map.mjs:54` — affected types silently dropped from RULES_MAP.md (auto-generated wiki). Fixed by moving comments above the `issues.push` block. Logged as M18 in IDEAS_BACKLOG (long-term: AST-based regex replacement).

**Tests:** 3 new severity-contract tests pin the new behavior. Validator suite 273 → 276. Full suite 2110 → 2113.

**Methodology note:** Both PJ-013 and PJ-014 surfaced via stratified benchmark scan (logistics + clinic + legal + construction prompts), not single-app dogfood. n=1 sample on `test-projector` (CDM's strongest training territory) hid both bugs. R7 in IDEAS_BACKLOG codifies the benchmark methodology going forward.

---
id: PJ-015
type: bug
confidence: verified
status: resolved
date: 2026-05-07
fixed_in: [0.19.0]
evidence: [repo:///tmp/coherent-bench-20260506-161120/logistics-dispatch/]
---

### PJ-015 — Mutating buttons ship without disabled={...} (double-submit hazard)

**Observed:** Same 2026-05-06 stratified benchmark scan that produced PJ-014 also turned up a state-design gap. Across 171 .tsx files in 3 generated apps (logistics-dispatch 72 + test-projector 64 + 35-file pilot):
- **0 instances** of `disabled={...}` on any button
- **0 instances** of `useTransition` / `useOptimistic` / `startTransition`

Every form submit, every async-onClick action, every mutating button shipped without click-guard. Real-world impact: users double-submit, creating duplicate orders / charges / records on every demo run.

**Root cause:** No validator rule. `INTERACTION_PATTERNS` already had soft guidance ("set disabled={loading}") but no enforcement, so the AI optimized away the cost (extra state hook = more code to hand-write) and shipped the page without it. Pure prose constraints don't override AI's bias toward concise output.

**Why F11, not F12:** F11 (`disabled={...}` on mutating buttons) is regex-detectable with low false-positive risk. F12 (`useOptimistic` coverage, also 0/171) needs domain classifier — a static marketing form shouldn't false-fire — and is gated on R7 measurement. F11 ships first as the high-confidence shippable.

**Fix shipped (v0.19.0):** Add validator rule `BUTTON_NO_DISABLED_ON_MUTATING` at `severity: 'error'`. Detects two mutation signals:
1. Inline async onClick: `<Button onClick={async () => ...}>` 
2. Submit button in a form with onSubmit: `<Button type="submit">` + page contains `onSubmit={...}`

Skip cases (false-positive guard): `variant="link"`, `asChild` (Link wrapper), already-has-`disabled=`, explicit `data-no-disable-needed` opt-out. Tag scanner walks brace/string depth so JSX expressions like `onClick={() => x > 0}` don't truncate the captured attrs (the v0.13.10 corruption hazard). Bails silently if the tag never closes.

Constraints update: rewrote the LOADING STATES section in `INTERACTION_PATTERNS` to be a HARD RULE with two canonical patterns (useTransition + local pending flag) and explicit reference to the validator. Soft prose → enforced contract.

**Tests:** 11 new unit tests cover both mutation signals + each skip case + lowercase `<button>` + balance-guard edge case. Validator suite 291 → 302. Full suite 2113 → 2124.

**Cost trade-off:** AI fix loop adds 1 extra retry on affected pages. False positive on unusual fire-and-forget patterns; opt-out attribute available. Net: every shipping app gets click-guard for free.

---

---
id: PJ-016
type: bug
confidence: established
status: resolved
date: 2026-07-17
fixed_in: [0.22.8]
evidence: [phase3-debug://RESPONSE_TRUNCATED, sha:7e0e540]
---

## PJ-016 · Sonnet 5 adaptive-thinking silently truncates full-file generations (empty pages)

**Observed:** After the v0.22.2 model migration (retired `claude-sonnet-4-20250514` → `claude-sonnet-5`), every *fresh* multi-page `coherent chat` produced empty pages. Symptom chain, all silent:
- Phase 3 anchor page: `⚠ Phase 3/6 — Home page generated (no code — AI may have failed)`
- Phase 4: `No style patterns extracted (anchor page had no code)` (no anchor → no style contract)
- Phase 6: `Generated N pages (0 with full code)`
- Downstream `Cannot read properties of undefined (reading 'sections')` crashes on the empty requests.

Instrumenting the swallowed Phase-3 `catch` revealed the real error: `AI response truncated (max_tokens reached) while parsing the request` → `code=RESPONSE_TRUNCATED`.

**Root cause:** Sonnet 5 runs **adaptive thinking ON by default when the `thinking` field is omitted** (our pinned SDK ^0.32.x omits it). The `thinking` block and the emitted page JSON both draw from the same `max_tokens` budget. `parseModification` and the full-file code editors were sized at `max_tokens: 16384` — plenty for Sonnet 4 (no thinking), but under Sonnet 5 the thinking tokens + a rich anchor page's TSX exceed 16384, so the model hits `max_tokens` mid-JSON. The `send()` truncation guard (v0.22.5) correctly throws `RESPONSE_TRUNCATED`, but Phase 3's `catch` swallowed it into the soft "no code" warning, so the failure was invisible in normal output.

This was NOT caching-related (a parallel prompt-caching experiment was reverted) and NOT test-project corruption — it reproduced on a brand-new `coherent init` project every time.

**Fix (v0.22.8):** Raise the budget on every full-file / large-JSON generator in `claude.ts` so thinking + output both fit:
- `parseModification`, `generateJSON`, `editPageCode`, `extractSharedComponents`: `16384 → 32000`
- `editSharedComponentCode`, `replaceInlineWithShared`: `8192 → 16384`

A `max_tokens` raise costs nothing extra per call — you pay per token *generated*, not per ceiling; it only prevents truncation. Thinking stays ON (aligns with the Tier 0 DESIGN_THINKING thesis and improves output quality).

**Not chosen:** pinning `thinking: {type:'disabled'}`. It would restore the exact Sonnet-4 economics but (a) needs a cast past the pinned SDK's stale types, and (b) discards the design-reasoning quality boost. Revisit only if giant pages truncate even at 32000.

**The truncation was only symptom #1.** Once credits were restored and live generation ran, four more Sonnet-5-vs-Sonnet-4 differences surfaced, each independently producing an empty page and masking the others:

- **#2 Slower generation** — anchor + thinking takes ~140–200s; the 180s request timeout aborted valid runs. Raised to 300s.
- **#3 Flattened request shape** — Sonnet 5 puts page fields on the request (`{type, id, name, route, pageCode}`) instead of nesting under `changes`; every consumer reads `request.changes.pageCode` → looked empty. Added `normalizeRequestShape()`.
- **#4 Trailing content after JSON** — Sonnet 5 appends a code block / prose after a valid JSON value; strict `JSON.parse` discarded the response. Added `extractFirstJson()` (balanced-brace scan).
- **#5 JSON-string fragility (the real one)** — cramming a 15KB TSX file into an escaped JSON string is inherently unreliable; even with #1–#4 fixed, the anchor still failed ~1/3 of runs.

**Durable fix (#5):** route the in-process anchor + page prompts through the **fenced-TSX protocol** skill-mode already used — a small JSON header + the page in a real ```tsx code fence, never an escaped JSON string. Added `parseFencedTsxResponse()` (shared, tried before plain-JSON parsing on both provider rails). This is the same reliability lever `parseAnchorOrPageResponse` gave skill-mode.

**Verification (established):** live-verified on two fresh `coherent init` projects (marketing landing + app dashboard) — both anchors generated (was ~1/3 failure), pages 14/15 with full code (was ~60–70%), `coherent check` 87/100 (Good). Shipped in v0.22.8.

**Tests:** `claude.test.ts` ceiling 16384 → 32000; 21 new unit tests for `normalizeRequestShape`, `extractFirstJson`, `parseFencedTsxResponse`. Suite 2467 green.

---

## PJ-017 · Absolute "Popular" pricing badge is clipped by the card's rounded corners

**Observed:** On a generated pricing page (Neon showcase, dogfooding the gallery), the highlighted tier's "Most popular" badge poked above the card as `-top-3` and got visibly **clipped by the card's rounded corners** — a lopsided half-badge, the classic broken-looking AI pricing table.

**Root cause:** a **contradiction inside `design-constraints.ts`**. The `RULES_CARDS_LAYOUT` block already said *"NEVER position Badge with absolute/relative — always inline in flow"* (the BADGE PLACEMENT rule), but the `RULES_CONTENT` pricing block modeled the popular badge as `<Badge className="absolute -top-3 left-1/2 -translate-x-1/2">`. When both blocks load, the concrete pricing example wins over the abstract rule — the model copies the pattern it's shown. An absolute badge above a card is clipped the moment the card has `overflow-hidden` or rounded corners (both common), so the "golden" example was itself the bug.

**Fix (v0.23.6):** rewrite the `RULES_CONTENT` pricing-badge line to place the badge **inline at the top of the highlighted `CardHeader`**, in normal flow above the tier name — `<CardHeader className="space-y-2"><Badge className="w-fit">Most popular</Badge>…`. In flow it can never clip regardless of card overflow, and it's now consistent with the BADGE PLACEMENT rule instead of contradicting it. Verified in a regenerated page: badge renders `position: static`, no clip.

**Lesson:** a contextual block's *example code* is a golden pattern whether or not it lives in `golden-patterns.ts`. When two blocks can co-load, an example that violates another block's rule is worse than no example — the model imitates the concrete one. Audit cross-block examples against the abstract rules they might contradict.

---

## PJ-018 · `import design` silently overridden on Tailwind v4 (imported palette renders as the scaffold default)

**Observed:** `coherent import design neon.md` reported success and wrote the green palette into `design-system.config.ts` **and** `globals.css` — yet the rendered page came out in the **default blue** (`#3B82F6`), not the imported green. `curl` of the served `globals.css` showed green `--primary`; the browser's computed `--primary` was blue. Two sources of truth disagreeing.

**Root cause:** the scaffold writes an inline `<style dangerouslySetInnerHTML={{__html: ":root{…}"}} />` **theme block into `app/layout.tsx`** (a FOUC-prevention critical-CSS block) carrying the DEFAULT palette. It sits in `<head>` *after* the linked `globals.css`, so at equal `:root` specificity the later inline rule **wins** — every imported token is overridden on render. `applyPlan` (`import-design/apply.ts`) called `fixGlobalsCss` — which regenerates the v3 inline block *or strips it for v4* — **only for Tailwind v3** (`if (!plan.isV4)`). So on v4 projects the stale blue block was never touched. This is why earlier v3 imports (empower/stripe) rendered correctly while the v4 Neon import reverted to default: the bug was **version-gated and invisible** (config + globals both correct on disk; only the render was wrong).

**Fix (v0.23.6):** call `fixGlobalsCss(projectRoot, plan.newConfig)` for **both** versions. For v4 it rewrites `globals.css` (idempotent with the atomic batch write) and, load-bearingly, **strips the inline `<style>` block** from `layout.tsx` so `@theme inline` in `globals.css` is the single source of truth. Regression test: a v4 fixture with a blue inline block → after `applyPlan`, the block is gone and the imported green survives.

**Lesson:** "the file on disk is correct" is not "the page renders correctly." When a token lives in two places (linked stylesheet + inline critical CSS), a writer that updates only one silently loses to the other. Verify imports by the **computed** style in a browser, not by grepping the source — the whole neon-blue rabbit hole (browse-cache theories, served-CSS curls) collapsed the moment I read the *inline* `<style>` in the HTML.

---

## PJ-019 · URL extractor emits spacing outliers + breakpoint spam (thin/noisy DESIGN.md)

**Observed:** Dogfooding the gallery, the Vercel specimen's teardown looked skimpy *and* noisy: spacing scale `4·6·8·12·24·40·208px` (the `208px` a lone hero-margin outlier breaking the ramp), and the downloadable `.md` carried a **23-row breakpoints table** — every distinct media-query width the site declared, including scraped one-offs named literally `2300px`. Reads as "the extractor gave up," which undermines trust in the whole gallery. Neon had the same shape (a `160px` spacing outlier, `1599px`/`1919px` breakpoint junk).

**Root cause:** `token-normalizer.ts` deduped spacing but never **sorted or outlier-filtered** it, and there was **no breakpoint normalizer at all** — the serializer dumped `breakpoints.values` verbatim. A real design system has a rhythmic spacing ramp and ~4–5 breakpoints; the raw computed-CSS capture has neither until normalized.

**Fix (v0.23.7):**
- `normalizeSpacing`: sort ascending, then trim **trailing** values >4× their predecessor (a section-gap / one-off, not part of the rhythm), keeping ≥4 so a short scale is never gutted. Tail-only so a wide-but-continuous scale (clerk `8→272`, every step ≤4×) is preserved. Calibrated against all 5 gallery specimens: trims vercel `208` (5.2×) + neon `160` (5.7×), leaves clerk/stripe/supabase untouched.
- New `normalizeBreakpoints`: drop width-named one-offs (`/\d/` in the name → `2300px`), collapse multiple widths per named bucket to the **smallest** (the bucket's entry point), sort by px. 23 rows → `sm/md/lg/xl`. Wired into `normalizeTokens`.

**Lesson:** faithful extraction ≠ good extraction. Raw computed CSS is a firehose (every declared width, every one-off margin); a normalizer's job is to recover the *intended* system, not transcribe the noise. The thresholds must be calibrated against real specimens, not invented — a naive "cap at N" or "drop the largest" would have gutted clerk's legitimately wide scale.

**Also (separate, same session):** the Vercel specimen is the weakest *showcase* for the "designs don't have to look the same" thesis precisely because Vercel is genuinely monochrome — kept as the deliberate "minimal archetype" data point, but only viable once the noise above was cleaned so it reads as *intentional* restraint, not thin output.

---

## PJ-020 · Eyebrow stacking reads as AI text (and our own rules prescribed it)

**Observed:** In a sister project (the founder's agency site, 17 hero variants reviewed on a verdict board, 2026-10), the most repeated rejection was "too many labels": a pill badge, then an uppercase tracked micro-label (`SHEET 01 /`, `— 02`), then the H1, and an uppercase eyebrow above every section. The reviewer read it as "AI text" before reading any copy. Coherent's marketing output has the same shape.

**Root cause:** our own rules asked for it. `DESIGN_QUALITY_MARKETING` → Step/Process told the model to add a "Label above: text-xs font-semibold tracking-widest uppercase", the hero rule allowed a badge above the headline, and the `mono-labels` atmosphere asked for uppercase section labels. Nothing capped how many, and nothing forbade stacking a badge and an eyebrow above one heading. Sonnet treats an optional pattern as a template and repeats it on every section.

**Fix:**
- Rule (DESIGN_THINKING → AI SLOP TEST): eyebrow stacking is a red flag on marketing pages. Default is no eyebrow; at most 2 per page; never two above one heading. The hero badge rule and the Step/Process label rule now reference that budget. The `mono-labels` atmosphere is capped to 2 on marketing pages.
- Motion lesson from the same review (MOTION DECISION FRAMEWORK #5): signature motion tells ONE story readable in ~5s, and captions attach to the object they describe.
- Validator `EYEBROW_OVERUSE` (warning, marketing pages only): more than 3 `uppercase` + `tracking-*` classNames in a file, `<TableHead>`/`<th>` exempt. The threshold is one above the rule's budget so a page that follows the rule never warns.

**Lesson:** before adding an anti-slop rule, grep for the slop in our own prompts. A pattern marked "optional" in a prompt is still a suggestion the model will apply everywhere unless it carries a count.

---

## PJ-021 · Pages that cannot build: leaked ```tsx fence + imports of data modules that were never written

**Observed:** Portfolio-case dogfood (Halden, 11-page coffee-roaster site, one prompt). Two pages broke `next dev` for the WHOLE site: `journal/[slug]/page.tsx` started with a literal ```` ```tsx ```` line (SWC "Unterminated template"), and `shop/page.tsx` did `import { shopProducts } from '@/src/data/shop-products'` — a file that never existed. `coherent check` scored 57 and flagged neither as an error.

**Root cause:**
- *Fence:* `parseFencedTsxResponse` requires a closing `\n```` ``` ````. A response that ends without it (stopped early, or the model just omitted it) falls through to the raw path with the opening fence still attached. Nothing downstream strips a fence from page code.
- *Data module:* our own rules said "extract 5+ item arrays to `src/data/<name>.ts` and import" (CORE, RULES_DATA_DISPLAY, charts, columns, auto-heal for `INLINE_MOCK_DATA`). The pipeline writes **one file per page**, so the model obeys, writes the import, and the module is never created. The `INLINE_MOCK_DATA` auto-heal actively pushed regenerations toward the broken shape.

**Fix:**
- `autoFixCode`: if code starts with a markdown fence line, strip it and a trailing fence (`stripped leaked markdown code fence`). Valid TSX never starts with ```` ``` ````, so the guard is deterministic.
- Rules now say: 5+ item arrays go at **module scope in the same file**; never import a separate data module. `INLINE_MOCK_DATA` only fires for arrays declared *inside* a component (indented), so the recommended location no longer warns.

**Lesson:** a rule that asks for a multi-file action is a bug when the pipeline writes one file. Check every "extract to X" instruction against what the writer can actually produce.

---

## PJ-022 · Two headers: planner's SiteHeader next to the layout's Header

**Observed:** Same run. The architecture plan produced `SiteHeader`/`SiteFooter` (type `layout`) while the manifest already had `Header`/`Footer` (CID-001/002) wired into `app/layout.tsx`. Some pages imported `SiteHeader` and rendered it inside a layout that already renders `Header` — two headers, two footers. `check` warned on the other pages: "SiteHeader is available but not imported".

**Root cause:** `generateSharedComponentsFromPlan` generated every planned component without checking which layout roles the manifest already fills. `stripInlineLayoutElements` only removes inline `<header>`/`<footer>` tags, not component usages.

**Fix:** `dropDuplicateLayoutChrome` runs before shared generation and skips a planned `layout` component whose role (header/nav or footer) is already filled by a different manifest component. Pages then see only the layout-owned chrome.

**Also fixed in the same run:** `coherent check` counted `/journal/resting-beans` as a broken link despite `/journal/[slug]` existing — check's link scan lacked the dynamic-route matching the validator and `autoFixCode` already had. Three false positives cost 45 score points (57 → 75 after the fixes, same code).

**Also fixed (was IDEAS_BACKLOG P1):** Shop and Cafés came back with no `pageCode` on both the first attempt and the retry, silently. Raw dumps (`COHERENT_DEBUG_DIR`, new) showed the code WAS there: Sonnet 5 sometimes fences the JSON header in its own untagged ``` block before the ```tsx block. `parseFencedTsxResponse` took the first fence, treated the header as the page, returned null, and the JSON fallback produced an add-page without code. It now uses the first fence whose body is TSX. Verified on the captured failing response: 0 → 344 lines recovered. Reproduced on 3 of 3 runs (different pages each time) before the fix.

---

## PJ-023 · Prompt said "terracotta", site rendered default blue (and a project-management footer on a coffee site)

**Observed:** Same Halden run. The planner extracted the mood correctly (`primaryHint: "terracotta"`, `background: "warm-stone"`), yet the site rendered `#3B82F6` primary on `#FFFFFF`/`#F3F4F6` with a violet `secondary` (purple "Partner" badges). The footer said "Modern project management for teams of all sizes."

**Root cause:**
- `resolveColorPreset` knew 8 hues (zinc, emerald, indigo, rose, amber, teal, violet, slate). Any other word returned `null` and the default blue stayed, with no warning. Brand words the planner actually emits (terracotta, forest, navy, sage, gold…) were all misses.
- The atmosphere `background` only shaped class directives; it never touched `background`/`muted`/`border`/`secondary` tokens.
- `PageGenerator.generateSharedFooterCode` hardcoded a product tagline from an early dogfood app.

**Fix:** 24 more hues (every light shade AA with white text, tested), hex hints accepted, last word of compound hints ("deep terracotta") resolved, a warning for unknown hints. `resolveSurfacePreset` maps `warm-stone` / `soft-warm` to warm background, muted, border and a neutral secondary (AA body text in both modes, tested). Footer uses the project description, or nothing.

**Lesson:** a silent fallback on the brand color is worse than a failure — the run "succeeds" and the output looks generic, which is exactly the problem Coherent exists to solve.

---

## PJ-024 · `/campaigns/:id` written as a literal folder (detail pages unreachable)

**Observed:** SubmitAd case-study run (13-screen marketplace spec). Phase 1 planned `Campaign Detail (/campaigns/:id)`, `Review Submission (/submissions/:id)`, `Creator Detail (/creators/:id)` — Express/React-Router param syntax. `routeToFsPath` slices the route verbatim, so the file would land in `app/(app)/campaigns/:id/page.tsx`: a static segment literally named `:id`, reachable only at `/campaigns/:id`. Links to `/campaigns/cmp-104` would 404, and `check`'s dynamic-route matching (PJ-022) only understands `[id]`.

**Root cause:** nothing normalized route syntax. Sonnet 5 uses `[id]` for Next.js-shaped prompts but switches to `:id` when the spec reads like a product PRD (the SubmitAd prompt never said "Next.js").

**Fix:** `normalizeRouteParams` (`:param` → `[param]`) on Phase 1 page routes and defensively in `routeToFsPath` / `routeToRelPath`; the architecture-plan schema normalizes `groups[].pages` and `sharedComponents[].usedBy` the same way so `getPageGroup` still matches.

---

## PJ-025 · One invalid route aborted the whole run (8 of 18 pages written)

**Observed:** SubmitAd run, after the PJ-024 fix. All 18 pages generated with code, then `✖ Chat command failed — pages.8.route: Must be a valid route`. Eight pages were on disk; the other ten were generated, paid for, and dropped.

**Root cause:** two bugs stacked.
- The config schema's route regex was `^\/[a-z0-9\-/[\]]*$` — lowercase only, so a camelCase param (`/advertiser/campaigns/[id]/review/[submissionId]`) failed validation. `[...slug]` failed too.
- `applyRequests` ran requests in a plain loop; the Zod error from one page escaped the loop and the top-level handler ended the command.

**Fix:** static segments stay kebab-case; dynamic params may be `[camelCase]` or `[...catchAll]`. `applyRequests` catches a non-`CoherentError` per request, records `success: false` with the first line of the reason, and applies the rest. Typed `CoherentError`s (contract signals like E007) still propagate.

**Lesson:** in a batch of expensive AI outputs, validation failures must be per-item. The cost of one bad page should be one page.

---

## PJ-026 · The pipeline loses to the same model with no pipeline (A/B, SubmitAd)

**Observed:** Same spec, same model (`claude-sonnet-5`), same stack. **A** = plain Claude Code (`claude -p`, one agent, whole app in context). **B** = `coherent chat`. A won all 8 matched screens: correct app shell (sidebar, role switcher, wallet), working charts, AI review flags with "Accept fix / Ignore". B: marketing header + footer on every app page, empty chart, AI review flags rendered with the creator-matching component ("96% match", "Swap"), text squeezed one word per line.

**Root cause:** every B defect is a Coherent step, not a model limit — template `Header()/Footer()` in `PageGenerator.ts`; keyword-category reuse (`reuse-planner.ts`, `ComponentManager.findBestMatch` take the first category match → "AI suggestion" reused for "AI flag"); pages generated 3-at-a-time each told to generate one page only (`split-generator.ts`); the spec compressed into a plan before any page sees it; ~20K tokens of mostly prohibitive rules.

**Fix:** direction change, not a patch — ADR-0011 (model authors, Coherent governs). Slice shipped on `feat/governance-graph`: code-derived transitive graph, scoped `coherent edit` with an enforced write set, byte-exact transactions, build-based rendered checks, identity-leak scan.

**Lesson:** guardrails written for a weaker model become a ceiling for a stronger one. Re-run a plain-model baseline whenever the default model changes; a rule that cannot beat the baseline is a cost, not a safeguard.

**Also observed in A:** the agent read `git config` and put the founder's real name + email into the sidebar, settings and sign-in field. Generated apps get screenshotted and published → `governance/privacy.ts`.

---

## PJ-027 · Rendered verification lagged one CSS edit behind the source

**Observed:** `coherent edit` token edits reported "0% pixels changed" while `globals.css` held the new values; the change then showed up in the *next* edit's screenshots (pixel-sampled: after-T1 still `#ffffff`, after-T2 showed T1's `#fafaf9` with the old blue button, after-C1 showed T2's green). TSX edits rendered on time. Separately, a user's running `next dev` (Turbopack) kept serving the pre-edit `--primary` minutes after the write.

**Root cause:** (1) a running dev server is not a trustworthy oracle; (2) Turbopack's persistent production build cache (`.next/cache`) intermittently did not invalidate a CSS-only change to `globals.css` (Tailwind v4 + `@tailwindcss/postcss`); a controlled two-build repro was fresh, so it is intermittent, not deterministic; (3) a 24-unit RGB noise threshold hid a real token edit (`#ffffff → #fafaf9` = 16 units).

**Fix:** verification builds its own production server (`next build` + `next start` on a free port; Next 16 keeps dev output in `.next/dev`, so a running dev server is undisturbed), wipes `.next/cache` before every verification build (cold build of a 13-page app ≈ 6s), and compares pixels exactly, except a ±1 per-channel tolerance (added after an untouched control failed on 26 rounded-border edge pixels that differed by exactly 1 between identical builds; the smallest real token edit moves 5+ per channel). Screenshots are cached by tree hash, so a chain of edits reuses each "after" as the next "before".

**Lesson:** verify against an artifact you built, from a cold cache, with an exact comparison. Pixel-sample the cached screenshots when a result looks wrong; it located a one-step lag that log output could not.

---

## PJ-028 · Agents keep writing a renamed token's old class (silent in Tailwind 4)

**Observed:** step 0 of the design-kit plan (2026-11-18; `docs/plans/2026-11-18-design-kit-export.md`): 30 Claude Code sessions (sonnet + haiku) added screens to a copy of the SubmitAd app; before the third turn `--success` was renamed to `--positive` in the CSS and in every existing class. In **17 of 30 runs** the agent's new code used `text-success` anyway, in every arm (no instructions, a one-line pointer, a full exported design kit). The build passed; the colour was simply missing. The same scan found `text-success-foreground` / `text-warning-foreground` (tokens that never existed) in the original app and `animate-in`/`zoom-in-95` in three apps that never imported `tw-animate-css`.

**Root cause:** the agent's own session memory of the old name, not missing documentation (it happened without any kit). Tailwind 4 drops a utility whose value resolves to nothing without a warning, so neither the build nor the type check notices. Agents also put classes in variables and maps (`const tone = up ? "text-success" : "text-destructive"`) before they reach `className`, where a className-only scan does not look.

**Fix (v0.33.0):** `governance/tailwind-classes.ts` asks the project's own Tailwind 4 design system (`@tailwindcss/node` `__unstable__loadDesignSystem`) whether each candidate parses as a utility and compiles: parses + no CSS = dead. Strings outside class contexts count only when every string of their ternary/array/object is utilities and one of them works, so slugs (`"my-threads"`, `"from-hambela-to-bergen"`) are not flagged. A dead class an edit adds **fails the edit** (`verifyEdit` problem); on Tailwind 3 the verdict says the check was skipped. The same code ships as the standalone `scripts/design-check.mjs` that `coherent init` writes, so the check outlives Coherent. Measured on 3 local apps + 30 runs: 17/17 stale uses caught, no false positives after the grouping rule.

**Lesson:** documentation did not stop it in any arm; only a check did. Ask the tool that owns the semantics (Tailwind's own design system) instead of re-implementing its rules with regexes.

---

## How to add a new entry

1. Observe the failure (screenshot/transcript in the repo's discussion).
2. Diagnose root cause (why did the AI produce this?).
3. Pick the right response layer:
   - **Rule** (prevention): CORE or contextual block in `design-constraints.ts`.
   - **Golden pattern** (prevention via copy): `templates/patterns/*.tsx` + inline string in `golden-patterns.ts`.
   - **Validator** (detection): regex/structural check in `quality-validator.ts`.
   - **Pipeline guard** (correctness): in `chat.ts` / `split-generator.ts`.
4. Ship as a patch release, append journal entry here with screenshot/context.
5. Use `coherent wiki reflect` to scaffold the entry with correct frontmatter shape.

A good rule of thumb: if the same class of bug shows up twice, don't patch — add a validator. If it shows up three times, add a golden pattern.

**Curator tip (v0.7.19+):** run `coherent journal aggregate` first to see which validators are recurring. The top-3 list is where the next PJ entries should focus — raw data beats blank-page guesses.
