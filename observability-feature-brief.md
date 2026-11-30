# Brief: Define the Observability Feature from Existing Work and the Senior Principal Engineer's Guidance

## Your role
You will produce a **feature definition** that an existing story-writing agent will use to create user stories. To do that you need to:
1. Understand exactly what observability work already exists in the code: what works, what's partial, what's broken.
2. Understand the senior principal engineer's guidance.
3. Work out which concrete metrics, traces, logs, and alerts the guidance calls for in our code, and which of them already exist.
4. Define a feature that closes the gap.

**The story agent will not read the code or the guidance document.** The feature must be self-contained: include every fact, reference, file path, and constraint the story agent needs.

**This is an analysis task. Do not change application code.** Write only under `docs/observability/feature/`.

## Before you start
Confirm that you can read the guidance document and access the repos and branches listed below. If anything under Inputs is missing, stop and ask.

## Inputs
- **Senior principal engineer's guidance:** `docs/input/<file>` (TODO: path). If it's a .docx, convert it to Markdown first (e.g. with `pandoc`) and check that tables and diagram text survived.
- **Repos/modules in scope:** TODO.
- **Branches:** main/default branch TODO; POC branch TODO. Work out what is merged and what exists only on the POC branch.
- **Signal catalogue:** if `docs/observability/03-signal-catalogue.md` exists (from the separate analysis brief) and has been reviewed, use it and skip Phase 4. Otherwise build it in Phase 4.
- **Dynatrace dashboards/DQL:** these live outside the code. TODO: export them into `docs/input/dashboards/`, or list what exists.
- **Feature template:** TODO: if the team or the story agent uses a specific Feature template or format (e.g. a Jira/Rally Feature, SAFe fields, JSON), put it in `docs/input/` and follow it. Otherwise use the structure in this brief.

## Context

### Flows
Use full product names everywhere.

| Flow | Type | What we know |
|---|---|---|
| NSVS (TODO: full name) | File-based | NGFT file notifications; file types R111, TU4Q; chunked download with file processor and writer in parallel; records persisted per acquirer ICA; batch statuses; prod/SMB pairing; report publishing windows; idle unpaired pairs carried to the next window. |
| Clear Now (formerly CNFA) | Message-based, multi-leg | 1200 sent → AUTQ received (via Clear Now / RTC adapter) → AUTP published → FINAP → 1210 final response. Kafka. |
| Clear on Behalf (COB) | File-based | R111 / TU4Q files. |
| COD (TODO: full name) | TODO | Recent incident: a DDL step was missed during deployment, so ~4 lakh transactions were not processed and were found late. |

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

### Phase 2: Extract the guidance
List every concept, recommendation, and explicit "don't capture" item, each with a section/page reference and a short paraphrase. Group them into themes. Record ambiguities as questions for the senior principal engineer.

Output: `docs/observability/feature/01-guidance-concepts.md`

### Phase 3: Gap analysis
Build a matrix of **concept × flow**. Each cell gets one of: Done / Partial / Not started / Not applicable, with evidence and a short description of the gap. Where a concept is abstract (e.g. "queue depth"), name the concrete places in the code where it applies (Kafka consumer lag, thread pool queues, the processor→writer handoff, DB tables used as work queues, connection pool pending threads), so the story agent has specifics.

Output: `docs/observability/feature/02-gap-analysis.md`

### Phase 4: Define the concrete signals
The guidance names concepts; the story agent needs exact signals. For every concept, and every place in the code where it applies (from Phase 3), define the signal.

- **Gap check:** apply RED (rate, errors, duration) to every stage, USE (utilisation, saturation, errors) to every resource (thread pools, connection pools, queues, JVM memory, disk), and a business funnel (count per stage, per product and outcome). Add anything missing, marked **Added** with a reason.
- **Signal type:** metric for counts, rates, durations, and levels; trace span for one transaction's path and its DB/Kafka/HTTP calls; log for event detail (carrying trace ID, TLC ID, file ID); alert for conditions that need a human. Questions about a single transaction are never answered with metrics.
- **Automatic first:** prefer Micrometer binders and Spring Boot metrics (e.g. `spring.data.repository.invocations`, `hikaricp.*`, `executor.*`, Kafka consumer metrics), the OTel agent's automatic spans, and what Dynatrace OneAgent already provides. Write custom code only where business meaning is needed.
- **Naming:** propose a convention for custom metric names and tags, and apply it.
- **Exclusions:** list what you decided not to capture and why, including the guidance's "don't capture" items.
- **Incident test:** walk through the COD missed-DDL incident (deployment → DB errors on insert → transactions not persisted). Show which signals and alerts would detect it, and how quickly. If the catalogue wouldn't catch it, fix the catalogue. Repeat for 2–3 realistic failures found in the code (e.g. Kafka consumer stalls, a file stuck in one status, Clear Now sends no 1210).
- **Prioritise:** P1 = detects outages or data loss, or answers daily operational questions (BizOps checks); P2 = speeds up diagnosis; P3 = nice to have. Effort: S = config or automatic, M = custom code in one place, L = cross-cutting or needs other teams.

