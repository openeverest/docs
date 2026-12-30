# Measure OpenEverest resource consumption

Use the OpenEverest controller's Prometheus metrics to see which Instances and
resources your installation manages, retain that inventory over time, and
export a clearly labeled report for operations or support.

This guide uses **requested resources** from OpenEverest. It does not measure
CPU utilization, database throughput, or billable usage.

:::warning Inventory is an estimate, not a billing ledger

OpenEverest calculates current resource requests from the Instance spec and its
configured replica counts. Provider defaults, proxies, sidecars and exporters
can be missing from this calculation. The metrics are sampled by Prometheus,
so a scrape gap can also leave a gap in the history.

For this release, describe exported totals as "requested resource estimates"
and preserve the source, collection interval, retention window and gaps beside
the numbers. Do not use the current endpoint as a contractual per-second
meter.
:::

## Prerequisites

You need:

- OpenEverest 2.0 or newer, with the controller metrics endpoint enabled;
- Prometheus with enough retention for the reporting period;
- permission to read the OpenEverest metrics service;
- Grafana 10 or newer if you want to use the supplied dashboard.

Database-engine metrics, such as replication, query latency and actual CPU
usage, come from [monitoring extensions](../../use/monitoring.md). They are
separate from the OpenEverest inventory metrics described here.

## 1. Decide where to attach the cluster name

OpenEverest metrics do not carry a cluster label. A single-cluster Prometheus
can omit one, but a multi-cluster setup must add a stable label at ingestion.

For the Prometheus you query directly, attach the label during scraping. The
OpenEverest metrics endpoint is scraped by a `ServiceMonitor`, so add a metric
relabeling to it:

```sh
kubectl get servicemonitor openeverest-controller -n openeverest-system -o json \
  | jq '.spec.endpoints[0].metricRelabelings = [
          {
            "action": "replace",
            "targetLabel": "cluster",
            "replacement": "production-eu"
          }
        ]' \
  | kubectl apply -f -
```

Choose an identifier that is stable across Prometheus restarts and chart
upgrades. Do not use a temporary node, Pod or Kubernetes lease name.

For a plain Prometheus scrape job, use
`metric_relabel_configs` with the same `cluster` replacement.

Prometheus `external_labels` are useful for federation and remote write, but
they are not added to that Prometheus server's local query results. Add the
scrape label when Grafana queries the local Prometheus data source.

The supplied dashboard uses the **Cluster** variable. Its **All** selection
also works when a single-cluster Prometheus has no `cluster` label.

## 2. Configure Prometheus

### Prometheus Operator

Enable the `ServiceMonitor` in the OpenEverest chart and add the label your
Prometheus Operator selects. For a `kube-prometheus-stack` release named
`monitoring`, the common label is `release=monitoring`:

```sh
helm upgrade openeverest oci://ghcr.io/openeverest/charts/openeverest \
  --version 2.0.0-rc.1 \
  --namespace openeverest-system \
  --reset-then-reuse-values \
  --set controller.metrics.serviceMonitor.enabled=true \
  --set controller.metrics.serviceMonitor.labels.release=monitoring
```

Replace the version and label with the OpenEverest and Prometheus Operator
release you use. If your Prometheus Operator selects all `ServiceMonitor`
objects, the label is not necessary.

Bind the Prometheus service account to the chart-provided metrics role:

```sh
kubectl create clusterrolebinding prometheus-openeverest-metrics \
  --clusterrole=openeverest-metrics-reader \
  --serviceaccount=monitoring:monitoring-kube-prometheus-prometheus
```

Replace the service-account name if your Prometheus installation uses a
different one. Check access before troubleshooting the scrape:

```sh
kubectl auth can-i get /metrics \
  --as=system:serviceaccount:monitoring:monitoring-kube-prometheus-prometheus
```

The result must be `yes`.

### Prometheus without the Operator

Add a scrape job that reaches the controller metrics Service. Prometheus runs
inside the cluster in this example and uses its service-account token:

```yaml
scrape_configs:
  - job_name: openeverest
    scrape_interval: 30s
    scheme: https
    static_configs:
      - targets:
          - openeverest-controller-metrics.openeverest-system.svc:8443
    authorization:
      credentials_file: /var/run/secrets/kubernetes.io/serviceaccount/token
    tls_config:
      insecure_skip_verify: true
    metric_relabel_configs:
      - action: replace
        target_label: cluster
        replacement: production-eu
```

Bind that Prometheus service account to `openeverest-metrics-reader`. Use a proper
CA bundle or certificate instead of `insecure_skip_verify` when your
installation supplies one.

## 3. Verify the scrape

In the Prometheus UI, query:

```promql
openeverest_build_info
```

Then query:

```promql
openeverest_instance_info
```

`openeverest_build_info` comes from every controller replica.
`openeverest_instance_info` comes from only the elected leader and can be empty
if no Instances exist yet.

