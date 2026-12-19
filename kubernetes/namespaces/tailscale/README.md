# Tailscale

We use the Tailscale Kubernetes Operator to allow in-cluster services to connect securely to external services via a secure tunnel.

## Deployment

1. Add the Helm chart `helm repo add tailscale https://pkgs.tailscale.com/helmcharts`
2. Update the Helm repo `helm repo update`
3. Install or upgrade the tailscale operator, replacing OAuth credentials as necessary (from the Trust credentials section of Tailscale admin console):
    ```bash
    helm upgrade \
    --install \
    tailscale-operator \
    tailscale/tailscale-operator \
    --version 1.106.6 \
    --namespace=tailscale \
    --create-namespace \
    -f values.yaml \
    --set-string oauth.clientId="<OAuth client ID>" \
    --set-string oauth.clientSecret="<OAuth client secret>" \
    --wait
    ```
4. Apply the default proxy class with `kubectl apply -f proxyclass.yaml`.
5. Check that each proxy pod restarts with a memory request: `kubectl get pods -n tailscale`.

## Proxy memory requests

`proxyclass.yaml` sets a memory request for every proxy pod that the operator creates.
`values.yaml` makes the operator use this proxy class by default.
The operator updates each proxy StatefulSet when the proxy class changes. This restarts the proxy pods, so the Prometheus remote write and the Postgres tunnel stop for a short time.
