# Kafka

A single Apache Kafka node (KRaft, no ZooKeeper) holding the Pixels event log. It is only used by
Pixels, so it lives in the `pixels` namespace.

The `pixel.events` topic is the source of truth for the canvas and is kept forever. Losing this
volume loses the canvas and its history. The Redis and Postgres views are rebuilt from it.

The `api.requests` topic holds recent API traffic for the anti-spam service. It is limited to 23
hours and 2GiB, so that it can never fill the volume which `pixel.events` needs.

Topics are created by an init container on the `pixels-engine` deployment. Kafka has no
authentication, and `network-policy.yaml` limits connections to pods labelled
`app.kubernetes.io/part-of: pixels`.
