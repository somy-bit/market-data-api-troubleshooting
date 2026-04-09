
# Troubleshooting API Failure Due to DNS Resolution Issues

## Problem

Client reports intermittent failure when calling market data API:

Error:
"ENOTFOUND api.provider.com"

---

## Hypotheses

- DNS resolution failure
- Incorrect DNS configuration
- Network connectivity issues
- Firewall blocking requests
- Temporary outage of DNS provider

---

## Investigation Steps

### 1. Reproduce Issue

Attempt API request:

```bash
curl https://api.provider.com

Result:

Intermittent failure

2. DNS Lookup Test
nslookup api.provider.com

Observation:

Occasional failure to resolve IP

3. Ping Test
ping api.provider.com

Observation:

  Packet loss / inconsistent response

4. Compare with Alternate Network
Switching network resolves issue → indicates local DNS problem

Resolution
Switch to reliable DNS (e.g., Google DNS 8.8.8.8)
Flush DNS cache
Add retry logic in application

Preventive Measures
Implement DNS fallback
Monitor API connectivity
