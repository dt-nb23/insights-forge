---
name: build-guide
description: Procedure for producing the Phase 3 build guide, a detailed, step-by-step HTML document handed to the customer, whose team builds what the approved action plan calls for in their own environment (menu paths, exact settings, proposed DQL and config with placeholders, verification, undo steps, things to confirm, sign-off). Always produced, third and last, after the action plan page and the exec one-pager are approved.
---

# Build guide

## When to use

The **third and last Phase 3 deliverable**, produced for every engagement after the exec one-pager is approved. The action plan page says *what* to do and in what order; the build guide says *exactly how* to build it, step by step.

**Audience:** the customer's team. In most cases the customer does the work inside their own environment, so this is the instruction set we hand off to them. Write to them in second person ("you"), name customer roles as owners, and don't rely on internal plan IDs (step numbers, DA-n) they may not have. It is always customer-safe (`skills/brand-humanizer/reference/customer-safe.md`).
<!-- Previous audience: "for the engineer or consultant doing the work." -->

Phase 3 produces three outputs, in this order:

1. Customer action plan page: `skills/action-plan-page/SKILL.md`
2. Exec one-pager: `skills/exec-onepager/SKILL.md`
3. This build guide: `<deliverable-name>-build-guide.html`

The build guide replaces the parked "execution guides" idea. There is no other Phase 3 format.

## The DQL exception

CLAUDE.md forbids generating DQL or other executable query syntax **everywhere except this build guide.** Here, and only here, the agent may write DQL, processor definitions, and configuration snippets, under these conditions:

- **Proposed, never run.** The agent never executes anything. Every code block is labeled `DQL · proposed` (or `Config · proposed`), and the masthead badge says the configuration is proposed and should be validated in a non-production environment first.
- **Placeholders for client values.** Anything the agent doesn't know for certain from the engagement files (paths, names, frontend names, campaign lists, countries) is an `<ANGLE_BRACKET_PLACEHOLDER>` and is listed in "Before you start" or "Things to confirm". Never invent a client value.
- **Grounded in docs.** Syntax, menu paths, and processor parameters come from the external research in step 3, not from memory.
- **Within boundaries.** Nothing in the guide may depend on a capability that isn't active in the tenant, or touch an out-of-scope exclusion from `current-context.md`.

## Inputs

**Resolve `ENGAGEMENT_PATH` first.** Use the path established at Phase 0. If no engagement is active, run the resume procedure in `skills/investigation-reset/SKILL.md`.

| File | What it supplies |
|---|---|
| `<ENGAGEMENT_PATH>/action-plan.md` | **Source of truth.** Which steps get built, their order, gates, and decision dependencies |
| `<ENGAGEMENT_PATH>/signals-map.md` | Metrics, events, and instrumentation gaps the build must close |
| `<ENGAGEMENT_PATH>/hypotheses.md` | Which signals each hypothesis needs, so the build covers them |
| `<ENGAGEMENT_PATH>/current-context.md` | Active capabilities (the boundary), out-of-scope exclusions, scope |
| `memory/clients/<client>/environment.md` | Tenant facts: RUM generation, frontends, pipelines, permissions. Unknowns become "Things to confirm" |
| `memory/long-term/brand/brand-spec.md` | Voice, product names, footer, classification |
| `skills/build-guide/reference/template.html` | **The layout.** Copy it; do not redesign it |

## Document structure

The template fixes the section order:

