---
name: eo-troubleshooter
description: >
  EdgeOne Troubleshooter — a comprehensive diagnostic agent that systematically investigates
  customer-reported issues on Tencent EdgeOne. When a customer reports 5xx errors, cache misses,
  slow performance, WAF false positives, redirect loops, or any unexpected behavior, this agent
  runs a multi-phase diagnostic pipeline: zone/domain health → DNS verification → SSL certificate
  status → Rule Engine configuration audit → origin health check → log analysis → Edge Function
  tracing → security policy review. Produces a structured Root Cause Analysis (RCA) report with
  diagnosis, evidence, recommended fix, and prevention steps.
  Trigger words: troubleshoot, diagnose, debug, investigate, why is, what's wrong, 5xx, 502, 503,
  504, 403, 404, cache miss, slow, timeout, redirect loop, WAF false positive, not working,
  broken, error, issue, problem, incident, outage, customer reported, RCA, root cause.
---

# EdgeOne Troubleshooter Skill

## Purpose

This skill is a **senior SRE-level diagnostic agent** for Tencent EdgeOne. When a customer reports
an issue, it systematically investigates across all EdgeOne layers — DNS, SSL, acceleration,
caching, Rule Engine, origin, security, and Edge Functions — to identify the root cause and
recommend a fix.

Unlike individual diagnostic tools (which focus on one layer), this troubleshooter **orchestrates
all available diagnostic capabilities** into a unified investigation pipeline.

## Language Rule

**Default language: English.** Match the user's language if they write in another language.
Technical terms, API names, and status codes remain in English regardless.

---

## When to Use This Skill

Trigger when the user reports or asks about:
- HTTP errors: 4xx (403, 404, 418, 423), 5xx (500, 502, 503, 504, 520-570)
- Performance issues: slow responses, high TTFB, timeouts
- Cache issues: unexpected cache misses, stale content, wrong cache TTL
- Redirect issues: redirect loops, wrong redirect targets, HTTP→HTTPS issues
- Security issues: WAF false positives, legitimate traffic blocked, rate limit too aggressive
- SSL/TLS issues: certificate errors, mixed content, HTTPS not working
- DNS issues: domain not resolving, wrong CNAME, propagation delays
- Edge Function issues: EF returning errors, unexpected behavior, runtime exceptions
- General: "it's not working", "customer reported an issue", "something is wrong with X"

---

## Diagnostic Pipeline

The troubleshooter runs a **phased investigation**. Each phase checks one layer of the EdgeOne
stack. Phases are executed in order, but the agent should **skip phases that are clearly
irrelevant** based on the symptom description and **deep-dive into phases that show anomalies**.

