---
title: "kimi_client.py Built + Caching Verified"
date: 2026-05-19T03:23:25.060916+00:00
category: integrations
severity: success
actor: jarvis
slug: 2026-05-19-kimi_client-py-built-caching-verified
related_prd: jarvis/prd/kimi-cost-optimization-master-prd.md
---

# kimi_client.py Built + Caching Verified

**Date:** May 19, 2026 at 03:23 UTC  
**Actor:** `jarvis`  
**Severity:** ✅ success  
**Related PRD:** [jarvis/prd/kimi-cost-optimization-master-prd.md](jarvis/prd/kimi-cost-optimization-master-prd.md)  

## Summary
Unified Kimi client live at /home/hermes/lib/kimi_client.py. Caching verified: 308 tokens at $0.000056 (cached) vs $0.000195 (fresh) = 71% off on identical prompts.

## Details
chat() method with auto-cache friendly message structure. JSONL usage log at /home/hermes/data/kimi_usage.jsonl. Summary engine reports per-agent cost + cache hit rate. K2.6, K2.5, moonshot-v1-auto pricing tables baked in.

