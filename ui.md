# CVE Triage UI: design and build handoff (`ui.md`)

This file explains the UI prototype `cve-triage-ui.html` from end to end: every screen, card, rule, planned feature and design decision.
It is written so that another engineer or AI can pick the work up without the conversation that produced it.

- **Read this first, then open the HTML file.** Both files stand alone; nothing else is needed.
- **Status:** clickable prototype with generic sample data. It is not a production build.
- **Built:** 2026-12-05 15:22 UTC. The HTML file names the same build time in its header comment.

---

## 0. Rules for whoever picks this up

1. **Hard rules (section 2) are not negotiable.** These are the display rules T1 to T11 and the safety rules. If a design idea breaks one of them, drop the idea.
2. **Everything else is a proposal.**
   - If something here conflicts with the real data, the API or the team's framework, choose the better option and write down why.
   - The same applies when something is not possible or there is a clearly better way.
   - Section 12 lists the decisions that were deliberately left open.
3. **If something is missing, build it.**
   - Section 11 lists the known gaps, including spec screens with no page yet and API endpoints that do not exist yet.
   - Follow the same design system (section 4) and the same rules (section 2).
4. **Keep sample data generic.**
   - Cards are `<CARD_A>` … `<CARD_I>`.
   - Plans are `<PLAN_Q>`, `<PLAN_R>`, `<PLAN_S>`, `<PLAN_T>`.
   - The second product is `<PRODUCT_B>` and the user is `<USER>`.
   - Paths use `…/runs/<RUN_ID>/…`.
   - CVE ids, package names and release names such as `rls_05.00.00` are fine as they are.
   - Never put a real host, address, user name, token or link in a screen, a sample or a document.
5. **The UI is read-only.**
   - It shows recorded results and starts runs.
   - It never edits a verdict and never sends or publishes anything.
   - It never touches a card or a simulator.

---

## 1. What the product is

CVE Triage checks, for every CVE, whether each hardware card of a product release is affected. It does this through a pipeline of nodes:

| Node | What it does |
|---|---|
| 00 Intake | advisory and signals |
| 01 Registry | product and release facts |
| 02 Prefilter | is the package shipped, and in which version |
| 03 Static | layers, copies, fix check, then the AI assessor and auditor |
| 04 Dynamic | read-only runtime facts from simulators |
| 05 Decision | the decision ladder, then the gate for AI closures |
| 06 Report | report, Jira drafts and VEX drafts |

The UI lets people see where every product, release, build and card stands, why each verdict was reached, what is still open, and who must act.

**Users and their top jobs**

- **Security triager:** what is open, what is Affected, and what needs me today.
- **Release or build owner:** does my release ship this, and which cards are affected.
- **Static-analysis maintainer:** coverage gaps, failed or timed-out runs, wrong answers.
- **Reviewer:** approve AI closures and check the evidence and the gate.
- **Pipeline operator:** live runs, batches, queue, reruns.

**Verdicts**

Verdicts are per card, and there are only these:

| Verdict | Meaning |
|---|---|
| Affected | the card ships the vulnerable code and it can be exploited |
| Under Investigation | open. This is not safe: a fact is still missing. |
| Patched | the fix is in the shipped source |
| Not Affected | not exploitable, with a VEX justification |
| Not recorded | no value, shown as is (rule T3) |

---

## 2. Hard rules (never break these)

From UI_DATA_SPEC section 0 (display rules T1 to T11):

| # | Rule |
|---|---|
| T1 | The UI shows recorded results. It never decides, edits or re-computes a verdict, rung or reason code. Verdicts come from Node 05 only. |
| T2 | Run status (queued, running, completed, failed) and card verdict (Affected, Not Affected …) are different things. Never merge them in one badge. A completed run often has an Under Investigation card. |
| T3 | Null, missing or empty values show as "Not recorded" or "Unknown". They are never hidden or defaulted. "No data" must not read as "safe". |
| T4 | Under Investigation is not safe. An empty "missing evidence" list does not prove safety. |
| T5 | Every report output is a draft that needs a person's approval. There is no send or publish button for Jira, VEX or Black Duck, only "Copy … draft". |
| T6 | Always show who closed the card (`final_source`: assessor or engine). For assessor closures, also show the auditor vote and the gate checklist. |
| T7 | Show both the card verdict and the OpenVEX draft status. They can differ by design: an unreviewed card stays `under_investigation` in VEX. Explain the difference; never hide it. |
| T8 | For assessor closures, lead with the assessor's summary. Show the engine text ("Not Affected (affected_presumed, R4) …") as secondary. |
| T9 | Large lists are paged and filtered on the server. Never load `static.json` or `prefilter.json` whole in the browser (74–80 MB each). |
| T10 | No secrets, tokens or credentials anywhere in the UI. Paths are evidence: show them with copy buttons and sha256. |
| T11 | Colour is never the only signal (text plus a shape icon). Everything is keyboard reachable. |

Extra rules from the plan:

- **Runtime (Node 04):**
  - The read-only catalog only.
  - Simulators and lab cards only, never a production card.
  - "Not running" or "not listening" never closes a CVE.
  - Dynamic never writes the final status; Node 05 applies the rules.
- **Sign-in:**
  - The token profile never shows, asks for or stores a token value.
  - SSO is planned.
- **Graphs:**
  - A missing graph path proves nothing until graph completeness (C1–C9) passes.
  - Until then a graph is a hint for Step 1, never a closure.
- **Planned features:**
  - A section appears when the API returns its data.
  - There is no pipeline on/off switch; the owner rejected per-change pipeline feature flags.

---

## 3. How the prototype file is built

`cve-triage-ui.html` is one self-contained file of about 460 KB. Open it by double-clicking; the start screen is `#/dashboard`.

- It needs no network: no fonts, scripts or images are fetched.
- It works offline from disk in any current browser.
- It has 10 screens behind a hash router (`#/dashboard`, `#/runs` …).

### 3.1 Parts of the file, top to bottom

| Part | What it holds |
|---|---|
| `<head>` comment | Short map of the file and the hard rules. |
| `<style>` | Design tokens (`.lt` light, `.dk` dark), verdict colours, the shell layout (side menu, top bar, scope bar), responsive rules, the planned-panel, graph, runtime and roadmap styles. |
| `<script type="text/x-cvt-template" id="tpl-<route>">` | One HTML template per screen (10). |
| `<script type="text/x-cvt-template" id="partial-<name>">` | Shared partials: `planned-panel`, `planned` (feature accordion), `graph` (graph demo). |
| `<script>` runtime | `CVT` template engine, DOM morphing, router, delegated events, toast, responsive-table pass. |
| `<script>` shared and screens | `CVT.features` registry, `CVT.plannedList`, `CVT.graphDemo`, `CVT.shell`, then one `CVT.define('<route>', meta, factory)` per screen. |

### 3.2 Template language

The templates are the visual reference; copy their markup and styles into the real framework.

| Syntax | Meaning |
|---|---|
| `{{a.b}}` | value lookup in the screen's `renderVals()` result (or the loop variable) |
| `<sc-for list="{{rows}}" as="r"> … </sc-for>` | repeat for each item |
| `<sc-if value="{{flag}}"> … </sc-if>` | render only when truthy (`"false"` and `"0"` are false) |
| `<sc-include name="x"></sc-include>` | insert partial `partial-x` with the current scope |
| `onClick="{{fn}}"`, `onChange="{{fn}}"` | event handler holes. `onChange` fires on `input` for text fields and on `change` for the rest. |
| `hint-placeholder-*` attributes | design-tool hints; ignored at runtime |

### 3.3 Screen logic

- Each screen is `class Component extends DCLogic` with a `state` and a `renderVals()` that returns plain values and handler functions.
- `setState(patch)` re-renders. The DOM is patched in place, so focus and scroll stay put.
- Scope values (`product`, `release`, `build`, `cards`) are shared across screens through `CVT.scope`.
- Only three preferences are kept in `localStorage`:

  | Key | Value |
  |---|---|
  | `cvt-theme` | `light` or `dark` |
  | `cvt-rail` | side menu collapsed |
  | `cvt-preview` | show planned features with demo data |