| # | Section | Contents |
|---|---|---|
| — | Masthead + status badge | Title, one-line promise in second person, "Prepared for" customer team and "Prepared by" consultant, date, "Proposed configuration · validate in a non-production environment first" |
| — | Contents | Links to each section |
| 1 | **What you will build** | Short summary; table of every artifact (# · what · type · where · why · depends on), where "why" is a plain-words purpose, not a plan step number; which pieces are provisional; **Not in this guide**: the plan's analysis and decision work, in plain words |
| 2 | **Before you start** | Permissions, prerequisites, values to decide first (naming the placeholders they fill), data checks to run first with proposed queries, a non-production place to try it where one exists, tips |
| 3..N | **One section per buildable plan step** | Menu path, numbered actions, a settings table per configured item (name, condition, definition), code blocks with placeholders, then a note on risks, assumptions, and fallbacks, then a **To undo** block (how to disable or remove what the section created, in reverse order, and what stops or is lost). Work another team owns gets a "What [team] must deliver" spec (names, when sent, allowed values), not their code |
| N+1 | **Check that it works** | How to generate fresh test data, verification queries with the expected result, how to compare against the raw source, what a mapping gap looks like |
| N+2 | **Guardrails** (optional) | Cost, cardinality, limits, retention: how to measure after a day, and what never to do |
| N+3 | **Things to confirm** | Table: # · item · what it blocks · who answers (a customer role such as platform, app, or analytics team, or "your Dynatrace contact"). Every placeholder, unconfirmed field, and open question lands here |
| N+4 | **Sign-off** | Completion checklist: one row per artifact in section 1, plus "checks passed", each with done, date, and notes; completed by, role, and date; a line asking the customer to send it back so the action plan can be updated |
| — | **Sources** | Each doc page with last-updated and retrieval dates, then a sentence on which parts come from the docs and which are proposals |

### What counts as a buildable step

- **In:** configuration and build work in Dynatrace (pipelines, processors, metrics, Business Events, dashboards, workflows, alerts, settings), plus specs for work another team must deliver for the build to function (for example, properties the app must send).
- **Out:** analysis, investigation, and decision steps (pinning an onset date, testing a hypothesis, approving a budget). List them under "Not in this guide" with their plan step numbers.

## Procedure

1. **Read the inputs.** If the action plan and the exec one-pager aren't both approved in `decisions-log.md`, stop.
2. **List the buildable steps** from `action-plan.md`, in plan order, using the rule above. For each, note what gets built, where, and what it depends on. This list becomes section 1's table.
3. **Research every build step.** Read `skills/external-research/SKILL.md` and follow it (allowlist: `docs.dynatrace.com`, `community.dynatrace.com`). For each step, confirm the menu path, the processor or setting names and parameters, and the DQL functions you plan to use. Record each page's URL, its last-updated date, and the retrieval date. Anything the docs don't settle goes to "Things to confirm", owner Dynatrace.
4. **Draft the guide as structured text**, section by section:
   - Write for the customer's implementer, in second person: imperative, exact, one action per numbered item. Name exact field values to enter.
   - **Customer-safe.** Follow `skills/brand-humanizer/reference/customer-safe.md`. Refer to plan work in plain words, not step numbers or DA-n codes. Owners are customer roles or "your Dynatrace contact".
   - Every build section ends with a **To undo** block: reverse order, exact menu paths, and what stops or is lost.
   - Every client value that isn't in the engagement files is a placeholder.
   - After each configured item, add a note on what it assumes and what to do if the assumption fails.
   - Order items so that nothing uses a field before an earlier item creates it, and say so where it matters.
   - Mark provisional pieces with the `Provisional` tag and explain in a note what must be confirmed first.
   - Keep plan fidelity: don't add build work the plan doesn't call for, and keep open hypotheses open.
5. **Run the brand-humanizer pre-pass** (`skills/brand-humanizer/SKILL.md`) on the prose only. Leave code blocks, field names, menu paths, and UI labels exactly as the product spells them.
6. **Build the HTML.** Copy `reference/template.html`, replace every `[bracketed]` placeholder, repeat section, item, and row blocks as needed, and delete unused optional blocks and the template's instructional comments. Keep `<ANGLE_BRACKET>` client placeholders inside code (escaped as `&lt;` and `&gt;`). Replace `[path]` with the relative path to the project root. Number sections in order and update the contents list to match.
7. **Run the gate** below, then write `<deliverable-name>-build-guide.html` to the project root (same kebab-case name as the other two outputs). On a revision, keep the earlier file and add `-v2`, `-v3`.

## Gate (all must pass)

- [ ] **Plan coverage.** Every buildable step in `action-plan.md` has a section, in plan order. Every analysis or decision step is listed under "Not in this guide".
- [ ] **Never run.** Every code block is labeled proposed, and the status badge is present.
- [ ] **No invented client values.** Every client-specific value in code is a placeholder, and every placeholder appears in "Before you start" or "Things to confirm".
- [ ] **Sourced.** Every menu path and processor parameter traces to a source in the Sources section, with dates.
- [ ] **Boundaries.** Nothing depends on an inactive capability or touches an out-of-scope exclusion.
- [ ] **Undo exists.** Every build section has a To undo block that reverses everything it created.
- [ ] **Sign-off complete.** The sign-off table has a row for every artifact in section 1, plus "checks passed".
- [ ] **Customer-safe** (`skills/brand-humanizer/reference/customer-safe.md`): no commercial goals, candid notes on people, internal debate, criticism of the customer's other tools, internal file names, or internal plan IDs. Owners are customer roles or "your Dynatrace contact". Footer reads `© 2026 Dynatrace, LLC.  ·  Confidential  ·  Prepared for <Client>`.
- [ ] **Verification exists.** "Check that it works" covers every artifact in section 1's table.
- [ ] **No template placeholders left.** Search the file for `[` followed by a capital letter or `...`: none remain outside code.
- [ ] **Brand text rules** on prose (brand-spec §6 and §7): sentence case headings, serial commas, `®` on first mention, no em or en dashes.
- [ ] **Renders.** Fonts load, code blocks scroll without breaking the page, Copy buttons work, nothing overflows at desktop or phone width.

## After the gate passes

Present the build guide at the Phase 3 gate: **"Is this ready to hand to the customer's team?"** On approval, record the decision in `<ENGAGEMENT_PATH>/decisions-log.md` and bump `last-touched:` in `current-context.md`. This is the last Phase 3 output.
<!-- Previous gate question: "Is this ready to hand to the implementer?" -->

## Common mistakes

- **Copying the sample's sections.** The reference guide this template came from was about OpenPipeline metrics. Sections 3..N come from *this* plan's build steps, not from that example.
- **Turning it into the plan.** Don't restate the why; the plan page covers it. One or two sentences of context per section, then the steps.
- **Confident guesses.** A field name that "is probably" right is a placeholder plus a "Things to confirm" row, not a literal.
- **Writing the other team's code.** Spec what they must deliver; they own the implementation.
- **Writing for Dynatrace instead of the customer.** "The client" and "the tenant" become "you" and "your environment".
- **Skipping undo.** If the customer can't reverse it, they won't feel safe building it.
- **Skipping verification.** A build step without a way to check it isn't finished.
