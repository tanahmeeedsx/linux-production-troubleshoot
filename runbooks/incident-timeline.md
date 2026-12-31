# Incident Timeline Template

Use one consistent timezone (prefer UTC in shared incident records) and preserve original timestamps from logs.

| Timestamp (UTC) | Event / observation | Evidence or source | Action / owner |
|---|---|---|---|
| YYYY-MM-DD HH:MM:SS | Alert triggered | Monitoring link / alert ID | On-call |
| YYYY-MM-DD HH:MM:SS | User impact confirmed | Synthetic check / support report | Incident lead |
| YYYY-MM-DD HH:MM:SS | Hypothesis tested | Command output / dashboard | Responder |
| YYYY-MM-DD HH:MM:SS | Mitigation applied | Change / deployment reference | Change owner |
| YYYY-MM-DD HH:MM:SS | Recovery verified | Health check / error rate | Incident lead |

## Recording rules
- Separate facts from hypotheses.
- Record commands, outputs, dashboards, deployment IDs, and decisions.
- Note when impact starts and ends; do not infer times without evidence.
- Track customer impact without including secrets or personal data.
- Record unsuccessful actions as well as successful ones.
