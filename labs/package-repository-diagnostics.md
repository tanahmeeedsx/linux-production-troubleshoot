# Package Repository Diagnostics

## Objective
Diagnose APT repository, metadata and package-candidate issues without installing or upgrading packages.

## Inspect configured sources

```bash
apt-cache policy
grep -R --no-filename -E '^(deb |Types:|URIs:|Suites:|Components:)' /etc/apt/sources.list /etc/apt/sources.list.d 2>/dev/null
apt-cache policy PACKAGE
```

Replace `PACKAGE` with the affected package.

## If metadata refresh is approved
An `apt update` changes local package indexes and contacts configured repositories. Run it only when permitted by the host's change policy:

```bash
sudo apt update
```

Review errors, repository signatures, release metadata and DNS/connectivity separately.

## Diagnose
- No installation candidate: inspect enabled suites/components and package architecture.
- Signature failure: verify system time and repository signing configuration; never bypass signature checks.
- 404 or missing Release file: confirm the distribution codename and repository support.
- DNS or timeout: investigate network path separately.

## Safety
Do not use `trusted=yes`, disable signature verification, or add random third-party repositories to make an error disappear.

## Completion criteria
Identify whether the issue is repository configuration, trust, network, metadata or package availability.