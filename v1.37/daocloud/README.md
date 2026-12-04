# DaoCloud Enterprise – Kubernetes AI Conformance v1.37

[DaoCloud Enterprise (DCE)](https://docs.daocloud.io/en/dce/) is a Kubernetes platform from DaoCloud.
The [product checklist](PRODUCT.yaml) covers the v1.37 requirements and links to the supporting evidence.

## How to run the suite

### 1. Create the cluster

In the DCE console, open **Container Management** and [create a worker cluster](https://docs.daocloud.io/en/kpanda/user-guide/clusters/create-cluster/).
The submitted run used DCE v5.0, Kubernetes v1.37.0 and three VMware nodes running Ubuntu 22.04.4 with containerd 2.3.7.

Set `KUBECONFIG` to the cluster's kubeconfig. Use a Bash shell with Git, Go 1.25 or later, kubectl and jq.

```bash
kubectl config current-context
kubectl version
kubectl get nodes -o wide
```

### 2. Prepare the workloads and metrics

| Component | Configuration |
| --- | --- |
| Kueue v0.18.2 | Create ClusterQueue `ai-v137-cq` with 500m CPU and 512Mi memory. Bind LocalQueue `ai-v137-lq` in namespace `ai-conformance-gang-v137` to it. |
| JobSet v0.12.0 and Kubeflow Trainer v2.3.0 | Configure `ai-v137-cpu-training` as a single-node ClusterTrainingRuntime that runs a CPU training job to completion. |
| Gateway API v1.6.3 and agentgateway v1.7.0 | Create GatewayClass `agentgateway-clusterip` with controller `agentgateway.dev/agentgateway` and a ClusterIP data plane Service. |
| Prometheus v3.16.0 | Expose the `prometheus` Service on port `web` in `ai-conformance-monitoring`. Discover EndpointSlices for Services labeled `monitoring=ai-conformance`. |
| prometheus-adapter v0.12.0 | Scrape the `metrics` port of Pods labeled `ai-conformance.kubernetes.io/hpa-metric-source=true` every 15 seconds in Prometheus. Retain the `namespace` and `pod` labels and publish `ai_conformance_hpa_queue_depth` as a per-Pod metric. |

Check the queues, the custom metrics API, the training runtime and the GatewayClass.

```bash
kubectl wait clusterqueue/ai-v137-cq --for=condition=Active --timeout=90s
kubectl wait -n ai-conformance-gang-v137 localqueue/ai-v137-lq --for=condition=Active --timeout=90s
kubectl wait apiservice/v1beta1.custom.metrics.k8s.io --for=condition=Available --timeout=90s
kubectl get clustertrainingruntime ai-v137-cpu-training
kubectl get gatewayclass agentgateway-clusterip
```

## Running the tests

Check out the [upstream suite](https://github.com/kubernetes-sigs/ai-conformance/tree/9b080e0d157f4353e122dcf288a60a1f205c646b/test)
at the revision used for the submitted run. Create a temporary directory for the
Service template and reports.

```bash
git clone https://github.com/kubernetes-sigs/ai-conformance.git ai-conformance-suite
cd ai-conformance-suite
git checkout --detach 9b080e0d157f4353e122dcf288a60a1f205c646b
out=$(mktemp -d)
cat > "$out/service-metrics-scrape.yaml" <<'YAML'
apiVersion: v1
kind: Service
metadata:
  name: "{{.ServiceName}}-scrape"
  namespace: "{{.Namespace}}"
  labels:
    monitoring: ai-conformance
  annotations:
    prometheus.io/scrape_interval: "{{.ScrapeInterval}}"
spec:
  selector:
    "{{.AppLabelKey}}": "{{.AppLabelValue}}"
  ports:
  - name: "{{.PortName}}"
    port: {{.Port}}
    targetPort: {{.Port}}
YAML
```

In the same shell, set `METRICS_NAMESPACE`, `METRICS_SERVICE` and `METRICS_PORT`
to the namespace, Service name and port of the cluster's accelerator metrics endpoint.
The command selects all eight MUST cases. Leaving `-autoscaler-node-pool-label`
unset skips node autoscaling on a fixed cluster.

```bash
cases='^(TestSecureAcceleratorAccess|TestAcceleratorPerformanceMetrics|TestHPAAutoscaling|TestAcceleratorClusterAutoscaling|TestAIServiceMetrics|TestGangScheduling|TestGatewayAPIInference|TestRobustCRDControllerOperation)$'
go test -count=1 -timeout=90m -run "$cases" -json ./test -args \
  -allocation-mode=device-plugin \
  -accelerator-metrics-namespace="${METRICS_NAMESPACE:?Set METRICS_NAMESPACE}" \
  -accelerator-metrics-service-name="${METRICS_SERVICE:?Set METRICS_SERVICE}" \
  -accelerator-metrics-service-port="${METRICS_PORT:?Set METRICS_PORT}" \
  -hpa-custom-metric-name=ai_conformance_hpa_queue_depth \
  -service-metrics-prometheus-service=ai-conformance-monitoring/prometheus:web \
  -service-metrics-scrape-manifest="$out/service-metrics-scrape.yaml" \
  -gang-scheduler-name=kueue -gang-scheduler-namespace=ai-conformance-gang-v137 \
  -gang-job-labels=kueue.x-k8s.io/queue-name=ai-v137-lq \
  -gateway-api-class=agentgateway-clusterip \
  -operator=kubeflow-trainer -operator-runtime-name=ai-v137-cpu-training \
  -operator-reconcile-timeout=6m > "$out/results.json"
```

### Collect the results

Save the raw [Go test events](results.json) as emitted by the suite.
Generate the [text log](e2e.log) and [JUnit report](junit.xml) from that same file.

```bash
jq -rj 'select(.Action=="output") | .Output' "$out/results.json" > "$out/e2e.log"
go run gotest.tools/gotestsum@v1.13.0 --junitfile "$out/junit.xml" --raw-command -- cat "$out/results.json"
```
