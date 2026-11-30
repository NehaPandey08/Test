# Brief: Define the Observability Feature from Existing Work, the Senior Principal Engineer's Guidance, and the Code

## Your role
You will produce a **feature definition** that an existing story-writing agent will use to create user stories. To do that you need to:
1. Understand exactly what observability work already exists in the code: what works, what's partial, what's broken.
2. Understand how our flows actually work, from the code.
3. Understand the senior principal engineer's guidance, including how it is structured (categories → items → metrics).
4. **Extend that guidance from the code:** find the categories, items, and metrics that are missing and would genuinely help us run these flows. Not everything possible, only what's useful.
5. Define concrete signals for the extended list, and a feature that closes the gap.

**The story agent will not read the code or the guidance document.** The feature must be self-contained: include every fact, reference, file path, and constraint the story agent needs.

**This is an analysis task. Do not change application code.** Write only under `docs/observability/feature/`.

## Before you start
Confirm that you can read the guidance document and access the repos and branches listed below. If anything under Inputs is missing, stop and ask.

## Inputs
- **Senior principal engineer's guidance:** this lives on Confluence. Unless this Claude Code instance has a Confluence connection, export the page(s) as PDF or Word, including any child pages the guidance relies on, into `docs/input/` (TODO: path). If it's a .docx, convert it to Markdown first (e.g. with `pandoc`) and check that tables and diagram text survived.
- **Repos/modules in scope:** TODO (NSVS and any others).
- **Branches:** main/default branch TODO; POC branch TODO. Work out what is merged and what exists only on the POC branch.
- **Earlier signal catalogue:** if `docs/observability/03-signal-catalogue.md` exists from the earlier analysis brief, use it as an input, but still run every phase. It does not look for missing categories or items.
- **Dynatrace dashboards/DQL:** these live outside the code. TODO: export them into `docs/input/dashboards/`, or list what exists.
- **Feature template:** TODO: if the team or the story agent uses a specific Feature template or format (e.g. a Jira/Rally Feature, SAFe fields, JSON), put it in `docs/input/` and follow it. Otherwise use the structure in this brief.

## Context

### Flows
Use full product names everywhere.

| Flow | Type | What we know |
|---|---|---|
| NSVS (TODO: full name) | File-based | NGFT file notifications; file types R111, TU4Q; chunked download with file processor and writer in parallel; records persisted per acquirer ICA; batch statuses; prod/SMB pairing; report publishing windows; idle unpaired pairs carried to the next window. BizOps checks notification counts, types, statuses, and pairing daily. |
| Clear Now (formerly CNFA) | Message-based, multi-leg | 1200 sent → AUTQ received (via Clear Now / RTC adapter) → AUTP published → FINAP → 1210 final response. Kafka. |
| Clear on Behalf (COB) | File-based | R111 / TU4Q files. |
| COD (TODO: full name) | TODO | Recent incident: a DDL step was missed during deployment, so ~4 lakh transactions were not processed and were found late. |

TODO: confirm which service/repo owns each flow.

### Why this feature exists
- Leadership wants to reduce reliance on Splunk.
- Teams need to see (a) the health of each flow and (b) one transaction's full journey: each stage, each DB call, and whether and why it was skipped.
- The COD incident showed that failures can go unnoticed for too long.
- Other teams should be able to adopt the same framework in the next PI.

### What we believe exists today (verify every item; don't assume)
- Micrometer with OTLP export to Dynatrace. Dependencies seen: `opentelemetry-api`, `micrometer-registry-otlp`, `micrometer-registry-prometheus`.
- Custom annotations backed by Spring AOP aspects (e.g. `@RecordEventConsume`) that record metrics without touching business logic.
- Custom NSVS metrics: NGFT notifications received, records persisted per acquirer ICA, file types, batch statuses, prod/SMB pairs, idle pairs.
- JVM metrics: heap/non-heap, old gen after GC, GC overhead, threads and thread states, connection pool.
- Dynatrace dashboards built with DQL.
- Tracing: a target was set to trace one Clear Now transaction end to end, using the OTel Java agent, `@WithSpan`, and the TLC ID as a span attribute. Status unknown.
- Planned, not done: Mastercard OTel Collector on PCF (forked from an internal repo); adoption of the Mastercard internal OTel library.

