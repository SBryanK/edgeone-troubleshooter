# 🔍 EdgeOne Troubleshooter

A comprehensive, senior SRE-level diagnostic agent for **Tencent EdgeOne** — the Edge Security & Acceleration Platform.

When customers report issues (5xx errors, cache misses, slow performance, WAF false positives, redirect loops, or any unexpected behavior), this troubleshooter runs a **9-phase diagnostic pipeline** to systematically identify the root cause and recommend a fix.

## 🏗️ Architecture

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
└──────────────────────────────┬──────────────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────────────┐
│                     LOG ANALYSIS (Phase 6)                          │
│  Download logs → parse anomalies → pattern recognition → inference │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────────────┐
│               EDGE FUNCTION TRACING (Phase 7)                       │
│  Trace EF code → check runtime errors → analyze routing decisions  │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────────────┐
│                SECURITY POLICY REVIEW (Phase 8)                     │
│  WAF rules → rate limits → bot management → IP groups → token auth │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
┌──────────────────────────────▼──────────────────────────────────────┐
│                ROOT CAUSE ANALYSIS REPORT (Phase 9)                 │
│  Synthesize findings → diagnosis → evidence → fix → prevention     │
└─────────────────────────────────────────────────────────────────────┘
```

## 📁 Structure

```
edgeone-troubleshooter/
├── SKILL.md                          # Full skill definition — 9-phase diagnostic pipeline
├── AGENT.md                          # Agent behavior definition — SRE personality & protocol
├── references/
│   └── diagnostic-trees.md           # Visual decision trees for 5 common issue categories
└── README.md                         # This file
```

## 🚀 How to Use

### 1. As an AI Agent Skill

Load `SKILL.md` into any AI agent framework (OpenClaw, Codebuddy, etc.) to give the agent EdgeOne troubleshooting capabilities. The agent will follow the 9-phase pipeline automatically.

### 2. With the Decision Trees

Open `references/diagnostic-trees.md` for quick self-diagnosis flowcharts:

- **5xx Errors** — Maps each code (500, 502, 520-555, 545) to root cause
- **403 Forbidden** — Token auth → WAF → IP blocklist → COS PrivateAccess
- **Cache Issues** — Miss → Stale → Wrong content
- **Redirect Issues** — Loop → Wrong target → Missing redirect
- **Performance** — High TTFB → Slow download → Intermittent

### 3. Quick Diagnostic Commands

```bash
# Check zone & domain status
tccli teo DescribeZones --Filters '[{"Name":"zone-name","Values":["example.com"]}]' 2>&1; echo "EXIT_CODE:$?"

# Check DNS
dig +short CNAME www.example.com

# Check SSL certificate
echo | openssl s_client -connect www.example.com:443 -servername www.example.com 2>/dev/null | openssl x509 -noout -dates

# Quick HTTP test with timing
curl -o /dev/null -s -w "HTTP %{http_code} | TTFB: %{time_starttransfer}s | Total: %{time_total}s\n" https://www.example.com/
```

## 🔧 Prerequisites

- **`tccli`** — Tencent Cloud CLI, authenticated to the account that owns the EdgeOne zone
- **`curl`** — For HTTP testing
- **`dig`** — For DNS verification
- **`openssl`** — For SSL certificate inspection
- **`jq`** (optional) — For log analysis (JSON Lines parsing)

## 📊 Smart Symptom Routing

The troubleshooter doesn't blindly run all 9 phases. It prioritizes based on the reported symptom:

| Symptom | Priority Phases | Skipped |
|---------|----------------|---------|
| 5xx errors | 1 → 5 → 6 → 4 | SSL (unless 525) |
| 403 Forbidden | 8 → 4 → 1 | Origin |
| 418 Config Not Found | 1 → 2 | Most phases |
| Cache miss | 4 → 6 | DNS, SSL, Security |
| WAF false positive | 8 → 6 | DNS, SSL, Origin |
| Edge Function error (545) | 7 → 6 | DNS, SSL, Security |
| "Not working" (vague) | All phases | — |

## 📋 EdgeOne Status Code Quick Reference

| Code | Meaning | Layer |
|------|---------|-------|
| 418 | Config Not Found | DNS / Domain binding |
| 423 | Request Loop | Rule Engine / EF |
| 520-522 | Origin connection issues | Origin server |
| 523 | Origin DNS failure | Origin DNS |
| 524 | Origin response timeout | Origin performance |
| 525 | SSL handshake failure | Origin SSL |
| 545 | Edge Function error | Edge Function |
| 566 | WAF managed rules block | Security |
| 567 | Custom rules / rate limit | Security |
| 570 | Platform rate limit | Platform |

## 📚 Related Resources

- [EdgeOne Product Documentation](https://cloud.tencent.com/document/product/1552) (Chinese)
- [EdgeOne International Docs](https://www.tencentcloud.com/document/product/1145) (English)
- [EdgeOne Developer Portal](https://edgeone.ai/docs)
- [EdgeOne API Reference](https://cloud.tencent.com/document/api/1552)

## 📄 License

MIT
