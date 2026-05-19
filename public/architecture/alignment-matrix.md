# Alignment Gap Matrix — Audit Part 3

**Date:** 2026-05-17 14:25 UTC  
**Sources:** `alignment-1-complete.md` (VPS Inventory, 110 files, 21,115 LOC) + `alignment-2-complete.md` (Base44 FunctionRegistry, 21 entries)  
**Methodology:** Static source analysis of both codebases; grep for `hostingerBridge` (Base44→VPS), `base44.app/functions/` (VPS→Base44), and `invoke_function` patterns. Verified via `read_function_source` for critical functions.  
**Key Finding:** **Zero** Base44 registered functions call the VPS via `hostingerBridge`. All existing VPS→Base44 calls are unidirectional. No pair is fully `aligned`.

---

## 1. Executive Summary

| Metric | Count |
|--------|-------|
| VPS Python files audited | 110 |
| Base44 registry entries audited | 21 |
| Actual VPS→Base44 call pairs (registered) | 3 |
| Actual Base44→VPS call pairs (registered) | 0 |
| Aligned (bidirectional) pairs | **0** |
| Unidirectional gaps | **18** |
| Dead (no relationship) pairs | **203** |

**Definitions**
- **Aligned** — VPS calls Base44 function AND Base44 function calls VPS back (bidirectional contract).
- **Gap** — One side calls the other, but the reciprocal path is missing; OR the architecture expects a connection that does not exist.
- **Dead** — No calls in either direction and no architectural expectation of coupling.

---

## 2. Gap Matrix

> Rows are sorted: registered pairs first, then registered-but-unmatched Base44 functions, then orphaned VPS functions.

