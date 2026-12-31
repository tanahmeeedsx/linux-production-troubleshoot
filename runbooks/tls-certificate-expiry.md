# TLS Certificate Expiry

## Inspect the served certificate
```bash
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates
```
Replace the hostname. SNI matters when a server hosts multiple sites.

## Diagnose
- Check the certificate actually served at the public endpoint, not only a local file.
- Inspect the full chain, hostname SANs, expiry, and intermediate certificates.
- Determine whether a load balancer, CDN, ingress, or reverse proxy terminates TLS.
- Review ACME client logs and renewal timers.

## Renew safely
Use the existing certificate automation and documented deployment/reload process. Do not paste private keys into tickets or chat. Confirm permissions and ownership of key files.

## Verify
Re-run the inspection from an external network and test the application handshake. Confirm monitoring/alerting covers future expiry.
