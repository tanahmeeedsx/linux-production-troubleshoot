# Nginx Failure Simulation and Recovery

## Objective

Practice a controlled Nginx configuration failure, identify the root cause, recover from a known-good backup, and verify that the service continues to work.

This lab deliberately introduced an invalid listening port in the enabled Nginx site configuration. The service was not reloaded or restarted while the invalid configuration was present.

## Safety and scope

- Service: `nginx.service`
- Configuration: `/etc/nginx/sites-available/default`
- Enabled site: `/etc/nginx/sites-enabled/default` (symlink to the available site)
- Backup: `/tmp/nginx-default.backup`
- Temporary failure copy: `/tmp/nginx-default-failure`
- Failure: invalid port `99999` in a `listen` directive

The backup was made before changing the configuration. The backup command used `cp -L` to copy the symlink target as a regular file rather than preserving the symlink itself.

## 1. Create and verify a backup

```bash
sudo cp -L /etc/nginx/sites-enabled/default /tmp/nginx-default.backup
ls -l /tmp/nginx-default.backup
file /tmp/nginx-default.backup
```

Observed:

- Regular file, not a symlink
- Owner: `root`
- Size: 2412 bytes
- File type: ASCII text

**Lesson:** When backing up a symlinked configuration, decide whether the goal is to preserve the link or copy the actual target. Here, `cp -L` captured the target file contents for rollback.

## 2. Inspect the active site configuration

```bash
sudo grep -nE 'server \\{|listen|server_name|root|index|location' \
  /etc/nginx/sites-available/default
```

Relevant original directives included:

```nginx
listen 80 default_server;
listen [::]:80 default_server;
root /var/www/html;
server_name _;
```

## 3. Prepare a temporary failure copy

```bash
sudo cp /etc/nginx/sites-available/default /tmp/nginx-default-failure
sudo sed -i 's/listen 80 default_server;/listen 99999 default_server;/' \
  /tmp/nginx-default-failure
grep -n 'listen' /tmp/nginx-default-failure | head
```

The temporary copy showed `listen 99999 default_server;`. This step alone did not affect the active Nginx configuration.

## 4. Inject the controlled failure

For this lab, the same invalid directive was then introduced into the enabled site's target configuration:

```bash
sudo sed -i 's/listen 80 default_server;/listen 99999 default_server;/' \
  /etc/nginx/sites-available/default
sudo nginx -t
```

Observed error:

```text
[emerg] invalid port in "99999" of the "listen" directive
nginx: configuration file /etc/nginx/nginx.conf test failed
```

**Root cause:** Port `99999` is outside the valid TCP/UDP port range (0–65535), so Nginx rejected the configuration.

**Safety detail:** Nginx was not reloaded or restarted while the invalid configuration was on disk. The already-running workers continued using the previously loaded configuration. A reload/restart attempt with the invalid configuration could fail and must not be treated as a safe step.

## 5. Recover from the verified backup

```bash
sudo cp /tmp/nginx-default.backup /etc/nginx/sites-available/default
sudo nginx -t
```

Observed after restore:

```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

The configuration was valid again.

## 6. Verify service and HTTP behavior

```bash
sudo systemctl status nginx --no-pager
curl -I http://localhost
```

Observed:

- `nginx.service` remained `active (running)`.
- Nginx master and worker processes were running.
- HTTP response was `HTTP/1.1 200 OK`.
- The default page was still served successfully.

No reload or restart was needed because the running service had never loaded the invalid on-disk configuration.

## 7. Inspect logs after recovery

```bash
sudo journalctl -u nginx --since "2026-12-28 06:45:00" --no-pager
sudo tail -n 10 /var/log/nginx/error.log
```

Observed:

- No journal entries in the selected time window.
- Nginx error log was empty.

This was consistent with the fact that no reload or restart was attempted and the running service continued to serve requests.

## Final result

**Controlled configuration failure reproduced and recovered successfully.**

| Check | Result |
|---|---|
| Backup created as regular file | Verified |
| Invalid port detected by `nginx -t` | Yes |
| Root cause identified | Port 99999 is invalid |
| Original configuration restored | Yes |
| Configuration test after recovery | Passed |
| systemd service | Active (running) |
| HTTP response after recovery | `200 OK` |
| Reload/restart during failure | Not performed |
| Downtime observed | None during this exercise |

## Production lessons

1. Take and verify a known-good backup before changing service configuration.
2. Understand symlinks before copying configuration files.
3. Use `nginx -t` to validate configuration before any reload.
4. Treat a failed configuration test as a stop signal; do not reload or restart.
5. A running process may continue using its previously loaded configuration even when the on-disk configuration has become invalid. This is not proof that a future reload will succeed.
6. Restore the known-good configuration, validate it, then verify service state and an actual HTTP request.
7. Keep failure simulation scoped and reversible. Do not manufacture an outage on a production service.

## Changes made

The default site's configuration was temporarily changed to contain an invalid port, then restored from the verified backup. Nginx was not reloaded or restarted. No other service or system configuration was changed.

## Troubleshooting takeaways

- Validate configuration with `nginx -t` before any reload; a syntax check is a low-risk gate against applying a broken configuration.
- Preserve a known-good copy before an intentional failure simulation, and verify that the copy is a regular file when the source path is a symlink.
- Do not reload or restart a service while its configuration is deliberately invalid.
- After restoring the configuration, validate it again and confirm the HTTP endpoint responds; recovery is not complete until behavior is verified.
