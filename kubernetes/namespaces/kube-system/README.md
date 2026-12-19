# Kubernetes System Namespace

The `kube-system` namespace contains several services used for the operation of
the Kubernetes cluster.

## Folder Contents

### `coredns-custom.yaml`

This is a custom CoreDNS configuration file loaded in by Linode allowing us to
add additional configuration options to our cluster DNS server, such as
additional logging of specific queries.

### `limit-range.yaml`

This `LimitRange` gives each container in `kube-system` a default memory request of 48 MiB when the
container has none. Linode manages most `kube-system` workloads, so we cannot keep a request on them.
The default applies only to new pods. After you apply the file, restart the workloads one at a time:

``` sh
$ kubectl apply -f limit-range.yaml
$ kubectl rollout restart -n kube-system deployment/calico-kube-controllers deployment/calico-typha deployment/coredns deployment/konnectivity-agent
$ kubectl rollout restart -n kube-system statefulset/csi-linode-controller
$ kubectl rollout restart -n kube-system daemonset/calico-node daemonset/kube-proxy daemonset/csi-linode-node
```

### `nginx`

This folder contains the deployment of the `ingress-nginx` service which handles
all inbound traffic to the cluster, TLS termination and forwarding to the
relevant internal services.

### `reflector`

This is a system component which allows specific annotations on secrets to
trigger them to replicate to a selected set of other namespaces.

See the README.md in the folder for more information.

### `metrics-server`

This is the metrics server component for Kubernetes that allows commands like
`kubectl top` to work successfully. It is deployed from a Helm chart.

## Other components

We also deploy [`kube-state-metrics`](https://github.com/kubernetes/kube-state-metrics) again using the manifests located in the repository.
