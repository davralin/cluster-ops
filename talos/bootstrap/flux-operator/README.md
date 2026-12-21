# Flux Operator Bootstrap

```sh
helm upgrade --install flux-operator \
  oci://ghcr.io/controlplaneio-fluxcd/charts/flux-operator \
  --version 0.65.0 \
  --namespace flux-system \
  --set web.enabled=false \
  --set serviceMonitor.create=false \
  --wait --timeout 5m
```
