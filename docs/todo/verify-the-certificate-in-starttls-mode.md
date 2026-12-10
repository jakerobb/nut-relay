# Verify the certificate in STARTTLS mode

`tls_mode: starttls` with `tls_skip_verify: false` (the default) can never connect. After the server accepts
`STARTTLS`, [`startTLS`](../../src/internal/nut/client.go#L84-L86) wraps the connection with `tls.Client` and a
`tls.Config` that sets neither `ServerName` nor `InsecureSkipVerify`, and Go refuses that before the handshake starts.
Every poll fails with:

```
failed to connect: TLS handshake: tls: either ServerName or InsecureSkipVerify must be specified in the tls.Config
```

(reproduced with a stub server that answers `OK STARTTLS`). `tls_mode: tls` doesn't have the problem, because
`tls.DialWithDialer` fills in `ServerName` from the address. The only working STARTTLS setup today is the one in the
[README](../../README.md#settings-for-both-outputs) example, with verification turned off, so the README's promise of
STARTTLS support only holds for servers whose certificate isn't checked. The existing STARTTLS test
([`client_test.go`](../../src/internal/nut/client_test.go)) only runs with `tlsSkipVerify` true, which is why nothing
caught it.

## Fix

Pass the host into `startTLS` and set `ServerName: host` in its `tls.Config`, as `tls.DialWithDialer` does for `tls`
mode. Building both configs in one helper keeps the two modes from drifting apart again.

## Check

A test with a STARTTLS stub server serving a certificate from `httptest`'s test CA (or one generated in the test), with
`tlsSkipVerify` false: the poll succeeds when the client trusts that CA, and fails with a certificate error (not the
`ServerName` error) when it doesn't.