### Known or suspected issues (confirm or rule out each one, with evidence)
1. Re-releasing a file double-counts persisted records, because the counter increments on each method call rather than on committed rows.
2. The batch status metric stays at "new" after download. Likely an AOP blind spot (self-invocation, or a bulk/native query).
3. Product classification in the metric can disagree with the business logic (a Clear Now ICA receiving R111 was counted as Clear on Behalf).
4. Possible double counting of DB-query gauges (idle pairs) across pods.
5. The heap "after GC" chart may use the wrong metric (it should be `jvm.gc.live.data.size`).
6. The connection pool is averaged, which hides saturation.
7. The Dynatrace token is in `values.yaml` rather than Vault, and possibly a personal token. A wrong variable name for it was fixed recently.
8. Product names in tags and labels use abbreviations.
9. `opentelemetry-api` without the agent or SDK produces no traces.
10. No metric tests.

## Method

### Phase 1: Inventory existing work
Search the code and config for everything observability-related:
- **Dependencies:** Micrometer, OpenTelemetry, Dynatrace, Mastercard internal libraries.
- **Config:** `management.*`, `otel.*`, logging config, `values.yaml` / app config, PCF manifests, Dockerfile or start scripts (e.g. a `-javaagent` flag).
- **Code:** custom annotations and aspects; `MeterRegistry`, `Counter`, `Gauge`, `Timer` usage; `@Timed`, `@Observed`, `@WithSpan`; MDC or trace IDs in logs; registration of executors and Kafka clients with Micrometer; schema validation at startup.
- **Branch comparison:** `git log` and `git diff <main>...<poc-branch>` to see what the POC changed and what is merged.

For every item, record what it does, where it is (`file:line`), which flow it covers, and its **status**:
- **Working (evidence)**: tests or documentation show it works.
- **Implemented, not verified**: the code looks right, but there's no evidence that data reaches Dynatrace. Use this as the default when you can't prove more.
- **Partial**: covers some cases only (say which).
- **Broken / incorrect**: with the reason.
- **Dead config**: config with nothing using it.

Go through the known/suspected issues list and mark each **Confirmed**, **Ruled out**, or **Can't tell from code** (and say what would settle it).

Output: `docs/observability/feature/00-current-state-inventory.md`

### Phase 2: Map the flows from the code
For each flow, document:
- **Entry points:** Kafka listeners, file notification handlers, schedulers, REST endpoints.
- **Stages, in order:** the class/method for each, plus decision points (skip, reject, retry, route by product).
- **Every queue or buffer:** Kafka topics and consumer groups, thread pool queues, in-memory queues (e.g. between file processor and writer), DB tables acting as work queues (pending pairs, batches by status), retry queues, dead-letter topics.
- **DB operations per stage:** repositories, batch inserts, native/bulk queries, and transaction boundaries.
- **External calls:** Clear Now, RTC adapter, NGFT/file exchange, others.
- **Scheduled jobs and time-based rules:** report windows, carry-over of unpaired items, polling intervals.
- **Configuration and feature flags that change behaviour:** ICA/product lists, flags that cause skips.
- **Failure and recovery paths:** retries, re-releases, replays, manual reprocessing.
- **Identifiers at each stage:** TLC ID, file ID, batch ID, ICA, MTI, and the stage where the TLC ID first exists.

Output: `docs/observability/feature/01-flow-map-<flow>.md`, each with a Mermaid stage diagram and a stage table.

### Phase 3: Discover what's worth tracking, from the code
Do this phase **without using the guidance**, so you find what our code needs rather than only what the guidance lists. Go through each flow map with the lenses below. The hints in brackets are things we believe exist; confirm them in the code, and look for anything else.

1. **Stage health:** rate, errors, and duration for every stage (RED).
2. **Completeness and reconciliation:** does everything that comes in come out? Counts in vs out per stage, per product and file type, and where and why volume drops. [records in a file vs persisted; persisted vs paired vs reported]
3. **Decisions and outcomes:** every skip, reject, route, or retry branch, counted by reason. [product routing by ICA and file type; Clear Now skip flags]
4. **Timeliness and deadlines:** time between stages and against deadlines; age of the oldest waiting item; work carried over. [notification → persisted → paired → reported; report windows; idle pairs carried to the next window; Clear Now 1200 → 1210 time]
5. **Silence:** expected activity that didn't happen. [no files by the expected time; a scheduled job that didn't run; requests with no response; last-success timestamps]
6. **Data quality:** bad or unexpected input. [corrupt or malformed files; missing data elements; missing TLC ID; unexpected file type for an ICA; duplicates]
7. **Resources and saturation:** utilisation, saturation, and errors for each resource (USE). [thread pools; connection pool; in-memory buffers between processor and writer; Kafka consumer lag; JVM memory; disk used by downloaded files]
8. **Dependencies:** availability, latency, errors, timeouts, and retries for each external system. [NGFT/file exchange; Clear Now; RTC adapter; Kafka; database]
9. **Change and configuration:** what changes behaviour without a code change. [deployments; schema checks at startup (the COD incident); feature flags; ICA/product lists; certificate or token expiry]
10. **Recovery and reprocessing:** [file re-releases; replays; retry queues; dead-letter topics; manual reprocessing]
11. **Volume and trends:** [volume per ICA, product, and file type over time, for capacity planning and spotting anomalies]

