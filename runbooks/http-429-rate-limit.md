# HTTP 429 Rate Limit

## Purpose
Triage HTTP 429 responses without disabling protections or amplifying traffic.

## 1. Confirm the response
```bash
curl -sS -D /tmp/headers.txt -o /tmp/body.txt https://example.com/endpoint
grep -iE 'HTTP/|retry-after|ratelimit|x-ratelimit' /tmp/headers.txt
```
Use an approved, low-volume request. Do not loop or load-test a production endpoint during an incident.

## 2. Identify the limiting layer
Determine whether the response comes from a CDN/WAF, reverse proxy, API gateway, application, or upstream provider. Correlate timestamp, request ID, route, client identity, and source IP with the relevant logs.

## 3. Inspect policy and traffic
- Check configured request limits, burst settings, and keying dimensions.
- Compare normal and peak request rates.
- Look for retries without backoff, duplicate jobs, abusive clients, or a recent deployment.
- Verify whether multiple users share one NAT address or API credential.

## 4. Mitigate safely
- Respect `Retry-After` when present.
- Add exponential backoff with jitter to clients and workers.
- Stop duplicate or runaway retry loops.
- Apply a narrow, approved limit adjustment only when legitimate demand is established.
- Keep WAF and abuse controls enabled; do not globally disable rate limiting.

## 5. Verify
Confirm legitimate requests recover, abusive traffic remains controlled, and 429 rates return to expected levels. Record the limiting layer, policy, time window, and any policy change.

**Safety:** Never publish API keys, authorization headers, or user identifiers in incident notes.