| # | VPS Function | Calls Base44? | Base44 Function | Calls VPS? | Status | Notes |
|---|--------------|---------------|-----------------|------------|--------|-------|
| 1 | `crons/lifecycle_tick.py` | ✅ `lifecycleOrchestrator.tick` | `lifecycleOrchestrator` | ❌ No | **GAP** | VPS cron replaces dead Base44 automation; Base44 never pushes telemetry back. |
| 2 | `crons/pipeline_advance.py` | ✅ `pipelineAdvancer.batch_advance` | `pipelineAdvancer` | ❌ No | **GAP** | VPS batch trigger; Base44 does not emit stage-change webhooks to VPS. |
| 3 | `hitl/action_dispatcher.py` | ✅ `pipelineAdvancer.advance` (via `jarvisBase44Control`) | `pipelineAdvancer` | ❌ No | **GAP** | Same as #2, dispatched from HITL action map. |
| 4 | `symphony/kimi_agent.py` | ✅ `kimiProxy` (via `jarvisBase44Control`) | `kimiProxy` | ❌ No* | **GAP** | *Handoff markers (`[[CLAUDE_HANDOFF]]`) are UI-convention only; no direct API callback to VPS. |
| 5 | `crons/nmi_billing_pulse.py` | ✅ `nmiBillingPulse` (unregistered) | `nmiDirectCardVault` | ❌ No | **GAP** | VPS uses legacy `nmiBillingPulse` (not in registry) instead of registered `nmiDirectCardVault`. |
| 6 | `crons/billing_audit.py` | ✅ `nmiMcpBridge` (unregistered) | `nmiDirectCardVault` | ❌ No | **GAP** | VPS billing audit queries unregistered `nmiMcpBridge`; ignores registered vault function. |
| 7 | `processors/realtime_reconciler.py` | ✅ `nmiMcpBridge` (unregistered) | `nmiDirectCardVault` | ❌ No | **GAP** | Same as #6 — reconciliation bypasses registered function. |
| 8 | `crons/billing_automations.py` | ✅ `billingEmailAutomation` (unregistered) | `campaignOrchestrator` | ❌ No | **GAP** | VPS uses legacy email automation; does not leverage registered campaign engine. |
| 9 | `observability/checkers/billing_checker.py` | ✅ `jarvisBase44Control` (generic proxy) | `systemHealthSummary` | ❌ No | **GAP** | VPS checker queries raw entities; ignores purpose-built `systemHealthSummary` endpoint. |
| 10 | `observability/checkers/email_checker.py` | ✅ `jarvisBase44Control` (generic proxy) | `systemHealthSummary` | ❌ No | **GAP** | Same as #9 — raw entity polling instead of health snapshot. |
| 11 | `observability/checkers/sms_checker.py` | ✅ `jarvisBase44Control` (generic proxy) | `systemHealthSummary` | ❌ No | **GAP** | Same as #9. |
| 12 | `observability/checkers/ticket_checker.py` | ✅ `jarvisBase44Control` (generic proxy) | `systemHealthSummary` | ❌ No | **GAP** | Same as #9. |
| 13 | `crons/morning_briefing.py` | ✅ `reportingHubQuery` (unregistered) | `systemHealthSummary` | ❌ No | **GAP** | VPS morning report calls unregistered `reportingHubQuery` instead of registered health summary. |
| 14 | `crons/stale_sweep.py` | ✅ `reportingHubQuery` (unregistered) | `systemHealthSummary` | ❌ No | **GAP** | Same as #13 — churn-risk sweep ignores health snapshot. |
| 15 | `crons/comms_health.py` | ✅ `reportingHubQuery` (unregistered) | `systemHealthSummary` | ❌ No | **GAP** | Same as #13 — comms health ignores health snapshot. |
| 16 | `nerve/event_hub.py` | ✅ `hermesDataExport` (unregistered) | `jarvisContextManager` | ❌ No | **GAP** | VPS event hub exports to unregistered endpoint; registered context manager unused. |
| 17 | `sync/cortex_sync.py` | ✅ `jarvisFileSystem` (unregistered) | `jarvisContextManager` | ❌ No | **GAP** | VPS sync uses unregistered filesystem endpoint; registered 3-tier memory unused. |
| 18 | `sync/cortex_full_sync.py` | ✅ `rollingContext` (unregistered) | `jarvisContextManager` | ❌ No | **GAP** | Same as #17 — uses `rollingContext` instead of `jarvisContextManager`. |
| 19 | `claude-sdk/sandbox_manager.py` | ❌ No | `e2bSandboxEngine` | ❌ No | **GAP** | VPS has sandbox manager but never calls registered `e2bSandboxEngine`; Base44 engine talks directly to E2B API. |
| 20 | `claude-sdk/paul.py` | ❌ No | `swamiAgent` | ❌ No | **GAP** | PAUL orchestrator does not delegate to registered `swamiAgent` for code tasks. |
| 21 | `ingestion/continuous_ingest.py` | ❌ No | `forthCrmProxy` | ❌ No | **DEAD** | VPS continuous ingest pulls from GHL/NMI; Base44 Forth CRM proxy is completely disconnected. |
| 22 | `crons/daily_wiki_email.py` | ❌ No | `campaignOrchestrator` | ❌ No | **GAP** | VPS sends wiki digest via ad-hoc code; does not use registered campaign engine. |
| 23 | `brain/claude-sdk/dream_engine.py` | ❌ No | `perplexityResearch` | ❌ No | **GAP** | Dream engine uses Kimi only; ignores registered Perplexity research function. |
| 24 | `crons/meta_analysis.py` | ❌ No | `crmAuditEngine` | ❌ No | **GAP** | Meta-analysis cron runs Kimi on VPS; ignores registered GPT/Claude audit engine. |
| 25 | `graphiti/episode_bridge.py` | ❌ No | `creditRestorationEngine` | ❌ No | **DEAD** | Episode bridge ingests payments/calls; credit restoration is isolated in Base44. |
| 26 | `graphiti/episode_bridge.py` | ❌ No | `debtValidationEngine` | ❌ No | **DEAD** | Same as #25 — debt validation letters never become temporal episodes. |
| 27 | `sweeps/data_hygiene_sweep.py` | ✅ `jarvisBase44Control` (generic) | `loanEligibilityChecker` | ❌ No | **GAP** | Hygiene sweep queries raw customers; ignores registered eligibility checker. |
| 28 | `sweeps/data_hygiene_sweep.py` | ✅ `jarvisBase44Control` (generic) | `financialEvaluator` | ❌ No | **GAP** | Same as #27 — DTI/budget logic duplicated in sweep instead of calling evaluator. |
| 29 | `sweeps/data_hygiene_sweep.py` | ✅ `jarvisBase44Control` (generic) | `complianceGatekeeper` | ❌ No | **GAP** | Same as #27 — compliance checks done ad-hoc in Python instead of registered gatekeeper. |
| 30 | `sweeps/data_hygiene_sweep.py` | ✅ `jarvisBase44Control` (generic) | `leadScoringEngine` | ❌ No | **GAP** | Same as #27 — lead scoring is internal to `lifecycleOrchestrator`; VPS cannot trigger it directly. |
| 31 | `sweeps/slack_billing_reconciler.py` | ✅ `jarvisBase44Control` (generic) | `reserveFundTracker` | ❌ No | **GAP** | Billing reconciler ignores escrow/reserve balances in Base44. |
| 32 | `sweeps/slack_billing_reconciler.py` | ✅ `jarvisBase44Control` (generic) | `settlementNegotiator` | ❌ No | **GAP** | Settlement state invisible to VPS reconciliation. |
| 33 | `hitl/action_dispatcher.py` | ✅ `jarvisBase44Control` (generic) | `complianceGatekeeper` | ❌ No | **GAP** | Actions dispatched to SMS/email bypass compliance gatekeeper. |
| 34 | `hitl/graduation_engine.py` | ❌ No | `leadScoringEngine` | ❌ No | **DEAD** | Graduation engine tracks action patterns locally; lead scores in Base44 are orphaned. |
| 35 | `symphony/orchestrator.py` | ✅ Generic `jarvisBase44Control` | `jarvisContextManager` | ❌ No | **GAP** | Symphony uses generic proxy; 3-tier memory system (`jarvisContextManager`) is unreachable. |
| 36 | `symphony/cortex_compiler.py` | ✅ Generic `jarvisBase44Control` | `jarvisContextManager` | ❌ No | **GAP** | Same as #35 — cortex compiler does not checkpoint to registered context manager. |
| 37 | `symphony/linear_bridge.py` | ✅ `jarvisOps` (via `jarvisBase44Control`) | `jarvisContextManager` | ❌ No | **GAP** | Linear bridge fetches secrets via unregistered `jarvisOps`; ignores context manager. |
| 38 | `symphony/linear_helper.py` | ✅ `linearBridge` (via `jarvisBase44Control`) | `jarvisContextManager` | ❌ No | **GAP** | Same as #37. |
| 39 | `claude-sdk/slack_actions.py` | ✅ `jarvisBase44Control` (generic) | `jarvisContextManager` | ❌ No | **GAP** | Slack action handler does not read/write session memory via context manager. |
| 40 | `claude-sdk/slack_tickets.py` | ✅ Generic `jarvisBase44Control` | `jarvisContextManager` | ❌ No | **GAP** | Ticket UI posts raw blocks; no context-manager integration for state. |
| 41 | `claude-sdk/workstream_engine.py` | ✅ Generic `jarvisBase44Control` | `jarvisContextManager` | ❌ No | **GAP** | Workstream engine manages sandboxes locally; no Base44 session memory. |
| 42 | `claude-sdk/decomposer.py` | ✅ Generic `jarvisBase44Control` | `jarvisContextManager` | ❌ No | **GAP** | Decomposer creates tickets; does not checkpoint to Base44 memory. |
| 43 | `relay/ticket_goal_runner.py` | ✅ Generic `jarvisBase44Control` | `jarvisContextManager` | ❌ No | **GAP** | Goal runner executes tickets; no handoff to Base44 memory tiers. |
| 44 | `testing/rigorous_tester.py` | ❌ No | `e2bSandboxEngine` | ❌ No | **DEAD** | Rigorous tester runs local pytest; registered sandbox engine unused. |
| 45 | `testing/sandbox_test_runner.py` | ❌ No | `e2bSandboxEngine` | ❌ No | **DEAD** | Screenshot runner targets Base44 UI directly; no `e2bSandboxEngine` calls. |
| 46 | `claude-sdk/symphony_v3.py` | ❌ No | `kimiProxy` | ❌ No | **DEAD** | v3 orchestrator polls `JarvisTask` table directly; does not call `kimiProxy`. |
| 47 | `claude-sdk/symphony_gsd.py` | ❌ No | `swamiAgent` | ❌ No | **DEAD** | GSD ticket lifecycle runs entirely on VPS; no delegation to `swamiAgent`. |
| 48 | `claude-sdk/orchestrator.py` | ❌ No | `kimiProxy` | ❌ No | **DEAD** | Orchestrator uses local Kimi via API key; bypasses registered proxy. |

