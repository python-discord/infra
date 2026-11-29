# Pixels

The deployment for the [Pixels project](https://git.pydis.com/pixels-v2), hosted at https://pixels.pythondiscord.com.

## Secret

It requires a `pixels-env` secret with the following entries:

| Environment   | Description                                                                                             |
|---------------|---------------------------------------------------------------------------------------------------------|
| AUTH_URL      | A Discord OAuth2 URL with scopes: identify & guilds.members.read                                        |
| CLIENT_ID     | Discord Oauth2 client ID                                                                                |
| CLIENT_SECRET | Discord Oauth2 client secret                                                                            |
| DATABASE_URL  | Postgres database URL.                                                                                  |
| JWT_SECRET    | 32 byte (64 digit hex string) secret for encoding tokens. Any value can be used.                        |
| REDIS_URL     | Redis storage URL                                                                                       |
| SENTRY_DSN    | The Sentry DSN to send sentry events to                                                                 |
| WEBHOOK_URL   | The webhook to periodically post the canvas state to                                                    |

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

## Deployments

A replacement pod must report ready before the old one is stopped. The engine is ready once it
leads or stands by, the canvas view once it has caught up, and the stream, replay and stats services
once they have loaded their data. Web pods wait 5 seconds before stopping, so that the gateway has
stopped sending them requests.

The sandbox canvas needs Redis 7.4 or newer, for per-field expiry.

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
