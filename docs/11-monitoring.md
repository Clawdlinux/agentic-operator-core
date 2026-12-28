# Monitoring

The operator serves Prometheus metrics. An optional chart adds Prometheus, Grafana, Tempo and an OTel Collector.

## Metrics

| Metric | Labels | Set when |
|---|---|---|
| `agentic_model_routing_total` | `task_category`, `provider`, `model` | a workload is routed to a model |
| `agentic_tokens_used_total` | `provider`, `model`, `type` (`input` or `output`) | same |
| `agentic_workload_cost_usd` | `workload`, `namespace` | cost tracking is on |
| `agentic_workload_tokens_total` | `workload`, `namespace`, `type` | cost tracking is on |
| `clawdlinux_agent_cost_dollars` | `workload`, `namespace`, `model` | cost tracking is on |

`agentic_estimated_cost_usd` is registered, but nothing sets it yet. The sample `AgenticProviderCostHigh` alert uses it, so that alert never fires.

Cost tracking is off by default. Turn it on with `--enable-cost-tracking` or `AGENTIC_COST_TRACKING=memory`. It keeps totals in memory, so a restart resets them.

## Endpoints

With the Helm chart's defaults:

| Port | Path | Notes |
|---|---|---|
| 8081 | `/metrics` | HTTPS. The caller needs a Kubernetes token allowed to read `/metrics` |
| 8080 | `/metrics` | plain HTTP, only when cost tracking is on |
| 8082 | `/healthz`, `/readyz` | liveness and readiness |

## Dashboards and traces

Set `clawdlinuxObservability.enabled: true` in the chart's values. It installs into the `clawdlinux-observability` namespace. Traces go to Tempo and ClickHouse.

```bash
kubectl get svc -n clawdlinux-observability
kubectl port-forward -n clawdlinux-observability svc/<grafana service> 3000:3000
```

To use your own Grafana and Prometheus, see [config/grafana](../config/grafana/README.md) for a dashboard and sample alerts.

## Logs

```bash
kubectl logs -n <namespace> -l app.kubernetes.io/name=agentic-operator -f
```
