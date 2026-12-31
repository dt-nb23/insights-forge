# Customer-safe check

Every Phase 3 output (the executive summary, and the project plan and build plan when chosen) can reach the customer. There is **one version of each, and it is always customer-safe.** Internal context stays in the engagement's working files (`current-context.md`, `action-plan.md`, `hypotheses.md`, `decisions-log.md`, stakeholder overlays), which are never shared.

The agent may *use* internal context to decide what matters and how to frame it. It never *writes* it into a Phase 3 output.

## Never in a Phase 3 output

| Category | Examples of what to keep out | What to do instead |
|---|---|---|
| **Dynatrace's commercial goals** | Renewal, expansion, upsell, "prove value", at-risk account, relationship health, deal timing, license or consumption targets (the agent no longer asks for these, but they can still come up in conversation) | Frame the value in the customer's terms: the business outcome they get |
| **Candid notes on people** | Stakeholder overlay notes, judgments about someone's authority, influence, skill, or politics ("may not be able to authorize", "politically sensitive", "skeptical of us") | State the fact neutrally as a dependency: "Needs engineering time approved by [role]" |
| **Internal debate** | Persona council "tensions resolved", critique lens names and verdicts, ICE score numbers and internals, "the skeptic argued" | Show the result: the ranked order and the reason in plain language |
| **Criticism of the customer's other tools** | "came up empty", "couldn't explain it", "what [tool] can't show you", "someone will reach for [tool]" | State the gap neutrally and factually: "Current reporting shows the drop but not where in the journey it happens". Naming a tool the customer uses is fine; judging it is not |
| **Internal file names and process** | `issue-tree.md`, `signals-map.md`, `decisions-log.md`, phase numbers, gate names, lens names | Describe the evidence in plain words: "Diagnostic summary, December 2026" |
| **Internal IDs** | Codes from the working files: `DA-1`/`DA-01` (decisions), `IA-n` (actions), `H1`/`H-01` (hypotheses), `RA-n` (risks), `BA-n`, `NC-n`, or any similar letter-number code. The customer has never seen these files and can't decode them | Use the plain title: "Gated on the tagging decision", "if the mobile-mix hypothesis is confirmed". Step numbers ("Step 3") are fine: they are printed on the project plan, and the build plan uses them to point back to it. "Priority #n" on hypotheses is fine too |
| **Timing and effort** | Day or week schedules ("Day 1", "Days 1-5", "by Day 5", "~2 weeks after Step 2", 30/60/90), effort sizes ("1-2 hours", "a 1-5 day engineering task", "a 4-8 week investment"), target or due dates ("Target: March 3", "Needed by"), and urgency windows ("respond within 48 hours", "authorize a same-day response", "treat it as a first-week item", "every week of delay adds…"). Watch for hyphenated forms ("same-day", "first-week", "Day-0"): they are timing too. When these documents are written there is no start date, and the work is still early | Show order and dependencies only: "first", "after Step 2", "can run alongside Step 3", "before the Step 4 review". Still allowed: the date the document was produced ("Prepared…", "Status as of…"), technical data windows needed to do the work correctly ("sessions in the last 30 days", "RUM retention is 35 days", "wait 24 hours, then re-check"), and business timing context without dates ("before peak season") when the customer said it. The Phase 0 **Timing** row is internal context only: it never becomes dates on a page |

## How to run it

1. After drafting and before building HTML, read the draft once for each category above.
2. Rewrite every hit using the "What to do instead" column. Keep the fact; drop the judgment or the internal framing.
3. If removing something changes the meaning of a step, risk, or decision, flag it to the user at the gate instead of silently softening it.
4. Re-run the same read on the finished HTML, including the footer and sources line.

## Gate line (copy into each output's gate)

- [ ] **Customer-safe** (`skills/brand-humanizer/reference/customer-safe.md`): no commercial goals, candid notes on people, internal debate, criticism of the customer's other tools, internal file names, internal IDs (DA-n, IA-n, H-n and similar), or timing and effort (day ranges, effort sizes, target dates, urgency windows), anywhere on the page, including the footer and sources.
