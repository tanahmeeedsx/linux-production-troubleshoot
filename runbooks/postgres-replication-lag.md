# PostgreSQL Replication Lag

## Purpose
Diagnose standby lag and determine whether it is caused by WAL generation, transport, or replay.

## 1. Confirm topology and impact
Identify primary/standby roles, synchronous versus asynchronous configuration, replication slots, lag alert threshold, and user-visible impact. Do not assume every replica is safe to promote.

## 2. Check the primary
```sql
SELECT application_name, client_addr, state, sync_state,
       sent_lsn, write_lsn, flush_lsn, replay_lsn
FROM pg_stat_replication;
```
Check slot retention carefully:
```sql
SELECT slot_name, active, restart_lsn, wal_status
FROM pg_replication_slots;
```

## 3. Check the standby
```sql
SELECT pg_is_in_recovery(),
       now() - pg_last_xact_replay_timestamp() AS replay_delay;
SELECT pg_last_wal_receive_lsn(), pg_last_wal_replay_lsn();
```
A null replay timestamp can be normal on an idle primary; interpret it with LSN movement and workload.

## 4. Locate the bottleneck
- Receive LSN not advancing: inspect network, sender process, and primary load.
- Receive advances but replay stalls: inspect standby CPU, disk I/O, recovery conflicts, and logs.
- WAL retention grows: inspect inactive slots and archive health; never drop a slot without owner approval.

## 5. Recovery
Restore the failed network or storage dependency, then monitor LSN movement and lag. Rebuild a replica only with an approved backup/reseed plan.

**Safety:** Do not promote, rewind, drop replication slots, or delete WAL files as a quick fix. Record role, LSNs, and timeline before any failover action.