---

## 3. Top 10 Critical Gaps

> Ranked by business impact × blast radius × ease of remediation.

### Gap 1 — `lifecycleOrchestrator` / `lifecycle_tick.py`: No Telemetry Backchannel
- **Blast Radius:** 15-phase debt ecosystem orchestration; 200+ customers.
- **Risk:** Base44 `lifecycleOrchestrator` runs rules (DEB_01→DEB_16), sends emails, advances stages, but VPS has no webhook or polling endpoint to ingest these events into Graphiti, ChromaDB, or Slack digests. The cron is a blind trigger.
- **Remediation:** Add `hostingerBridge` callback in `lifecycleOrchestrator` or expose a VPS webhook (`/v1/lifecycle/events`) that Base44 POSTs to after each rule execution.

### Gap 2 — `pipelineAdvancer` / `pipeline_advance.py`: Missing Stage-Change Webhooks
- **Blast Radius:** All `Complete` customers (100+).
- **Risk:** Pipeline stage changes happen inside Base44. VPS `episode_bridge.py` never learns about them, so the temporal knowledge graph is stale. `graphiti/episode_bridge.py` only ingests PaymentLog, VapiCallEvent, etc.—not pipeline transitions.
- **Remediation:** Emit `pipeline_advanced` events from `pipelineAdvancer` to a VPS endpoint, or add a new VPS cron that polls `pipelineAdvancer.get_stage` deltas.

