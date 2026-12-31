---
name: build-guide
description: Procedure for producing the Phase 3 build plan (internal skill name build-guide), a detailed HTML document handed to the customer with one section per project-plan step, whose team carries out what the approved action plan calls for in their own environment (menu paths, exact settings in plain words, Dynatrace Assist prompts for any query or configuration syntax, verification, undo steps, things to confirm, sign-off). Optional: produced only when the user chose it, after the executive summary is approved.
---

# Build plan (build guide)

## When to use

An **optional Phase 3 deliverable**, produced after the executive summary is approved and only when the user chose it (recorded under `outputs:` in `current-context.md`). It can also be built later: the user resumes the engagement and asks for it, and the agent builds it from the approved `action-plan.md` without redoing Phases 0 to 2. The project plan says *what* to do and in what order; the build plan says *exactly how* to carry out each of its steps.

**Audience:** the customer's team. In most cases the customer does the work inside their own environment, so this is the instruction set we hand off to them. Write to them in second person ("you"), name customer roles as owners, and never use internal IDs (DA-n, IA-n, H-n, RA-n). Step numbers are fine: they are the project plan's numbers, and they tie the two documents together. It is always customer-safe (`skills/brand-humanizer/reference/customer-safe.md`).
<!-- Previous audience: "for the engineer or consultant doing the work." -->

The document this skill produces is titled **Build plan** on the page, in the browser tab, and in its file name. "Build guide" is only this skill's internal name; always call it the build plan when talking to the user.

The build plan follows the **project plan step by step**: one section per step, with the same step numbers and titles, so the customer can hold the two side by side. The project plan says *what* happens and in what order; the build plan says *exactly how* to carry out each step.

Phase 3 outputs:

1. Executive summary (always): `skills/exec-onepager/SKILL.md`
2. Project plan (optional): `skills/action-plan-page/SKILL.md`
3. This build plan (optional): `<deliverable-name>-build-plan.html`

The build guide replaces the parked "execution guides" idea. There is no other Phase 3 format.

## No query or configuration syntax: hand it to Dynatrace Assist

The guide contains **no DQL and no other query or configuration syntax**: no queries, no OpenPipeline matching conditions, no processor definitions, no JSON or YAML settings. This holds whether or not dtctl is connected (CLAUDE.md operating principles). Syntax the agent writes without the customer's environment in front of it is too often invalid.

Instead, wherever a step needs a query or a piece of syntax, the guide gives an **Ask Dynatrace Assist** block with three parts:

- **What it must do**, in plain words: the data it reads (for example, RUM user actions or a log source), the filters and conditions, the fields or values involved, and the result expected (a count per day, a new field on each record, a metric with these dimensions).
- **Prompt for Dynatrace Assist**: a ready-to-paste prompt the customer's team runs in Dynatrace Assist inside their own environment, which creates the query or syntax there against their real data. Client values the agent doesn't know are `<ANGLE_BRACKET_PLACEHOLDERS>` the reader fills in before pasting.
- **Check the result**: how to tell Assist's answer is right (what it should return, a quick sanity check against the raw data, what a wrong answer looks like).

Everything else stays exact: menu paths, the order of actions, setting names, and plain values (names, toggles, thresholds, retention) in the settings tables.

- **Never run.** The agent never executes anything, and never pastes Assist's output back into the guide.
- **Placeholders for client values.** Anything the agent doesn't know for certain from the engagement files (paths, names, frontend names, campaign lists, countries) is an `<ANGLE_BRACKET_PLACEHOLDER>` and is listed in "Before you start" or "Things to confirm". Never invent a client value.
- **Grounded in docs.** Menu paths, setting names, and processor types come from the external research in step 3, not from memory.
- **Within boundaries.** Nothing in the guide may depend on a capability that isn't active in the tenant, or touch an out-of-scope exclusion from `current-context.md`.

## Inputs

**Resolve `ENGAGEMENT_PATH` first.** Use the path established at Phase 0. If no engagement is active, run the resume procedure in `skills/investigation-reset/SKILL.md`.