- Links to pages that are not built use `href="#"` and show a toast: "Not part of this prototype yet."

### 3.4 Editing the prototype

- The HTML file is now the source of truth for the design.
- To change a screen, edit its `tpl-<route>` template and its `CVT.define('<route>', …)` logic in the same file.
- To add a planned feature, add an entry to `CVT.features`. It then appears in the matching screens' panels and on Planned features.
- To add a screen:
  1. Copy a shell template (for example `tpl-runtime`).
  2. Replace its `<main>`.
  3. Add a `CVT.define` with the logic.
  4. Add a nav link in every shell template.

### 3.5 Production note

- The `CVT` runtime exists only so the prototype runs from one file. **Do not ship it.**
- Rebuild the screens in the team's framework, for example React, Vue or server templates.
- Keep the markup, tokens, copy and rules.
- The shell (side menu, top bar, scope bar) is repeated in every screen template. In a real app it is one layout component.

---

## 4. Design system

### 4.1 Tokens

The theme class sits on the root element of each screen: `.lt` for light, `.dk` for dark. The user picks the theme in the account menu, and the choice is kept for every screen. Until a choice is made, the system light or dark setting is used.

| Token | Light | Dark | Use |
|---|---|---|---|
| `--bg` | #F4F5F7 | #0B0E14 | page |
| `--sf` | #FFFFFF | #121722 | card surface |
| `--sf2` | #F8F8FA | #0E121A | inner surface, planned items |
| `--bd` / `--bd2` | #E4E6EB / #D7DAE0 | #1E2533 / #2A3345 | borders (plain / control) |
| `--tx` / `--tx2` / `--mu` | #111827 / #374151 / #5B6170 | #E8ECF3 / #C5CCD8 / #9AA4B5 | text: main / secondary / muted |
| `--ac`, `--acbg`, `--acfg`, `--acbd` | #4F3CC9, #EEEBFF, #3A2A9E, #C9C1F5 | #B3A8FF, #221D45, #D3CCFF, #4B3FA8 | accent (violet): active nav, focus, selection, "in build" chips |
| `--trk` | #EEF0F3 | #1E2533 | tracks, neutral chips |
| `--good` / `--warn` / `--bad` | #0F5C1C / #7A4B00 / #A11B1B | #8FE3A3 / #F2C46B / #F4A3A3 | status text and icons (pass / warning / fail) |
| `--pbg` / `--pfg` | #111827 / #FFFFFF | #E8ECF3 / #0B0E14 | primary button |

### 4.2 Verdict encoding

Every verdict is shape plus word plus colour, never colour alone (T11).

| Verdict | Shape | Fill (light / dark) | Text (light / dark) | Mark |
|---|---|---|---|---|
| Affected | ▲ | #FDECEC / #3A1517 | #8E1F1F / #F6B4B4 | #dc3c3d / #eb6263 |
| Under Investigation | ◆ | #FFF3D6 / #33260A | #6B4200 / #F2C46B | #C98A00 / #d28e05 |
| Patched | ■ | #E4EEFC / #102A4A | #174E93 / #9CC8F7 | #257de0 / #338ced |
| Not Affected | ● | #E2F5E5 / #0F2A16 | #0F5C1C / #8FE3A3 | #0aac23 |
| Not recorded | ○ | #EEF0F3 / #1E2533 | #4B5563 / #9AA4B5 | same as text |

- These colours are CSS variables: `--aB/--aF/--aM`, `--uB/--uF/--uM`, `--pB/--pF/--pM`, `--nB/--nF/--nM`, `--rB/--rF`.
- Run status uses different glyphs from verdicts (T2): ✓ completed, ● running, ○ queued or not reached, ✕ failed, ! with issues.
- Gate and check results use ✓ pass, ! warning, ✕ fail, ? unknown, • info.

### 4.3 Type, spacing, shapes

- **Fonts:**
  - UI text is Inter with a system-ui fallback. Code, ids, paths and hashes use JetBrains Mono with a ui-monospace fallback.
  - The file loads no fonts. To match the design exactly, bundle Inter and JetBrains Mono in the real app.
- **Sizes:**
  - Page title 26–28 px / 700. Card title 15–16 px / 600.
  - Body 13.5–14 px. Meta 12–12.5 px. Eyebrow labels 11 px uppercase, letter-spacing 0.07em.
- **Radius:** cards 16 px, controls 10 px, chips 999 px.
- **Spacing:**
  - Card padding 18–24 px; 16 px on phones.
  - Grid gaps 16–20 px.
- **Shadows:** `--sh` on cards (none in dark); `--pop` on menus and popovers.
- **Focus:** a visible 2 px accent outline on every interactive element.

### 4.4 Components used everywhere

| Component | Notes |
|---|---|
| KPI tile | label, big number, one-line context ("7 without a Jira draft"). Never a bare number without meaning. |
| Verdict chip / pill | shape plus word; small chips may show the shape and the card letter (`▲ G`) with the full name in `title` and screen-reader text |
| Card (section) | `section` with `aria-label`, h2 title, optional meta line, optional actions on the right |
| Table | real `<table>` or CSS grid with a header row. Wide tables restack into labelled rows on narrow widths (section 6). |
| Accordion | `button[aria-expanded]` header with title on the left and summary on the right. Used on Case details and planned items. |
| Tabs | `role=tablist` / `tab` with counts ("Answered 41") |
| Segmented filter | `button[aria-pressed]` group (quick filters, track filter) |
| Popover listbox | scope pickers; closes on Escape, on a press outside it, or on a second press of its button |
| Toast | `role=status`, 2.6 s |
| Planned item | dashed border, id chip, track chip, drop chip; see section 8 |

---

## 5. Shell (every signed-in screen)

- **Side menu** (`nav aria-label="Main"`), grouped:
  - **Overview:** Dashboard, Live runs (badge: running count)
  - **Work:** Batches, Cases, Assessor queue (badge: pending count)
  - **Build facts:** Coverage & explorer, Runtime targets, Guide & glossary (not built)
  - **Roadmap:** Planned features
- **Side menu behaviour:**
  - Above 860 px, the menu can collapse to an icon rail (each icon has a `title`). The choice is remembered.
  - At 860 px and below, the menu is a drawer opened by the ☰ button and closed by the backdrop, Escape or a link.
- **Top bar** (sticky):
  - The menu button.
  - The scope summary button ("All products · All releases · Latest per release · all cards"), which opens and collapses the scope bar.
  - Search (CVE, component, card, build). It is in the top bar above 860 px; at 860 px and below it appears when the scope bar is opened.
  - "Start run" (shows only "+" up to 1400 px; the label stays for screen readers).
  - The theme button (sun/moon). Above 860 px only; on phones the theme is in the account menu.
  - The account menu (avatar; the user name is shown above 1400 px).
- **Scope bar:**
  - Pickers: Product, Release, Build (latest per release, or a named plan), Cards (multi-select).
  - It starts open above 1180 px and collapsed at 1180 px and below, so the sticky top bar stays short. The user can always open it.
  - On phones each picker opens full width.
  - The scope applies to every screen and lives in the URL or session in a real app.
- **Account menu:**
  - `<USER>`, with a note that the server works with the user's own token profile (the token is never shown).
  - Profile and sessions (not built).
  - Theme (Light/Dark).
  - Preview planned features (Off/On).
  - Sign out. With the token profile this goes to the sign-in page.
- **Quick filters** (dashboard): Everything · My open items · KEV only · Affected without Jira.

---

## 6. Responsive rules and verification

**Breakpoints**

- **Above 1180 px:** scope filters start open.
- **861–1400 px:** compact top bar (no user name, "+" instead of "Start run", shorter scope summary, flexible search).
  - With filters collapsed it is one row from about 1000 px up, and two rows below that.
