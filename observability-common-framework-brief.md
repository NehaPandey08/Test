# Brief: Design a Common Observability Framework Across Our Repositories

## The ask
Senior leadership (Sanjay) wants **one common observability framework** that almost every project adopts, instead of each team building its own. Every project should get a standard baseline with little effort, and then **extend it** with metrics specific to its product.

At a minimum, the framework must give every repo visibility of:
1. **End-to-end flow:** what came in, what happened at each stage, what came out, what was skipped or failed and why, how long it took, and whether anything is stuck or missing.
2. **Application health:** how the application itself is behaving (runtime, thread and connection pools, database, messaging, outbound calls, errors).
3. **Infrastructure health:** how the platform it runs on is behaving (CPU, memory, containers/instances, restarts, disk, network).

Why it matters:
- Reduce reliance on Splunk and make Dynatrace the primary view.
- Give every product the same baseline, so flows can be compared and on-call engineers know where to look, whichever service they support.
- Catch failures early. (Example: in a recent COD incident, a missed DDL step during deployment meant ~4 lakh transactions weren't processed, and nobody noticed for too long.)
- Let teams plan adoption into the next PI, with a clear and small amount of work per repo.

## Your role
Analyse the repositories in scope, find what they have in common, and propose the framework: what is common to everyone, what is common to a type of integration, and what stays product-specific. Back every conclusion with evidence from the code.

**This is an analysis and design task. Do not change code in any repo.** Write only under `docs/observability-framework/` (TODO: confirm which workspace or repo holds these outputs).

## Before you start
List the repos you can access, with language, framework, and version. If any repo in scope is missing or inaccessible, or the inputs below are missing, stop and ask.

## Inputs
- **Repos in scope:** TODO, e.g. NSVS, Clear on Behalf, Clear Now, COD, ModelHub, and others across the org. If there are too many to analyse in depth, analyse a sample that covers every integration style (file-based, Kafka/message-based, request/response, batch/scheduled, TCP/ISO 8583), and list which repos were covered.
- **Mastercard internal OTel library and Collector:** documentation (exported from Confluence) and, if accessible, the library source or its published artifacts. Put these in `docs/input/` (TODO). **The framework must build on this library, not compete with it.**
- **Senior principal engineer's observability guidance**, if available (exported from Confluence into `docs/input/`).
- **NSVS POC outputs**, if available: signal catalogue, extended taxonomy, feature definition (`docs/observability/…`). Use them as one input, but don't let NSVS shape the core framework on its own.
- **Platform details:** where services run (PCF, Kubernetes, other) and which infrastructure metrics the platform or Dynatrace OneAgent already provides. TODO: platform/SRE team.

## Context and lessons so far
- **Stack:** Spring Boot services; Micrometer with OTLP export; Dynatrace as backend (requires delta temporality); OTel Java agent for traces; target path is app → Mastercard OTel Collector (on PCF) → Dynatrace or Grafana.
- **Lessons from the NSVS POC that the framework should prevent by design:**
  - Exporter config that silently did nothing (wrong token variable name; config for a registry that wasn't on the classpath). → The framework should fail loudly or warn at startup when export is misconfigured.
  - Counting method calls rather than outcomes double-counted re-released files. → The framework API should count committed outcomes, with explicit outcome and reason.
  - Spring AOP aspects missed self-invoked methods and bulk queries. → Don't rely only on AOP; offer an explicit API.
  - Metric classification differed from the business logic. → Record the decision the code made, don't recompute it.
  - DB-query gauges duplicated across pods; averaged pools hid saturation; raw heap spikes were noise. → Standard definitions and dashboards should already handle these.
  - Abbreviated product names in tags. → A fixed list of full product names.
  - Metrics were expected to answer single-transaction questions. → The framework must be clear: metrics for aggregates, traces and logs (with correlation IDs) for single transactions.

## Method

### Phase 1: Profile each repo
Use the same template for every repo, citing evidence as `repo:file:line`:
- **Purpose** and the product(s) it serves (full names).
- **Runtime:** language, Java version, Spring Boot version, build tool. Note anything that limits framework options (e.g. Spring Boot 2 vs 3 affects which Micrometer and OTel features are available).
- **Deployment:** PCF, Kubernetes, other; instance count if visible.
- **Integration styles:** Kafka in/out (topics, consumer groups), files (sources, types, chunking), REST in/out, TCP/ISO 8583, scheduled jobs, batch.
- **Flow stages** at a high level, with decision points (skip, reject, retry, route).
- **Data stores and external dependencies.**
- **Identifiers available** for correlation (e.g. TLC ID, file ID, batch ID, message reference) and where each first appears.
- **Existing observability:** dependencies, config, custom metrics, annotations/aspects, logging (MDC, trace IDs), tracing, health checks, schema validation at startup, alerts or dashboards referenced.
- **Known incidents or recurring operational checks**, if documented.

Output: `docs/observability-framework/01-repo-profiles/<repo>.md` plus `00-repo-inventory.md` (one-line summary per repo).

### Phase 2: Find what's common
Build a matrix of **repos × capabilities and patterns** (integration styles, resources such as thread pools, connection pools, Kafka clients, HTTP clients, flow concepts such as stages, backlog, retries, skips, reprocessing, report or business deadlines). For each, sort it into:
- **Universal:** present in (nearly) every repo → candidate for the **core** framework.
- **Common to an integration style:** e.g. every file-based repo, or every Kafka consumer → candidate for a **pattern module**.
- **Product-specific:** one repo or one product → stays an **extension** (give examples, so teams see how extensions fit).

Also record **divergence**: where repos do the same thing in different ways today (e.g. three different correlation ID names in logs, different metric names for the same concept). Each one is a standardisation candidate.

State counts as "n of N repos", with the repo names.

Output: `docs/observability-framework/02-commonality-matrix.md`

### Phase 3: Check what the Mastercard library and the platform already cover
- What the internal OTel library provides: dependencies, default config, exporters, resource attributes, any metrics, conventions, Collector setup.
- What the platform and Dynatrace OneAgent provide for infrastructure and runtime health without any app code.
- What's missing for the three pillars.
- Whether the gaps are best filled **inside the internal library** (contributed upstream) or as a **thin layer on top of it**. Recommend one, with reasons.

Output: `docs/observability-framework/03-existing-coverage.md`

**Checkpoint 1: stop here.** Summarise the commonality findings, the divergences, and what the existing library and platform cover, then wait for review before designing.

### Phase 4: Design the framework
Organise it in layers:

| Layer | What it contains | Who does the work |
|---|---|---|
| **0. Platform / automatic** | Infrastructure and runtime signals the platform, OneAgent, the OTel agent, and Micrometer binders already provide | Nobody; just switch it on and standardise it |
| **1. Core** | Universal signals and conventions for all three pillars | Framework team; every repo adopts it |
| **2. Pattern modules** | Signals for one integration style: file-based, Kafka/messaging, request/response, batch/scheduled, TCP/ISO 8583 | Framework team; repos opt in per style |
| **3. Product extensions** | Product-specific metrics, built on the framework's conventions and API | Product team |

Define:
1. **Metric dictionary** for layers 0–2 (columns below). Every entry needs an exact **definition**: when it is recorded, what counts, and what doesn't. Without that, numbers from different repos can't be compared.
2. **Conventions:**
   - Metric and tag naming. Follow OpenTelemetry semantic conventions where they exist; propose a prefix for custom ones (TODO: agree).
   - A standard tag set with fixed allowed values: e.g. product (full names), flow, stage, outcome (success / failed / skipped), reason (a fixed list per flow).
   - Resource attributes every service must set (e.g. `service.name`, `service.version`, `deployment.environment`, instance), so infrastructure and application signals join up in Dynatrace.
   - Units.
3. **End-to-end flow model:** a generic stage model any repo can map its flow onto (received → stages → completed / failed / skipped), with standard signals: items per stage and outcome, stage duration, end-to-end duration, backlog and age of the oldest waiting item, last successful run or item (to detect silence), and reconciliation (in vs out).
4. **Correlation across services:** the standard name for the business correlation ID in span attributes and log fields; how trace context crosses each integration style (the OTel agent handles HTTP and Kafka; files, batches, and ISO 8583 over TCP need a defined approach); log format with trace ID and correlation ID.
5. **Extension model:** how a team adds product metrics: the API, naming rules, review of tag values and cardinality, and when a product metric gets **promoted** into the core or a pattern module (e.g. when several repos need it).
6. **Built-in safeguards** (from the lessons above): startup checks of export config, an outcome-based counting API that records after commit, fixed tag value lists, protection against unbounded tags, single-instance or max aggregation for DB-derived gauges, and test utilities that assert metric values.
7. **Default configuration:** OTLP to the Collector, delta temporality, export interval, sampling defaults, secrets from Vault.
8. **Standard dashboards and alerts:** templates for each pillar that work for any repo by filtering on `service.name`, plus default alerts (e.g. failure rate, silence, backlog growth, consumer lag, pending DB connections, GC overhead, restarts). Thresholds TODO, overridable per repo.
9. **Compatibility:** supported Java and Spring Boot versions, and what repos on older versions get.

Worked example (names illustrative only):

| Concept | Core / pattern | NSVS (file-based) | Clear Now (Kafka, multi-leg) |
|---|---|---|---|
| Items per stage and outcome | Core: `flow.items{flow, stage, outcome, reason}` | stage = received / persisted / paired / reported | stage = 1200 sent / AUTQ received / AUTP published / 1210 received |
| Silence | Core: `flow.last.success{flow, stage}` | no NGFT file by expected time | no 1210 responses for N minutes |
| Backlog | Core: `flow.backlog.oldest.age{flow, stage}` | unpaired items waiting for the next report window | requests with no response yet |
| Integration specifics | Pattern module | file module: files received by type, records per file, parse errors | Kafka module: consumer lag, dead-letter count |
| Product-specific | Extension | prod/SMB pairs per ICA | Clear Now leg-matching rate |

Outputs: `docs/observability-framework/04-framework-design.md`, plus `04-metric-dictionary.md` and `04-metric-dictionary.csv`

### Phase 5: Baseline and fit-gap per repo
- Write the **observability baseline**: the checklist a repo must meet to count as "instrumented" (version 1). Keep it short and achievable.
- For each repo: what it already meets, what's missing, which pattern modules apply, which existing custom metrics map to the framework and which stay as extensions, and adoption effort (S / M / L with reasons).
- Recommend **pilot repos**: at least one file-based and one Kafka-based, ideally where a team is willing.

Outputs: `docs/observability-framework/05-baseline-checklist.md` and `06-fit-gap-and-adoption.md`

### Phase 6: Ownership and rollout
- Who owns the framework, how it's versioned and released, and how teams request changes.
- The promotion path for product metrics into core or pattern modules.
- An outline of the onboarding guide for teams.
- A rollout sequence across PIs, with dependencies (platform/SRE for the Collector, Security for Vault, Dynatrace access, owners of the internal library).

Output: `docs/observability-framework/07-ownership-and-rollout.md`

### Phase 7: One-page summary for leadership
Write for Sanjay: the problem, the layered framework in one diagram, what every repo gets from the baseline, effort per repo, the pilot proposal, dependencies, and decisions needed. Plain language, no metric names unless essential.

Output: `docs/observability-framework/08-leadership-summary.md`

Throughout, keep `docs/observability-framework/open-questions.md` up to date, grouped by who answers (leadership, internal library owners, platform/SRE, Security, product teams).

## Metric dictionary columns
ID · Pillar (end-to-end flow / application health / infrastructure health) · Layer (0 platform / 1 core / 2 pattern: file, Kafka, request, batch, TCP / 3 extension example) · Name · Instrument (counter / gauge / timer / histogram / span / span attribute / log field) · Unit · Tags (allowed values; estimated series count) · Definition (exactly when recorded and what counts) · Source (automatic / framework API / app code) · In baseline v1? (Yes / No) · Repos it applies to (n of N, names) · Default alert (condition; threshold TODO) · Standard dashboard tile · Notes and risks

## Rules
- **Evidence:** every claim about a repo cites `repo:file:line`; every commonality claim states "n of N repos" and names them.
- **Don't invent:** no made-up thresholds, volumes, SLAs, prefixes, or ownership. Write TODO and add an open question.
- **Don't generalise from one repo:** something seen only in NSVS is an extension example, not core, unless other repos need it too.
- **Build on what exists:** prefer the Mastercard internal library, platform metrics, OneAgent, the OTel agent, and Micrometer binders over new code. Say clearly where the framework adds something new.
- **Cardinality:** no unbounded tags (transaction/correlation IDs, file names, batch IDs, raw error messages) in metrics. Correlation IDs belong in traces and logs.
- **Sensitive data:** no PAN, track data, CVV, PIN block, or cardholder name in any tag, attribute, span name, or log field. The framework should help enforce this.
- **Vendor neutrality:** no Dynatrace-specific code in applications; export through the Collector.
- **Secrets:** never print tokens or secrets found in config.
- **Plain language and full product names.** Readers include people who aren't observability specialists.