Catalogue columns: ID · Concept (guidance ref) · Origin (From guidance / Added + reason) · Flow and stage · Signal type · Name · Instrument (counter / gauge / timer / histogram / span / span attribute / log field) · Unit · Tags (values; estimated series count) · Where measured (`file:line`) · Automatic or custom · Exists today (Working / Implemented-not-verified / Partial / Broken / No) · Question it answers · Alert (condition; threshold TODO) · Priority · Effort · Risks / notes

Output: `docs/observability/feature/03-signal-catalogue.md` plus `03-signal-catalogue.csv`, and `docs/observability/feature/04-exclusions-and-scenarios.md`

**Checkpoint: stop here.** Summarise the result (signals per priority and flow, the top 10 P1 signals, broken items to fix, open questions) and wait for review before writing the feature.

### Phase 5: Define the feature
Write the feature using the structure below. If the gap is too large for one feature in a PI (TODO: team capacity), propose a split: an MVP feature first, then follow-on features. State the reasoning.

Output: `docs/observability/feature/feature-<short-name>.md`

**Mark the feature "Draft, for review" at the top.** It will be reviewed before it goes to the story agent.

## Feature structure
1. **Title:** clear and specific, using full product names.
2. **Problem statement:** what hurts today, with evidence (Splunk reliance, the COD incident, no per-transaction view, manual BizOps checks).
3. **Benefit hypothesis:** "We believe <this capability> will result in <outcome>. We'll know when <measure>." Measures such as time to detect a failure, flows covered, or manual checks replaced. Targets are TODO, not invented.
4. **Current state:** a short summary of the Phase 1 inventory, including what is done and must **not** be rebuilt, and what is broken and must be fixed.
5. **Scope: capabilities.** Group the work into capabilities (e.g. shared observability module and conventions; fixes to existing metrics; per-flow business funnel; per-transaction tracing and log correlation; database signals; runtime signals; alerts; dashboards; Collector and secrets). For each capability give:
   - What it delivers and why.
   - Guidance reference (section/page).
   - Current state and gap, with `file:line` evidence.
   - Signals it delivers: catalogue IDs, with name, type, tags, and priority.
   - Flows affected.
   - Dependencies on other teams.
   - Suggested order.
6. **MVP:** the smallest slice that proves value (e.g. one flow with a stage funnel, one transaction traceable by TLC ID, and alerts that would have caught the COD incident).
7. **Out of scope**, with reasons.
8. **Feature acceptance criteria:** testable statements at feature level.
9. **Non-functional requirements:**
   - **Cardinality:** no unbounded metric tags (transaction/TLC IDs, file names, batch IDs, raw error messages).
   - **Correctness:** count committed outcomes after commit; record the business logic's decision; handle multi-pod gauges.
   - **Sensitive data:** no PAN, track data, CVV, PIN block, or cardholder name in tags, attributes, span names, or logs.
   - **Performance:** measured instrumentation overhead (budget TODO).
   - **Vendor neutrality:** export through the Collector; no vendor-specific code in the app.
   - **Secrets:** tokens in Vault, owned by a service account.
   - **Sampling** plan for traces at production volume.
10. **Dependencies:** platform/SRE (Collector on PCF), Dynatrace access and tokens, Security (Vault), the Clear Now team (cross-app tracing), BizOps (dashboard and alert needs). Add others you find.
11. **Risks and assumptions.**
12. **Open questions**, grouped by who answers (senior principal engineer, BizOps, platform/SRE, product).
13. **Definition of Done for every story under this feature:**
   - Tests assert metric values (new input, duplicate/re-released input, rollback, skipped) or span presence.
   - Tag cardinality is reviewed and documented.
   - Checked: no sensitive data.
   - Verified in ITF Dynatrace.
   - Documentation updated (signal catalogue, naming conventions, onboarding guide for other teams).
14. **Guidance for the story agent:**
   - Write vertical slices: one stage or concern including instrumentation, tests, dashboard tile, and alert where relevant. No "add all metrics" stories.
   - Don't create stories for items marked Working; do create stories for items marked Broken, Partial, or Implemented-not-verified.
   - Put fixes to existing metrics before new instrumentation.
   - Every story references capability IDs, signal IDs, guidance sections, and `file:line` locations from this feature.
   - Each story implements specific signals from the catalogue. Don't invent new signals; raise them as open questions instead.
   - Use full product names and the naming convention defined here.
15. **Traceability matrix:** guidance concept → signal IDs → capability → current state → gap.
16. **Signal catalogue:** include every P1 and P2 signal in full (as an appendix), so the story agent has exact names, tags, and code locations. P3 signals can be listed by name only.

## Rules
- **Evidence:** every claim about the code cites `file:line`; every concept cites the guidance section/page.
- **Don't invent:** no made-up thresholds, SLAs, volumes, targets, topic names, or field numbers. Write TODO and add an open question.
- **Show where each idea came from:** mark content **From guidance** or **Added** (with a reason, e.g. "POC issue" or "gap check").
- **Conflicts:** if the guidance conflicts with the NFRs above (e.g. a per-transaction ID as a metric tag), flag it in the open questions rather than silently choosing one.
- **Honest status:** never mark something Working without evidence.
- **Secrets:** never print tokens or secrets found in config.
- **Plain language:** readers include people who aren't observability specialists.
