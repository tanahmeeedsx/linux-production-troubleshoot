# CI Pipeline Failure Triage

## Purpose
Classify a failed CI run before changing application code or pipeline configuration.

## 1. Capture run context
Record repository, branch, commit SHA, workflow, run URL, failing job/step, runner type, and whether the failure is reproducible. Compare with the last successful run.

## 2. Classify the failure
- Source/test failure: inspect test output and changed code.
- Dependency failure: inspect lockfiles, registry status, and cache behavior.
- Runner failure: inspect disk, memory, process limits, and runner image.
- Credential/permission failure: inspect secret presence and token scope without printing values.
- Network/service failure: check provider status and retry policy.
- Artifact/deployment failure: verify artifact identity and target environment.

## 3. Reproduce safely
Use the same pinned toolchain and dependency lockfile locally or in a disposable environment. Do not rerun a production deployment job merely to test a hypothesis.

## 4. Fix and verify
Make the smallest source-controlled correction. Rerun required checks and verify the exact commit SHA being tested. Keep deployment approval gates intact.

**Safety:** Never paste secrets into logs, workflow output, or issue comments. Do not bypass failing security or test gates to obtain a green badge.