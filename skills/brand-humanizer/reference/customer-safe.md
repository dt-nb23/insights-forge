# Customer-safe check

Every Phase 3 output (the exec one-pager, and the action plan page and build guide when chosen) can reach the customer. There is **one version of each, and it is always customer-safe.** Internal context stays in the engagement's working files (`current-context.md`, `action-plan.md`, `hypotheses.md`, `decisions-log.md`, stakeholder overlays), which are never shared.

The agent may *use* internal context to decide what matters and how to frame it. It never *writes* it into a Phase 3 output.

## Never in a Phase 3 output

| Category | Examples of what to keep out | What to do instead |
|---|---|---|
| **Dynatrace's commercial goals** | Renewal, expansion, upsell, "prove value", at-risk account, relationship health, deal timing, license or consumption targets (the agent no longer asks for these, but they can still come up in conversation) | Frame the value in the customer's terms: the business outcome they get |
| **Candid notes on people** | Stakeholder overlay notes, judgments about someone's authority, influence, skill, or politics ("may not be able to authorize", "politically sensitive", "skeptical of us") | State the fact neutrally as a dependency: "Needs engineering time approved by [role]" |
| **Internal debate** | Persona council "tensions resolved", critique lens names and verdicts, ICE score numbers and internals, "the skeptic argued" | Show the result: the ranked order and the reason in plain language |
| **Criticism of the customer's other tools** | "came up empty", "couldn't explain it", "what [tool] can't show you", "someone will reach for [tool]" | State the gap neutrally and factually: "Current reporting shows the drop but not where in the journey it happens". Naming a tool the customer uses is fine; judging it is not |
| **Internal file names and process** | `issue-tree.md`, `signals-map.md`, `decisions-log.md`, phase numbers, gate names, lens names | Describe the evidence in plain words: "Diagnostic summary, December 2026" |

## How to run it

1. After drafting and before building HTML, read the draft once for each category above.
2. Rewrite every hit using the "What to do instead" column. Keep the fact; drop the judgment or the internal framing.
3. If removing something changes the meaning of a step, risk, or decision, flag it to the user at the gate instead of silently softening it.
4. Re-run the same read on the finished HTML, including the footer and sources line.

## Gate line (copy into each output's gate)

- [ ] **Customer-safe** (`skills/brand-humanizer/reference/customer-safe.md`): no commercial goals, candid notes on people, internal debate, criticism of the customer's other tools, or internal file names, anywhere on the page, including the footer and sources.
