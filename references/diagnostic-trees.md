# EdgeOne Troubleshooter — Diagnostic Decision Trees

Quick-reference decision trees for the most common EdgeOne issues.
Use these to rapidly narrow down root causes before running the full diagnostic pipeline.

---

## Decision Tree 1: HTTP 5xx Errors

```
Customer reports 5xx errors
│
├─ What specific 5xx code?
│  │
│  ├─ 500 Internal Server Error
│  │  └─ Check: Origin returning 500? (Phase 5)
│  │     ├─ Yes → Origin application error. Check origin logs.
│  │     └─ No → Check Rule Engine for construct-response rules (Phase 4)
│  │
│  ├─ 502 Bad Gateway
│  │  └─ Check: Origin health (Phase 5)
│  │     ├─ Origin also returning 502 → Origin backend is down
│  │     └─ Origin healthy → Check EF code (Phase 7), check origin timeout settings
│  │
│  ├─ 503 Service Unavailable
│  │  └─ Check: Zone status (Phase 1)
│  │     ├─ Zone paused → Resume zone
│  │     └─ Zone active → Origin overloaded (Phase 5)
│  │
│  ├─ 504 Gateway Timeout
│  │  └─ Check: Origin response time (Phase 5)
│  │     ├─ Origin slow (>30s) → Origin performance issue
│  │     └─ Origin fast → Check EdgeOne timeout config, check EF timeout
│  │
│  ├─ 520/550 (Origin Connection Reset)
│  │  └─ Origin sent RST after connection established
│  │     → Check origin server logs for forced disconnections
│  │     → Check origin firewall for EdgeOne IP ranges
│  │
│  ├─ 521/551 (Origin Refused Connection)
│  │  └─ Origin sent RST during TCP handshake
│  │     → Check origin port availability (80/443)
│  │     → Check origin firewall rules
│  │
│  ├─ 522/552 (Origin Connection Timeout)
│  │  └─ Origin did not respond during TCP handshake
│  │     → Check if origin server is running
│  │     → Check network path (traceroute)
│  │
│  ├─ 523/553 (Origin DNS Failure)
│  │  └─ Domain-based origin DNS lookup failed
│  │     → Verify origin domain DNS configuration
│  │     → Try IP-based origin as workaround
│  │
│  ├─ 524/554 (Origin Response Timeout)
│  │  └─ Connection OK but origin didn't respond in time
│  │     → Check origin load and processing latency
│  │     → Increase EdgeOne origin timeout if possible
│  │
│  ├─ 525/555 (SSL Handshake Failure)
│  │  └─ HTTPS origin SSL handshake failed
│  │     → Check origin SSL certificate validity
│  │     → Check origin port 443 is open
│  │     → Check TLS version compatibility
│  │
│  └─ 545 (Edge Function Error)
│     └─ EF runtime error
│        → Get EF source code and trace (Phase 7)
│        → Check for undefined variables, fetch errors
```

---

## Decision Tree 2: HTTP 403 Forbidden

```
Customer reports 403 Forbidden
│
├─ Is there an origin pull? (Check logs for origin request)
│  │
│  ├─ No origin pull (blocked at edge)
│  │  │
│  │  ├─ Check: Token authentication enabled? (Phase 4)
│  │  │  ├─ Yes → Request not properly signed
│  │  │  │  → Verify signing method (A/B/C/D)
│  │  │  │  → Check key, TTL, sign parameter
│  │  │  └─ No → Continue
│  │  │
│  │  ├─ Check: WAF/security rules (Phase 8)
│  │  │  ├─ 566 in logs → Managed WAF rules blocking
│  │  │  │  → Review managed rule logs, add exception
│  │  │  ├─ 567 in logs → Custom rules / rate limit / bot mgmt
│  │  │  │  → Review custom rule conditions
│  │  │  │  → Check rate limit thresholds
│  │  │  │  → Check bot management settings
│  │  │  └─ No security block → Continue
│  │  │
│  │  └─ Check: IP blocklist (Phase 8)
│  │     ├─ Client IP in blocklist → Remove from blocklist or whitelist
│  │     └─ Not in blocklist → Check geo-blocking rules
│  │
│  └─ Origin pull exists (403 from origin)
│     │
│     ├─ COS origin?
│     │  ├─ Yes → Check PrivateAccess setting
│     │  │  ├─ PrivateAccess: "off" → Set to "on" (EO-LRN-001)
│     │  │  └─ PrivateAccess: "on" → Check COS bucket policy
│     │  └─ No → Continue
│     │
│     └─ Check origin server auth requirements
│        → Missing auth headers?
│        → Wrong Host header? (Phase 4 - HostHeader action)
│        → IP-based access control on origin?
```

---

## Decision Tree 3: Cache Issues