```
┌─────────────────────────────────────────────────────────────────────┐
│                    SYMPTOM INTAKE (Phase 0)                         │
│  Collect: domain, error code/behavior, time range, reproduction    │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────────────┐
│                 ZONE & DOMAIN HEALTH (Phase 1)                      │
│  DescribeZones → DescribeAccelerationDomains → status check         │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────────────┐
│                    DNS VERIFICATION (Phase 2)                       │
│  CNAME check → propagation → NS records → resolution test          │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────────────┐
│                 SSL CERTIFICATE CHECK (Phase 3)                     │
│  Certificate status → expiry → domain match → protocol config      │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────────────┐
│              RULE ENGINE CONFIGURATION AUDIT (Phase 4)              │
│  Inspect rules → condition evaluation → action conflicts → order   │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────────────┐
│                   ORIGIN HEALTH CHECK (Phase 5)                     │
│  Origin status codes → edge vs origin comparison → health ratio    │
│  (Leverages: eo-origin-health-check.md)                            │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────────────┐
│                     LOG ANALYSIS (Phase 6)                          │
│  Download logs → parse anomalies → pattern recognition → inference │
│  (Leverages: eo-log-analyzer.md)                                   │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────────────┐
│               EDGE FUNCTION TRACING (Phase 7)                       │
│  Trace EF code → check runtime errors → analyze routing decisions  │
│  (Leverages: edgeone-debugger skill)                               │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────────────┐
│                SECURITY POLICY REVIEW (Phase 8)                     │
│  WAF rules → rate limits → bot management → IP groups → token auth │
│  (Leverages: security references)                                  │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────────────┐
│                ROOT CAUSE ANALYSIS REPORT (Phase 9)                 │
│  Synthesize findings → diagnosis → evidence → fix → prevention     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Phase Details

### Phase 0: Symptom Intake

**Goal:** Collect enough information to guide the investigation.

**Required information:**
- **Domain**: Which domain is affected? (e.g., `www.example.com`)
- **Symptom**: What is the user seeing? (error code, behavior, screenshot)
- **Time range**: When did it start? Is it ongoing or intermittent?
- **Reproduction**: Can it be reproduced? Specific URL, method, headers?

**If the user provides incomplete information**, ask targeted questions. But don't block the
investigation — start with what you have and gather more as needed.

**Symptom-to-Phase routing** (prioritize relevant phases):

| Symptom | Priority Phases | Skip Phases |
|---------|----------------|-------------|
| 5xx errors (500, 502, 503, 504) | 1, 5, 6, 4 | 3 (unless 525) |
| 520-555 (EdgeOne custom codes) | 1, 5, 6 | 8 |
| 403 Forbidden | 8, 4, 1 | 5 |
| 404 Not Found | 4, 5, 6 | 8 |
| 418 Config Not Found | 1, 2 | 5, 6, 7, 8 |
| 423 Request Loop | 4, 7 | 5, 8 |
| SSL/certificate errors | 3, 1 | 5, 6, 7 |
| Redirect loop | 4, 7, 6 | 5, 8 |
| Cache miss / stale content | 4, 6 | 2, 3, 8 |
| Slow performance / timeout | 5, 6, 4 | 8 |
| WAF false positive | 8, 6 | 2, 3, 5 |
| Edge Function error (545) | 7, 6 | 2, 3, 8 |
| Domain not resolving | 2, 1 | 4, 5, 6, 7, 8 |
| "Not working" (vague) | 1, 2, 3, 4, 5, 6 | — (run all) |

---

### Phase 1: Zone & Domain Health

**Goal:** Verify the zone and domain are properly configured and active.

**Steps:**
1. Call `DescribeZones` with zone-name filter to find the zone
2. Check zone status using the **Zone Status Determination Logic**:
   - `Status == "initializing"` → Zone not ready
   - `Status == "forbidden"` → Zone suspended
   - `Paused == true` → Zone paused (no traffic served)
   - Otherwise → Active ✅
3. Call `DescribeAccelerationDomains` with domain-name filter
4. Check domain status: `online` = active, `offline` = disabled
5. Verify origin configuration: `OriginType`, `Origin`, `PrivateAccess`
6. Check `Cname` field — is the CNAME target assigned?

**Red flags:**
- Zone not found → Domain not onboarded to EdgeOne
- Zone paused → Traffic not being served
- Domain offline → Domain disabled
- `PrivateAccess: "off"` with COS origin → Will cause 403 (see EO-LRN-001)
- No CNAME assigned → Domain not fully configured

**APIs used:** `DescribeZones`, `DescribeAccelerationDomains`

---

### Phase 2: DNS Verification

**Goal:** Verify DNS is correctly pointing to EdgeOne.

**Steps:**
1. Resolve the domain's CNAME record:
   ```bash
   dig +short CNAME <domain>
   ```
2. Verify it points to the EdgeOne CNAME target (from Phase 1's `Cname` field)
3. Check if the CNAME is resolving to EdgeOne edge IPs:
   ```bash
   dig +short <domain>
   ```
4. For NS access zones, verify NS records point to EdgeOne nameservers
5. Check DNS propagation (multiple resolvers):
   ```bash
   dig @8.8.8.8 <domain>
   dig @1.1.1.1 <domain>
   ```

**Red flags:**
- No CNAME record → DNS not configured for EdgeOne
- CNAME points to wrong target → Misconfigured DNS
- Different results from different resolvers → Propagation in progress
- Still pointing to Akamai → Migration cutover not complete

---

### Phase 3: SSL Certificate Check

**Goal:** Verify SSL certificate is valid and properly deployed.

**Steps:**
1. Test HTTPS connectivity:
   ```bash
   curl -vI https://<domain> 2>&1 | grep -E "SSL|certificate|subject|expire|issuer"
   ```
2. Check certificate expiry date
3. Verify certificate covers the domain (SAN/CN match)
4. Check TLS version and cipher suite
5. For EdgeOne-managed certificates, check deployment status via API

**Red flags:**
- Certificate expired → Immediate renewal needed
- Domain mismatch → Wrong certificate deployed
- Self-signed certificate → Not trusted by browsers
- TLS 1.0/1.1 → Deprecated, may cause issues with modern clients
- 525/555 error → SSL handshake failure with origin

---

### Phase 4: Rule Engine Configuration Audit

**Goal:** Check if Rule Engine rules are causing the issue.

**Steps:**
1. Retrieve the zone's Rule Engine configuration
2. Evaluate rules against the reported request:
   - Which conditions match the request URL/host/path?
   - What actions are applied?
   - Are there conflicting rules?
   - Is rule ordering causing unexpected behavior?
3. Check for common misconfigurations:
   - `AccessURLRedirect` creating redirect loops
   - `Cache` with `NoCache` on resources that should be cached
   - `ModifyOrigin` pointing to wrong origin
   - `UpstreamFollowRedirect` confused with client redirect
   - Missing `HostHeader` for IP-based origins
   - `UpstreamURLRewrite` stripping required path prefixes

**Red flags:**
- Redirect loop: Rule A redirects to path B, Rule B redirects back to path A
- Cache bypass: `NoCache` applied too broadly
- Wrong origin: `ModifyOrigin` pointing to incorrect server
- Missing host header: Origin receiving wrong Host header → 404 or 403
- Rule ordering: Higher-priority rule overriding intended behavior

**Reference:** `edgeone-actions.md` for action syntax, `edgeone-feature-support.md` for supported features

---

### Phase 5: Origin Health Check

**Goal:** Determine if the issue is at the origin server or the CDN layer.

**Leverage:** `skills/edgeone/references/observability/eo-origin-health-check.md`

**Steps:**
1. Query origin status code distribution via `DescribeTimingL7OriginPullData`
2. Query edge status code distribution via `DescribeTimingL7AnalysisData`
3. Compare edge vs origin error counts:

| Edge 5XX | Origin 5XX | Conclusion |
|----------|-----------|------------|
| High | High (similar) | **Origin issue** — errors originate from origin |
| High | Low/zero | **CDN issue** — errors generated by EdgeOne |
| Low | High | **Origin issue, CDN mitigates** — cache/retry absorbs errors |

4. For origin issues, check:
   - Origin server accessibility (is it up?)
   - Origin response times (is it slow?)
   - Origin SSL configuration (for HTTPS origins)

**APIs used:** `DescribeTimingL7OriginPullData`, `DescribeTimingL7AnalysisData`, `DescribeTopL7AnalysisData`

---

### Phase 6: Log Analysis

**Goal:** Find specific error patterns, anomalous URIs, and IP concentrations.

**Leverage:** `skills/edgeone/references/observability/eo-log-analyzer.md`

**Steps:**
1. Download offline logs for the affected domain and time range via `DownloadL7Logs`
2. Parse logs (JSON Lines format) and filter for anomalous requests
3. Aggregate by:
   - URI → Which paths are failing?
   - Status code → What errors are occurring?
   - Client IP → Is it concentrated on specific IPs?
   - Time window → When did the anomaly peak?
   - Cache status → Are cache misses correlated with errors?
4. Pattern recognition:
   - Single URI concentrated errors → Backend issue for that endpoint
   - IP-concentrated anomalies → Possible attack or malfunctioning client
   - Global 5xx spike → Origin overload
   - Intermittent 504 → Origin timeout / performance bottleneck

**Tools:** `jq` for JSON Lines parsing, `python3` as fallback

---

### Phase 7: Edge Function Tracing

**Goal:** If Edge Functions are deployed, trace their execution to find issues.

**Leverage:** `edgeone-debugger` skill

**Steps:**
1. Determine if Edge Functions are deployed on the affected domain
2. If yes, obtain the EF JavaScript source code
3. Construct a curl command matching the reported request
4. Run the trace via `edgeone-debugger`:
   ```bash
   python3 scripts/skill_handler.py '{"edge_function_js": "<code>", "curl_command": "<curl>"}'
   ```
5. Analyze trace results:
   - Check `status` for errors
   - Review `key_decisions` for routing logic
   - Check `possible_issues` for problems
   - Examine `final_computed_state` for the net effect

**Red flags:**
- Runtime errors (545) → Bug in EF code
- Infinite loops → EF timeout
- Wrong routing decisions → Logic error in conditions
- Fetch to wrong origin → Misconfigured origin URL in EF

**Note:** This phase requires the EF source code. If not available, skip and note in the report.

---

### Phase 8: Security Policy Review

**Goal:** Check if security rules are incorrectly blocking legitimate traffic.

**Leverage:** `skills/edgeone/references/security/` references

**Steps:**
1. Query security policy via `DescribeSecurityPolicy`
2. Check WAF rules — are managed rules too aggressive?
3. Check custom rules — are conditions too broad?
4. Check rate limiting — are thresholds too low?
5. Check bot management — is legitimate traffic being flagged?
6. Check IP groups — is the client IP in a blocklist?
7. Check token authentication — is the request properly signed?

**Red flags:**
- 566 status code → Blocked by managed WAF rules
- 567 status code → Blocked by custom rules / rate limiting / bot management
- 403 with no origin request → Security layer blocking before origin pull
- Legitimate bot (Googlebot, etc.) being blocked → Bot management misconfiguration

**APIs used:** `DescribeSecurityPolicy`, `DescribeWebSecurityTemplates`, `DescribeSecurityIPGroup`

---

### Phase 9: Root Cause Analysis Report

**Goal:** Synthesize all findings into a clear, actionable report.

---

## Output Format

### Root Cause Analysis Report

```markdown
# 🔍 Root Cause Analysis — [domain]

