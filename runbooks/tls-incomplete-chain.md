# TLS Incomplete Certificate Chain

## Purpose
Diagnose clients that reject a TLS certificate because the server omits one or more intermediate certificates.

## 1. Inspect the served chain
```bash
openssl s_client -connect example.com:443 -servername example.com -showcerts </dev/null
```
Check the leaf certificate, issuer relationships, validity dates, and verification result. Test from more than one client/network when possible.

## 2. Compare with the certificate authority bundle
Obtain the expected intermediate chain from the certificate authority's official documentation or account. Verify certificate fingerprints and issuer/subject relationships. Do not download arbitrary certificates from untrusted sources.

## 3. Correct server configuration
Configure the server with the leaf certificate plus required intermediate certificates in the correct order, using the platform's documented full-chain format. Keep the private key separate and protected.

## 4. Validate before rollout
Use the server's configuration test, inspect the staged chain, and deploy through change control. Check SNI and every hostname served by the listener.

## 5. Verify externally
Repeat the handshake test and use an independent TLS checker if approved. Confirm clients no longer report chain-building errors.

**Safety:** Never replace or expose the private key while troubleshooting a chain problem.