# Jarvis Wiki Changelog

## 2026-05-19

### Added
- [Master CRM/Billing/Portal Overhaul PRD](/architecture/2026-05-19-master-crm-billing-portal-overhaul-prd) — Single source of truth merging 10 existing PRDs. 5-phase plan: P0 fires tonight, P1 payment matrix 24h, P2 Slack ingestion 48h, P3 Vercel sandbox 3-7d, P4 production promotion 7-14d, P5 autonomous nex
- [Master Orchestrator Architecture Locked](/architecture/2026-05-19-master-orchestrator-architecture-locked) — Universal pipeline designed: Slack/issue → K2.5 classify → K2.6 plan → dispatch to specialist agent → execute → K2.6 verify (Grade A-F) → wiki publish → Slack notify. 6 specialist agents handle all us
- [Dashboard auto-rebuild wired](/infrastructure/2026-05-19-dashboard-auto-rebuild-wired) — wiki_agent.py now regenerates index.html on every publish. Dashboard always fresh.
- [Autonomous Self-Improving System Master PRD](/architecture/2026-05-19-autonomous-self-improving-system-master-prd) — The parent vision: Slack signals → Slack scanner classifies → JarvisTask created → Lane B picks up → Kimi generates fix → deploy → wiki documents → review.
- [Cortex Router Updated for Wiki + Kimi](/decisions/2026-05-19-cortex-router-updated-for-wiki-kimi) — jarvis/cortex/router.md updated with new keyword → skill mappings for wiki, kimi, lane B, autonomous deploy. Future sessions auto-load relevant skills.
- [Base44 Publish API Discovered](/integrations/2026-05-19-base44-publish-api-discovered) — POST /api/apps/{appId}/deploy with BASE44_API_KEY publishes prod. No browser/cookies needed. VNC/Playwright agent obsolete.
- [Wiki Agent Master PRD](/decisions/2026-05-19-wiki-agent-master-prd) — Living documentation engine designed. Every major action auto-publishes to wiki + CHANGELOG + Slack. Builds on existing wiki_http_server (port 9001) + Vercel project.
- [Lane B Runner v1 Skeleton](/agents/2026-05-19-lane-b-runner-v1-skeleton) — Autonomous coding pipeline runner built at /home/hermes/brain/lane_b/runner.py. DRY-RUN mode default, polls JarvisTask, asks Kimi for execution plan.
- [kimi_client.py Built + Caching Verified](/integrations/2026-05-19-kimi_client-py-built-caching-verified) — Unified Kimi client live at /home/hermes/lib/kimi_client.py. Caching verified: 308 tokens at $0.000056 (cached) vs $0.000195 (fresh) = 71% off on identical prompts.
- [Kimi Cost Optimization Master PRD](/decisions/2026-05-19-kimi-cost-optimization-master-prd) — Adopted Kimi context caching (75% off) + batch API (40% off). $11K-22K/year savings opportunity quantified.
- [Lane B Deploy Pipeline Proven Live](/deployments/2026-05-19-lane-b-deploy-pipeline-proven-live) — VPS → git push → GitHub → Base44 sync → POST /deploy succeeded end-to-end. First autonomous code change went live without human touchpoint.
- [Wiki Agent v1 deployed](/infrastructure/2026-05-19-wiki-agent-v1-deployed) — wiki_agent.py is live at /home/hermes/brain/wiki/. Single entry point for all major actions to publish to wiki + CHANGELOG + Slack.


## 2026-05-17 21:22 - Kimi K2.6 Master Reference
- Slug: `kimi-k2-6-master-reference` | Category: integrations | Goal: `research-kimi-docs-full-ingest`
- Summary: Auto-generated wiki page.
