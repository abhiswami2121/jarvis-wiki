---
title: "Kimi Cost Optimization Master PRD"
date: 2026-05-19T03:23:25.059002+00:00
category: decisions
severity: success
actor: jarvis
slug: 2026-05-19-kimi-cost-optimization-master-prd
related_prd: jarvis/prd/kimi-cost-optimization-master-prd.md
---

# Kimi Cost Optimization Master PRD

**Date:** May 19, 2026 at 03:23 UTC  
**Actor:** `jarvis`  
**Severity:** ✅ success  
**Related PRD:** [jarvis/prd/kimi-cost-optimization-master-prd.md](jarvis/prd/kimi-cost-optimization-master-prd.md)  

## Summary
Adopted Kimi context caching (75% off) + batch API (40% off). $11K-22K/year savings opportunity quantified.

## Details
Direct api.moonshot.ai endpoint (not OpenRouter) for cache support. All future agents go through /home/hermes/lib/kimi_client.py. Cache-friendly message structure: static system prompts FIRST, dynamic user last. Verified 71% cost savings on second identical call.