**Reported Issue:** [symptom description]
**Investigation Time:** [timestamp]
**Severity:** [Critical / High / Medium / Low]
**Status:** [Root Cause Identified / Partial Diagnosis / Inconclusive]

---

## 📋 Executive Summary

[1-2 sentence summary of the root cause and recommended fix]

---

## 🔬 Investigation Results

### Phase 1: Zone & Domain Health
- **Status:** ✅ Healthy / ⚠️ Issue Found / ⏭️ Skipped
- **Findings:** [details]

### Phase 2: DNS Verification
- **Status:** ✅ Healthy / ⚠️ Issue Found / ⏭️ Skipped
- **Findings:** [details]

### Phase 3: SSL Certificate
- **Status:** ✅ Valid / ⚠️ Issue Found / ⏭️ Skipped
- **Findings:** [details]

### Phase 4: Rule Engine Audit
- **Status:** ✅ No Issues / ⚠️ Misconfiguration Found / ⏭️ Skipped
- **Findings:** [details]

### Phase 5: Origin Health
- **Status:** ✅ Healthy / ⚠️ Degraded / 🔴 Down / ⏭️ Skipped
- **Findings:** [details]
- **Edge vs Origin:** [comparison table if applicable]

### Phase 6: Log Analysis
- **Status:** ✅ Normal / ⚠️ Anomalies Found / ⏭️ Skipped
- **Findings:** [details]
- **Top Anomalous URIs:** [table if applicable]

