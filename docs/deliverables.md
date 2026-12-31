# Phase 3 deliverables — brand, layout, voice

Phase 3 is where the workspace earns its keep. Every engagement produces an **executive one-pager**, the brief you use to get approval to move forward. Two more HTML outputs are optional: a **customer action plan page** and a **build guide**. You choose them at Phase 0 or at the one-pager gate, or add them later by resuming the engagement, so no tokens go into documents you don't need yet. All of them are brand-conformant and tuned to a *named* stakeholder. This page walks you through what the brand spec actually requires, how the outputs come together, and how to spot-check brand conformance before sending.

<!-- PARKED pending team review (PowerPoint deck / execution guides hidden, not deleted). Original text:
Phase 3 is where the workspace earns its keep — a one-page written summary and a PowerPoint deck, both brand-conformant and tuned to a *named* stakeholder. This page walks you through what the brand spec actually requires, how the one-pager and deck come together, and how to spot-check brand conformance before sending.
-->

If you remember one thing: the **brand spec is authoritative**. The agent will not improvise off-palette colors, off-brand fonts, or made-up layouts — and you shouldn't either. The spec lives at [`memory/long-term/brand/brand-spec.md`](../memory/long-term/brand/brand-spec.md) and is loaded before any Phase 3 artifact gets produced.

## What the brand spec covers

The spec is the single source of truth for these eight dimensions:

| Dimension | Where in the spec |
|---|---|
| Color palette (HEX values) | Color section |
| Typography (DT Flow Medium / DT Flow Light, Arial fallback) | Typography section |
| Slide format (16:9, 13.33" × 7.5") | Header |
| Layout templates (64 named slide layouts) | Layout patterns section |
| Logo lockups (horizontal preferred for headers) | Logo usage section |
| Voice and tone | Voice section, sourced from `styleguide.dynatrace.com` |
| Product-name capitalization (Dynatrace®, OneAgent®, Grail®, Smartscape®, AppEngine, ActiveGate, Davis AI) | Terminology section |
| Footer conventions | Footer section |

Each of these is sourced from one of three places — the spec's "Sources" table lists which source confirms which dimension. When the official PowerPoint template and the brand PDF disagree, the **PowerPoint wins** because it's what gets rendered.

**Source files in this repo.**

- [`Dynatrace_Brand_Insights-Forge.pptx`](../Dynatrace_Brand_Insights-Forge.pptx) — the rendered theme; source of truth.
- [`DTFlow/`](../DTFlow/) — the DT Flow typeface files.
- [`memory/long-term/brand/`](../memory/long-term/brand/) — the spec and supporting reference notes.

## What the action plan page looks like

Optional. Produced after the one-pager is approved, when you chose it, by [`skills/action-plan-page/SKILL.md`](../skills/action-plan-page/SKILL.md), from the approved `action-plan.md`. It's mainly the Dynatrace resource's tool for managing the work, and it may be shared with the customer: a scrolling HTML page, not a single sheet. The layout is fixed by [`reference/template.html`](../skills/action-plan-page/reference/template.html) and shares the one-pager's colors and fonts, so the two outputs read as a set.

Sections, in order: masthead, an optional **What changed** callout on revised versions, a six-cell context strip (client, contact, phase, scope, existing tools, out of scope), a **progress** panel, an optional **starting point** callout for an instrumentation gap, **the core insight**, then **recommended steps** (each with owner and status; no dates or effort), **ranked hypotheses**, **decisions needed now**, **known risks**, and a closing note on sequencing.

It carries the full plan: every step, hypothesis, decision, and risk, in the action plan's order. The one-pager is the 2 to 3 minute summary of it.

It doubles as the tracker. Owners, statuses, and dates live in the engagement's `plan-status.md`, and the agent regenerates the page in place when you tell it what moved. A change to the plan itself goes back through Phase 2 and produces a `-v2` page.

## What the one-pager looks like

Always produced, and produced first. It's the brief for getting approval to move forward. It's used internally and shared with the customer and the customer's leadership, so they understand what we're attempting to do.


Produced by [`skills/exec-onepager/SKILL.md`](../skills/exec-onepager/SKILL.md). One page, written for a *named* stakeholder pulled from [`memory/long-term/stakeholder-profiles.md`](../memory/long-term/stakeholder-profiles.md). This isn't decoration — the voice and emphasis genuinely change between stakeholders. A VP of Reliability and a VP of Product get different one-pagers from the same investigation:

- VP of Reliability — error-budget framing, SLO impact, on-call burden, post-incident learnings.
- VP of Product — feature impact, customer-experience surface, release velocity, competitive considerations.

Default structure: TL;DR → top hypothesis → recommended action → decision ask → risks. The skill defines the exact section order and word-budget guidance — open the `SKILL.md` if you want to see the template.

The exec-onepager skill runs in five steps: recipe selection, content draft, brand-humanizer pre-pass, HTML build, and brand gate. The brand-humanizer pre-pass (Step 3) runs on all drafted copy before any HTML is assembled, catching AI writing patterns and DT voice violations while the copy is still in plain text and easy to fix.

<!-- PARKED pending team review (PowerPoint deck / execution guides hidden, not deleted). Original text:
## What the deck looks like

Produced by [`skills/pptx-builder/SKILL.md`](../skills/pptx-builder/SKILL.md), **only after** the one-pager is approved. The order matters — it's much easier to expand a tight one-pager into a deck than to compress a sprawling deck into a one-pager.

The pptx skill is an adapter: it delegates to the standard pptx skill when available, applies the brand spec on top, and uses layouts from the official template. Practical implications you'll see in the output:

