# Proposal: AINotify Activity, Goal and Workflow Observability

Date: 2026-11-29

Status: **DEVELOPMENT PROPOSAL / DESIGN ONLY / NOT IMPLEMENTATION OR RELEASE AUTHORIZATION**

This proposal records a possible evolution after the existing v0.4.x work. It does not supersede the current release gates in [Goal Train through v0.4.1](../GOAL-TRAIN-v0.4.0.md), admit a new production runtime, or certify any proposed API. Preserve unresolved full paired/direct regressions, real provider Hook, real FCM, physical device and release-signing gates. Re-audit exact component heads and evidence before starting.

## 1. Product direction

AINotify remains a lightweight, self-hosted AI notification system, extended into an independent activity, progress and notification hub. The Relay should serve stable, versioned, documented read APIs to Android, Wear OS, optional native Web Console, desktop applications and third-party dashboards. No consumer is a mandatory dependency. Token accounting, host metrics, agent scheduling and engineering acceptance remain external concerns.

Keep the existing four-repository topology and local CI policy:

- AINotify: proposal, roadmap, compatibility/release and family acceptance.
- ai-notify-agent: version-specific provider adapters, Goal/Workflow observation sources, local durable spool, retry and health.
- ai-notify-relay: Rust/SQLite ingestion, state projections, notification policy, scoped query API, incremental sync, optional bundled static console and protocol artifacts.
- ai-notify-android: inbox compatibility, activity/Goal views and appropriate mobile/watch notification policy.

No new mandatory runtime service, source-tree imports across repositories, or additional repository is proposed.

## 2. Observation boundaries

Keep provider lifecycle separate from durable work identity. A completed turn does not prove session closure, native Goal completion, a workflow stage passing or engineering acceptance. Agent heartbeat only proves liveness of the observer. Distinguish device, provider/frontend, session, turn, native goal, externally managed goal/workflow, work item and execution attempt. Relations are explicit and many-to-many; do not join unrelated observations by title, cwd or time.

Prefer admitted event hooks, plugin interfaces, read-only structured exports, or independently verified existing provider interfaces. Start with Codex and Claude Code; qualify Cursor and OpenCode separately using exact versions and real captures. Other providers are optional. Native Goal tracking is a distinct adapter, subject to proving safe access to existing sessions without starting, resuming, mutating or interrupting them. No speculative status inference from transcript text, process existence, token count or time spent. Unknown, stale, unsupported and observed terminal states remain distinct.

Goal Train tracking consumes explicitly configured, versioned state files or publisher calls; stage outcomes must come from source receipts. Support plan revision, generation, run ID, progress numerator/denominator, outcome and evidence reference. Budget consumption is never completion percentage.

Optional workflow sources (including Coordination Loop or other external orchestrators) provide sanitized snapshots and events through a generic observer/publisher interface. For Coordination Loop, preserve the publicly described distinction between authoritative goal/state, execution events and validated receipts. Never schedule, approve, acquire leases, issue work, recover/cancel execution or mutate source state. Do not depend on its private internals or require it to depend on AINotify. Qualify serialized, versioned read-only interfaces using synthetic fixtures first; actual integration requires independent source admission. No private paths, credentials, prompts, raw evidence or personal infrastructure details in public artifacts.

## 3. Proposed contracts and transport

Keep existing protocol v1 notification and inbox behavior compatible. Add a separately versioned observation envelope (candidate ainotify.observation.v1) with source instance/epoch, source protocol/version and identity, subject identity, event identity, sequence, observed/received timestamps, optional explicit relations, safe typed payload, freshness, provenance and quality. Preserve source state and distinguish source claims, verified source exports and Relay-derived projections. Define identity scope, idempotency, bounded payloads, duplicate/conflict semantics, out-of-order handling, tombstones, schema negotiation and limits. Only an admitted source can update its own namespace; stale/unknown data does not become success.

Proposed kinds: device heartbeat, session/turn lifecycle, goal state, workflow snapshot/stage, execution state, attention required/resolved, source health. Heartbeats and frequent progress are not inbox messages or push events. Existing notification defaults remain unchanged unless explicitly migrated. Use configurable rules, dedupe and rate limits for completion, failure, attention and milestone alerts. FCM is pointer-only; no reply body or sensitive progress content in third-party push.

Reuse local persistent queue, bounded retry/backoff, stable IDs and existing stream identity semantics. SQLite remains the preferred local store. Separate notification records from observation history, materialized state and bounded rollups. Snapshot + cursor must be transactionally consistent; incremental pull and optional SSE share recoverable sequencing and reset semantics. On retention gaps or stream replacement, require a fresh snapshot. Prevent delayed events from overwriting newer state; preserve source timestamps and freshness independently of delivery order.

## 4. Relay API proposal

All paths below are candidates, not implemented claims. Keep existing /v1/events and /v1/inbox compatibility.