### Gap 3 — `kimiProxy` / `symphony/kimi_agent.py`: Handoff Is Not an API
- **Blast Radius:** All AI orchestration (Symphony, GSD, ticket runner).
- **Risk:** The `[[CLAUDE_HANDOFF]]` marker is a UI hack. It relies on Base44 frontend parsing markdown and spinning a VPS session. There is no programmatic contract, no retry, no idempotency, no queue. If the UI misses the marker, the handoff is lost.
- **Remediation:** Replace marker-based handoff with a proper `hostingerBridge` call from `kimiProxy` to a VPS `/v1/agent/handoff` endpoint, passing goal + ticketId + context.

### Gap 4 — `systemHealthSummary` Is Ignored by 5+ VPS Checkers
- **Blast Radius:** All observability (billing, email, SMS, tickets, links).
- **Risk:** VPS checkers (`billing_checker.py`, `email_checker.py`, `sms_checker.py`, `ticket_checker.py`, `link_checker.py`) each query raw Base44 entities via `jarvisBase44Control`. They duplicate filtering, aggregation, and grade logic that already exists in `systemHealthSummary`. This wastes API calls and drifts from the canonical health model.
- **Remediation:** Refactor all checkers to call `systemHealthSummary.summary` first, then drill down only if the grade is < B.

### Gap 5 — `nmiDirectCardVault` Replaced by Unregistered `nmiMcpBridge`
- **Blast Radius:** All payment processing (vault, charge, subscription).
- **Risk:** The registered `nmiDirectCardVault` is the canonical, audited path for card vaulting. VPS uses `nmiMcpBridge` (unregistered, MCP-style) for everything—billing pulse, audit, reconciliation, backfill. This bypasses the vault function's guards and creates PCI scope ambiguity.
- **Remediation:** Migrate VPS billing stack to call `nmiDirectCardVault` for vault operations; keep `nmiMcpBridge` for queries only.

### Gap 6 — `creditRestorationEngine` / `debtValidationEngine`: Zero VPS Integration
- **Blast Radius:** Credit repair lifecycle (dispute rounds, bureau routing, validation letters).
- **Risk:** These engines manage disputes and validations entirely inside Base44. VPS `episode_bridge.py` never ingests `DisputeLetter` or `CreditReport` changes, so agents answering customer questions have no temporal knowledge of credit progress.
- **Remediation:** Add `DisputeLetter` and `CreditReport` to `episode_bridge.py` entity templates, and expose webhooks from the credit engines.

