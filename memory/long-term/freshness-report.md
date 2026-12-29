# Dynatrace Doc Citation Freshness Report

Written by the `doc-freshness-checker` sub-agent (defined in `.claude/agents/doc-freshness-checker.md`).
The main agent dispatches it as a Haiku background task at the start of every Phase 0 (context-framing) and reads this report at the Phase 0 gate. The user can also trigger a manual refresh at any time.

The sub-agent **never edits `domain-knowledge.md` or `dynatrace-playbooks.md` directly**. It only writes here. Updates to long-term memory require explicit user approval at a phase gate.

---

## Last refresh

- **Run date:** 2026-12-29
- **Source:** `doc-freshness-checker` sub-agent run (found 22 drifted, 3 unreachable), then every citation re-verified by hand against the live docs and updated in long-term memory with user approval.
- **Cadence:** per engagement (every Phase 0) + on-demand
- **URLs in scope:** 35 unique Dynatrace doc URLs across `domain-knowledge.md` (11), `dynatrace-playbooks.md` (24) and `terminology.md` (11, all shared with `domain-knowledge.md`).

## Drifted (page rewritten since our citation, or baseline missing)

_None. All drift found on 2026-12-29 was resolved: wording was updated to match the current pages and page-last-updated values were refreshed. Most old `/docs/...` URLs now redirect to `/latest/...` or `/classic/...`; where the current address was confirmed, the citation uses it._

## Unreachable (404, redirect, or timeout)

_None. Three 404s in `dynatrace-playbooks.md` were replaced on 2026-12-29:_

- `.../distributed-traces/analysis/get-started` → `https://docs.dynatrace.com/latest/observe/distributed-tracing/distributed-tracing-app`
- `.../distributed-traces/use-cases/error-analysis` → `https://docs.dynatrace.com/latest/observe/distributed-tracing/use-cases/detect-performance-issues`
- `.../service-detection-v1/monitor-3rd-party-services` → `https://docs.dynatrace.com/latest/best-practices/preserve-metrics-and-service-visibility/upgrade-external-provider-monitoring`

## Notes for the next run

- Some pages show no visible date; they are stored as `unknown` per the citation rule.
- Playbook dates were read from each page's changelog (newest entry), the same method used for the 2026-05-20 baseline.
- Claims the docs do not state are marked "practitioner guidance" in the playbooks rather than cited.

## Unchanged (verified current)

Verified 2026-12-29.

### domain-knowledge.md

| URL | Stored page-last-updated | Last checked |
|---|---|---|
| https://docs.dynatrace.com/latest/administer/license/concepts | 2026-12-14 | 2026-12-29 |
| https://docs.dynatrace.com/latest/operate/dynatrace-grail | 2026-01-28 | 2026-12-29 |
| https://docs.dynatrace.com/latest/reference/dynatrace-query-language | 2026-01-28 | 2026-12-29 |
| https://docs.dynatrace.com/classic/observe/smartscape-classic | unknown | 2026-12-29 |
| https://docs.dynatrace.com/latest/operate/smartscape-on-grail | 2026-12-11 | 2026-12-29 |
| https://docs.dynatrace.com/latest/intelligence/root-cause-analysis-overview | unknown | 2026-12-29 |
| https://docs.dynatrace.com/classic/administer/management-zones | 2026-11-16 | 2026-12-29 |
| https://docs.dynatrace.com/latest/ingest/oneagent | 2026-10-14 | 2026-12-29 |
| https://docs.dynatrace.com/latest/ingest/oneagent/monitoring-modes/oneagent-monitoring-modes | 2026-11-09 | 2026-12-29 |
| https://docs.dynatrace.com/classic/observe/rum/rum-concepts/rum-overview | 2023-10-20 | 2026-12-29 |
| https://docs.dynatrace.com/classic/observe/rum/rum-concepts/user-actions | 2026-04-10 | 2026-12-29 |

### dynatrace-playbooks.md

