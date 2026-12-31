# PostgreSQL Slow Query Triage

## Purpose
Investigate elevated query latency while avoiding disruptive database actions.

## 1. Establish the symptom
Capture affected application route, query time window, database instance, and whether latency affects reads, writes, or both. Correlate application traces with database metrics.

## 2. Inspect database activity
With an authorized read-only database role:
```sql
SELECT now(), pid, usename, state, wait_event_type, wait_event,
       clock_timestamp() - query_start AS query_age,
       left(query, 300) AS query_sample
FROM pg_stat_activity
WHERE state <> 'idle'
ORDER BY query_start;
```
Avoid collecting full query text if it may contain sensitive values.

## 3. Inspect query statistics
If `pg_stat_statements` is enabled and access is authorized:
```sql
SELECT calls, mean_exec_time, max_exec_time, rows,
       left(query, 300) AS query_sample
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 10;
```
Compare normalized query patterns and time windows rather than relying on one sample.

## 4. Examine plan and contention
Use `EXPLAIN` for a safe plan review. Run `EXPLAIN ANALYZE` only when execution is safe and approved because it executes the statement. Check locks, index usage, table growth, I/O latency, and recent schema or data changes.

## 5. Remediate and verify
Prefer an application/query fix or a reviewed index migration. Test on representative data, assess write overhead, and deploy through change control. Compare latency, rows scanned, and database load after the change.

**Safety:** Do not terminate sessions, run VACUUM FULL, or create indexes on production tables without impact analysis and approval.