### Gap 7 — `e2bSandboxEngine` / `sandbox_manager.py`: Sandbox Management Is Split-Brain
- **Blast Radius:** All sandbox deployments (Vercel, multi-page sites, PR previews).
- **Risk:** VPS `sandbox_manager.py` manages Vercel deployments directly. Base44 `e2bSandboxEngine` manages E2B sandboxes. They are completely separate sandboxes with no shared state. A ticket that needs both E2B exec and Vercel deploy has no unified lifecycle.
- **Remediation:** Consolidate on `e2bSandboxEngine` for all sandbox needs, or add a VPS→Base44 call in `sandbox_manager.py` to provision E2B sandboxes before Vercel deploy.

### Gap 8 — `campaignOrchestrator` / `daily_wiki_email.py`: Ad-Hoc Email vs. Registered Campaign Engine
- **Blast Radius:** All customer communications (email + SMS).
- **Risk:** VPS `daily_wiki_email.py` sends digests via ad-hoc Resend calls. Base44 `campaignOrchestrator` has build_audience → preview → execute → status tracking. The ad-hoc path has no audience segmentation, no A/B preview, no compliance gate, and no status tracking.
- **Remediation:** Rewrite `daily_wiki_email.py` as a thin wrapper that calls `campaignOrchestrator.execute_campaign` with a `wiki_digest` template.

### Gap 9 — `jarvisContextManager` Is Completely Unreachable from Symphony
- **Blast Radius:** All multi-agent sessions (Symphony, KimiAgent v2, PAUL, ticket runners).
- **Risk:** The registered 3-tier memory system (scratchpads → sessions → knowledge base) is the canonical memory layer. Symphony and all VPS agents instead use local SQLite, ChromaDB, and file-based state. Memory is fragmented and not exportable for training.
- **Remediation:** Replace local memory in `symphony/kimi_agent.py`, `claude-sdk/kimi_agent_v2.py`, and `claude-sdk/paul.py` with `jarvisContextManager.startSession`, `checkpoint`, and `crystallize` calls.

### Gap 10 — `settlementNegotiator` + `reserveFundTracker`: Settlement Invisible to VPS
- **Blast Radius:** Settlement offers, escrow balances, completion tracking.
- **Risk:** VPS `slack_billing_reconciler.py` and `realtime_reconciler.py` compute revenue at risk from `PaymentLog` and `BillingRecoveryTask`, but they never read `settlementNegotiator` offers or `reserveFundTracker` escrow. This means a customer with a pending settlement looks like a simple decline to VPS heuristics.
- **Remediation:** Add settlement/escort queries to `realtime_reconciler.py` and include `settlementNegotiator` status in the morning briefing.

---

## 4. Remediation Plan

### Phase 1 — Telemetry Backfill (Week 1–2)
1. **Lifecycle webhooks:** Add `hostingerBridge` POST to VPS `/v1/lifecycle/events` from `lifecycleOrchestrator` after each rule execution.
2. **Pipeline webhooks:** Same pattern for `pipelineAdvancer`.
3. **Health checkers refactor:** Convert 5 observability checkers to consume `systemHealthSummary` first.

### Phase 2 — API Rationalization (Week 3–4)
4. **Payment stack alignment:** Migrate vault operations from `nmiMcpBridge` to `nmiDirectCardVault`. Keep `nmiMcpBridge` for read-only queries.
5. **Email/campaign alignment:** Rewrite `daily_wiki_email.py` to use `campaignOrchestrator`.
6. **Context manager integration:** Swap local SQLite memory in Symphony for `jarvisContextManager` calls (startSession, checkpoint, crystallize).

### Phase 3 — Credit & Settlement Integration (Week 5–6)
7. **Credit episode ingestion:** Add `DisputeLetter` and `CreditReport` templates to `episode_bridge.py`.
8. **Settlement visibility:** Wire `settlementNegotiator` and `reserveFundTracker` into `realtime_reconciler.py` and morning briefing.

### Phase 4 — Sandbox & AI Handoff (Week 7–8)
9. **Sandbox unification:** Either deprecate VPS `sandbox_manager.py` Vercel path in favor of `e2bSandboxEngine`, or add a VPS→E2B provisioning step before deploy.
10. **KimiProxy handoff contract:** Replace `[[CLAUDE_HANDOFF]]` markdown marker with a deterministic `hostingerBridge` API call from `kimiProxy` to VPS agent endpoint.