| File | What it supplies |
|---|---|
| `<ENGAGEMENT_PATH>/action-plan.md` | **Source of truth.** Every step, its order, gates, and decision dependencies. Step numbers and titles must match the project plan (`<deliverable-name>-project-plan.html` if built, otherwise the plan order in `action-plan.md`) |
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
| — | Masthead + status badge | Eyebrow "Build plan · <Client>", title, one-line promise in second person, "Prepared for" customer team and "Prepared by" consultant, date prepared, "Proposed configuration · validate in a non-production environment first" |
| — | Contents | Links to each section; step entries read "Step N: <title>" |
| — | **What you will do** | Short summary; table of **every** project-plan step (step · title as in the project plan · type · what you have when it is done · depends on); which pieces are provisional |
| — | **Before you start** | Permissions, prerequisites, values to decide first (naming the placeholders they fill), a non-production place to try it where one exists, tips |
| — | **One section per project-plan step**, headed "Step N: <exact title>" with a type tag | **Build:** menu path, numbered actions, a settings table per configured item (numbered N.1, N.2), an Ask Dynatrace Assist block wherever the item needs a query, condition, or definition, a note on risks, assumptions, and fallbacks, a **To undo** block (reverse order, what stops or is lost), and for work another team owns a "What [team] must deliver" spec, not their code. **Analysis:** what you are finding out, the checks as Ask Dynatrace Assist blocks, and a "How to read the result" table (if you see · it means · what happens next). **Review:** purpose, what to prepare and who attends, questions to settle, and what to record and send back. Every step section states what it depends on and its owner, and ends with **Done when** |
| — | **Check that it works** | How to generate fresh test data, verification checks (Ask Dynatrace Assist blocks) with the expected result, how to compare against the raw source, what a mapping gap looks like |
| — | **Guardrails** (optional) | Cost, cardinality, limits, retention: how to measure after a day, and what never to do |
| — | **Things to confirm** | Table: # · item · what it blocks · who answers (a customer role such as platform, app, or analytics team, or "your Dynatrace contact"). Every placeholder, unconfirmed field, and open question lands here |
| — | **Sign-off** | Completion checklist: one row per project-plan step, plus "checks passed", each with done, date completed, and notes; completed by, role, and date; a line asking the customer to send it back so the project plan can be updated |
| — | **Sources** | Each doc page with last-updated and retrieval dates, then a sentence on which parts come from the docs and which are proposals |

### Step types

Every step of the project plan gets a section. Give each one a type:

- **Build:** configuration and build work in Dynatrace (pipelines, processors, metrics, Business Events, dashboards, workflows, alerts, settings), plus specs for work another team must deliver for the build to function (for example, properties the app must send).
- **Analysis:** investigation and checks (pinning an onset date, testing a hypothesis, segmenting a metric). Give the checks as Ask Dynatrace Assist blocks and say how each result changes what happens next, keeping open hypotheses open.
- **Review:** a meeting, readout, or decision (presenting findings, approving engineering time). Say what to prepare, who decides, what to settle, and what to record.

A step that mixes types uses the blocks it needs, in the order the work happens.

## Procedure

1. **Read the inputs.** If the action plan and the executive summary aren't both approved in `decisions-log.md`, stop.
2. **List every step** from `action-plan.md`, in plan order, with the same numbers and titles the project plan uses. Give each a type (see "Step types"), and note what it produces and what it depends on. This list becomes the "What you will do" table.
3. **Research every build and analysis step.** Read `skills/external-research/SKILL.md` and follow it (allowlist: `docs.dynatrace.com`, `community.dynatrace.com`). For each step, confirm the menu path, the processor types, and the setting names, and what Dynatrace Assist can generate for the step. Record each page's URL, its last-updated date, and the retrieval date. Anything the docs don't settle goes to "Things to confirm", owner Dynatrace.
4. **Draft the guide as structured text**, section by section:
   - Write for the customer's implementer, in second person: imperative, exact, one action per numbered item. Name exact field values to enter.
   - **Customer-safe.** Follow `skills/brand-humanizer/reference/customer-safe.md`. Refer to other steps by the project plan's step number and title ("after Step 2: Confirm step tagging"); refer to hypotheses and decisions by their plain titles, never by internal IDs (DA-n, IA-n, H-n, RA-n). Owners are customer roles or "your Dynatrace contact".
   - **No timing or effort.** No day references ("By Day 5"), day or week ranges, effort sizes, target dates, or urgency windows, even when `action-plan.md` has them. Use order and dependencies ("after Step 2", "alongside Step 3"). Technical data windows inside checks and prompts ("sessions in the last 30 days", "wait 24 hours, then re-check") stay: they are needed to do the work correctly.
   - Every step section ends with **Done when**: what exists or is decided, and which step comes next.
   - Every build step has a **To undo** block: reverse order, exact menu paths, and what stops or is lost.
   - Every query, condition, or definition is an Ask Dynatrace Assist block (spec, prompt, check), never syntax.
   - Every client value that isn't in the engagement files is a placeholder.
   - After each configured item, add a note on what it assumes and what to do if the assumption fails.
   - Order items so that nothing uses a field before an earlier item creates it, and say so where it matters.
   - Mark provisional pieces with the `Provisional` tag and explain in a note what must be confirmed first.
   - Keep plan fidelity: don't add build work the plan doesn't call for, and keep open hypotheses open.
