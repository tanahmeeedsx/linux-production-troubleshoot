# TCP Port Connectivity

## Objective
Determine whether a service is listening locally and whether a TCP connection can reach it.

## Local inspection

```bash
ss -lntup
ss -lnt
sudo lsof -i -P -n
```

Use `sudo` only when process details are needed and permitted.

## Test a known endpoint

```bash
nc -vz -w 3 127.0.0.1 22
curl -v --connect-timeout 3 http://127.0.0.1:80/
```

Replace the example ports with an approved service and destination. Do not scan networks or systems outside your authorization.

## Interpret results
- No listener: inspect the service unit and application bind address.
- Listener on loopback only: remote clients cannot connect through that socket.
- Connection refused: host was reachable but no accepting listener or an active reject occurred.
- Timeout: investigate routing, filtering, security groups and packet loss.
- TCP connects but HTTP fails: move to application protocol and logs.

## Evidence
Record destination, port, source host, timestamp, command, result and relevant listener address.

## Safety
Avoid broad port scans and firewall changes. A successful local connection does not prove remote reachability.

## Completion criteria
Identify the failing layer without changing host or network policy.