- **Above 860 px:** side menu visible (rail optional); scope bar inline.
- **860 px and below:**
  - The side menu becomes a drawer.
  - The scope summary button fills the top bar.
  - Scope popovers open full width.
- **640 px and below (phones):**
  - Smaller page padding.
  - KPI grids go to 2 columns, then 1.
  - Accordion summaries move under their titles.
  - Detail rows stack (label above value).
  - The verdict pill wraps.

**Wide tables restack based on their own box, not the window**

- A table restacks based on the width of its own card, not the window. The same table can then sit in a wide or a narrow column, with the side menu open or collapsed.
- Rule: a table restacks when its box is narrower than its minimum width + 20 px.
  - Minimum widths run from 620 px (coverage) to 980 px (dashboard recent runs, batch cases).
- A restacked row becomes a block. Each cell gets its header as a small uppercase label, and the first cell becomes the row title.
- The prototype does this in `responsiveTables()`: it adds `rtw`/`rt*` classes and `data-label`, and a `ResizeObserver` toggles `.rt-on`.
- In a real app, render card-style rows directly when the container is narrow, for example with container queries or a measured breakpoint.
- Short lists inside cards (the runtime rows) use a CSS container query instead: under 460 px of card width they stack label over value.

**Long strings**

- Ids, paths, hashes and reason codes (`MF_TOOL_UNSCOPED`, `vulnerable_code_not_in_execute_path`) may break anywhere (`overflow-wrap:anywhere` on mono text).
- Truncation with an ellipsis is allowed only where the full value is in `title` and on the detail page.

**Never hide data behind horizontal scroll on phones**

- The only allowed horizontal scroller is the graph canvas (`data-scroll-ok`).
- Nothing may scroll sideways at page level.

**Verification method**

The scripts are not shipped; the method is described here so it can be repeated in any browser test tool.

1. **Layout audit** (Playwright, Chromium):
   - It opens every screen at 1440, 1180, 1024, 900, 768, 390 and 320 px with preview off, and also at 1280 px with preview on.
   - It opens every expandable control one at a time (accordions, rows, tabs, pickers, menus, the side menu rail) and checks again.
   - It checks for page-level sideways scroll, boxes whose content is wider than the box, clipped text, fixed-height boxes that overflow, elements off-screen, unexpected sideways scrollers, and JavaScript errors.
2. **Interaction tests** (25 checks):
   - Scope picker and account menu open and close (button, Escape, a press outside).
   - The theme switches and stays the same across screens.
   - Every screen follows the system theme until the user picks one (18 checks).
   - Preview shows the demo rows and the graph.
   - Every route renders.
   - The phone drawer opens and closes with Escape.
   - Case section summaries sit under their titles on phones.
   - The start form reacts to an invalid CVE list.
   - There are no page errors.
3. **Screenshots** were looked at by eye on phone, tablet and desktop, in light and dark.

Result for this build: **0 issues.**

- **Layout audit, preview off:** 10 screens × 7 widths (1440, 1180, 1024, 900, 768, 390, 320).
- **Layout audit, preview on:** 10 screens × 8 widths (adds 1280).
- **Interaction tests:** 25 of 25 passed, plus 18 of 18 theme checks.

**Problems found and fixed while verifying** (keep these fixed in the real app):

| Where | Problem | Fix |
|---|---|---|
| Phones, top bar | The bar wrapped into 3 rows, and the account menu opened partly off-screen. | Compact controls; menu width `min(320px, 100vw - 24px)`. |
| 1024 px, scope bar | The Build and Cards pickers opened 6–13 px past the right edge. | The last two pickers open right-aligned. |
| 861–1180 px, sticky top bar | The bar was 160–260 px tall. | Scope filters start collapsed at 1180 px and below; compact top bar up to 1400 px. |
| Case, phones | The ladder, the 3-box verdict row, the "Why" grid, detail rows and the big verdict pill ran out of their boxes. | Auto-fit grids, stacked rows, wrapping pill. |
| Case, phones | Section titles ("Runtime evidence · Node 04") were squeezed by their summary. | The summary moves under the title. |
| Every screen, tablets and phones | Wide tables scrolled sideways: dashboard runs and posture, batch cases and gaps, live runs, coverage, case verdicts. | Tables restack by their own width. |
| Case, 900 px with side menu collapsed | The verdict table scrolled 18 px. | Restack point = table minimum + 20 px, measured per table. |
| Dashboard, phones | Opened run rows: the per-card verdict pills overflowed by up to 54 px. | Rows wrap on phones. |
| Batches, 320 px | Opened case rows: a 250 px grid column sat in a 190 px box. | Every auto-fit grid uses `minmax(min(Npx,100%),1fr)`. |
| Runtime targets, 1180 px | Snapshot rows (long probe names, scope chips) overflowed half-width cards. | Rows stack by card width (container query). |
| Long ids and reason codes | Strings like `MF_TOOL_UNSCOPED` and `vulnerable_code_not_in_execute_path` ran out of their boxes. | Mono text may break anywhere. |
| Theme | Live runs and Assessor queue opened in dark while the other screens opened in light. | One theme for all screens: the saved choice, else the system setting. |
| Menus | Escape and a press outside did not close the scope picker, the account menu or the drawer. | Added both. |
| Fonts | The file fetched web fonts from the internet. | Removed; the file makes no network requests. |

---

## 7. Screens

Each screen below lists its route, the matching screen in UI_DATA_SPEC (`S#`), its sections (cards) with the fields they show, and the rules it applies. All numbers in the prototype are sample data.

### 7.1 Dashboard: `#/dashboard` (S1 Portfolio dashboard)

Answers: where does every product and release stand today, and what needs me.

**Header**

- Eyebrow "Overview", h1 "Security posture".
- Scope line with the last update time.
- Quick filters: Everything · My open items · KEV only · Affected without Jira.

**Key figures** (6 KPI tiles)

| Tile | Example |
|---|---|
| CVEs tracked | +N this week |
| Card decisions | cards · releases |
| Affected | N without a Jira draft |
| Open (Under Investigation) | %, with count and trend vs. an earlier plan |
| Closed, review pending | AI closures waiting for a person |
| Overdue open items | oldest age |

**Posture by release** (table)

- Columns:
  - release · build · card count;
  - a stacked verdict bar (decisions, with legend ▲◆■●);
  - Affected;
  - Open, with % open.
- Footer: "Open = Under Investigation. It is not a safe state: every open card has an owner and a due date."
- The dashboard is generic: it never assumes one release. Every row is a product + release + build in scope.

**Needs you** (attention list)

| Item | Note |
|---|---|
| Affected without Jira draft | |
| Blocked closures | the gate rejected an AI closure |
| Reopened by runtime facts | Dynamic Drop 1; links to Runtime targets |
| KEV-listed CVEs | |
| Closed, review pending | |
| Failures and timeouts | |

Each item has an icon, a label, a hint, a count and a link.

**Cards** ("6 of 9 · sorted by open + affected")

- One tile per card: name, arch, release · build, ▲ affected, ◆ open, decisions.
- A link to all cards and builds.

**Trends**

- Open rate per day: a bar chart of the share of card verdicts still Under Investigation, with a hover tooltip. Annotations mark plan changes ("Plan C ▸ Dec 2").
- Open items by owner: horizontal bars per owner role.

**Recent runs** (paged on the server)

- Columns: CVE · component, release · build, card verdicts (chips per card), closed by, gate, run status, updated.
- A row expands to show:
  - WHY: the assessor summary first and the engine text secondary (T8);
  - verdict per card with rung and gate;
  - the VEX note (T7);
  - actions: Open case, Run timeline, Copy Jira draft.
- Run status and verdicts are separate columns (T2).
- Running and failed rows show "Not recorded" for verdicts (T3).

**Planned panel:** "Planned for the dashboard" (section 8).

### 7.2 Live runs: `#/runs` (S3 Run history, S6 Run timeline, live part)

**Header**

- "2 running · 2 queued · 3 workers · Updates every 1.5 s". The current API is polled every 1.5 s; there is no push.

**Active runs**

