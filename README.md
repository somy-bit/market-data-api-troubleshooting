# market-data-api-troubleshooting
Troubleshooting stale data issues in real-time market data APIs


# Troubleshooting Stale Data in a Market Data API

## Problem
A client reports that stock prices returned from an API are delayed by 2–5 minutes, impacting real-time decision-making.

---

## Hypotheses

- API provider latency
- CDN or server-side caching
- Client-side caching
- Incorrect timestamp handling
- Network latency or DNS delays
- Rate limiting fallback responses

---

## Investigation Steps

### 1. Verify API Response
- Inspect timestamps in API response
- Compare with real-time data (e.g., Yahoo Finance)

### 2. Reproduce Issue
- Use Postman or curl to call API repeatedly
- Log response times and data

### 3. Check Caching Behavior
- Add headers:
Cache-Control: no-cache

- Observe if data updates

### 4. Network Diagnostics
- Check latency (ping conceptually)
- Evaluate DNS resolution delays

### 5. Client-Side Validation
- Ensure frontend is not caching old responses
- Compare browser vs backend fetch results

---

## Root Cause (Simulated)

CDN caching stale responses due to misconfigured cache headers.

---

## Resolution

- Update cache headers to prevent stale responses
- Implement timestamp validation in API responses
- Force fresh fetch when stale data detected

---

## Preventive Measures

- Monitor timestamp drift
- Set alerts for delayed data
- Log API latency
- Implement fallback data sources

---

## Example Code (Node.js)

```javascript
fetch("https://finnhub.io/api/v1/quote?symbol=AAPL&token=d7c033hr01quh9fc129gd7c033hr01quh9fc12a0")
.then(res => res.json())
.then(data => {
    console.log("Current Price:", data.c);
    console.log("Timestamp:", new Date(data.t * 1000));
});

### API Response Sample

```json
{
  "c": 260.83,
  "t": 1775764117
}

Converted Timestamp
API Timestamp: 1775764117
Converted: 2026-04-08 14:08:37 UTC
System Time at Request
Local Time: 2026-04-08 14:12:10 UTC
Observed Issue
Data delay: ~3 minutes behind real-time market data


Analysis

The discrepancy between API timestamp and system time indicates stale data being served.

Possible causes:

CDN caching old responses
API provider delay
Network latency
Rate-limited fallback data


Debugging Actions Taken
Repeated API calls every 10 seconds → timestamp remained unchanged
Added cache-bypass headers → no improvement
Compared with live market data → confirmed delay
