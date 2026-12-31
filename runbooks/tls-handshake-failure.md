# TLS Handshake Failure

## Trigger
Clients report TLS negotiation errors even though the service port is reachable.

## Inspect endpoint

```bash
openssl s_client -connect HOST:443 -servername HOST -showcerts </dev/null
curl -Iv --connect-timeout 5 https://HOST/
```

Use the correct hostname for SNI and an authorized endpoint.

## Diagnose
Separate DNS, TCP connection, certificate validation, protocol/cipher negotiation and application-layer failures. Inspect certificate dates, SANs, chain, client trust store, server policy and recent certificate/configuration deployments.

## Compare
Test from more than one client environment. A server may work with one trust store and fail with another.

## Remediation
Use approved TLS configuration and certificate deployment procedures. Do not disable certificate verification or re-enable obsolete protocols as a workaround.

## Verify
Repeat the handshake with SNI, inspect the presented chain, and test the actual application client.

## Safety
Redact private keys, bearer tokens and sensitive request data from evidence.