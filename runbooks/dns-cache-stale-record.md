# Stale DNS Cache

## Purpose
Distinguish authoritative DNS changes from resolver, host, and application cache behavior.

## 1. Query multiple layers
```bash
dig example.com A
dig @1.1.1.1 example.com A
dig @8.8.8.8 example.com A
dig +trace example.com
```
Use resolvers approved for the environment. Compare answer, TTL, flags, and authoritative response.

## 2. Check local resolver state
```bash
resolvectl status
resolvectl query example.com
getent ahosts example.com
```
Applications may also cache DNS independently of the operating system.

## 3. Validate the change
Confirm the authoritative zone contains the intended record, serial/version is updated where applicable, and TTL behavior is understood. Check split-horizon DNS and VPN-specific resolvers.

## 4. Mitigate
Wait for valid TTL expiry when appropriate. Flush only the relevant local cache if authorized; restart an application only if its own cache cannot be refreshed safely. Do not repeatedly edit records to chase cached answers.

## 5. Verify
Re-query authoritative and recursive resolvers, then test the application from the affected network.

**Safety:** DNS propagation is not instantaneous. Preserve the previous record and rollback plan for critical changes.