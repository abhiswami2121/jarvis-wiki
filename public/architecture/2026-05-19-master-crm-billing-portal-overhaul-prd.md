---
title: "Master CRM/Billing/Portal Overhaul PRD"
date: 2026-05-19T04:14:17.705600+00:00
category: architecture
severity: success
actor: jarvis+abhi
slug: 2026-05-19-master-crm-billing-portal-overhaul-prd
related_prd: jarvis/prd/crm-billing-portal-master-overhaul-may19.md
related_skills:
  - wiki-agent-usage.md
  - master-orchestrator-prd.md
  - billing-imperatives.md
---

# Master CRM/Billing/Portal Overhaul PRD

**Date:** May 19, 2026 at 04:14 UTC  
**Actor:** `jarvis+abhi`  
**Severity:** ✅ success  
**Related PRD:** [jarvis/prd/crm-billing-portal-master-overhaul-may19.md](jarvis/prd/crm-billing-portal-master-overhaul-may19.md)  

## Summary
Single source of truth merging 10 existing PRDs. 5-phase plan: P0 fires tonight, P1 payment matrix 24h, P2 Slack ingestion 48h, P3 Vercel sandbox 3-7d, P4 production promotion 7-14d, P5 autonomous next project 14d+. Trust model: MEDIATED — Jarvis plans+verifies, VPS executes. K2.6 grades every action. First perfect run earns AGI trust.

## Details
Comprehensive plan for fixing every CRM, billing, customer portal scenario. Includes payment scenario matrix (8 scenarios: in-CRM CVV, hosted link, reschedule, update card, cancel, refund, recovery, day zero), Slack channel ingestion expansion (recovery, support, admin, bug), Vercel sandbox build of AgentDashboard/CustomerProfile/MyPortal pages, MCP promotion to production. Replaces fragmented work across crm-customer-portal-clone-revamp, payment-orchestration-master, unified-billing-action-center, crm-agent-dashboard-overhaul, billing-link-cvv-failure-fix, customer-profile-ux-overhaul, nmi-hosted-payment-channels, pay-now-cit-sale-flow, agent-pain-points-comprehensive-fix, agent-action-capture PRDs.