| URL | Stored page-last-updated | Last checked |
|---|---|---|
| https://docs.dynatrace.com/latest/observe/distributed-tracing/distributed-tracing-app | 2026-12-18 | 2026-12-29 |
| https://docs.dynatrace.com/latest/observe/distributed-tracing/use-cases/use-traces-and-dql-to-spot-patterns | 2026-11-16 | 2026-12-29 |
| https://docs.dynatrace.com/docs/observe/application-observability/services/services-app | 2026-12-22 | 2026-12-29 |
| https://docs.dynatrace.com/docs/observe/application-observability/services/failure-analysis | 2026-11-19 | 2026-12-29 |
| https://docs.dynatrace.com/latest/observe/distributed-tracing/distributed-tracing-app/exception-analysis | 2026-11-16 | 2026-12-29 |
| https://docs.dynatrace.com/latest/observe/distributed-tracing/use-cases/detect-performance-issues | 2026-11-16 | 2026-12-29 |
| https://docs.dynatrace.com/docs/observe/digital-experience/new-rum-experience/users-and-sessions | 2026-11-17 | 2026-12-29 |
| https://docs.dynatrace.com/docs/observe/digital-experience/new-rum-experience/error-inspector | 2026-01-08 | 2026-12-29 |
| https://docs.dynatrace.com/latest/observe/digital-experience | 2026-12-21 | 2026-12-29 |
| https://docs.dynatrace.com/docs/platform/grail/dynatrace-query-language/dql-guide | 2026-05-04 | 2026-12-29 |
| https://docs.dynatrace.com/docs/platform/grail/dynatrace-query-language/commands/filtering-commands | 2026-08-27 | 2026-12-29 |
| https://docs.dynatrace.com/docs/platform/grail/dynatrace-query-language/commands/aggregation-commands | 2026-08-27 | 2026-12-29 |
| https://docs.dynatrace.com/docs/platform/grail/dynatrace-query-language/commands/extraction-and-parsing-commands | 2026-09-07 | 2026-12-29 |
| https://docs.dynatrace.com/docs/deliver/service-level-objectives | 2026-11-18 | 2026-12-29 |
| https://docs.dynatrace.com/docs/deliver/release-monitoring/monitor-releases-with-dynatrace | 2025-08-11 | 2026-12-29 |
| https://docs.dynatrace.com/docs/deliver/release-monitoring/version-detection-strategies | 2026-11-16 | 2026-12-29 |
| https://docs.dynatrace.com/docs/deliver/pipeline-observability-sdlc-events | 2026-10-14 | 2026-12-29 |
| https://docs.dynatrace.com/latest/observe/synthetic/synthetic-app | 2026-12-21 | 2026-12-29 |
| https://docs.dynatrace.com/latest/observe/synthetic/synthetic-app/create-a-nam-monitor-synthetic-app | 2025-12-05 | 2026-12-29 |
| https://docs.dynatrace.com/latest/best-practices/preserve-metrics-and-service-visibility/upgrade-external-provider-monitoring | 2026-12-22 | 2026-12-29 |
| https://docs.dynatrace.com/latest/best-practices/upgrade-digital-experience-monitoring/upgrade-synthetic-monitoring/upgrade-third-party-integrations | 2026-11-24 | 2026-12-29 |
| https://docs.dynatrace.com/docs/discover-dynatrace/platform/davis-ai/root-cause-analysis/davis-problems-app | 2026-12-17 | 2026-12-29 |
| https://docs.dynatrace.com/docs/platform/davis-ai/problem-and-root-cause | 2026-12-10 | 2026-12-29 |
| https://docs.dynatrace.com/docs/discover-dynatrace/platform/davis-ai/root-cause-analysis/concepts/events | 2026-11-24 | 2026-12-29 |

### terminology.md

| URL | Stored page-last-updated | Last checked |
|---|---|---|
| https://docs.dynatrace.com/latest/operate/dynatrace-grail | 2026-01-28 | 2026-12-29 |
| https://docs.dynatrace.com/latest/reference/dynatrace-query-language | 2026-01-28 | 2026-12-29 |
| https://docs.dynatrace.com/classic/observe/smartscape-classic | unknown | 2026-12-29 |
| https://docs.dynatrace.com/latest/operate/smartscape-on-grail | 2026-12-11 | 2026-12-29 |
| https://docs.dynatrace.com/latest/intelligence/root-cause-analysis-overview | unknown | 2026-12-29 |
| https://docs.dynatrace.com/latest/ingest/oneagent | 2026-10-14 | 2026-12-29 |
| https://docs.dynatrace.com/latest/ingest/oneagent/monitoring-modes/oneagent-monitoring-modes | 2026-11-09 | 2026-12-29 |
| https://docs.dynatrace.com/classic/administer/management-zones | 2026-11-16 | 2026-12-29 |
| https://docs.dynatrace.com/latest/administer/license/concepts | 2026-12-14 | 2026-12-29 |
| https://docs.dynatrace.com/classic/observe/rum/rum-concepts/rum-overview | 2023-10-20 | 2026-12-29 |
| https://docs.dynatrace.com/classic/observe/rum/rum-concepts/user-actions | 2026-04-10 | 2026-12-29 |
