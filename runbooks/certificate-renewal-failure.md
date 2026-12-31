# Certificate Renewal Failure

## Purpose
Investigate automated certificate renewal failures before service certificates expire.

## 1. Establish expiry and scope
```bash
echo | openssl s_client -servername example.com -connect example.com:443 2>/dev/null | openssl x509 -noout -subject -issuer -dates
systemctl list-timers --all | grep -i cert
```
Record all affected names, certificate paths, expiry dates, and renewal system.

## 2. Inspect renewal evidence
For Certbot installations:
```bash
sudo certbot certificates
sudo journalctl -u certbot --since "7 days ago" --no-pager
sudo certbot renew --dry-run
```
A dry run validates the renewal path; do not force production renewal repeatedly.

## 3. Check common causes
Validate DNS challenge records, HTTP challenge routing, firewall reachability, ACME account status, rate limits, filesystem permissions, timer/service status, and deploy hooks.

## 4. Recover
Correct the specific challenge or hook failure. Run the approved renewal process once, then verify the renewed certificate and key match. Reload the service only after its configuration test passes.

## 5. Verify automation
Confirm the timer is enabled, next run is scheduled, deploy hook succeeded, and external clients receive the renewed chain.

**Safety:** Protect ACME account material and private keys. Do not delete certificate directories or revoke a certificate without a recovery plan.