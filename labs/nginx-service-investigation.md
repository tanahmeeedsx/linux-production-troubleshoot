# Nginx Service Investigation

## Objective

Investigate an Nginx service on Ubuntu using a production-style troubleshooting workflow. Verify service state, systemd logs, listening sockets, HTTP behavior, loaded configuration, document root, and application logs.

The investigation was read-only. No configuration changes, restarts, package changes, or cleanup actions were performed.

## Environment

- Service: `nginx.service`
- Web server: Nginx 1.28.3 (Ubuntu)
- HTTP port: TCP/80
- Default document root: `/var/www/html`

## Investigation

### 1. Check service status

```bash
systemctl status nginx
```

Observed:

- Unit was loaded and enabled.
- Service state was `active (running)`.
- Main PID was `3042`.
- Nginx had a master process and worker processes.

**Interpretation:** Nginx was running and configured to start automatically at boot. A running state alone does not prove that the service can accept and successfully handle requests, so further checks were required.

### 2. Inspect service logs

```bash
sudo journalctl -u nginx -n 30 --no-pager
sudo journalctl -b -u nginx --no-pager
```

The historical log showed clean stop/start events. The current-boot log contained only successful startup messages:

- `Starting nginx.service`
- `Started nginx.service`

**Interpretation:** No startup failure was visible. Using `-b` isolates the current boot and avoids mixing older service events into the current incident window.

### 3. Verify listening sockets

```bash
sudo ss -tulpn | grep nginx
```

Observed listeners:

- `0.0.0.0:80` — IPv4
- `[::]:80` — IPv6

Both sockets were in the `LISTEN` state and associated with Nginx processes.

**Interpretation:** Nginx was listening on TCP port 80 for IPv4 and IPv6 connections.

### 4. Verify the HTTP response

```bash
curl -I http://localhost
```

Observed:

```text
HTTP/1.1 200 OK
Server: nginx/1.28.3 (Ubuntu)
Content-Type: text/html
Content-Length: 615
```

**Interpretation:** The local HTTP request reached Nginx and received a successful response.

### 5. Validate and inspect configuration

```bash
sudo nginx -t
sudo nginx -T 2>&1 | grep -E '^(# configuration file|[[:space:]]*listen|[[:space:]]*server_name|[[:space:]]*root)'
```

Configuration test result:

```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

Relevant loaded configuration:

```nginx
listen 80 default_server;
listen [::]:80 default_server;
root /var/www/html;
server_name _;
```

The enabled default virtual host was `/etc/nginx/sites-enabled/default`.

**Interpretation:** The configuration parsed successfully. The default server listens on port 80 and serves content from `/var/www/html`.

### 6. Inspect the document root and response body

```bash
sudo ls -lah /var/www/html/
curl -s http://localhost | head -20
```

The document root contained:

```text
index.nginx-debian.html
```

The response body contained the default **Welcome to nginx!** page.

**Interpretation:** The default Nginx page was being served from the configured document root.

### 7. Correlate access and error logs

```bash
sudo tail -n 10 /var/log/nginx/access.log
sudo tail -n 20 /var/log/nginx/error.log
```

Access log observations:

- A `HEAD /` request returned `200`.
- A `GET /` request returned `200` with 615 bytes.
- A browser `GET /` request returned `200`.
- A browser request for `/favicon.ico` returned `404`.

The error log was empty during this inspection.

**Interpretation:** Requests were reaching Nginx and being recorded. The favicon 404 was limited to a missing favicon resource; it did not indicate that the main page or Nginx service was failing. No corresponding error-log entries were observed.

## Final diagnosis

**Nginx was healthy during this investigation.**

Evidence:

- systemd reported `active (running)`.
- Current-boot startup logs showed successful startup.
- Nginx listened on IPv4 and IPv6 port 80.
- Local HTTP requests returned `200 OK`.
- Nginx configuration validation passed.
- The configured document root contained the default HTML page.
- Access logs recorded successful requests.
- The error log was empty during the inspection.

The only observed HTTP issue was `404` for `/favicon.ico`, a non-critical missing resource. The server was still serving the main page successfully.

## Troubleshooting lessons

1. Do not conclude that an application is healthy from `systemctl status` alone.
2. Correlate systemd state, journal logs, listening sockets, HTTP responses, configuration, and application logs.
3. Use `journalctl -b` to focus on the current boot.
4. Use `ss -tulpn` to verify that the expected process owns the listening socket.
5. Use `curl` to test the service from the client side.
6. Validate configuration with `nginx -t` before considering a reload or restart.
7. Distinguish a missing optional resource (favicon 404) from a failure of the main application.
8. Prefer evidence-based diagnosis and avoid making unnecessary changes to a healthy service.

## Changes made

None. This was a read-only investigation; no service restart, configuration edit, or log cleanup was needed.

## Troubleshooting takeaways

- A running systemd unit is only one health signal; verify the listening socket and make a real HTTP request as well.
- Read the service journal and Nginx access/error logs together to correlate startup events with request behavior.
- Inspect the effective configuration and document root before changing site files.
- Keep investigation read-only until evidence points to a specific fault.
