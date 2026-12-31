# SSH Host Key Verification

## Objective
Understand SSH host identity verification and safely investigate a changed host key warning.

## Inspect known host entries

```bash
ssh-keygen -F HOST
ssh-keygen -lf ~/.ssh/known_hosts
ssh -G HOST | grep -i -E 'hostname|port|userknownhostsfile|stricthostkeychecking'
```

Replace `HOST` with the expected hostname or IP.

## Verify server identity
Obtain the host-key fingerprint from an independent trusted channel, such as the server console or approved configuration management. On the server, an administrator can inspect public host-key fingerprints with:

```bash
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

The algorithm and filename may differ by host.

## Changed-key investigation
A changed key may result from a legitimate rebuild, address reuse, load-balancer change or a potential interception attempt. Confirm the change with the system owner before updating the client record.

## Safety
Never bypass the warning with `StrictHostKeyChecking=no` as a routine fix. Do not delete known-host records until identity is independently verified.

## Completion criteria
Record the old and independently verified fingerprints, confirmation source and reason for any approved key rotation.