---
name: action-plan-page
description: Procedure for producing the Phase 3 project plan (internal skill name action-plan-page), a brand-conformant HTML rendering of the approved action plan (numbered steps in order with owner and status, ranked hypotheses, decisions, risks) that the Dynatrace resource uses to manage the work and can share with the customer. Optional: produced only when the user chose it, after the executive summary is approved, or later on a resumed engagement.
---

# Project plan (action plan page)

The document this skill produces is titled **Project plan** on the page, in the browser tab, and in its file name. "Action plan page" is only this skill's internal name; always call it the project plan when talking to the user.

## When to use

An **optional Phase 3 deliverable**, produced after the exec one-pager is approved and only when the user chose it (`outputs:` in `current-context.md`). It can also be built later: the user resumes the engagement and asks for it, and the agent builds it from the approved `action-plan.md` without redoing Phases 0 to 2. `action-plan.md` is the agent's working file; this page is the managed view of it.

**Audience:** primarily the Dynatrace resource, who uses it to track and manage what we are trying to accomplish: who owns each step, where it stands, and what is due next. It may also be shared with the customer, so it is always customer-safe (`skills/brand-humanizer/reference/customer-safe.md`). There is one version; internal context stays in the working files.
<!-- Previous audience line: "`action-plan.md` is the agent's working file; this page is the version a customer contact can read, forward, and act on." -->

Phase 3 outputs, in this order:

1. The executive summary (always): `skills/exec-onepager/SKILL.md`
2. This project plan (optional): `<deliverable-name>-project-plan.html`
3. The build plan (optional): `skills/build-guide/SKILL.md`. It has one section per step of this plan, with the same step numbers and titles

There is no other Phase 3 format. (The PowerPoint deck is parked pending team review, and the build guide replaces the parked execution guides. Do not offer either.)

## Inputs

**Resolve `ENGAGEMENT_PATH` first.** Use the path established at Phase 0. If no engagement is active, run the resume procedure in `skills/investigation-reset/SKILL.md`.

| File | What it supplies |
|---|---|
| `<ENGAGEMENT_PATH>/action-plan.md` | **Source of truth.** Step order, dependencies, gates, decision asks, risks and mitigations (its effort estimates stay internal) |
| `<ENGAGEMENT_PATH>/hypotheses.md` | Hypothesis wording, ICE rank, open / confirmed / ruled-out status, what each is gated on |
| `<ENGAGEMENT_PATH>/signals-map.md` | Instrumentation gaps (feeds the optional "starting point" callout) |
| `<ENGAGEMENT_PATH>/current-context.md` | Context strip: client, primary contact, phase, scope, existing tools, out-of-scope exclusions |
| `<ENGAGEMENT_PATH>/decisions-log.md` | Corrections made at gates since the last version (feeds "What changed") |
| `<ENGAGEMENT_PATH>/plan-status.md` | **Tracker state.** Owner and status for every step and decision. Created on the first run (see "Tracking") |
| `memory/long-term/brand/brand-spec.md` | **Mandatory.** Voice, product names, footer, classification |
| `skills/action-plan-page/reference/template.html` | **The layout.** Copy it; do not redesign it |

## Page structure

The template fixes the section order. Fill every required section; drop an optional one entirely (markup and comment) when it doesn't apply.

| # | Section | Required? | Filled from |
|---|---|---|---|
| — | Masthead: eyebrow "Project plan · <Client>", title, one-line promise, stakeholder and consultant names, "Status as of" date | Required | current-context.md, plan-status.md |
| — | Revision badge + **What changed** callout | Only on a revised version | decisions-log.md |
| — | Context strip (six cells) | Required | current-context.md |
| — | **Progress** panel: status as of date, next step, bar, and counts (done, in progress, blocked, not started) | Required | plan-status.md |
| — | **Important starting point** callout | Optional: use when an instrumentation gap gates the plan | signals-map.md, action-plan.md |
| — | **The core insight** | Required | action-plan.md framing: what existing tools can't see and Dynatrace can |
| 01 | **Recommended steps**: numbered cards (Step 1, Step 2, …) with a meta row (status, owner), optional gate or "Blocked on" line | Required | action-plan.md (same rank order), plan-status.md |
| 02 | **The hypotheses**, ranked | Required | hypotheses.md, ICE order |
| 03 | **What needs a decision now**: decision cards titled in plain words (no DA-n), with status, decided by, the step it is needed before, and consequence if deferred | Required | action-plan.md decision asks, plan-status.md |
| 04 | **Known risks** with mitigations | Required | action-plan.md |
| — | Closing note on sequencing | Required | action-plan.md |
| — | Footer: copyright, Confidential, prepared for client, sources | Required | brand-spec.md §8 |

