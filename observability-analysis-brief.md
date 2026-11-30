# Brief: Turn the Architect's Observability Guidance into Signals and User Stories

## Your role
You are helping the team turn a principal architect's observability guidance into (1) a concrete, prioritised catalogue of signals (metrics, traces, logs, alerts), based on our actual code, and (2) user stories the team can plan.

The architect's document describes **concepts** (for example, "queue depth") rather than specific metrics. Your job is to close that gap: for each concept, find every place it applies in our code and define exactly what to measure, how, and what question it answers.

**This is an analysis task. Do not change application code.** Write only under `docs/observability/`.

## Before you start
Confirm that you can read the architect's document, and list the repos/modules and flows you found. If anything under Inputs is missing or unclear, stop and ask.

## Inputs
- **Architect's guidance:** `docs/input/architect-observability-guidance.<pdf|md>` (TODO: actual path). If it's a .docx, convert it to Markdown first (e.g. with `pandoc`) and check that tables and diagram text survived the conversion.
- **Code in scope:** TODO: list repos/modules. If flows live in separate repos, run this per repo or in a workspace that contains all of them.
- **Existing POC branch:** TODO: branch name. Shows what is already instrumented.
- **Existing dashboards / DQL queries,** if exported: TODO.

## Context

### Flows in scope
Always use full product names in signals, tags, dashboards, and documents.

| Flow | Type | What we know |
|---|---|---|
| NSVS (TODO: full name) | File-based | NGFT file notifications; file types R111, TU4Q; chunked download, with file processor and file writer running in parallel; records persisted per acquirer ICA; batch statuses; prod/SMB pairing; report publishing windows; idle unpaired pairs carried to the next window. BizOps checks notification counts, types, statuses, and pairing daily. |
| Clear Now (formerly CNFA) | Message-based, multi-leg | 1200 sent → AUTQ received (via Clear Now / RTC adapter) → AUTP published → FINAP → 1210 final response. Kafka. |
| Clear on Behalf (COB) | File-based | R111 / TU4Q files. |
| COD (TODO: full name) | TODO | Recent incident: a DDL step was missed during deployment, so ~4 lakh transactions were not processed and were found late. |

TODO: confirm which service/repo owns each flow.

### Stack and decisions so far
- Spring Boot. Metrics through Micrometer, exported over OTLP. **Dynatrace** is the backend (it requires delta temporality).
- Traces: OTel Java agent plus `@WithSpan` on key methods, with the TLC ID as a span attribute.
- Target architecture: app → Mastercard OTel Collector (on PCF, forked from the internal repo) → Dynatrace or Grafana. The team is adopting the Mastercard internal OTel library.
- Leadership goal: reduce reliance on Splunk, and be able to see (a) the overall health of each flow and (b) a single transaction's journey: each stage, each DB call, and whether and why it was skipped.

### Lessons from the first POC (apply all of them)
- Metrics are aggregates. Questions about a single transaction are answered by traces and logs, not metrics.
- Counting every method call double-counted re-released files. Count **committed outcomes** (rows actually inserted), and use separate counters for skipped/duplicate items with a reason.
- Spring AOP aspects miss self-invoked and private methods and bulk/native queries. A status metric stuck at "new" was likely caused by this.
- A metric's product classification disagreed with the business logic. Metrics must record the **decision the business code made**, never work it out again.
- Gauges built from DB queries run on every pod, so summing them multiplies the value.
- Raw heap readings spike constantly and are noise. Use after-GC live data (`jvm.gc.live.data.size`).
- Averaging the connection pool hides saturation. Use pending threads and acquire time.
- The COD incident would have been caught within minutes by a DB error-type counter, a drop in the stage funnel, and an alert. A schema check at startup would have prevented it.

## Ground rules
1. **Pick the right signal type:**
   - **Metric:** counts, rates, durations, levels. Aggregated, with tags drawn only from fixed, bounded sets.
   - **Trace/span:** one transaction's path, time per stage, and its DB/Kafka/HTTP calls. IDs go in as span attributes.
   - **Log:** the details of a specific event (e.g. error context), carrying the trace ID, TLC ID, and file ID.
   - **Alert:** a condition on a metric that needs a human to act.
