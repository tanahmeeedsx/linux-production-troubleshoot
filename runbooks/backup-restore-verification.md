# Backup Restore Verification

## Objective
Prove that a backup can be restored and meets recovery objectives.

## Before the drill
Obtain system/data owner approval. Select a non-production isolated target, identify the exact backup, encryption key access procedure, restore dependencies and expected RPO/RTO. Confirm enough capacity is available.

## Verify backup metadata
Record backup timestamp, source, size, checksum (if provided), encryption status, retention and job result. A successful backup job alone does not prove recoverability.

## Restore drill
Restore into an isolated environment using the documented procedure. Do not overwrite production data. Keep network access restricted to what the drill requires.

## Validate
Check filesystem/database consistency, application startup, representative records, permissions, ownership and dependency configuration. Measure actual restore duration and data recovery point.

## Evidence
Record operator, approval, start/end times, backup identifier, validation results, deviations and remediation owners.

## Safety
Never paste encryption keys or credentials into the report. Securely remove temporary restored data according to the approved retention process.