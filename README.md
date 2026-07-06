# Infra

Cluster-wide infrastructure manifests for the personal VPS running k3s. This repo holds everything that is **not specific to a single application** — things like TLS issuance, monitoring, and alerting — as opposed to app-specific manifests, which live in each app's own repo (e.g. [`portfolio`](https://github.com/) has its own `k8s/` folder for its Deployment, Service, and Ingress).

## Why a separate repo?

Mixing platform-level config (monitoring, cert issuance) into an application repo makes it unclear where things belong once a second app joins the cluster. This repo is the single source of truth for anything that could be shared across multiple apps running on the same k3s cluster.

## Stack overview

- **k3s** (single-node) as the Kubernetes distribution
- **Traefik** (bundled with k3s) as the ingress controller
- **cert-manager** for automatic TLS certificates via Let's Encrypt
- **kube-prometheus-stack** (Prometheus + Grafana + Alertmanager), installed via Helm
- **Discord** as the alert notification channel (via Alertmanager's Slack-compatible webhook endpoint)

## Repository structure

```
infra/
├── cluster-issuer.yaml          # Let's Encrypt ClusterIssuer (cluster-wide, used by any Ingress)
└── monitoring/
    ├── grafana-ingress.yaml     # Ingress exposing Grafana on its own subdomain
    └── alertmanager-values.yaml # Helm values override for Alertmanager (routes + Discord receiver)
```

## Prerequisites on the node

- k3s installed and running
- `kubectl` configured (`~/.kube/config`)
- `helm` installed
- `cert-manager` installed (see below)
- `kube-prometheus-stack` installed via Helm (see below)

## Setup

### 1. Install cert-manager

```bash
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.16.2/cert-manager.yaml
```

Wait for all pods in the `cert-manager` namespace to be `Running`, then apply the ClusterIssuer:

```bash
kubectl apply -f cluster-issuer.yaml
```

> Update the `email` field in `cluster-issuer.yaml` before applying — Let's Encrypt uses it for expiry notifications.

### 2. Install kube-prometheus-stack

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

kubectl create namespace monitoring

helm install kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --set-string grafana.adminPassword='<choose-a-password>'
```

> Use `--set-string` (not `--set`) for the admin password if it could be interpreted as a number — otherwise Helm's templating will fail with a type error.

### 3. Expose Grafana

```bash
kubectl apply -f monitoring/grafana-ingress.yaml
```

Update the `host` fields in `grafana-ingress.yaml` to match your subdomain, and make sure the corresponding DNS `A` record points to the VPS before applying (cert-manager needs it resolvable to complete the HTTP-01 challenge).

Check the certificate status:

```bash
kubectl get certificate -n monitoring
```

### 4. Configure Discord alerting

Create a Discord webhook (channel settings → Integrations → Webhooks), then append `/slack` to its URL — Discord's webhooks accept the Slack payload format natively, so Alertmanager's `slack_configs` receiver works without any extra relay.

Set that URL in `monitoring/alertmanager-values.yaml`, then apply:

```bash
helm upgrade kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --reuse-values \
  -f monitoring/alertmanager-values.yaml

kubectl delete pod alertmanager-kube-prometheus-stack-alertmanager-0 -n monitoring
```

> The pod must be manually deleted (it will be recreated by the StatefulSet) for the new config to be picked up reliably.

> **Gotcha:** the default chart config routes the `Watchdog` alert to a `"null"` receiver. If your custom `receivers` list doesn't also define a `"null"` receiver, the Alertmanager operator will reject the whole config with `undefined receiver "null" used in route` and silently fall back to the default config. Always keep a `- name: "null"` receiver alongside your custom ones.

### Verify alerting end to end

```bash
kubectl port-forward -n monitoring svc/kube-prometheus-stack-alertmanager 9093:9093
```

```bash
curl -XPOST http://localhost:9093/api/v2/alerts -H "Content-Type: application/json" -d '[
  {
    "labels": {"alertname": "TestAlert", "severity": "warning"},
    "annotations": {"summary": "Test alert", "description": "Checking Discord delivery"}
  }
]'
```

A message should appear in the configured Discord channel within a few seconds.

## Notes

- Secrets (Discord webhook URL, Grafana admin password) are **not** stored as Kubernetes Secrets yet — they're passed via Helm flags/values files. For a stricter setup, consider migrating to native `Secret` resources or a tool like Sealed Secrets / SOPS.
- Default `kube-prometheus-stack` alerting rules (node resource pressure, pod crash loops, cert expiry, etc.) are enabled out of the box and route through the same Discord channel.
- App-specific alert rules (e.g. "is my app down") live in each app's own repo, not here — see `portfolio/k8s/alert-rules.yaml` for an example.
