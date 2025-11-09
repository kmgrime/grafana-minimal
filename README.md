# grafana-minimal
Deploy a minimal grafana solution to your home lab

## Config

Retention
Prometheus metrics: 72h (3 days)
Loki logs: 72h (3 days)
This will keep your resource footprint small.

Persistence disabled
For single-node setups and short retention, PVCs are optional. Everything runs in memory or ephemeral storage.

Resource limits
Tuned for a single node with minimal CPU/memory. You can scale these up if you add more workloads.

```
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update

helm upgrade --install prometheus-stack prometheus-community/kube-prometheus-stack -n monitoring --create-namespace -f values.yaml
helm upgrade --install loki grafana/loki -n monitoring -f values.yaml
```

```
kubectl get pods -n monitoring
kubectl get svc -n monitoring
```
