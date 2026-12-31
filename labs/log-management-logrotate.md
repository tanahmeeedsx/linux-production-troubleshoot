# Log Management and Logrotate

**Session:** 28 December 2026  
**Goal:** Understand system log rotation, inspect the Nginx policy, and safely test rotation, compression, and retention in an isolated directory.

## Inspect the timer

```bash
systemctl status logrotate.timer
systemctl list-timers --all | grep logrotate
```

The `logrotate.timer` was active (waiting), with its next trigger shown by systemd. This confirms the timer is waiting; it does not mean every log rotates on every timer run.

## Global configuration

File: `/etc/logrotate.conf`

```conf
weekly
su root adm
rotate 4
create
#dateext
#compress
include /etc/logrotate.d
```

The global policy sets weekly rotation, a default retention count of four, and creation of replacement logs. Compression is commented out globally; individual service configurations can define it.

## Nginx configuration

File: `/etc/logrotate.d/nginx`

```conf
/var/log/nginx/*.log {
    daily
    missingok
    rotate 14
    compress
    delaycompress
    notifempty
    create 0640 www-data adm
    sharedscripts
    prerotate
        if [ -d /etc/logrotate.d/httpd-prerotate ]; then \
            run-parts /etc/logrotate.d/httpd-prerotate; \
        fi
    endscript
    postrotate
        invoke-rc.d nginx rotate >/dev/null 2>&1
    endscript
}
```

| Directive | Meaning |
|---|---|
| `daily` | Consider logs for daily rotation |
| `missingok` | Do not report an error if a log is missing |
| `rotate 14` | Retain up to 14 old rotations |
| `compress` | Compress rotated logs |
| `delaycompress` | Defer compression of the most recent rotated log until the next cycle |
| `notifempty` | Do not rotate an empty log |
| `create 0640 www-data adm` | Create the replacement log with the specified mode, owner, and group |
| `sharedscripts` | Run script blocks once for the matching log group |
| `postrotate` | Ask Nginx to rotate/reopen its logs after rotation |

## Dry-run system configuration

```bash
sudo logrotate -d /etc/logrotate.conf
```

The debug output handled 24 log definitions. Nginx access and error logs were empty at the time and did not need rotation. Debug mode reports planned actions without changing files.

## Inspect Nginx log files

```bash
sudo ls -lah /var/log/nginx/
sudo du -sh /var/log/nginx/
sudo cat /var/lib/logrotate/status | grep nginx
```

Observed Nginx directory usage was approximately 24K. Current `access.log` and `error.log` were empty. Several older rotated error logs were compressed. The status file contained rotation timestamps for Nginx log paths.

Compressed archives were inspected with:

```bash
sudo zcat /var/log/nginx/error.log.2.gz
sudo zcat /var/log/nginx/error.log.3.gz
```

The sample entries were Nginx `notice` messages about inherited sockets, not necessarily application errors.

## Create an isolated test

A dedicated directory was used so the experiment would not rotate system logs:

```bash
sudo mkdir -p /tmp/logrotate-lab
sudo chmod 700 /tmp/logrotate-lab

echo "Application started" | sudo tee /tmp/logrotate-lab/app.log
echo "ERROR: Database connection failed" | sudo tee -a /tmp/logrotate-lab/app.log
```

Test config at `/tmp/logrotate-lab/logrotate.conf`:

```conf
/tmp/logrotate-lab/app.log {
    daily
    rotate 3
    compress
    missingok
    notifempty
    create 0644 root root
}
```

## Dry-run the test config

```bash
sudo logrotate -d -f \
  -s /tmp/logrotate-lab/status \
  /tmp/logrotate-lab/logrotate.conf
```

The output showed the planned rename, creation of a new log, and gzip compression. Since `-d` was used, no files were changed.

## Perform and verify one rotation

```bash
sudo logrotate -v -f \
  -s /tmp/logrotate-lab/status \
  /tmp/logrotate-lab/logrotate.conf
```

Verify:

```bash
sudo ls -lah /tmp/logrotate-lab/
sudo cat /tmp/logrotate-lab/app.log
sudo zcat /tmp/logrotate-lab/app.log.1.gz
```

Observed: a new empty `app.log` was created; the original log became `app.log.1.gz`; `zcat` recovered both original test lines.

## Verify retention

Four iterations appended a marker and forced rotation using the isolated status file:

```bash
for i in 1 2 3 4; do
    echo "Retention test $i - $(date)" | sudo tee -a /tmp/logrotate-lab/app.log
    sudo logrotate -f \
      -s /tmp/logrotate-lab/status \
      /tmp/logrotate-lab/logrotate.conf
done

sudo ls -lah /tmp/logrotate-lab/
```

Final observed files:

```text
app.log       0 bytes
app.log.1.gz 69 bytes
app.log.2.gz 69 bytes
app.log.3.gz 69 bytes
logrotate.conf 122 bytes
status        77 bytes
```

Four forced rotations left exactly three compressed archives, matching `rotate 3`. The current log was empty and ready for new writes.

**Important:** `-f` forces rotation. Repeating forced rotations verifies archive retention, but does not prove that the daily scheduler waits for a full day. The test used a separate status file and did not force rotation of system logs.

## Key takeaways

- Logs record events from applications and the operating system.
- Rotation prevents active log files from growing indefinitely.
- Compression reduces archive size; retention limits how many old archives remain.
- Inspect configuration with `logrotate -d` before applying changes.
- Service-specific `postrotate` handling matters because a process may need to reopen its log file.
- Do not casually force rotation against production logs; use an isolated test directory and separate state file.

## Troubleshooting takeaways

- The global logrotate policy supplies defaults, while a service-specific file can override rotation frequency, retention, compression, and ownership.
- Use `logrotate -d` to inspect the planned actions without rotating logs.
- Test rotation behavior in an isolated directory before touching production logs.
- Compression and delayed compression affect when rotated files become compressed; verify the actual files after a test rather than relying only on configuration text.
