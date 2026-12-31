# Backup Restore Drill

A backup is not proven until a restore has been tested. Perform drills in an isolated, approved environment.

## Plan
- Identify the data, owner, recovery point objective (RPO), and recovery time objective (RTO).
- Confirm backup timestamp, encryption, retention, and access permissions.
- Choose a non-production restore target with enough capacity.
- Record the expected checksums or application-level validation.

## Restore
Use the backup system's documented restore command. Never overwrite production data during a drill. Protect credentials and encryption keys.

## Validate
- Confirm files, metadata, ownership, and permissions.
- Run database integrity or application consistency checks as appropriate.
- Start the application against the restored copy only.
- Measure elapsed restore time and data-loss window.

## Closeout
Record pass/fail, gaps, corrective actions, and the next drill date. A successful backup job alone is not a restore test.