5. **Run the brand-humanizer pre-pass** (`skills/brand-humanizer/SKILL.md`) on the prose only. Leave Assist prompts, field names, menu paths, and UI labels exactly as written.
6. **Build the HTML.** Copy `reference/template.html`, replace every `[bracketed]` placeholder, repeat section, item, and row blocks as needed, and delete unused optional blocks and the template's instructional comments. Keep `<ANGLE_BRACKET>` client placeholders inside Assist prompts (escaped as `&lt;` and `&gt;`). Replace `[path]` with the relative path to the project root. Head each step section "Step N: <exact project-plan title>" and update the contents list to match.
7. **Run the gate** below, then write `<deliverable-name>-build-plan.html` to the project root (same kebab-case prefix as the other outputs) and set `build-guide: drafted` under `outputs:`. Set `drafted` when the file is written, and `built` only after the user approves it at the gate; never set `built` before approval. On a revision, keep the earlier file and add `-v2`, `-v3`.

## Gate (all must pass)

- [ ] **Plan coverage.** Every step in `action-plan.md` has a section, in plan order, headed with the same step number and title as the project plan, and a type tag. The "What you will do" table lists every step. Every step section ends with "Done when".
- [ ] **No timing or effort.** Search, ignoring case and including hyphenated forms ("same-day", "first-week", "Day-0"), for "day", "week", "hour", "target", and "within": the only hits are technical data windows in checks and prompts and the date prepared.
- [ ] **No internal IDs.** Search for `DA-`, `IA-`, `RA-`, `BA-`, `NC-`, and `H` followed by a digit: none remain.
- [ ] **No syntax.** The guide contains no DQL, matching conditions, processor definitions, or JSON/YAML config. Every query or definition a step needs is an Ask Dynatrace Assist block with all three parts (what it must do, prompt, check the result), and the status badge is present.
- [ ] **No invented client values.** Every client-specific value in a prompt or setting is a placeholder, and every placeholder appears in "Before you start" or "Things to confirm".
- [ ] **Sourced.** Every menu path, processor type, and setting name traces to a source in the Sources section, with dates.
- [ ] **Boundaries.** Nothing depends on an inactive capability or touches an out-of-scope exclusion.
- [ ] **Undo exists.** Every build step has a To undo block that reverses everything it created.
- [ ] **Sign-off complete.** The sign-off table has a row for every project-plan step, plus "checks passed".
- [ ] **Customer-safe** (`skills/brand-humanizer/reference/customer-safe.md`): no commercial goals, candid notes on people, internal debate, criticism of the customer's other tools, internal file names, or internal plan IDs. Owners are customer roles or "your Dynatrace contact". Footer reads `© 2026 Dynatrace, LLC.  ·  Confidential  ·  Prepared for <Client>`.
- [ ] **Verification exists.** "Check that it works" covers everything the build steps create.
- [ ] **No template placeholders left.** Search the file for `[` followed by a capital letter or `...`: none remain.
- [ ] **Brand text rules** on prose (brand-spec §6 and §7): sentence case headings, serial commas, `®` on first mention, no em or en dashes.
- [ ] **Renders.** Fonts load, Assist prompt blocks wrap without breaking the page, Copy buttons work, nothing overflows at desktop or phone width.

## After the gate passes

Present the build plan at the Phase 3 gate: **"Is this build plan ready to hand to the customer's team?"** Give the file path for the user to open; don't publish or upload the file (for example as a claude.ai artifact) unless the user asks. On approval, record the decision in `<ENGAGEMENT_PATH>/decisions-log.md` and bump `last-touched:` in `current-context.md`. If the user also chose the project plan and it isn't built yet, build it next, then check that this build plan's step numbers and titles still match it; otherwise Phase 3 is done. Mark `build-guide: built` under `outputs:` in `current-context.md`.
<!-- Previous gate question: "Is this ready to hand to the implementer?" -->

## Common mistakes

- **Copying the sample's sections.** The reference guide this template came from was about OpenPipeline metrics. The step sections come from *this* plan's steps, not from that example.
- **Covering only the build steps.** Every project-plan step gets a section, including analysis and review steps. Skipping them leaves the customer without guidance for half the plan.
- **Renumbering or retitling steps.** "Step 4" here must be "Step 4" on the project plan, with the same title.
- **Turning it into the plan.** Don't restate the why; the project plan covers it. One or two sentences of context per section, then the steps.
- **Confident guesses.** A field name that "is probably" right is a placeholder plus a "Things to confirm" row, not a literal.
- **Writing the other team's code.** Spec what they must deliver; they own the implementation.
- **Writing for Dynatrace instead of the customer.** "The client" and "the tenant" become "you" and "your environment".
- **Skipping undo.** If the customer can't reverse it, they won't feel safe building it.
- **Skipping verification.** A build step without a way to check it isn't finished.
- **Writing the syntax anyway.** A query "just as an example" is still DQL. Describe it and give the Assist prompt.
- **Vague Assist prompts.** "Write a query for conversion" fails. Name the data, filters, fields, time range, and the shape of the result.
