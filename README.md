# temporal-grpc-route

TLS entry point for the hub's Temporal gRPC frontend, for activity workers on
remote MCE clusters:

```
remote worker ──TLS :443──► router (passthrough, routes by SNI)
              ──TLS──► temporal-grpc-tls-proxy :8443 ──plain gRPC──► temporal-frontend:7233
```

No IngressController change (no fleet-wide HTTP/2 toggle), no change to
Temporal or to any client already on the hub — they keep plain gRPC to
`temporal-frontend:7233`.

## Prerequisite — the CA Secret

**Not in this chart.** Create ONCE, out-of-band (a private key must not live
in git), in the release namespace:

```sh
# 1. Generate a CA (ECDSA P-256, 20 years, CN=temporal-ca):
openssl ecparam -name prime256v1 -genkey -noout -out temporal-ca.key
openssl req -x509 -new -key temporal-ca.key -days 7300 -subj "/CN=temporal-ca" \
    -addext "basicConstraints=critical,CA:TRUE" \
    -addext "keyUsage=critical,keyCertSign,cRLSign" -out temporal-ca.crt

# 2. Deliver it as a Secret in the release namespace (ns `temporal`):
oc -n temporal create secret tls temporal-ca --cert=temporal-ca.crt --key=temporal-ca.key
```

cert-manager only SIGNS with it and never renews it, so the CA — which is
what remote workers pin in their values — never changes when the server
certificate renews.

## Values

| Key | Default | Description |
| --- | --- | --- |
| `routeHost` | — (required) | Host workers dial; also the name on the certificate |
| `ipWhitelist` | — (required) | List of source CIDRs allowed in (router allow-list — this is the only access control). One CIDR per line: allocate-segment (`temporal_grpc_whitelist: true`) appends a cluster's segment and release-segment removes it. A space-separated string still renders, but the workflows won't edit it |
| `backend.service` / `backend.namespace` / `backend.port` | `temporal-frontend` / `temporal` / `7233` | The plaintext gRPC frontend |
| `image.repository` / `image.tag` | — (required) / `1.28-alpine` | The nginx stream TLS proxy; a mirror of `docker.io/nginx` in your registry |
| `replicaCount` | `2` | Proxy replicas |

## What it deploys

`Issuer temporal-ca` (uses the Secret above) → `Certificate temporal-grpc-tls`
(default 10y, ECDSA, auto-renewed) → `ConfigMap` with the stream-only nginx.conf
(`ssl_alpn h2`, 10m proxy timeout for the ~70s long polls) → `Deployment`
+ `Service temporal-grpc-tls-proxy` :8443 → `Route temporal-frontend-grpc`
(passthrough, `ip_whitelist`, `timeout-tunnel 1h`).
