# Engagements

Each engagement gets its own subfolder, created by `context-framing` at Phase 0 start.

## Naming convention

```
YYYY-MM-DD-<slug>/
```

- **Date**: today's date when the engagement was started
- **Slug**: 2-3 word lowercase hyphen-separated description of the problem (e.g., `api-latency`, `auth-timeout`, `checkout-conversion`)
- **Collision**: if the same client+date+slug already exists, append `-2`, `-3`, etc.

## What lives inside each engagement folder

```
YYYY-MM-DD-<slug>/
├── current-context.md     (Phase 0 — context-framing)
├── issue-tree.md          (Phase 1 — mece-decomposition)
├── hypotheses.md          (Phase 1 — hypothesis-generation + ice-scoring)
├── signals-map.md         (Phase 1 — signal-mapping)
├── action-plan.md         (Phase 2 — action-plan-builder)
├── decisions-log.md       (all phases — append-only gate record)
├── plan-status.md         (Phase 3 — action-plan-page tracker, only if that page was built: owner, status, target per step)
├── lessons-learned.md     (investigation-reset — written at archive)
└── one-pager-YYYY-MM-DD.md (Phase 3 — exec-onepager, if produced)
```

## Status

Each engagement is **self-describing**. `current-context.md` opens with a YAML status front-matter block:

```yaml
---
client: <client-short-name>
slug: <slug>
state: active        # active | paused | complete
phase: 0             # current phase, 0–3
opened: YYYY-MM-DD
last-touched: YYYY-MM-DD
outputs:             # Phase 3: exec-onepager pending | drafted | built; the optional two not chosen | chosen | drafted | built (built = approved at the gate)
  exec-onepager: pending
  action-plan-page: not chosen
  build-guide: not chosen
---
```

`state` and `phase` are how the agent finds and resumes this engagement — a resuming session scans `current-context.md` front-matter across all engagement folders for `state: active | paused | complete` — and how `investigation-reset` pauses or completes it. `outputs:` records which Phase 3 documents exist: the exec one-pager is always built; the action plan page and build guide only when chosen, and either can be added later by resuming the engagement, even a complete one. There is **no global pointer file**; the engagement history table in this client's `README.md` carries the human-readable summary. The folder itself is never deleted or moved — it remains here whether the engagement is active, paused, or complete.