For a direct endpoint check from a Pod that uses the Prometheus service
account:

```sh
TOKEN=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)
curl -sk \
  -H "Authorization: Bearer $TOKEN" \
  https://openeverest-controller-metrics.openeverest-system.svc:8443/metrics
```

## 4. Import the Grafana dashboard

Download
[`openeverest-resource-inventory.json`](https://raw.githubusercontent.com/openeverest/openeverest/main/docs/grafana/openeverest-resource-inventory.json)
from the OpenEverest repository. In Grafana:

1. Open **Dashboards**, select **New**, and choose **Import**.
2. Upload the JSON file.
3. Select the Prometheus data source that contains the OpenEverest metrics.
4. Save the dashboard.

The dashboard provides:

- cluster, provider and Instance counts;
- requested vCPU by provider;
- requested memory by namespace;
- requested vCPU and storage by Instance;
- active Instance health conditions;
- time since the last successful backup.

Use the namespace, provider and cluster filters to isolate the view. The
dashboard is an inventory visualization, not an engine-performance dashboard.

## 5. Use the common queries

### Current Instances by provider

```promql
count by (cluster, openeverest_provider) (
  openeverest_instance_info
)
```

### Current requested vCPU by namespace

```promql
sum by (cluster, openeverest_namespace) (
  openeverest_instance_resource_requests{resource="cpu"}
)
```

### Current requested storage by Instance

```promql
sum by (
  cluster,
  openeverest_namespace,
  openeverest_instance
) (
  openeverest_instance_resource_requests{resource="storage"}
)
```

### Requested vCPU by provider

Resource metrics do not contain the provider label. Join them to
`openeverest_instance_info`:

```promql
sum by (cluster, openeverest_provider) (
  openeverest_instance_resource_requests{resource="cpu"}
  * on (
      cluster,
      openeverest_namespace,
      openeverest_instance
    )
    group_left(openeverest_provider)
    openeverest_instance_info
)
```

### Instances that are not Ready

```promql
openeverest_instance_condition{
  condition="Ready",
  status="true"
} == 0
```

### Instances that need attention

```promql
openeverest_instance_condition{
  condition="NeedsAttention",
  status="true"
} == 1
```

### Estimated requested vCPU-hours

In a 24-hour Grafana range, use:

```promql
sum(
  avg_over_time(
    openeverest_instance_resource_requests{
      resource="cpu"
    }[$__range:$__interval]
  )
) * $__range_s / 3600
```

This is the average sampled request multiplied by the selected duration. It is
an estimate because `avg_over_time` does not prove that every period between
samples had the same value. If Prometheus was unavailable or began collecting
mid-period, report that coverage gap with the result.

## 6. Export a shareable snapshot

For a quick support audit:

1. Select the date range, cluster, provider and namespace in the dashboard.
2. Open the **Requested vCPU per instance** or **Requested storage per
   instance** panel.
3. Choose **Inspect** and then **Data**.
4. Download the table as CSV. Table panels show the state at the end of the
   selected range; use the time-series panels and range queries for history.
5. Include the selected time range, Prometheus retention, cluster label, and
   OpenEverest version with the export.

The CSV contains names and resource allocation. Review it before sharing
outside your organization. Treat it as an inventory estimate; it does not
contain actual CPU utilization or a tamper-evident accounting history.

## 7. Choose the scrape interval

The controller reuses a computed inventory result for 10 seconds. Scraping at
1 second therefore does not create one-second source observations.

For most inventory and support dashboards:

| Need | Suggested scrape interval |
| --- | --- |
| Operational visibility | 15-30 seconds |
| Resource and support reporting | 30-60 seconds |
| Long retention | 60 seconds or longer, with sufficient Prometheus retention |

Select a higher frequency only when faster monitoring is useful. Higher
scraping frequency does not make these spec-derived metrics billing-grade.

## Troubleshoot

| Symptom | Check |
| --- | --- |
| No `openeverest_build_info` | The metrics endpoint is disabled or unreachable. Check the controller Service and the `controller.metrics.enabled` chart value. |
| Build info exists but inventory metrics do not | Wait for the elected controller to initialize its cache. Confirm Prometheus scrapes every controller replica. |
| Dashboard has no cluster values | A single-cluster installation may have no `cluster` label. Select **All**. For multiple clusters, configure the scrape-time `metric_relabel_configs` or ServiceMonitor metric relabeling. |
| Resource totals are lower than container requests | The metric uses Instance specs and does not see all provider-defaulted containers, sidecars or exporters. |
| Historical totals disagree with a current snapshot | Check the range, scrape interval, retention, missing samples, leader changes and Instance changes during the range. |
| CSV includes sensitive names | Restrict the time range and filters, or redact namespace, Instance and storage names before sharing. |

## Next steps

- [OpenEverest metrics reference](../../reference/metrics.md)
- [Database monitoring](../../use/monitoring.md)
- [Lifecycle events](../../administer/events.md)
