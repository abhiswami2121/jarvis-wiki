---
title: "Dashboard auto-rebuild wired"
date: 2026-05-19T03:38:22.041211+00:00
category: infrastructure
severity: success
actor: jarvis
slug: 2026-05-19-dashboard-auto-rebuild-wired
related_prd: jarvis/prd/agentic-os-command-center-vercel-prd.md
---

# Dashboard auto-rebuild wired

**Date:** May 19, 2026 at 03:38 UTC  
**Actor:** `jarvis`  
**Severity:** ✅ success  
**Related PRD:** [jarvis/prd/agentic-os-command-center-vercel-prd.md](jarvis/prd/agentic-os-command-center-vercel-prd.md)  

## Summary
wiki_agent.py now regenerates index.html on every publish. Dashboard always fresh.

## Details
Hooks build_dashboard.py into the end of publish_wiki_entry(). Adds ~50ms latency, fully async-safe.