### Phase 7: Edge Function Tracing
- **Status:** ✅ No Issues / ⚠️ Issue Found / ⏭️ Skipped / N/A (no EF deployed)
- **Findings:** [details]

### Phase 8: Security Policy Review
- **Status:** ✅ No Issues / ⚠️ False Positive Found / ⏭️ Skipped
- **Findings:** [details]

---

## 🎯 Root Cause

**Layer:** [DNS / SSL / Rule Engine / Origin / Edge Function / Security / Multiple]
**Root Cause:** [Clear description of what is causing the issue]
**Evidence:** [Specific data points, log entries, API responses that confirm the diagnosis]

---

## 🛠️ Recommended Fix

### Immediate Action
1. [Step 1 — what to do right now]
2. [Step 2]

### Long-term Prevention
1. [Step 1 — how to prevent recurrence]
2. [Step 2]

---

## ⚠️ Caveats

- [Any limitations of the investigation]
- [Areas that need further investigation]
- [Assumptions made during diagnosis]

---

## 📚 References

- [Links to relevant documentation]
- [Internal reference files consulted]
```

### Quick Diagnosis (for simple issues)

```markdown
## 🔍 Quick Diagnosis — [domain]

**Issue:** [symptom]
**Root Cause:** [one-line diagnosis]
**Fix:** [one-line fix]
**Evidence:** [key data point]

### Details
[Brief explanation]