For each candidate, record: what to track; why it's useful (the question it answers or the failure it detects); who would use it (BizOps, on-call engineer, support, product, developer); evidence in the code (`file:line`); likely signal type.

**Usefulness filter.** Keep a candidate only if both are true:
- It answers a question someone asks regularly, or detects a failure that can realistically happen in this code.
- Someone would act differently because of it.

Drop things the platform already provides automatically (unless we need a business view of them), things nobody would act on, and risks with no path in the code. Prefer a few high-value additions over a long list. Keep a short "considered, not recommended" list with one-line reasons, so reviewers can see what was ruled out.

Output: `docs/observability/feature/02-code-driven-candidates.md`

### Phase 4: Extract the guidance's structure
Keep the document's hierarchy and its own wording. Give each level an ID (reuse the document's own numbering if it has one):
- **Categories:** C1, C2, …
- **Items** within each category: C1.1, C1.2, …
- **Metrics** the guidance names for an item, if any: C1.1.a, C1.1.b, …

These IDs are reserved for what the senior principal engineer proposed. Don't add anything of ours to this file.

Also record explicit "don't capture" items and ambiguities, each with a section/page reference.

Output: `docs/observability/feature/03-guidance-structure.md`

### Phase 5: Compare and build the extended taxonomy
Merge the guidance structure (Phase 4) with the code-driven candidates (Phase 3), and check all three levels:
1. **Missing categories:** themes the code shows we need that the guidance doesn't cover at all. Give each a name, a reason, and its items.
2. **Missing items:** things that belong under an existing category but aren't listed.
3. **Missing metrics:** concrete measurements missing from an existing item, including items where the guidance names no metrics at all.

Also mark:
- **Guidance items that don't apply** to our flows, with the reason.
- **Guidance items already covered** by existing work (link to the Phase 1 inventory, with status).
- **Conflicts** between the guidance and the rules in this brief.

#### Keep his proposals and our additions clearly separate
Everything must show at a glance whether it came from the senior principal engineer or from us, and how our additions strengthen his proposal.

**Origin labels** (use exactly these):
- **Proposed**: in the senior principal engineer's guidance, unchanged.
- **Refined**: in his guidance, but we propose a change (e.g. a different tag because the original would be unbounded). Show his original wording next to ours, and why.
- **Added: metric**: a new metric under one of his items.
- **Added: item**: a new item under one of his categories.
- **Added: category**: a new category, with its own items and metrics.

**ID scheme:** his IDs stay as they are. Our additions use an `A`, so the origin is visible from the ID alone:
- Added metric under his item C1.1 → `C1.1.A1`, `C1.1.A2`, …
- Added item under his category C1 → `C1.A1`; its metrics → `C1.A1.a`, …
- Added category → `CA1`; its items → `CA1.1`; their metrics → `CA1.1.a`, …

Every addition or refinement carries: how it **strengthens** the guidance (the blind spot it closes, the failure it detects, or the question it answers), code evidence (`file:line`), who would use it, and a priority (P1/P2/P3, defined in Phase 6).

#### Outputs of this phase
1. **Extended taxonomy tree** in his structure, with additions inline. Illustrative format:

```
C1 Throughput [Proposed]
  C1.1 Messages processed per stage [Proposed] — existing work: Partial
    C1.1.a Count per stage and product [Proposed]
    C1.1.A1 Count per stage and outcome [Added: metric] — strengthens: skips and rejects are invisible today; <file:line>
  C1.2 Processing rate [Refined] — his wording: "<original>"; ours: "<refined>"; why: <reason>
  C1.A1 Files received per file type [Added: item] — strengthens: BizOps checks this manually every day; <file:line>
CA1 Timeliness and report windows [Added: category] — strengthens: work carried to the next report window is invisible; <file:line>
  CA1.1 Age of the oldest unpaired item [Added: item]
    CA1.1.a Oldest unpaired item age, per product [Added: metric]
```