- GET /v2/info, /v2/capabilities, /v2/sources: negotiated version and source health.
- GET /v2/summary, /v2/activity, /v2/history: bounded overview and history queries.
- GET /v2/sessions and /v2/sessions/{id}: safe metadata and lifecycle views.
- GET /v2/goals and /v2/goals/{id}: native or external goal tracking.
- GET /v2/workflows and /v2/workflows/{id}: generic stages/graph, source authority and execution relations.
- GET /v2/executions and /v2/attention: execution and attention projections.
- GET /v2/stream: resumable, scoped SSE with bounded buffering and reconnect/reset rules.
- POST /v2/observations and optional /v2/observations/batch or /v2/snapshots: source-scoped ingestion.

Start with a minimal summary/session/goal/snapshot and cursor interface; expand workflow and statistics only after conformance. Specify pagination, filters, time ranges, max response size, error codes, freshness, caching and API versioning. Publish OpenAPI, JSON Schema, positive/negative fixtures and a compatibility matrix in the Relay repository; generated TypeScript/Rust/Kotlin models or clients may follow. Make a read-only third-party integration example without private values.

## 5. Security and native Web

Keep the existing single-owner trust model and v1 reader/writer/inbox separation while designing v2 scopes for observation write, activity/session/goal/workflow read, message body read, inbox mutation and push-device management. Dashboard credentials must not grant raw replies, writes or push registration by default. Separate credential namespaces, expiry/revocation, source identity binding, response allowlists, audit and rotation. Keep credentials off browser bundles, URLs, logs and SSE query strings. Treat cross-origin access as opt-in. Support reverse-proxy/OIDC browser integration externally without requiring any specific identity provider; browser sessions and machine bearer credentials are separate. If offering a native Web Console, package static assets in the Relay, use secure same-origin session handling and protect HTML/data routes, without adding a mandatory Node server. No remote agent control.

## 6. Candidate roadmap (not a committed version or schedule)

### AINOTIFY-OBSERVABILITY-FOUNDATION-001 — proposed v0.5, 48 engineering hours

| Stage | Work | Budget |
| --- | --- | ---: |
| A00 | Four-repo baseline and existing regression audit | 4h |
| A01 | Observation, identity and compatibility contracts | 6h |
| A02 | Codex and Claude Code lifecycle adapters | 6h |
| A03 | Cursor and OpenCode capability qualification | 6h |
| A04 | Native Goal read-only capability spike and adapter | 6h |
| A05 | Relay projections, REST, incremental sync/SSE, scopes | 8h |
| A06 | Optional native Web Console and external API example | 6h |
| A07 | Android/Wear integration, family regressions and performance | 6h |

### AINOTIFY-WORKFLOW-INTEGRATION-001 — proposed v0.6, 32 engineering hours

| Stage | Work | Budget |
| --- | --- | ---: |
| B00 | Generic workflow/export contracts | 4h |
| B01 | Goal Train publisher and source-state tracking | 6h |
| B02 | Optional Coordination Loop read-only adapter with fixtures | 6h |
| B03 | Goal/work item/execution relations and authority provenance | 6h |
| B04 | Workflow API and consumer views | 4h |
| B05 | Replay, failure, offline, privacy and compatibility acceptance | 6h |

Budgets are planning estimates, not runtime promises. A00 must re-establish exact source and release baselines. Freeze producer contracts before consumers. Preserve unavailable/blocked provider results; no mock-to-live promotion. No production mutation, real credentials, release publication or external workflow runtime activation follows from this proposal.

## 7. Acceptance requirements

- Existing v1 client and inbox tests remain green; separately retain actual paired and direct Wear results and real-device/FCM gates.
- Test synthetic, real provider, real device and real deployment evidence separately; no fabricated provider coverage.
- Exercise offline replay, duplicates, conflicting IDs, delayed events, stream switch/reset, restart, backup/restore, retention, revocation, forbidden scopes, source spoofing, redaction and notification suppression.
- Third-party consumer can query/subscribe to safe projections using documented versioned APIs without depending on Android or native Web UI.
- Snapshot/stream gap-free behavior, bounded queries and queues, no cross-source false joins and no false terminal claims.
- Candidate benchmark targets (not measured): Agent <=30 MiB, idle <=0.5% of one logical core; Relay <=80 MiB, personal-load average CPU <=2% of one core; event-to-view P95 <=2 s and summary query P95 <=100 ms in a documented test environment. Measure entire process trees, storage and sustained load, with 168h soak as a separate wall-clock gate.
- External workflow sources are optional; Relay/consumer outages never block the authoritative workflow runtime.

## 中文摘要

本建议将 AINotify 从 AI 回复通知工具扩展为独立、自托管的 AI 活动、Goal、Workflow 观测与通知中心，保持原有四仓和本地 CI。Relay 以版本化 REST/增量同步/SSE 服务手机、手表、可选原生 Web 及任意第三方 Dashboard；不要求 Dashboard 成为其依赖。现有 v1 通知与收件箱契约保持兼容，观测事件和推送解耦。原生 Goal、通用 Goal Train 与外部编排工作流分别建模；轮次完成不等于 Goal 或权威工程验收完成。Coordination Loop 等外部系统只通过获准的只读结构化导出接入，不修改源状态，不引入运行时硬依赖，不复制私有实现或原始证据。建议 v0.5（48h）与 v0.6（32h）两阶段发展，先冻结协议、验证原生适配器和遗留回归，再做 Workflow。以上均为研究建议，合并本文档不构成开发、生产部署、公开发行或外部系统运行授权。