- List of running and queued runs: CVE, status, component · release, plan · cards, current step, elapsed or queue position.
- Selecting a run opens its detail:
  - the stage strip (Intake → Registry → Prefilter → Static → Dynamic → Decision → Report) with status and time per stage;
  - Node 03 steps 1–6 with times;
  - tools (debuginfo lookup, consumer map, fix check, entry routes) with status;
  - the live progress source `static_progress.jsonl`.
- "Cancel run…" asks to confirm first. The stopped worker records the run as failed with the reason, and verdicts are never changed.

**Active batches**

- Per batch: release · plan · list name · cases.
- A segmented progress bar (done / rerunning / queued) with counts and flags.
- Estimated finish.

**Assessor queue (summary):** pending, answer slots, answered today (from cache), rejected as invalid, with a link to the queue.

**Reruns that changed a verdict:** CVE · component · release, the rerun tag, cards, before → after verdict, and the reason (gate 6/6, kernel_config owner chain …).

**Open rate per day:** the same chart as the dashboard, plus the note "open is not safe".

**Planned panel:** Release fact tables (D2.4), Ask only questions that can change the answer (DY2.2).

### 7.3 Batches: `#/batches` (S15 Batch / test run)

**Recent batches**

- Selectable list: name, run status, release · plan, cases · cards · start time.

**Selected batch header**

- Name, release · plan · cases · cards · start and duration.
- Run status (e.g. "With issues").
- Actions: Run timeline, Compare with previous batch, Rerun open cases, Copy summary draft.
- An issue banner, for example: 2 cases hit the 300 s limit and finished on rerun.

**Summary KPIs:** decisions (cases × cards), Affected, Under Investigation ("open · not safe yet"), Closed by reruns, check.md issues.

**Charts**

- Before and after reruns: two stacked verdict bars, with a sentence that states the change.
- check.md: pass / warning / fail / not run counts. Note: "A pass is a format check, not a verdict."
- Time per case: a histogram in 30 s bins with median and p95. Note: the 300 s limit retries a case once.

**Cases** (server-paged, 10 per page)

- Filter chips with counts: All, ▲, ◆, ■, ●, Rerun, check.md issues.
- Columns: case (CVE + component), cards (verdict chips), cve-check, prefilter, engine, assessor · audit, gate reason, seconds.
- An expanded row shows:
  - rerun history with times;
  - per card verdict;
  - missing facts with owner;
  - check.md notes;
  - actions.

**Coverage gaps:** component, reason code (BINARY_ONLY, NO_PIN …), card, cases, and what it means. Note: "A gap is not a safe result."

**Planned panel:** Version normaliser (D2.1), Cheap "not built" lane (D2.5).

### 7.4 Case: `#/case` (S4 CVE summary and S5 Card detail)

The deepest screen. The prototype shows CVE-2026-67216 (cjson 1.7.19). A real app routes `#/case/<CVE>` and optionally `?card=`.

**Header**

- CVE id; component, version and vulnerable function; how many cards ship it.
- Run status (separate from verdicts), Run timeline, Compare runs.
- Signals: CVE record state, KEV, EPSS, SSVC, profile, due date.

**Verdict per card**

- Table: card, arch, release · build, verdict, rung, closed by.
- Selecting a row sets the detail card.
- Note: N more cards do not ship the component (R1).

**Same CVE on other builds:** per earlier or later build, the verdict chips per card and one sentence on what changed.

**Detail for the selected card**

- Big verdict pill, "decided at R4", and the VEX justification in words and code.
- The assessor summary as the headline, then the status lines:
  - closed by AI assessor · confidence;
  - auditor agrees;
  - gate 6/6 accepted;
  - review pending (needs a person).
- Engine text (secondary), collapsed (T8).

**Card verdict, engine and VEX draft**

- Three boxes: final card verdict, engine result, OpenVEX draft status.
- A sentence explaining why they differ (T7).
- Buttons: Copy Jira draft, Copy VEX draft. "Drafts only. A person approves before anything is sent." (T5)

**Decision ladder**

- R1–R6 tiles: question, answer, state (answered / decided here / not evaluated).
- Rungs are asked in order; the first rung that decides closes the card.

**Details accordion**

| Section | Content |
|---|---|
| Why: the assessor's reasoning | Step 1 (who can reach the code), Step 2 (how an attack would work, as pseudocode), Decision |
| Gate checklist | finding present, confidence high, two evidence kinds, cited files exist with matching sha256, AI auditor agrees, VEX justification valid; then the reason recorded by Node 05 |
| AI auditor | vote and items checked |
| Evidence | items and kinds, with path, sha256 and copy |
| Open items and reason codes | owner and due date |
| Shipped copies | |
| Build context | artifacts verified |
| Fix | fix commits and hunk result |
| Runtime evidence · Node 04 | Dynamic Drop 1: answered, contradictions, not run; links to Runtime targets |
| Limits and reopen triggers | |
| Reports and drafts | which drafts exist |

**Planned panel:** "Planned evidence for this CVE" (23 items), including the reachability graph (section 9).

### 7.5 Assessor queue: `#/queue` (S16)

**Header**

- "AI answers are drafts · a person approves". Refreshes every 5 s.

**KPIs:** pending (answering / waiting / oldest), answer slots (busy of total), answered today (from cache), rejected as invalid (schema, files_ok), median answer time (assessor and auditor).

**Answer slots:** 6 slot tiles with state, CVE, component, role and age. Select one to open its question.

**Questions**

