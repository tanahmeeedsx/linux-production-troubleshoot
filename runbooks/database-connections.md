# Database Connection Exhaustion

## Symptoms
Applications report connection timeouts or errors such as too many clients. Confirm the database engine and deployment model before using engine-specific commands.

## PostgreSQL observation
```sql
SELECT state, count(*) FROM pg_stat_activity GROUP BY state ORDER BY count(*) DESC;
SHOW max_connections;
```

Run with an authorized account and avoid exposing query text or user data in shared logs.

## Diagnose
- Compare active/idle sessions with configured connection limits.
- Identify application instances and pool settings.
- Look for leaked connections, long transactions, idle-in-transaction sessions, or traffic spikes.
- Check database CPU, memory, locks, and connection establishment latency.

## Remediate
Prefer fixing pool sizing and connection lifecycle. Terminating sessions can interrupt transactions; do so only with owner approval and clear selection criteria. Do not raise limits without capacity review.

## Verify
Monitor connection counts, wait time, errors, and application latency after the change.