- **Slide format.** 16:9 widescreen, 13.33" × 7.5". No square slides, no 4:3.
- **Typography.** DT Flow Medium / DT Flow Light. Arial is the rendering-side fallback only — if a viewer doesn't have DT Flow installed, the slide falls back gracefully. The agent never substitutes a different font on its own.
- **Layouts.** 64 named layouts from the template — content card, chart, table, swimlane, gantt, timeline, funnel, hashtag-stat, and so on. The agent picks from this set, not freeform.
- **Logo lockup.** Horizontal lockup preferred for slide title bars and one-pager headers where horizontal space allows.
- **Product names.** Capitalized and trademarked as the spec requires. The agent never coins variants like "Dynatraces" or "the Dynatrace platform" when the spec says "Dynatrace®".
-->

## What the build guide looks like

Optional. Produced after the one-pager is approved, when you chose it, by [`skills/build-guide/SKILL.md`](../skills/build-guide/SKILL.md). It's the detailed, step-by-step instruction set we hand to the customer, whose team usually does the work in their own environment. It's written to them, in second person, with customer roles as owners. The layout is fixed by [`reference/template.html`](../skills/build-guide/reference/template.html) and shares the other two outputs' colors and fonts.

Sections, in order: **What you will do** (a table of every action-plan step, with the same numbers and titles as the action plan page), **Before you start**, one section **per step**, typed Build (menu path, numbered actions, settings tables, Dynatrace Assist prompts), Analysis (checks as Assist prompts and how to read the result), or Review (what to prepare, decide, and record), each ending with **Done when**, **Check that it works**, optional **Guardrails**, **Things to confirm**, **Sign-off** (a completion checklist the customer sends back), and **Sources**. Every build step has a **To undo** block. On the page the three outputs are titled **Executive summary**, **Project plan**, and **Build plan**, and none of them carries internal IDs (DA-n, H-n) or timing (day ranges, effort sizes, target dates).

Two rules make it different from the other outputs:

- **It hands query and config syntax to Dynatrace Assist.** The guide contains no DQL, matching conditions, processor definitions, or JSON config. Where a step needs one, it says in plain words what it must do, gives a ready-to-paste prompt for Dynatrace Assist (with `<PLACEHOLDERS>` for client values), and says how to check the answer. The customer's team runs Assist in their own environment, against their real data.
- **It's researched.** Menu paths and settings come from `docs.dynatrace.com` and `community.dynatrace.com` via the [external-research skill](../skills/external-research/SKILL.md), cited with dates. Anything the docs don't settle goes to "Things to confirm".

## Customer-safe by design

Every Phase 3 output can reach the customer, so each comes in one version that never contains Dynatrace's commercial goals, candid notes on people, internal debate, criticism of the customer's other tools, or internal file names. Internal context stays in the engagement's working files. Each footer reads `© 2026 Dynatrace, LLC. · Confidential · Prepared for <Client>`. The rule, with how to reword each kind of content, is in [`customer-safe.md`](../skills/brand-humanizer/reference/customer-safe.md), and every output's gate checks it.

## Voice and tone

Voice comes from `styleguide.dynatrace.com/docs/best-practices/top-10-tips` and from the matching stakeholder profile. **No critique lens runs in Phase 3** — the voice and framing were already enforced upstream, while the work could still change:

- The [Consultative lens](../.claude/agents/consultative-lens.md) ran a framing pass on the issue tree and hypotheses in Phase 1, and reviewed the action plan as a panel member in Phase 2, so the firm's voice is baked into the plan the one-pager summarizes.
- The [Customer lens](../.claude/agents/customer-lens.md) and [Skeptic lens](../.claude/agents/skeptic-lens.md) were both on the Phase 2 persona panel, so user-impact grounding and the hostile-leadership questions are already answered in the approved plan.

Phase 3 inherits that reviewed plan and packages it faithfully — it does not re-open the message. The deliverable stays in voice because the plan it summarizes was already in voice. You can still ask for any lens on demand at the Phase 3 gate, but none runs automatically. If you want to know exactly which lens catches what and when it runs, [lenses.md](lenses.md) has the full breakdown.

## Spot-checking before you send

Before you send any Phase 3 output, you can ask the agent for an explicit verification pass:

> *"Verify this one-pager against the brand spec — colors, typography, layout, terminology."*

The agent will load [`memory/long-term/brand/brand-spec.md`](../memory/long-term/brand/brand-spec.md), walk the artifact section by section, and flag anything off-spec. This catches the kinds of drift that are easy to miss: a trademarked product name without the ®, an Arial fallback that shouldn't be visible, a HEX value that's close to but not exactly the palette.

## Look inside

| What you'll find | Where to look |
|---|---|
| The authoritative brand spec | [`memory/long-term/brand/brand-spec.md`](../memory/long-term/brand/brand-spec.md) |
| Supporting reference notes (which page in the source PDF maps to which pattern) | [`memory/long-term/brand/reference/`](../memory/long-term/brand/reference/) |
| The rendered PowerPoint theme | [`Dynatrace_Brand_Insights-Forge.pptx`](../Dynatrace_Brand_Insights-Forge.pptx) |
| The DT Flow typeface files | [`DTFlow/`](../DTFlow/) |
| The action plan page skill and template | [`skills/action-plan-page/`](../skills/action-plan-page/SKILL.md) |
| The one-pager skill | [`skills/exec-onepager/SKILL.md`](../skills/exec-onepager/SKILL.md) |
| The build guide skill and template | [`skills/build-guide/`](../skills/build-guide/SKILL.md) |
<!-- PARKED: | The deck skill | [`skills/pptx-builder/SKILL.md`](../skills/pptx-builder/SKILL.md) | -->