```
Customer reports cache problems
│
├─ What type of cache issue?
│  │
│  ├─ Unexpected cache MISS
│  │  └─ Check: Cache rules (Phase 4)
│  │     ├─ NoCache action applied? → Remove or narrow condition
│  │     ├─ Cache TTL = 0? → Set appropriate TTL
│  │     ├─ Query string in cache key? → Check CacheKey config
│  │     ├─ Vary header from origin? → Origin sending Vary: *
│  │     └─ Check logs: EdgeCacheStatus field (Phase 6)
│  │        ├─ "dynamic" → Request treated as dynamic (POST, Set-Cookie, etc.)
│  │        ├─ "miss" → First request or cache expired
│  │        └─ "other" → Edge node issue
│  │
│  ├─ Stale content served
│  │  └─ Check: Cache TTL too long? (Phase 4)
│  │     ├─ Yes → Reduce TTL or purge cache
│  │     ├─ No → Check if purge was executed
│  │     │  └─ Purge task status via DescribePurgeTasks
│  │     └─ Check: IgnoreCacheControl setting
│  │        └─ "on" → Origin Cache-Control headers ignored
│  │
│  ├─ Wrong content served
│  │  └─ Check: Cache key configuration (Phase 4)
│  │     ├─ IgnoreCase: "on" → /Page and /page share cache
│  │     ├─ QueryString ignored → Different query params share cache
│  │     └─ Missing Vary handling → Different Accept-Encoding share cache
│  │
│  └─ Cache HIT but slow
│     └─ Check: Edge node location
│        ├─ Client far from nearest edge → Smart routing issue
│        └─ Edge node healthy → Check response size, compression
```

---

## Decision Tree 4: Redirect Issues

```
Customer reports redirect problems
│
├─ What type of redirect issue?
│  │
│  ├─ Redirect loop (423 or browser "too many redirects")
│  │  └─ Check: Rule Engine redirect rules (Phase 4)
│  │     ├─ HTTP→HTTPS redirect + origin also redirects → Double redirect
│  │     │  → Disable one of the redirects
│  │     ├─ AccessURLRedirect rules creating cycle → Fix rule conditions
│  │     └─ Edge Function fetch loop (Phase 7)
│  │        → EF fetching same URL → Add CDN-Loop check
│  │
│  ├─ Wrong redirect target
│  │  └─ Check: AccessURLRedirect action (Phase 4)
│  │     ├─ Wrong URLPath value → Fix the path
│  │     ├─ Wrong HostName → Fix hostname action
│  │     └─ Check: UpstreamFollowRedirect
│  │        → This follows ORIGIN redirects, not client redirects
│  │        → If confused with AccessURLRedirect, fix the action
│  │
│  └─ Missing redirect (should redirect but doesn't)
│     └─ Check: Rule condition (Phase 4)
│        ├─ Condition not matching → Fix condition variables/operators
│        ├─ Rule ordering → Higher-priority rule overriding
│        └─ Rule not deployed → Check rule deployment status
```

---

## Decision Tree 5: Performance Issues

```
Customer reports slow performance
│
├─ What is slow?
│  │
│  ├─ High TTFB (Time to First Byte)
│  │  └─ Check: Is it a cache HIT or MISS? (Phase 6)
│  │     ├─ Cache MISS → Origin is slow (Phase 5)
│  │     │  ├─ Origin response time high → Origin performance issue
│  │     │  └─ Origin fast → Edge processing delay
│  │     │     → Check EF execution time (Phase 7)
│  │     │     → Check Rule Engine complexity
│  │     └─ Cache HIT but still slow → Edge node issue
│  │        → Check edge node location
│  │        → Check if response is being compressed
│  │
│  ├─ Slow download speed
│  │  └─ Check: Response size and compression (Phase 6)
│  │     ├─ Large uncompressed responses → Enable Compression action
│  │     ├─ Many small requests → Check HTTP/2 multiplexing
│  │     └─ Geographic distance → Check acceleration area config
│  │
│  └─ Intermittent slowness
│     └─ Check: Time-based patterns (Phase 6)
│        ├─ Peak hours → Origin capacity issue
│        ├─ Random → Network path issue or origin instability
│        └─ Specific URLs → Backend endpoint performance
```

---

## Quick Diagnostic Commands

### Check zone and domain status
```bash
# Find zone
tccli teo DescribeZones --Filters '[{"Name":"zone-name","Values":["example.com"]}]' 2>&1; echo "EXIT_CODE:$?"

# Find domain with origin details
tccli teo DescribeAccelerationDomains --ZoneId zone-xxxxx --Filters '[{"Name":"domain-name","Values":["www.example.com"]}]' 2>&1; echo "EXIT_CODE:$?"
```

### Check DNS
```bash
# CNAME record
dig +short CNAME www.example.com

# Full resolution
dig www.example.com

# Check from multiple resolvers
dig @8.8.8.8 www.example.com +short
dig @1.1.1.1 www.example.com +short
```

### Check SSL
```bash
# Certificate details
curl -vI https://www.example.com 2>&1 | grep -E "SSL|certificate|subject|expire|issuer"

# Certificate expiry
echo | openssl s_client -connect www.example.com:443 -servername www.example.com 2>/dev/null | openssl x509 -noout -dates
```

### Check origin health (last 1 hour)
```bash
# Origin status code distribution
tccli teo DescribeTimingL7OriginPullData \
  --ZoneIds '["*"]' \
  --StartTime "$(date -u -v-1H +%Y-%m-%dT%H:%M:%SZ)" \
  --EndTime "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  --MetricNames '["l7Flow_request_hy"]' \
  --DimensionName origin-status-code-category \
  --Interval hour \
  --Filters '[{"Key":"domain","Operator":"equals","Value":["www.example.com"]}]' \
  2>&1; echo "EXIT_CODE:$?"
```

### Quick HTTP test
```bash
# Test with verbose output
curl -vI -H "Host: www.example.com" https://www.example.com/ 2>&1

# Test specific path
curl -sI https://www.example.com/api/health 2>&1 | head -20

# Test with timing
curl -o /dev/null -s -w "HTTP %{http_code} | TTFB: %{time_starttransfer}s | Total: %{time_total}s\n" https://www.example.com/
```