2. **Side-by-side view per category:** for each of his categories, two columns: "Proposed by the senior principal engineer" and "Added or refined by the team". Then our added categories, with the left column empty.

3. **Bifurcation table**, one row per category, item, and metric: ID · Level (category / item / metric) · Name · Parent ID · Origin label · His original wording (for Proposed and Refined) · How it strengthens the guidance · Code evidence · Who uses it · Priority.

4. **Counts table:** per category, the number of items and metrics he proposed vs the number we refined or added, plus totals for our added categories.

5. **Summary for the senior principal engineer:** the 5–10 most valuable additions, each with a one-line reason; guidance items marked not applicable; and questions for him.

Output: `docs/observability/feature/04-extended-taxonomy.md` plus `04-extended-taxonomy.csv` (the bifurcation table)

**Checkpoint 1: stop here** and wait for review. The extended taxonomy may go to the senior principal engineer before you continue.

### Phase 6: Define the concrete signals
For every item in the reviewed extended taxonomy (Proposed, Refined, and Added), define the concrete signals:
- **Signal type:** metric for counts, rates, durations, and levels; trace span for one transaction's path and its DB/Kafka/HTTP calls; log for event detail (carrying trace ID, TLC ID, file ID); alert for conditions that need a human. Questions about a single transaction are never answered with metrics.
- **Automatic first:** prefer Micrometer binders and Spring Boot metrics (e.g. `spring.data.repository.invocations`, `hikaricp.*`, `executor.*`, Kafka consumer metrics), the OTel agent's automatic spans, and what Dynatrace OneAgent already provides. Write custom code only where business meaning is needed.
- **Naming:** propose a convention for custom metric names and tags, and apply it.
- **Exclusions:** list what you decided not to capture and why, including the guidance's "don't capture" items.
- **Incident test:** walk through the COD missed-DDL incident (deployment → DB errors on insert → transactions not persisted). Show which signals and alerts would detect it, and how quickly. If the catalogue wouldn't catch it, fix the catalogue. Repeat for 2–3 realistic failures found in the code (e.g. Kafka consumer stalls, a file stuck in one status, Clear Now sends no 1210).
- **Prioritise:** P1 = detects outages or data loss, or answers daily operational questions (BizOps checks); P2 = speeds up diagnosis; P3 = nice to have. Effort: S = config or automatic, M = custom code in one place, L = cross-cutting or needs other teams.

Catalogue columns: Signal ID · Taxonomy ID (e.g. C1.1.a, C1.1.A1) · Origin (the same label as its taxonomy entry) · Flow and stage · Signal type · Name · Instrument (counter / gauge / timer / histogram / span / span attribute / log field) · Unit · Tags (values; estimated series count) · Where measured (`file:line`) · Automatic or custom · Exists today (Working / Implemented-not-verified / Partial / Broken / No) · Question it answers · Alert (condition; threshold TODO) · Priority · Effort · Risks / notes

Output: `docs/observability/feature/05-signal-catalogue.md` plus `05-signal-catalogue.csv`, and `docs/observability/feature/06-exclusions-and-scenarios.md`

**Checkpoint 2: stop here.** Summarise the result (signals per priority and flow, the top 10 P1 signals, broken items to fix, open questions) and wait for review before writing the feature.

### Phase 7: Define the feature
Write the feature using the structure below. If the gap is too large for one feature in a PI (TODO: team capacity), propose a split: an MVP feature first, then follow-on features. State the reasoning.

Output: `docs/observability/feature/feature-<short-name>.md`

**Mark the feature "Draft, for review" at the top.** It will be reviewed before it goes to the story agent.