2. **Cardinality:** never use transaction IDs, TLC IDs, file names, batch IDs, raw error messages, or other unbounded values as metric tags. For every tag, list its expected values and estimate the number of series. Dynatrace limits and bills on unique tag combinations.
3. **Correctness:** count committed outcomes, recorded after commit; record what the business logic decided; for gauges that would run on several pods, say whether they run on one instance or are aggregated with max. Every custom metric needs tests asserting its value for: new input, duplicate/re-released input, rollback, and skipped item.
4. **Automatic first:** prefer what already exists: Micrometer binders, Spring Boot metrics (e.g. `spring.data.repository.invocations`, `hikaricp.*`, `executor.*`, Kafka consumer metrics), the OTel agent's automatic spans, and anything Dynatrace OneAgent already provides. Write custom code only where business meaning is needed.
5. **Sensitive data:** no PAN, track data, CVV, PIN block, or cardholder name in any tag, attribute, span name, or log field. Flag any signal that would need such data and propose a safe alternative.
6. **Evidence:** every claim about the code cites `file:line`. Every concept cites the section/page of the architect's document.
7. **Don't invent:** no made-up thresholds, SLAs, volumes, topic names, or field numbers. Write TODO and add the item to the open questions.
8. **Show where each idea came from:** mark every signal **From architect** or **Added** (with a reason, e.g. "RED gap check" or "POC lesson"), so the architect can review the additions.
9. **Prioritise what happens daily** over rare edge cases.
10. **Conflicts:** if the architect's guidance conflicts with these rules (e.g. a per-transaction ID as a metric tag), flag it in the open questions. Don't silently override it.

## Method

### Phase 1: Extract the architect's concepts
- Read the whole document. List every concept, recommendation, and explicit "don't capture" item, each with a section reference and a short paraphrase.
- Group them into themes (e.g. throughput, latency, errors, saturation/queue depth, business flow, dependencies, infrastructure, data quality).
- Record ambiguities as questions for the architect.

Output: `docs/observability/01-architect-concepts.md`

### Phase 2: Map the flows in the code
For each flow in scope, document:
- **Entry points:** Kafka listeners, file notification handlers, schedulers, REST endpoints.
- **Stages, in order:** the class/method for each, plus decision points (skip, reject, retry, route by product).
- **Every queue or buffer:** Kafka topics and consumer groups, thread pool queues, in-memory queues (e.g. between file processor and writer), DB tables acting as work queues (pending pairs, batches by status), retry queues.
- **DB operations per stage:** repositories, batch inserts, native/bulk queries, and transaction boundaries.
- **External calls:** Clear Now, RTC adapter, NGFT/file exchange, others.
- **Identifiers at each stage:** TLC ID, file ID, batch ID, ICA, MTI, and the stage where the TLC ID first exists.
- **Existing instrumentation** on the POC branch, and AOP blind spots (self-invocation, private methods, bulk queries).

Output: `docs/observability/02-flow-map-<flow>.md`, each with a Mermaid stage diagram and a stage table.

### Phase 3: Turn concepts into concrete signals
- For every concept, and every place in the flow map where it applies, define the signal (columns below).
- **Gap check:** apply RED (rate, errors, duration) to every stage, USE (utilisation, saturation, errors) to every resource (thread pools, connection pools, queues, JVM memory, disk), and a business funnel (count per stage per product and outcome). Add anything missing as **Added**.
- Propose a naming convention for custom metrics and tags, and apply it.

Output: `docs/observability/03-signal-catalogue.md` plus `03-signal-catalogue.csv`

### Phase 4: Filter and test against real failures
- Apply the ground rules: cardinality, correctness, sensitive data, automatic first, overlap with OneAgent.
- List exclusions: what you decided not to capture and why, including the architect's "don't capture" items.
- **Incident test:** walk through the COD missed-DDL incident (deployment → DB errors on insert → transactions not persisted). Show which signals and alerts would detect it, and how quickly. If the catalogue wouldn't catch it, fix the catalogue.
- Repeat for 2–3 realistic failures found in the code (e.g. Kafka consumer stalls, a file stuck in one status, Clear Now sends no 1210).

Output: updated catalogue, plus `docs/observability/04-exclusions-and-scenarios.md`

