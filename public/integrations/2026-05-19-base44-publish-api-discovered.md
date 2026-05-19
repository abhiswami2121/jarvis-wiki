---
title: "Base44 Publish API Discovered"
date: 2026-05-19T03:23:25.067939+00:00
category: integrations
severity: success
actor: jarvis
slug: 2026-05-19-base44-publish-api-discovered
---

# Base44 Publish API Discovered

**Date:** May 19, 2026 at 03:23 UTC  
**Actor:** `jarvis`  
**Severity:** ✅ success  

## Summary
POST /api/apps/{appId}/deploy with BASE44_API_KEY publishes prod. No browser/cookies needed. VNC/Playwright agent obsolete.

## Details
Endpoint: https://base44.app/api/apps/{appId}/deploy. Auth: api_key header. Body: empty {}. Returns 200, takes 60-120s on real app. /home/hermes/lib/base44_publish.py wraps this. Verified live publish to prod confirmed by Abhi.