### Color and class rules

Colors come from the template's `:root` block, which matches `skills/exec-onepager/reference/layout-system.md` and the build guide, so the outputs look like a set. No red or green (brand-spec §5).

- **Step node** class follows the kind of work, not a time window: `confirm` (check data and prerequisites, royal blue), `diagnose` (investigate, purple), `measure` (build and measure, teal).
- **Hypothesis card** class follows sequencing: `first`, `parallel`, `gated`, `residual`. Badge text names the gate in plain words ("Gated on the tagging decision", "Needs promo calendar"), never an internal ID.
- **Status pill** class: `done` (teal), `doing` (royal blue), `todo` (gray), `blocked` (purple). Decisions use the same pills: Decided = `done`, Open = `todo`, Blocking a step = `blocked`. A finished step also gets `is-done`; a blocked step gets `is-blocked` and a "Blocked on:" line.
- On a revised version, mark changed steps with class `updated` plus the `Updated` tag, and risks added in the revision with class `new`.

## Tracking

The page doubles as the engagement's tracker. Its state lives in `<ENGAGEMENT_PATH>/plan-status.md`, one row per step and per decision:

```markdown
# Plan status: <client> <engagement>
status-as-of: YYYY-MM-DD

| Item | Owner | Status | Note |
|---|---|---|---|
| Step 1: <title> | <role or name> | not started / in progress / done / blocked | <blocked on, neutrally worded> |
| DA-1: <title> | <role or name> | open / decided / blocking | |
```

- **First run:** create the file. Owners come from `action-plan.md`; where the plan names only a role, use the role. The tracker holds no dates: there is no start date when the plan is written, so there are no target or due dates (see "Timing and effort" in `customer-safe.md`). Every status starts as `not started` or `open`. The `DA-n` IDs in this file are internal; the page shows only the decision's title.
- **Status update** (the user says "update the plan", or reports progress): ask what moved, update `plan-status.md`, bump `status-as-of`, and regenerate the page in place with the same file name. A status update changes only owners, statuses, and notes; it is not a plan change.
- **Plan change** (steps, order, hypotheses, decisions, or risks change): that goes back through Phase 2. The regenerated page is a revision: `-v2`, `-v3`, with "What changed".
- Notes are customer-safe too: "Waiting on engineering time approval", never a comment on a person.

## Procedure

1. **Read the inputs** above. If `action-plan.md` and the exec one-pager are not both approved in `decisions-log.md`, stop. Create or update `plan-status.md` (see "Tracking").
2. **Draft the copy as structured text** (not HTML), section by section, in the table's order.
   - Keep the action plan's step order and the ICE order. Do not re-rank, merge, or add steps.
   - Open hypotheses read as open ("if confirmed", "gated on"). Never state an open hypothesis as a finding.
   - **No timing or effort.** Every step names what it depends on, and nothing about time: no day references ("Day 1", "by Day 10", "Day 4-5 touchpoint"), week numbers, day ranges, effort sizes ("2-4 hours", "1-3 days"), target dates, or urgency windows, even when `action-plan.md` or the **Timing** row of `current-context.md` has them. Reword them as sequence ("first", "before Step 4", "alongside Step 3", "at the Step 4 review"). This applies to every section, including decisions, risks, and mitigations. Technical data windows ("sessions in the last 30 days") and the "Status as of" date stay. Every decision names who decides, which step it is needed before, and what happens if it's deferred.
   - **No internal IDs.** Replace every `DA-n`, `IA-n`, `H-n`, `RA-n`, or similar code from the working files with its plain title, including in badges, gate lines, "Blocked on" notes, and risks. Step numbers stay: they are how the build plan points back to this page.
   - Honor out-of-scope exclusions: nothing on the page may depend on an excluded capability. If a risk is "someone will reach for the excluded tool", say so plainly and route to the in-scope alternative, as the action plan does.
   - **Customer-safe.** Follow `skills/brand-humanizer/reference/customer-safe.md`. Risks are stated as neutral dependencies ("engineering time is not yet approved"), not judgments of people ("X may not be able to authorize"). A risk that someone may adopt an out-of-scope tool is worded as "route requests for [capability] to [in-scope alternative]", without judging the tool.
   - Write for the named stakeholder's level (see `memory/long-term/stakeholder-profiles.md`): plain business language first, Dynatrace capability names second.
