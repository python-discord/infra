# Cadmium

[Cadmium](https://github.com/owl-corp/cadmium) rebalances pods between nodes. `values.yaml` holds our
overrides for its Helm chart, which lives in that repository.

From a checkout of Cadmium at the image tag in `values.yaml`, run:

```
$ helm upgrade --install -n cadmium --values path/to/infra/kubernetes/namespaces/cadmium/values.yaml cadmium charts/cadmium
```