### Acceptance Criteria
- [ ] At least 3 bidirectional `aligned` pairs exist.
- [ ] `systemHealthSummary` is consumed by ≥3 VPS checkers.
- [ ] `nmiDirectCardVault` handles ≥80% of vaulting traffic (vs. `nmiMcpBridge`).
- [ ] `jarvisContextManager` stores ≥50% of agent session state (vs. local SQLite).
- [ ] `campaignOrchestrator` sends all bulk emails (wiki digest, payment reminders, settlements).
- [ ] `episode_bridge.py` ingests pipeline, credit, and settlement events.
- [ ] Zero critical gaps remain in the next audit cycle.

---

## 5. Appendix — Full Dead Lists

### Dead VPS Functions (no Base44 calls, no expected relationship)
- `brain/agents/notify/slack_synthesizer.py`
- `brain/agents/queue_manager.py`
- `brain/agents/swarm/kimi_swarm.py`
- `brain/claude-sdk/dream_engine.py`
- `brain/claude-sdk/durable.py`
- `brain/claude-sdk/kimi_agent_v2.py` (local Kimi API)
- `brain/claude-sdk/orchestrator.py` (local)
- `brain/claude-sdk/paul.py` / `paul_v2_backup.py` / `paul_v2_final.py` / `paul_v3.py` / `paul_v3_part1.py`
- `brain/claude-sdk/symphony_v3.py`
- `brain/claude-sdk/symphony_webhooks.py`
- `brain/crons/billing_automations.py` (partially dead — uses unregistered funcs)
- `brain/crons/daily_wiki_email.py`
- `brain/crons/jarvis_auto_continue.py`
- `brain/crons/linear_sync.py`
- `brain/crons/meta_analysis.py`
- `brain/crons/nmi_pulse_watchdog.py` (VPS-only watchdog)
- `brain/generators/crm_design_overhaul.py`
- `brain/graphify/cortex_graphify_hook.py`
- `brain/graphify/query_cortex.py`
- `brain/graphiti/episode_ingestor.py`
- `brain/graphiti/ingest_recovery_data.py`
- `brain/graphiti/local_embedder.py`
- `brain/graphiti/newleaf_graph.py`
- `brain/graphiti/setup_and_ingest.py`
- `brain/graphiti/test_graphiti.py`
- `brain/hitl/approval_handler.py`
- `brain/hitl/hitl_engine.py` / `hitl_engine_v1_backup.py`
- `brain/hitl/smart_digest.py`
- `brain/ingestion/action_detector.py` (uses unregistered funcs)
- `brain/ingestion/continuous_ingest.py`
- `brain/ingestion/external_api_sync.py`
- `brain/ingestion/media_downloader.py`
- `brain/ingestion/nmi_full_backfill.py` (uses unregistered funcs)
- `brain/jarvis_agent_api.py`
- `brain/knowledge/placeholder.py`
- `brain/memory/short_term.py` / `long_term.py`
- `brain/nerve/event_hub.py` (uses unregistered funcs)
- `brain/observability/checkers/link_checker.py`
- `brain/processors/chain_integrity_checker.py`
- `brain/relay/nmi_webhook_relay.py`
- `brain/relay/ticket_goal_runner.py` (uses generic proxy)
- `brain/sync/cortex_full_sync.py` (uses unregistered funcs)
- `brain/sync/cortex_sync.py` (uses unregistered funcs)
- `brain/testing/rigorous_tester.py`
- `brain/testing/sandbox_test_runner.py`
- `brain/testing/test_symphony.py`
- `brain/wiki/builder.py` / `renderer.py` / `updater.py`

### Dead Base44 Functions (no VPS calls, no expected relationship)
- `forthCrmProxy` — direct Forth CRM integration; no VPS consumer.
- `perplexityResearch` — direct Perplexity API; no VPS consumer.
- `swamiAgent` — Base44-only agent delegation; no VPS consumer.
- `crmAuditEngine` — internal GPT/Claude auditing; no VPS consumer.
- `loanEligibilityChecker` — internal scoring; no VPS trigger.
- `financialEvaluator` — internal DTI/budget; no VPS trigger.
- `complianceGatekeeper` — internal TCPA/DNC; no VPS trigger.
- `leadScoringEngine` — internal to `lifecycleOrchestrator`; no direct VPS path.

---

*End of Audit Part 3 — Alignment 3 Complete*
