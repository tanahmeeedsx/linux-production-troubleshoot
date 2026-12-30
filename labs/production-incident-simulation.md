# Production Incident Simulation

**Date:** 2026-12-30

## Scenario
A simulated report says the local website is unavailable. Perform a read-only first-response check.

## Investigation
1. `systemctl is-active nginx` returned `active`.
2. A local HTTP request to `http://127.0.0.1/` returned **HTTP 200**.
3. Measured response time was approximately **0.0144 seconds**.

## Outcome
The incident could not be reproduced: Nginx was running and the local endpoint responded successfully. No restart, configuration edit, or other recovery action was justified.

## Operational lesson
Check service state and an actual application response before restarting services. A running process alone does not prove that the application is serving requests.