- Tabs: Pending, Answered, Rejected.
- Role filter: All / AI assessor / AI auditor.
- Rows: CVE, role, state (answering · slot N / waiting · #N), component · release, plan · cards, age.
- Sorted oldest first within each state. A question times out at 20 min.

**Question detail**

- State and explanation.
- **Packet:** paths and hashes only, with product, cards, component, asked_as, static_json, dynamic_json, plan_artifacts, premises, skill and answer_file.
- Actions: Open case, See live runs.
- Note: credentials never enter a packet; answers are drafts; the Node 05 gate re-checks every AI closure.

**Planned panel:** none. No Drop 2/3 feature targets this screen, so the panel is hidden.

### 7.6 Coverage & explorer: `#/explorer` (S17 Plan source coverage and S18 Consumer and entry-point explorer)

**Header:** the source files `coverage.json`, `consumers.json`, `entrypoints.json` and `STAMP.json`.

**Source coverage by card**

- One row per card in scope: card, arch, release, plan, components, exact / uncovered bar.

**Selected card**

- STAMP date and time; components, exact, uncovered.
- "Why uncovered" by reason code.
- Paged component list: name and version, exact yes/no, source kind and patches applied, or the reason code.

**Who uses what**

- Tabs: Symbol / Library / Binary. Queried on the server per build and card; consumer maps are never loaded whole (T9).
- "Applies to" plan and cards.
- A "How it is reached" chain: entry (systemd unit) → binary → embedded copy → symbol, with a one-line conclusion.
- Four boxes: Defined in, Imported by, Embedded copies, dlopen/dlsym strings, each with count and items.

**Entry points by kind:** counts per kind (systemd-service, udev, socket, dbus, cron, init).

**Declared listeners**

- Service, unit, ports.
- Note: "A declared port is not proof that it is reachable from outside."

**Planned panel:** "Graphs and planned build facts" (G1, G2, D3.6, D3.9, D2.3, D2.4, …).

### 7.7 Runtime targets: `#/runtime` (new; Dynamic Drop 1, plan doc 66)

**Header**

- Text: read-only facts from running simulators; they check product facts and answer the assessor's runtime questions, and never close a CVE on their own.
- Chip: "Dynamic Drop 1 · in build".
- Four rules: catalog only; simulators and lab cards only; not running never closes; addresses, users and keys stay on the server.

**Targets** (one tile each; selectable)

| Target | Kind | Identity | Transport | Other |
|---|---|---|---|---|
| gsim-1 | GSIM simulator VM | ok | ssh | last snapshot, observations |
| wacsim-1 | WACSIM container | 1 file differs | machinectl | |
| lab card | planned (Drop 3) | | | says what it needs |
| card image | planned (Drop 3) | | | says what it needs |

**Identity check**

- Release (`/etc/os-release`), file hashes (plan files matched), binary build-ids, kernel.
- Each line has a result and an explanation. Simulator build-ids never match an Arm card, and that is expected and recorded. Kernel facts from a simulator are never used for the card.

**Snapshot**

- Time taken; validity (7 days or until the release changes).
- Counts by scope: total, scope card, scope none.
- Observations: kind · subject, value, scope chip (`config_equivalent`, `sim`, `none`).

**Runtime questions this release**

- Tabs: Answered / Contradictions / Not run.
- Each row: question, CVE · card, answer, scope and what it supports.
- Note: answers are evidence for Node 05, which applies the rules.

**Product facts checked against the snapshot**

- P-ids with statement, status (verified_runtime / contradicted / not checked) and source.
- A contradicted fact re-checks every closure that relied on it.

**Read-only catalog and audit log:** commands, what they answer, how often they were used. Every probe is logged with its output sha256.

**Planned panel:** Dynamic Drops 2 and 3, plus D2.11.

### 7.8 Planned features: `#/roadmap` (new)

**Header**

- Text that explains the drops.
- The preview toggle ("Preview with demo data").

**Lanes** (pressable cards that filter the list, with counts per track)

| Lane | Chip |
|---|---|
| Everything | |
| Static Drop 1 | in build |
| Dynamic Drop 1 | in build |
| Graphs | parked |
| Drop 2 | planned |
| Drop 3 | if needed |

**Track filter:** All / Static / Dynamic / Graphs.

**Feature list**

- Every feature as an accordion item: what it shows, the data it needs, the rule that limits it, and the other screens it appears on.
- With preview on, it also shows demo rows or the graph.

**How a planned section goes live:** 4 steps (section 8.4).

### 7.9 Start a run: `#/start` (S2)

**Form**

- CVEs: one per line or a pasted list, with a live count "N CVEs · M cards = K cases".
- Product (RLS / `<PRODUCT_B>`).
- Release.
- Build: latest, or a named plan with its date.
- Cards: checkboxes with Select all.
- Component (optional).
- Notes (optional, 2000 characters).
- "Use the AI assessor and auditor", with the gate explained.
- Buttons: "Start K cases", Cancel. Note: "Read-only analysis. Nothing on any card or simulator changes."

**What will happen**

- The case count and the list of CVE × card pairs.
- The seven stages with typical times.
- Expected wall time.
- A pointer to batches for a whole build (`list.csv`).

**Validation:**

- Each line must match `CVE-YYYY-NNNN…`.
- "Start" is enabled only when there is at least one case: one valid CVE and one ticked card.
- A real app also shows a 409 "busy" from `POST /api/runs` and the 400 validation message.

### 7.10 Sign in: `#/login`

**Today: token profile**

- The server runs with the user's own personal access token, read from its environment at start. The token never reaches the browser and is never shown, so there is nothing to type.
- The page shows the profile (`<USER>`, role, loaded) and what it allows:
  - ✓ read;
  - ✓ start runs;
  - ✓ copy drafts;
  - ✕ never sends, publishes or changes anything on a card.
- Button: "Continue as `<USER>`".

**Planned: company SSO**

- "Sign in with company SSO" is shown disabled as Planned.
- When SSO lands, it replaces the token profile and roles come from the identity provider. Keep the same "what you can do" list.

Sessions are audited.

---

## 8. Planned features (Drops 1, 2, 3, static and dynamic, and graphs)

### 8.1 The drop model (from plan docs 65 and 66)

| Drop | Contents |
|---|---|
| Static Drop 1 (in build) | Assessor `finding.json`, AI auditor `audit.json`, acceptance gate, evidence kinds, run summaries, `check.py`. Graph stages (joern → expand → explore) are turned off (D1.1); their code is kept. |
| Dynamic Drop 1 (in build) | Simulator targets, identity check, read-only catalog, snapshot, runtime questions, product facts checked at runtime, contradictions that reopen closures (Node 05 rules). |
| Graphs (parked) | Reachability graph and system graph. Code kept, not called. |
| Drop 2 (planned) | Static D2.1–D2.12, Dynamic DY2.1–DY2.6. |
| Drop 3 (only if the Drop 2 numbers show the need) | Static D3.1–D3.9 (D3.6 and D3.9 are graph work), Dynamic DY3.1–DY3.6. |

**Interpretation used** (changeable, see section 12):

- Static Drop 1 and Dynamic Drop 1 are the baseline, so they are shown on the normal screens with sample data:
  - Case: gate, auditor, evidence, runtime evidence.
  - Runtime targets: the whole screen.
  - Dashboard: "Reopened by runtime facts".
- Everything in Drop 2, Drop 3 and Parked is a planned placeholder.

### 8.2 How planned features appear in the UI

- **The registry:** `CVT.features` holds 43 entries. Each has `id`, `track` (static / dynamic / graphs), `drop` (1, 2, 3, parked), `task` (plan task id), `title`, `where` (screens), `what` (what the section shows), `data` (pipeline output it needs), `rule` (the limit it must respect), and demo rows or the graph demo.
- **The panel on each screen:**
  - Every screen except Planned features and Sign in ends with a dashed "Planned for …" panel listing the Drop 2, Drop 3 and Parked features for that screen.
  - It shows the first 6, with "Show all N".
  - Each item expands to what / data / rule, with "Also on" links.
  - A screen with no such feature hides the panel.
- **Preview toggle:** in the panel, the account menu and the roadmap.
  - Off (default): items say "Not built yet".
  - On: they render demo rows and the graph. The setting is stored in `cvt-preview`.
  - **This toggle exists only for the prototype and for design reviews. The real UI does not have it.**
- **Planned features screen:** every feature with filters (section 7.8).

### 8.3 Feature list

The source is `CVT.features` in the HTML. "Screens" are route ids.

**Static Drop 1 (in build; shown on Case, Queue, Batches with sample data)** · 3 features

| Id (task) | Feature | Screens | What it shows | Data it needs | Rule | Demo |
|---|---|---|---|---|---|---|
| S1.1 (D1.2-D1.3) | Assessor finding per CVE target | case, queue | present / fixed / built, Step 1 (who can reach the code), Step 2 (attack pseudocode), status, VEX reason, confidence, evidence list, open question. | finding.json (doc 65 PART 7.7) written by the Node 03 assessor stage. | The assessor's reasoning text is never evidence; every evidence item points to a real file with its sha256. | - |
| S1.2 (D1.5) | AI auditor and acceptance gate | case, queue, batches | Gate checklist (high confidence, 2 evidence kinds, files exist with matching sha256, auditor agrees), final_source and the auditor vote. | audit.json + decision.json (final status, final_source engine \| assessor). | The engine's own closures stay. An AI closure needs every gate line; otherwise Under Investigation (or Affected when present + not fixed + built). | - |
| S1.3 (D1.6-D1.7) | Run summary and wrong-answer checks | batches, runs | Per-batch summary, check.md results (pass / warning / fail) and reruns that changed a verdict. | Summary files and check.py output per batch. | A pass is a format check, not a verdict. | - |

**Dynamic Drop 1 (in build; Runtime targets screen and Case runtime evidence)** · 6 features

| Id (task) | Feature | Screens | What it shows | Data it needs | Rule | Demo |
|---|---|---|---|---|---|---|
| DY1.1 | Targets and identity check | runtime | Simulators we may read (GSIM VM, WACSIM container) and whether their files match the plan: release, file hashes, build-ids, kernel. | dynamic/targets.yaml + identity result per run. | Never a production card. Simulator build-ids differ from the card (x86 vs Arm): expected, recorded. | - |
| DY1.3 | Read-only command catalog and audit log | runtime | The fixed list of allowed read-only commands and a log of every probe that ran. | dynamic/catalog.yaml, audit log. | A command outside the catalog is never run. | - |
| DY1.4 | Snapshot per target and release | runtime, runs | The standard set of probes run once per target per release, with the identity result. | dynamic/store/<target>/<release>/snapshot.json + observations. | Observations are valid until the release changes or 7 days. | - |
| DY1.5 | Runtime questions per case | case | The assessor's runtime questions with answers (yes / no / unknown), scope and the observation behind each. | dynamic.json drop1.answered[], contradictions[], not_run[]. | "Not running" or "not listening" never closes a CVE by itself. | - |
| DY1.6 | Premises checked against the snapshot | runtime, case | Each product fact marked verified_runtime, contradicted or not checked. | premises/verify_runtime.py output. | A contradicted premise re-checks every closure that used it. | - |
| DY1.7 | Contradictions reopen closures | case, queue, dashboard | When an observation contradicts a closure, the card returns to Under Investigation with the contradiction as its open question. | Node 05 reads dynamic.json and the store (PART 6 rules). | Dynamic never writes the final status; Node 05 applies the rules. | - |

**Graphs (parked now; G3/G4 are Drop 3 tasks D3.6/D3.9)** · 4 features

| Id (task) | Feature | Screens | What it shows | Data it needs | Rule | Demo |
|---|---|---|---|---|---|---|
| G1 | Reachability graph | case, explorer | Paths from entry interfaces (NETCONF, REST, gNMI, SNMP, CLI, network peers) through services and libraries to the vulnerable function. | Node 03 graph stages joern -> expand -> explore (code stays in the repo; Drop 1 stopped calling them). | A missing path proves nothing until graph completeness (C1-C9) passes. Until then the graph is a hint for Step 1, never a closure. | graph |
| G2 | System graph: binaries, libraries, consumers | explorer | Who links, loads or embeds a library, drawn as a graph instead of the "Who uses what" list. | Graph-based consumer linking in Node 03 (on hold in Drop 1). | Same facts as the list; the list stays the source of truth. | 3 rows |
| G3 (D3.6) | Selective call graphs for company programs | explorer, case | Call graphs only for company programs where many cases stay Under Investigation for "caller unknown". | Compile databases made from the 115 company compile logs (existing log-to-database script). | Built only where the Drop 2 numbers show the need. | 2 rows |
| G4 (D3.9) | Graph completeness (C1-C9) and validation | explorer, case | A completeness badge on every graph: which of the checks C1-C9 passed. | Completeness and validation code (kept, not called). | Only needed if graph-based "not reachable" closures are ever allowed. | 3 rows |

**Static Drop 2 (planned)** · 12 features

| Id (task) | Feature | Screens | What it shows | Data it needs | Rule | Demo |
|---|---|---|---|---|---|---|
| S2.1 (D2.1) | Version normaliser | case, batches | Raw shipped version next to the normalised one used for comparisons; "unknown" when the pattern is not understood. | prefilter normalise(raw) -> {norm, raw, extra}. | An unknown pattern is treated as unknown, never as "older" or "newer". | 3 rows |
| S2.2 (D2.2) | Fix proof (deterministic Fixed) | case | Each code hunk of the upstream fix checked in the exact shipped source: post-fix, pre-fix or unclear; plus the version rule. | fix_status(...) -> {result: fixed \| not_fixed \| unclear, evidence[]} (advisory_non_nvd + nvd, or package_lists + source_code). | Any pre-fix hunk = not fixed. Any unclear hunk = unclear. A failed git apply is never evidence. | 3 rows |
| S2.3 (D2.3) | Copies per component | case, explorer | Every copy of the component: packaged, linked, embedded (static) and language bindings, with a "complete" flag and limits. | copies(component) -> {copies[], complete, limits[]}. | complete = every shipped ELF with debug info was checked. Stripped files are limits; they block only components they link or name. | 3 rows |
| S2.4 (D2.4) | Release fact tables | explorer, runs | Build options, kernel config and the debug-info function index, built once per release in the background. | release_facts/<PLAN>/build_options.json, kernel_config.json, dwarf_index.json, MANIFEST.sha256. | Lookups read the tables first when they exist; a missing table falls back to the slower live lookup. | 3 rows |
| S2.5 (D2.5) | Cheap "not built" lane | case, batches | Closes "vulnerable code not present" before the assessor when every copy is proven not built by two evidence kinds. | cheap_lanes.py per copy and vulnerable function; final_source = not_built_lane. | Needs both kinds (debug_info + build_options, or kernel_config + Makefile rule). Header or macro fixes are never closed here. | 3 rows |
| S2.6 (D2.6) | Claim checker in the gate (8 easy types) | case | Each claim the assessor makes is checked by code: pass, fail or not checkable. A closure needs every claim to pass. | finding.claims[] -> check(claim) for file_not_shipped, library_not_loaded, api_not_imported, build_option_off, function_absent_dwarf, config_symbol_off, ssh_forwarding_disabled, file_writable_only_by. | One failed or not-checkable claim keeps the card Under Investigation. | 3 rows |
| S2.7 (D2.7) | Vulnerable functions from the pre-fix code | case | Functions changed by the fix, read at the fix's parent commit; helpers added by the fix are listed but never searched. | vuln_functions.json per case (tree-sitter C parser). | Hunks in headers or macros are marked header_or_macro and never closed by the cheap lane. | 3 rows |
| S2.8 (D2.8) | Old deterministic fixes | (numbers only) | No new screen. Fewer false open items (for example SHIPPED_SET_UNDECLARED disappears for verified shipped lists). | Advisory snapshot order, registry file name, copies index schema /3, shipped-list generator. | Visible only as better numbers on Dashboard and Batches. | - |
| S2.9 (D2.9) | Decision output quality (Node 05) | case | Basis check (a closed card must cite a fact that implies its VEX reason), reason codes skipped by R3, clear text for tool timeouts. | decision.json: basis_ok, blocking_reason_codes[].skipped_by, open item text. | Only blocks; never loosens a rule. "Tool did not finish - re-run" is shown as an open item. | 3 rows |
| S2.10 (D2.10) | finding.md, CVSS 3.1 and OpenVEX impact | case | A readable report per case; for Affected a CVSS 3.1 table (8 metrics with reasons) and a computed base score; OpenVEX draft with impact statement. | report/finding.md, cvss.py (score computed from the vector with the public formula), OpenVEX draft. | The assessor proposes the vector; code computes the score. Drafts only - nothing is published. | 3 rows |
| S2.11 (D2.11) | Structured premises (product facts) | case, explorer, runtime | Product facts with ids, the file they were verified from, status and date. Closures list the premise ids they rely on. | premises/<CARD>.yaml (id, statement, verified_from path + sha, status, date). | An unverified or contradicted premise cannot support a closure. | 3 rows |
| S2.12 (D2.12) | Skill refinement log | roadmap | What changed in the assessor skill after each full run (general rules only, max 3 rounds). | skills CHANGELOG lines. | Never a case-specific rule. | 2 rows |

**Dynamic Drop 2 (planned)** · 6 features

| Id (task) | Feature | Screens | What it shows | Data it needs | Rule | Demo |
|---|---|---|---|---|---|---|
| DY2.1 | Trigger probes on simulators (function hit) | case, runtime | Runs a normal product action (from the test catalog) while watching the vulnerable function on the simulator's own binary. | function_hit observation (scope sim): test id, watcher, hit count. | A hit supports Affected and fills Step 1. No hit proves nothing. Simulators only; normal product actions only. | 2 rows |
| DY2.2 | Ask only questions that can change the answer | runs, runtime | Shows probes skipped because both outcomes give the same final status, and the probe budget per run. | not_run reason "would not change the answer"; budget N per full run (default 500). | Budget exhaustion is shown, never hidden. | 2 rows |
| DY2.3 | Runtime evidence for narrow closures | case | runtime_observation may be one of the two evidence kinds for a configuration fact on a config-equivalent simulator or a lab card. | Gate change in Node 05 (doc 66 DY2.3). | The other kind must be static; high confidence and auditor agreement still required. Process state ("not running") never closes. | 3 rows |
| DY2.4 | Fact store reuse and reopen triggers | runtime, dashboard | Observations reused across CVEs; when a new snapshot changes a fact a closure used, that closure is re-checked. | Fact store key: release, target, question, subject. | A changed fact always reopens; it never silently keeps a closure. | 2 rows |
| DY2.5 | Command import from the simulator pages | runtime | Read-only commands taken from the GSIM/WACSIM wiki pages into the catalog, with page title and version. | Catalog entries with source page + version. | Anything that writes or needs a shell is parked, not imported. | 2 rows |
| DY2.6 | Runtime evidence in reports | case | A "Runtime evidence" section in finding.md: observations used with scope and target, contradictions, questions not run with reasons. | report/finding.md. | Drafts only. | - |

**Static Drop 3 (only if the Drop 2 numbers need it)** · 6 features

| Id (task) | Feature | Screens | What it shows | Data it needs | Rule | Demo |
|---|---|---|---|---|---|---|
| S3.1 (D3.1) | Kernel: resolved config and Makefile owner chain | case, explorer | For a kernel source file: every Makefile rule, parent directory gate, select relation and driver binding that decides whether it is built and used. | Resolved config (alldefconfig in a scratch folder) + Kbuild parser + device-tree compatible strings. | A directory gate counts only if exactly one rule descends into it. A built driver counts as used only if a device-tree node is enabled or a boot script loads it. | 3 rows |
| S3.2 (D3.2) | Full fix proof for backports | case | Branch model per target, patch-id equal commits, ancestry of every fix commit, and later reverts. | git history restricted to the fix paths (with timeouts). | A clean reverse-apply supports "present"; a failed apply proves nothing. | 3 rows |
| S3.3 (D3.3) | Call sites from binaries | case | Where each program calls the vulnerable API (file:line from the debug line table) and whether the argument is a safe literal. | Disassembly (capstone) of PLT calls + debug line table + exact source. | literal_argument_safe is a claim that must pass the checker. | 2 rows |
| S3.4 (D3.4) | Markers for stripped files | explorer | Scans stripped files (for example the 54 ppm files) for each component's exported names, version strings and unique strings. | Marker sets per component library. | Files that cannot be parsed stay limits, scoped to the component kinds they could contain. | 2 rows |
| S3.5 (D3.5) | Full claim checker | case | More claim types: fix_hunks_present, fix_ancestor, patch_id_equal, introduced_after_base, listener_not_exposed, literal_argument_safe, driver_not_bound, no_cli_command_reaches. | Same claims[] format as Drop 2; no_cli_command_reaches needs a CLI inventory from company source. | Same gate rule: every claim must pass. | - |
| S3.8 (D3.8) | Other cards and decision reuse | case | Reuse a decision on another card only when code, build state and every premise are verified the same; show the reopen triggers. | Reuse record per closure: source card, checks, reopen triggers (config change, new interface, new version). | Never reuse on an unverified premise. | 2 rows |

**Dynamic Drop 3 (only if the Drop 2 numbers need it)** · 6 features

| Id (task) | Feature | Screens | What it shows | Data it needs | Rule | Demo |
|---|---|---|---|---|---|---|
| DY3.1 | Lab card with the same build | runtime | A real card running the same plan (build-ids match). Kernel facts get scope "card" and can confirm or contradict kernel closures. | targets.yaml role lab, kernel card. | Read-only catalog only. No lab card -> a request is written and the step is skipped. | - |
| DY3.2 | Card-image emulation | runtime | The card's own image booted in an emulator on an isolated network (scope card_image). | targets.yaml kind card_image. | Valid for configuration and service facts; never for hardware or driver behaviour. | - |
| DY3.3 | Coverage-instrumented simulator build | case | Which functions ran during the test catalog, without tracing tools. | Coverage data per component (scope sim). | Step 1 evidence only; not running proves nothing. | 1 rows |
| DY3.4 | Kernel tracing on a lab card | case | Function tracer or kprobes on the vulnerable kernel function during normal test actions. | Needs DY3.1. | Read-only, time-limited, stopped automatically. A hit supports Affected; no hit proves nothing. | - |
| DY3.5 | Proof-of-concept replay (last, riskiest) | case | A public proof-of-concept input replayed on an isolated simulator restored from a snapshot before and after. | Result counts toward Affected only. | Never closes a CVE. Never on a lab card or anything reachable from other networks. | - |
| DY3.6 | Continuous re-check on each new plan | runtime, dashboard | New snapshot per plan, compared with the previous one; closures whose facts changed are reopened without a full re-run. | Snapshot diff + reopen list. | Unchanged cases are not re-assessed. | 1 rows |

Total: 43 features.

Plan tasks with no feature entry of their own (plan docs 65 and 66):

| Task | What it is | Where it shows |
|---|---|---|
| D1.1 | graph stages turned off | the Graphs lane (G1, G2: parked) |
| D1.4 | fact helpers and product facts | premises on Runtime targets and Case (DY1.6, D2.11) |
| D3.7 | runtime facts on a lab card | DY3.1 lab card |
| DY1.0 | inventory of existing dynamic work | no screen (integrator task) |
| DY1.2 | connector and audit log | the read-only catalog and audit log card (DY1.3) |
| DY1.8 | assessor skill update and checks | no screen |
| DY1.9 | fake target for tests | no screen (tests only) |

### 8.4 How a planned section goes live

1. The pipeline writes the data, for example `finding.claims[]` (D2.6) or `dynamic.json` `drop1.answered[]`.
2. The UI API returns it from the same endpoint as today as a new optional field.
   - A missing field means the section is not shown. Never show a guessed value.
   - An empty list is a real answer and shows as "None recorded" (T3).
3. The screen renders the section when the field exists. This is data-driven; there is no pipeline switch. Move the item out of the "Planned" panel into the real layout shown by its demo.
4. Remove the demo rows from `CVT.features`. Real values come only from the API. Keep the `rule` text as the section's footnote.

---

## 9. Graphs (parked now, ready for later)

| Id | What | When |
|---|---|---|
| G1 | Reachability graph: paths from entry interfaces (NETCONF, REST, gNMI, SNMP, CLI, network peers) through services and libraries to the vulnerable function | when the graph stages are turned back on |
| G2 | System graph: binaries, libraries, consumers (who links, loads or embeds a library) | same; the "Who uses what" list stays the source of truth |
| G3 (D3.6) | Selective call graphs for company programs | Drop 3, only where many cases stay open for "caller unknown" |
| G4 (D3.9) | Graph completeness C1–C9 badge and validation | Drop 3, only if graph-based "not reachable" closures are ever allowed |

**Demo design** (`partial-graph`, `CVT.graphDemo()`)

- Four columns, left to right: entry interface → service/binary → library or embedded copy → function.
- **Edges:**
  - solid accent: path found;
  - dashed muted: unknown (not proven either way);
  - red with ✕: blocked, for example a loopback-only listener.
- The vulnerable function node has a ▲ marker.
- A legend sits under the canvas, and a text list of paths is the accessible equivalent: every path is written out in words, so the graph is never the only carrier of information.
- On narrow screens the canvas scrolls sideways inside its box (`data-scroll-ok`). This is the only allowed sideways scroller; the path list below it stays readable.

**Rules**

- Show a completeness badge (C1–C9) on every graph.
- Without it, label the graph "Hint for Step 1, not proof".
- Never show a closure that depends on a missing path.

**Integration**

- Endpoint: `GET R/codegraph` exists today. Add `paths[]` with `{entry, hops[], function, status: reach | unknown | blocked, evidence[]}` and `completeness{C1..C9}`.
- Render with any graph library that supports layered (left-to-right) layout. The SVG in the prototype is static.

---

## 10. Data and API expectations

**Existing endpoints** (UI_DATA_SPEC section 5)

- `GET /api/config`, `GET /api/runs`, `POST /api/runs`, `POST R/cancel`.
- `GET /api/dashboard?q=&status=&offset=&limit=`, `GET /api/compare`.
- `GET R`, `R/cve`, `R/details`, `R/findings`, `R/quality`, `R/ledger`, `R/artifacts`, `R/stages/<name>`, `R/evidence/E<n>`, `R/events`, `R/progress`, `R/log`, `R/codegraph`.

`R` = `/api/runs/<RUN_ID>`. All JSON and redacted on the server.

**New endpoints the prototype assumes** (proposals; adjust to the server)

| Screen | Proposed endpoint | Source files |
|---|---|---|
| Dashboard posture by release, cards | `GET /api/posture?product=&release=&build=&cards=` | decision.json across runs (aggregated on the server) |
| Batches | `GET /api/batches`, `GET /api/batches/<id>?offset=&limit=&filter=` | batch folder (spec 6.14), check.md, summary |
| Assessor queue | `GET /api/queue?state=&role=` | assessor inbox/, outbox/, rerun_outbox.json (spec 6.16) |
| Coverage | `GET /api/plans/<plan>/<card>/coverage?offset=&limit=&code=` | coverage.json, STAMP.json (spec 6.17) |
| Who uses what | `GET /api/plans/<plan>/consumers?kind=symbol\|library\|binary&q=` | consumers.json, entrypoints.json |
| Runtime targets | `GET /api/runtime/targets`, `GET /api/runtime/<target>/<release>/snapshot`, `GET /api/runtime/questions?release=&state=`, `GET /api/runtime/catalog` | dynamic/targets.yaml, dynamic/store/…/snapshot.json, dynamic.json, catalog.yaml, audit log |
| Product facts | `GET /api/premises?product=` | premises/<CARD>.yaml + verify_runtime output |

**Rules for every endpoint**

- Paged and filtered on the server (T9).
- Redacted. Never addresses, users or keys: a runtime target is shown by its name only.
- Fields may be missing; the UI then shows "Not recorded" (T3).

**Live updates:** polling every 1.5 s (runs) and 5 s (queue). Server-sent events would be better if the server adds them.

---

## 11. Known gaps (build these if needed)

**Spec screens with no page yet** (they are reached through links that show the "not part of this prototype" toast)

| Spec | Screen | Suggested approach |
|---|---|---|
| S6 | Run timeline (full) | Stage strip + events log (`R/events`, paged) + worker log (`R/log`). Reuse the Live runs detail layout. |
| S7 | Static deep-dive | Coverage ledger (paged by reason code), entry routes, code graph, vulnerable functions, tool status, timings. Can be tabs under Case. |
| S8 | Dynamic plan | Planned live-check questions; can merge into Runtime targets → Questions. |
| S9 | Reports and drafts | report.md text, Jira drafts, OpenVEX / CSAF / CycloneDX drafts with availability per format; copy only (T5). |
| S10 | Artifacts | Retained files with availability, sha256 and download (allowlisted keys). |
| S11 | Compare two runs | Changed cards and fields side by side (`/api/compare`). "Compare runs" and "Compare with previous batch" buttons point here. |
| S12 | Findings and owners | Missing evidence and conflicts across a run, filtered by owner role (`R/findings`). The dashboard "Open items by owner" links here. |
| S13 | Quality and gates | Per card static gate, static errors, engine versions, fix review (`R/quality`). |
| S14 | Guide and glossary | The 7-stage explainer, glossary, reason-code dictionary from `/api/config` `reason_codes`. The side menu already has the link. |

**Other gaps**

- **Case routing:** one fixed sample CVE. Add `#/case/<CVE>?card=`, and add a case list or search ("Cases" in the menu should open a list first).
- **Empty, loading and error states:** each section needs all three.
  - Loading: a skeleton.
  - Error: a message plus Retry. Never a blank section.
  - Empty: an explicit sentence, never "0" alone.
- **Pagination:** shown as "Page 1 of 8" with Previous/Next. Real pages also need a page-size choice and deep links.
- **Sign out, roles and audit display:** depend on SSO.
- **Printing or export** of a case summary: not designed.
- **Localisation:** none. Dates are ISO (2026-12-05) and times are 24 h.

---

## 12. Decisions the next person may change

| Decision | Why it was made | When to change it |
|---|---|---|
| Dynamic Drop 1 treated as baseline (shown with sample data, not as "planned") | Plan doc 66 puts DY1 in the current build | If DY1 is not live when the UI ships, move DY1.x items into the planned panels (set `drop: 2` in the registry) |
| Preview toggle in the shell | Lets reviewers see future sections without a pipeline | Remove in production; keep the data-driven rule |
| One shared "planned" panel per screen, at the bottom | Keeps future items visible but out of the way | Could become inline placeholders inside each card if reviewers prefer |
| Tables restack by the width of their own box | Same table works in wide and narrow columns | A real framework can render dedicated narrow rows instead |
| No external fonts | Single offline file | Bundle Inter and JetBrains Mono in the real app |
| Violet accent | Neutral and does not collide with verdict colours | Any accent works if it never matches a verdict colour |
| Quick filters on the dashboard only | Fast triage entry | Could move into the scope bar |
| Hash routes | Single-file prototype | Use real routes in the app |

**Open questions and possible conflicts**

1. **Case as one page vs. tabs (spec 4.1 lists tabs).** The prototype uses one long page with an accordion. Either is fine; keep the order verdict → why → gate → evidence.
2. **"Cards" naming.** The UI uses "card" for hardware cards, so UI containers are called sections in this file to avoid confusion.
3. **Batch "Rerun open cases".** This starts runs, which is allowed (read-only analysis). It must confirm the count first.
4. **Runtime target names (gsim-1, wacsim-1)** are sample names. Real names come from `targets.yaml`; never show addresses.
5. **Open rate chart annotations** ("Plan C ▸ Dec 2") need a data source: a plan or release change log.

---

## 13. Accessibility checklist

- [x] Landmarks: `nav aria-label="Main"`, `main`, one h1 per screen, sections with `aria-label`.
- [x] Every verdict, status and gate result has text plus a shape (T11).
- [x] Buttons are `<button>`, links are `<a>`. Toggles use `aria-expanded` / `aria-pressed`; tabs use `role=tab` with `aria-selected`.
- [x] Visible focus ring.
- [x] Escape closes the scope picker, the account menu and the drawer. A press outside closes the picker and the menu.
- [x] Charts are `role=img` with a one-sentence `aria-label` summary (for example "Open rate per day for 21 days, falling from 66% to 31%").
- [x] Bars carry a `title`.
- [x] Key charts also have a visible sentence ("Reruns closed 14 open decisions: …").
- [x] Text contrast was measured for every text/surface token pair, including verdict text on verdict fill and muted text on every surface. The lowest pair is 5.4:1 in light and 6.1:1 in dark, so every pair passes WCAG AA (4.5:1).
- [x] `prefers-reduced-motion` turns transitions off.
- [ ] To do in the real app:
  - an announced live region for run status changes;
  - a skip link;
  - focus returns to the opening button after a popover closes;
  - a table view for each chart;
  - a screen-reader pass.

---

## 14. Glossary (short)

| Term | Meaning |
|---|---|
| Card | a hardware board model in a product release (`<CARD_A>` …) |
| Plan / build | a release build (`<PLAN_S>`); "latest per release" is the default |
| Case | one CVE × one card in one run |
| Rung (R1–R6) | ladder question that decided the verdict |
| Gate | the 6 checks an AI closure must pass (Node 05) |
| final_source | who closed the card: engine or assessor |
| Evidence kinds | debug_info, elf_links, source_code, build_options, kernel_config, runtime_observation (Drop 2) … |
| Open item / reason code | a missing fact with an owner and due date (for example MF_REACHABILITY) |
| Premise | a product fact (P-07 …) a closure relies on |
| Scope (runtime) | sim, config_equivalent, card, card_image, none: where an observation is valid |
| KEV, EPSS, SSVC | known exploited, exploit probability, decision signal |
| VEX | machine-readable statement (OpenVEX) of status and justification; a draft here |