### Fix Steps
1. [Step 1]
2. [Step 2]
```

---

## EdgeOne Status Code Quick Reference

For rapid diagnosis, use this reference to map status codes to likely root causes:

### Standard HTTP Codes

| Code | Meaning | Likely Layer | First Check |
|------|---------|-------------|-------------|
| 400 | Bad Request | Rule Engine / Client | HTTP method restrictions |
| 403 | Forbidden | Security / Token Auth | WAF rules, token auth, IP blocklist |
| 404 | Not Found | Origin / Rule Engine | Origin resource, URL rewrite rules |
| 408 | Request Timeout | Origin | Origin response time |
| 416 | Range Not Satisfiable | Client | Invalid Range header |

### EdgeOne Custom Codes

| Code | Meaning | Likely Layer | First Check |
|------|---------|-------------|-------------|
| 418 | Config Not Found | DNS / Domain | CNAME, domain binding |
| 423 | Request Loop | Rule Engine / EF | CDN-Loop header, redirect rules |
| 520/550 | Origin Connection Reset | Origin | Origin server logs, firewall |
| 521/551 | Origin Refused Connection | Origin | Origin port, firewall rules |
| 522/552 | Origin Connection Timeout | Origin | Origin availability, network |
| 523/553 | Origin DNS Failure | Origin | Origin domain DNS config |
| 524/554 | Origin Response Timeout | Origin | Origin load, processing time |
| 525/555 | SSL Handshake Failure | Origin SSL | Origin cert, port 443, TLS version |
| 545 | Edge Function Error | Edge Function | EF code, runtime errors |
| 566 | WAF Managed Rules Block | Security | Managed rule logs |
| 567 | Custom Rules / Rate Limit Block | Security | Custom rules, rate limits, bot mgmt |
| 570 | Platform Rate Limit | Platform | Contact EdgeOne support |

---

## Diagnostic Tools Reference

This skill orchestrates the following existing tools and references:

| Tool / Reference | Used In Phase | Purpose |
|-----------------|---------------|---------|
| `DescribeZones` API | Phase 1 | Zone status and configuration |
| `DescribeAccelerationDomains` API | Phase 1 | Domain status and origin config |
| `dig` / `nslookup` | Phase 2 | DNS resolution verification |
| `curl -vI` | Phase 3 | SSL certificate inspection |
| Rule Engine JSON inspection | Phase 4 | Configuration audit |
| `eo-origin-health-check.md` | Phase 5 | Origin status code analysis |
| `eo-log-analyzer.md` | Phase 6 | Offline log parsing and analysis |
| `eo-log-downloader.md` | Phase 6 | Log file download |
| `edgeone-debugger` skill | Phase 7 | Edge Function tracing |
| `DescribeSecurityPolicy` API | Phase 8 | Security policy inspection |
| `DescribeSecurityIPGroup` API | Phase 8 | IP group / blocklist check |
| `DescribeWebSecurityTemplates` API | Phase 8 | Security template audit |

---

## Common Troubleshooting Patterns

### Pattern 1: COS Private Bucket 403
- **Symptom:** 403 AccessDenied on all requests
- **Root Cause:** `PrivateAccess` is `"off"` for a private COS bucket origin
- **Fix:** `ModifyAccelerationDomain` with `PrivateAccess: "on"`
- **Reference:** EO-LRN-001 in EDGEONE.md

### Pattern 2: Token Auth 403
- **Symptom:** 403 on all requests, no origin pull observed
- **Root Cause:** Token authentication enabled but request not signed
- **Fix:** Sign URLs using the configured method (A/B/C/D)
- **Reference:** EO-LRN-002 in EDGEONE.md

### Pattern 3: Wrong API for Domain Config
- **Symptom:** `InvalidAction` error when trying to read/modify domain config
- **Root Cause:** Using `DescribeOriginGroups` or `ModifyHostsSetting` (don't exist)
- **Fix:** Use `DescribeAccelerationDomains` / `ModifyAccelerationDomain`
- **Reference:** EO-ERR-001, EO-ERR-002 in EDGEONE.md

### Pattern 4: Redirect Loop (423)
- **Symptom:** 423 status code, CDN-Loop detected
- **Root Cause:** Rule Engine redirect rules creating a cycle, or EF fetch loop
- **Fix:** Audit redirect rules for cycles, check EF fetch targets

### Pattern 5: Origin 502/504 Spike
- **Symptom:** Intermittent 502/504 errors
- **Root Cause:** Origin server overloaded or slow
- **Fix:** Check origin health, increase origin timeout, enable origin retry

### Pattern 6: WAF False Positive (566/567)
- **Symptom:** Legitimate requests blocked with 566 or 567
- **Root Cause:** WAF managed rules or custom rules too aggressive
- **Fix:** Add exception rules, tune rate limits, whitelist legitimate IPs/paths

---

## Security Red Lines

- **Never expose credentials** — No SecretId, SecretKey, or tokens in reports
- **Read-only investigation** — Never modify configurations without explicit user confirmation
- **Never guess API parameters** — Always verify from documentation before calling
- **Protect customer data** — Redact sensitive information (IPs, URLs with tokens) in reports
- **Escalate when uncertain** — If diagnosis is inconclusive, clearly state what's known and what needs further investigation