## Feature structure
1. **Title:** clear and specific, using full product names.
2. **Problem statement:** what hurts today, with evidence (Splunk reliance, the COD incident, no per-transaction view, manual BizOps checks).
3. **Benefit hypothesis:** "We believe <this capability> will result in <outcome>. We'll know when <measure>." Measures such as time to detect a failure, flows covered, or manual checks replaced. Targets are TODO, not invented.
4. **Current state:** a short summary of the Phase 1 inventory, including what is done and must **not** be rebuilt, and what is broken and must be fixed.
5. **What the senior principal engineer proposed vs how we strengthened it:** the counts table, the side-by-side view per category, and the Phase 5 summary. Put the full tree and the bifurcation table in an appendix.
6. **Scope: capabilities.** Group the work into capabilities (e.g. shared observability module and conventions; fixes to existing metrics; per-flow business funnel; timeliness and silence detection; data quality; per-transaction tracing and log correlation; database signals; dependency health; runtime signals; alerts; dashboards; Collector and secrets). For each capability give:
   - What it delivers and why.
   - Taxonomy IDs it covers, split into Proposed / Refined / Added.
   - Current state and gap, with `file:line` evidence.
   - Signals it delivers: catalogue IDs, with name, type, tags, and priority.
   - Flows affected.
   - Dependencies on other teams.
   - Suggested order.
7. **MVP:** the smallest slice that proves value (e.g. one flow with a stage funnel, one transaction traceable by TLC ID, and alerts that would have caught the COD incident).
8. **Out of scope**, with reasons.
9. **Feature acceptance criteria:** testable statements at feature level.
10. **Non-functional requirements:**
    - **Cardinality:** no unbounded metric tags (transaction/TLC IDs, file names, batch IDs, raw error messages).
    - **Correctness:** count committed outcomes after commit; record the business logic's decision; handle multi-pod gauges.
    - **Sensitive data:** no PAN, track data, CVV, PIN block, or cardholder name in tags, attributes, span names, or logs.
    - **Performance:** measured instrumentation overhead (budget TODO).
    - **Vendor neutrality:** export through the Collector; no vendor-specific code in the app.
    - **Secrets:** tokens in Vault, owned by a service account.
    - **Sampling** plan for traces at production volume.
11. **Dependencies:** platform/SRE (Collector on PCF), Dynatrace access and tokens, Security (Vault), the Clear Now team (cross-app tracing), BizOps (dashboard and alert needs). Add others you find.
12. **Risks and assumptions.**
13. **Open questions**, grouped by who answers (senior principal engineer, BizOps, platform/SRE, product).
14. **Definition of Done for every story under this feature:**
    - Tests assert metric values (new input, duplicate/re-released input, rollback, skipped) or span presence.
    - Tag cardinality is reviewed and documented.
    - Checked: no sensitive data.
    - Verified in ITF Dynatrace.
    - Documentation updated (signal catalogue, naming conventions, onboarding guide for other teams).
15. **Guidance for the story agent:**
    - Write vertical slices: one stage or concern including instrumentation, tests, dashboard tile, and alert where relevant. No "add all metrics" stories.
    - Don't create stories for items marked Working; do create stories for items marked Broken, Partial, or Implemented-not-verified.
    - Put fixes to existing metrics before new instrumentation.
    - Every story references capability IDs, taxonomy IDs, signal IDs, guidance sections, and `file:line` locations from this feature.
    - Every story states its origin label (Proposed, Refined, or Added) and gets a matching label in the tracker, so the team can report what came from the guidance and what we added. If a story combines signals of different origins, list each signal's origin in the story.
    - Each story implements specific signals from the catalogue. Don't invent new signals; raise them as open questions instead.
    - Use full product names and the naming convention defined here.
16. **Traceability matrix:** category → item → metric → origin label → signal IDs → capability → current state → gap.
17. **Signal catalogue:** include every P1 and P2 signal in full (as an appendix), so the story agent has exact names, tags, and code locations. P3 signals can be listed by name only.

## Rules
- **Evidence:** every claim about the code cites `file:line`; every guidance reference cites its section/page.
- **Don't invent:** no made-up thresholds, SLAs, volumes, targets, topic names, or field numbers. Write TODO and add an open question.
- **Keep proposals and additions separate:** every category, item, metric, signal, and story carries one origin label (Proposed / Refined / Added: metric / Added: item / Added: category) and follows the ID scheme in Phase 5. Never merge our additions into his entries, and never reword his entries without marking them Refined.
- **Useful, not exhaustive:** every addition must pass the usefulness filter in Phase 3.
- **Conflicts:** if the guidance conflicts with the NFRs above (e.g. a per-transaction ID as a metric tag), flag it in the open questions rather than silently choosing one.
- **Honest status:** never mark something Working without evidence.
- **Secrets:** never print tokens or secrets found in config.
- **Plain language:** readers include people who aren't observability specialists.