3. **Run the brand-humanizer pre-pass.** Read `skills/brand-humanizer/SKILL.md` and run it on all drafted copy before any HTML is built.
4. **Build the HTML.** Copy `reference/template.html`, replace every `[bracketed]` placeholder, and remove unused optional blocks and the template's instructional comments. Replace `[path]` with the relative path to the project root (project root: empty prefix, so `DTFlow/...` and `assets/...`). Repeat step, hypothesis, decision, and risk cards as needed.
5. **Run the gate** below.
6. **Write the outputs:**
   - `<deliverable-name>-project-plan.html` in the project root (kebab-case client and engagement, e.g. `acme-checkout-gap-project-plan.html`). Set `action-plan-page: drafted` under `outputs:`. Set `drafted` when the file is written, and `built` only after the user approves it at the gate; never set `built` before approval.
   - On a plan revision, keep the earlier file and write the new one with a `-v2`, `-v3` suffix, so the customer's copy can be compared. A status update overwrites the current version in place.

## Gate (all must pass)

- [ ] **Plan fidelity.** Steps, hypotheses, decisions, and risks match `action-plan.md` and `hypotheses.md` in content and order. Nothing new was introduced in Phase 3.
- [ ] **No placeholders left.** Search the file for `[` and `]`: none remain outside real content.
- [ ] **Tracker complete.** Every step and decision has a status and an owner (role or name) matching `plan-status.md`. Progress counts add up to the number of steps.
- [ ] **No timing or effort.** Search the page, ignoring case and including hyphenated forms ("same-day", "first-week", "Day-0"), for "day", "week", "hour", "target", "needed by", and "within": the only hits are the "Status as of" date and technical data windows.
- [ ] **No internal IDs.** Search the page for `DA-`, `IA-`, `RA-`, `BA-`, `NC-`, and `H` followed by a digit: none remain.
- [ ] **Customer-safe** (`skills/brand-humanizer/reference/customer-safe.md`): no commercial goals, candid notes on people, internal debate, criticism of the customer's other tools, or internal file names, anywhere on the page, including risks, notes, the footer, and sources.
- [ ] **Out-of-scope check.** Nothing recommends, depends on, or encourages an excluded capability.
- [ ] **Brand text rules** (brand-spec §6 and §7): sentence case headings, serial commas, `®` on first mention of Dynatrace, OneAgent, Smartscape, and Grail, no em or en dashes in copy, no disallowed phrasings.
- [ ] **Footer** carries `© 2026 Dynatrace, LLC.  ·  Confidential  ·  Prepared for <Client>` and a sources line that describes evidence in plain words. Any external fact carries source, domain, and retrieval date.
- [ ] **Renders.** Open the file in a browser: fonts load (DT Flow, not Arial), the wave and lockup show, and nothing overflows at desktop or phone width.

## After the gate passes

Present the project plan to the user at the Phase 3 gate: **"Is this project plan ready to use to run the work, and safe to share with the customer?"** Give the file path for the user to open; don't publish or upload the file (for example as a claude.ai artifact) unless the user asks. On approval, record the decision in `<ENGAGEMENT_PATH>/decisions-log.md`, set `action-plan-page: built` under `outputs:` and bump `last-touched:` in `current-context.md`. If the build plan (`build-guide`) is `chosen` and not built yet, move on to it (`skills/build-guide/SKILL.md`); otherwise Phase 3 is done.
<!-- Previous gate question: "Is this ready to send to the named stakeholder?" -->

## Common mistakes

- **Redesigning the page.** The template is the reviewed design. Change copy, not layout or colors.
- **Turning it into the executive summary.** This page carries every step, hypothesis, decision, and risk. The executive summary is the 2 to 3 minute read; don't compress this page to match it.
- **Upgrading confidence.** A provisional or unreconciled result stays labeled provisional, exactly as the action plan says.
- **Treating a status update as a plan change.** Moving a step to done doesn't need Phase 2; changing what the step is does.
- **Writing internal notes into the page.** Candid context belongs in the working files, not in a risk or a "Blocked on" line.
- **Dropping the residual.** If the action plan sequences a residual or "by elimination" hypothesis last, it appears last here too.