### Phase 5: Prioritise
- **P1:** detects outages or data loss, or answers daily operational questions (BizOps checks). Happens daily.
- **P2:** speeds up diagnosis.
- **P3:** nice to have.
- Rough effort: **S** = config or automatic, **M** = custom code in one place, **L** = cross-cutting or needs other teams.

**Checkpoint: stop here.** Summarise the catalogue (counts per priority and flow, top 10 P1 signals, open questions) and wait for review before writing stories.

### Phase 6: Write user stories
- Group into epics, for example: shared observability module (annotations, naming, tags, test helpers); per-flow instrumentation (NSVS, Clear Now, Clear on Behalf, COD); database; runtime/JVM; tracing and log correlation; alerts; dashboards; Collector/platform.
- Make each story a **vertical slice**: one stage or concern, including instrumentation, tests, a dashboard tile, and an alert where relevant, deliverable within a sprint. No "add all metrics" stories.
- Use the story template and Definition of Done below.

Output: `docs/observability/05-user-stories.md` plus `05-user-stories.csv` (TODO: confirm the tracker, e.g. Jira or Rally, and its import columns).

Throughout all phases, keep `docs/observability/open-questions.md` up to date, grouped by who needs to answer (architect, BizOps, platform/SRE, product).

## Worked example: "queue depth"
The architect's single concept becomes several signals in our system:

| Where | Signal | Type | Tags | Source | Question it answers |
|---|---|---|---|---|---|
| Kafka consumers (e.g. the Clear Now AUTQ topic) | `kafka.consumer.fetch.manager.records.lag.max` | Gauge | topic, consumer group | Automatic (Kafka client metrics) | Are we falling behind incoming messages? |
| Thread pools for concurrent file processing | `executor.queued`, `executor.active`, `executor.pool.size` | Gauge | executor name | Automatic, if the executors are registered with Micrometer (check) | Are tasks waiting for a thread? |
| File processor → writer handoff | e.g. `nsvs.file.chunks.pending` | Gauge | flow | Custom (queue size) | Is the writer keeping up, or are chunks piling up in memory? |
| Unpaired settlement pairs (DB as a queue) | e.g. `nsvs.pairs.idle` | Gauge | product, pair type | Custom scheduled count query, one instance only | How many pairs are waiting for the next report window? |
| DB connection pool | `hikaricp.connections.pending` | Gauge | pool | Automatic | Are threads waiting for a connection? |

Possible alerts: consumer lag growing for N minutes; pending connections above 0 for a sustained period; idle pairs above normal after a report window. Thresholds are TODO. Custom names above are illustrative; apply the convention from Phase 3.

Aim for this level of detail for every concept.

## Signal catalogue columns
ID · Concept (architect ref) · Origin (From architect / Added + reason) · Flow and stage · Signal type · Name · Instrument (counter / gauge / timer / histogram / span / span attribute / log field) · Unit · Tags (values; estimated series count) · Where measured (`file:line`) · Automatic or custom · Exists today (Yes / Partial / No) · Question it answers · Alert (condition; threshold TODO) · Priority · Effort · Risks / notes

## User story template
**[ID] Title**
- **Epic:**
- **Story:** As a <on-call engineer / BizOps / support / developer>, I want <capability>, so that <outcome>.
- **Context:** why it matters; linked catalogue IDs; architect reference.
- **Acceptance criteria** (Given / When / Then), including:
  - The signal is visible in Dynatrace with the expected name and tags.
  - Correctness tests pass for new input, duplicate/re-released input, rollback, and skipped item.
  - The dashboard tile and alert exist, where specified.
- **Dependencies:**
- **Out of scope:**
- **Size:** S / M / L (team to confirm)
- **Open questions:**

## Definition of Done (all stories)
- Tests assert metric values or span presence.
- Tag cardinality is reviewed and documented.
- Checked: no sensitive data in tags, attributes, span names, or logs.
- Signal catalogue and naming docs are updated.
- Verified in ITF Dynatrace.
- No vendor-specific code in the application; export works through the Collector once it's deployed.

## Constraints
- Analysis and documentation only. No application code changes or commits.
- Never print tokens or secrets found in config.
- Write in plain language. Readers include people who aren't observability specialists.
