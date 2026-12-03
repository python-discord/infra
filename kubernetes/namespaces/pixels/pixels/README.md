# Pixels

The deployment for the [Pixels project](https://git.pydis.com/pixels-v2), hosted at https://pixels.pythondiscord.com.

## Secret

It requires a `pixels-env` secret with the following entries:

| Environment          | Description                                                                      |
|----------------------|----------------------------------------------------------------------------------|
| ANTISPAM_WEBHOOK_URL | Optional. A Discord webhook told about each new anti-spam detection              |
| AUTH_URL             | A Discord OAuth2 URL with scopes: identify & guilds.members.read                 |
| CLIENT_ID            | Discord Oauth2 client ID                                                         |
| CLIENT_SECRET        | Discord Oauth2 client secret                                                     |
| DATABASE_URL         | Postgres database URL.                                                           |
| JWT_SECRET           | 32 byte (64 digit hex string) secret for encoding tokens. Any value can be used. |
| REDIS_URL            | Redis storage URL                                                                |
| SENTRY_DSN           | The Sentry DSN to send sentry events to                                          |
| WEBHOOK_URL          | The webhook to periodically post the canvas state to                             |

## Services

All of these run the same image, and the deploy workflow in
[pixels-v2](https://github.com/python-discord/pixels-v2) updates them together. They share the
`pixels-env` secret and the `pixels-config-env` config map. Kafka itself is in [`../kafka`](../kafka).

| Deployment            | Role                                                                      |
|-----------------------|---------------------------------------------------------------------------|
| `pixels`              | The public API. Three replicas, which apply migrations one at a time.      |
| `pixels-engine`       | Turns commands into events. One replica leads and the other stands by.     |
| `pixels-canvas-view`  | Keeps the canvas in Redis. A replacement runs beside it until caught up.   |
| `pixels-history-view` | Keeps pixel history in Postgres. Must be a single replica.                 |
| `pixels-snapshotter`  | Saves canvas snapshots to Postgres. Must be a single replica.              |
| `pixels-stream`       | Serves `/api/stream`.                                                      |
| `pixels-replay`       | Serves `/api/replay`.                                                      |
| `pixels-stats`        | Serves the public dashboard at `/stats/`, with no login.                   |
| `pixels-webhook`      | Posts the canvas to `WEBHOOK_URL` as it changes. Must be a single replica. |
| `pixels-antispam`     | Looks through API traffic for linked users. Must be a single replica.     |
| `pixels-life`         | Steps the Game of Life zone while moderators turn the `LIFE` feature on.   |

## Deployments

A replacement pod must report ready before the old one is stopped. The engine is ready once it
leads or stands by, the canvas view once it has caught up, and the stream, replay and stats services
once they have loaded their data. Web pods wait 5 seconds before stopping, so that the gateway has
stopped sending them requests.

The sandbox canvas needs Redis 7.4 or newer, for per-field expiry.

## Request log and anti-spam

The API writes every request to the `api.requests` topic, including the client's address, and
`pixels-antispam` reads it. Moderators see what it finds in the mod-site. The topic keeps at most 23
hours or 2GiB of requests, and detections are deleted 24 hours after they begin.

`TRUST_EDGE_HEADERS` makes the API take the client's address from `CF-Connecting-IP`. Keep it set
only while every route to Pixels uses the `enforce-mtls` filter. Without it, every client appears to
be the gateway, and all users would be reported as sharing an address.

### TLS fingerprints

Cloudflare ends the client's TLS connection, so NGINX never sees it and can not fingerprint it.
Cloudflare has to pass the details on. In the `pythondiscord.com` zone, create a request header
transform rule for `http.host eq "pixels.pythondiscord.com"` which *sets* these headers dynamically:

| Header                           | Value                                   |
|----------------------------------|-----------------------------------------|
| `x-pixels-tls-version`           | `cf.tls_version`                        |
| `x-pixels-tls-cipher`            | `cf.tls_cipher`                         |
| `x-pixels-tls-ciphers-sha1`      | `cf.tls_client_ciphers_sha1`            |
| `x-pixels-tls-extensions-sha1`   | `cf.tls_client_extensions_sha1`         |
| `x-pixels-tls-hello-length`      | `to_string(cf.tls_client_hello_length)` |
| `x-pixels-http-version`          | `http.request.version`                  |
| `x-pixels-tls-client-random`     | `cf.tls_client_random`                  |
| `x-pixels-asn`                   | `to_string(ip.src.asnum)`               |

JA3 and JA4 need Enterprise with Bot Management. With it, also set `x-pixels-ja3` to
`cf.bot_management.ja3_hash` and `x-pixels-ja4` to `cf.bot_management.ja4`.

The client random matters most: it differs for every TLS connection, so two users who share it were
sent by one program. The ASN catches a client which moves between addresses at one provider.

Everything works without this rule, but those two links are then never found, and identical clients
are recognised by their HTTP headers alone. Until the rule exists, a client could also send these headers itself.

## Metrics

Each deployment serves Prometheus metrics on port 9000, set by `METRICS_PORT` in the config map. The
pod annotations have the `kubernetes-pods-port-integers` job scrape it. No Service or route points
at the port, so it is only reachable inside the cluster.

## First deployment

Apply `../kafka` and then the manifests for each deployment. Add the new routes in
`nginx-gateway/routes/service-routes/pixels-pythondiscord-com.yaml`. The database migration deletes
existing canvas data, which is only acceptable before release.

The cron jobs have been replaced. Remove them from the cluster:

```sh
kubectl -n pixels delete cronjob pixels-expire-sandboxes pixels-webhook-refresh
kubectl -n pixels delete serviceaccount pixels-cron
```
