# Monitoring

The operator serves Prometheus metrics. An optional chart adds Prometheus, Grafana, Tempo and an OTel Collector.

## Metrics

You get controller-runtime's own metrics, such as `controller_runtime_reconcile_total`, and 1 of ours:

| Metric | Labels |
|---|---|
| `clawdlinux_agent_cost_dollars` | `workload`, `namespace`, `model` |

It needs cost tracking, which is off by default. Turn it on with `--enable-cost-tracking` or `AGENTIC_COST_TRACKING=memory`. Totals live in memory, so a restart resets them.

The code also defines 5 `agentic_*` metrics for routing, tokens and cost. They aren't on `/metrics` yet, so the sample alerts and token panels that use them stay empty.

## Endpoints

With the Helm chart's defaults:

| Port | Path | Notes |
|---|---|---|
| 8081 | `/metrics` | HTTPS. The caller needs a Kubernetes token allowed to read `/metrics` |
| 8080 | `/metrics` | plain HTTP, only when cost tracking is on |
| 8082 | `/healthz`, `/readyz` | liveness and readiness |

## Dashboards and traces

Set `clawdlinuxObservability.enabled: true` in the chart's values. It installs into the `agentic-system` namespace. Its collector sends traces to Tempo and ClickHouse.

The operator sends no traces until you set `OTEL_EXPORTER_OTLP_ENDPOINT` on it. The chart doesn't set it.

```bash
kubectl port-forward -n agentic-system svc/<release>-observability-grafana 3000:3000
```

To use your own Grafana and Prometheus, see [config/grafana](../config/grafana/README.md) for a dashboard and sample alerts.

## Logs

```bash
kubectl logs -n <namespace> -l app.kubernetes.io/name=agentic-operator -f
```
