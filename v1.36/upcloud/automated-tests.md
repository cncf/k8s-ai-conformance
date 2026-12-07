# Automated conformance tests

The upstream [AI Conformance test suite](https://github.com/kubernetes-sigs/ai-conformance/tree/main/test)
(commit `fd9ba2d8e445068a037a769ee90d9a8165be7677`) was run against UKS v1.36.4
in device-plugin mode. Results: [junit.xml](junit.xml), [e2e.log](e2e.log),
[results.json](results.json).

| Test | Requirement | Result |
|---|---|---|
| TestAcceleratorDriverRuntimeManagement | driver_runtime_management | PASS |
| TestGangScheduling | gang_scheduling | PASS |
| TestAcceleratorClusterAutoscaling | cluster_autoscaling | PASS |
| TestHPAAutoscaling | pod_autoscaling | PASS |
| TestAcceleratorPerformanceMetrics | accelerator_metrics | PASS |
| TestAIServiceMetrics | ai_service_metrics | PASS |
| TestSecureAcceleratorAccess | secure_accelerator_access | PASS |
| TestRobustCRDControllerOperation | robust_controller | PASS |
| TestGatewayAPIInference | ai_inference | PASS |
| TestWorkloadSandboxing | (not in the v1.36 spec) | SKIP (no sandbox RuntimeClass) |

GPU sharing is documented in [gpu-sharing.md](gpu-sharing.md).

## Environment

* UKS v1.36.4, Cilium 1.18.6, containerd 2.2.4, Debian 13
* Node groups:
  * `small`: 3 × `CLOUDNATIVE` CPU nodes
  * `gpu2`: 1 × `GPU-8xCPU-64GB-1xL40S`, tainted `nvidia.com/gpu=present:NoSchedule`, labeled `feature.node.kubernetes.io/pci-10de.present=true`
* NVIDIA L40S, driver 615.71.09 and NVIDIA Container Toolkit, pre-installed on the UKS GPU node image

## Setup

### GPU node group

The GPU node group is tainted so that only GPU workloads and DaemonSets run on
it. The cluster autoscaling test requires this: it refuses to run when other
workloads share the GPU pool.

```bash
upctl kubernetes node-group create <CLUSTER-UUID> --name gpu2 --count 1 \
  --plan GPU-8xCPU-64GB-1xL40S --taint nvidia.com/gpu=present:NoSchedule
```

### NVIDIA GPU Operator

The driver and toolkit come with the node image, so they are disabled in the
operator. The operator provides the device plugin, GPU Feature Discovery and
the DCGM exporter.

```bash
helm repo add nvidia https://helm.ngc.nvidia.com/nvidia && helm repo update
helm install --wait gpu-operator nvidia/gpu-operator \
  -n gpu-operator --create-namespace --version v26.7.2 \
  --set driver.enabled=false --set toolkit.enabled=false
```
Autoscaler tests currently have an issue with Nvidia GPU operator scheduling test pods on the nodes, to get around that:
```bash
kubectl patch clusterpolicy cluster-policy --type=merge -p '{
  "spec":{"validator":{
    "cuda":{"env":[{"name":"WITH_WORKLOAD","value":"false"}]},
    "plugin":{"env":[{"name":"WITH_WORKLOAD","value":"false"}]}
  }}}'
```

Guide: https://upcloud.com/docs/guides/gpu-workloads-managed-kubernetes/

### Cluster autoscaler

The autoscaler is installed as described in
https://upcloud.com/docs/guides/cluster-autoscaler/, but with version v1.37.0. Two flags shorten the
scale-down delay so that the test finishes within its 30-minute timeout:

```bash
kubectl -n kube-system patch deploy cluster-autoscaler --type=json -p='[
  {"op":"add","path":"/spec/template/spec/containers/0/command/-","value":"--scale-down-unneeded-time=5m"},
  {"op":"add","path":"/spec/template/spec/containers/0/command/-","value":"--scale-down-delay-after-add=5m"}]'
```

### Gateway API

We ship Cilium out of the box, GatewayAPI can be enabled with docs at:
https://upcloud.com/docs/guides/gateway-api-migration/#install-gateway-api-crds
https://upcloud.com/docs/guides/gateway-api-migration/#enable-gateway-api-in-cilium

### Test prerequisites

These are installed with the upstream setup scripts in `test/e2e/setup.d`:

```bash
git clone https://github.com/kubernetes-sigs/ai-conformance && cd ai-conformance
export E2E_TEST_ARGS_FILE=$PWD/e2e-args.txt
bash test/e2e/setup.d/10-cert-manager.sh
bash test/e2e/setup.d/40-kubeflow-trainer.sh 
bash test/e2e/setup.d/50-kube-prometheus-stack.sh
bash test/e2e/setup.d/50-gang-scheduler.sh
bash test/e2e/setup.d/50-prometheus-adapter.sh
```



## Run

```bash
go test -v -count=1 -timeout 120m ./test \
  -skip '^TestWorkloadSandboxing$' \
  -allocation-mode=device-plugin \
  -service-metrics-prometheus-service=monitoring/prometheus-operated:9090 \
  -service-metrics-scrape-labels=release=kube-prometheus-stack \
  -gang-job-labels=kueue.x-k8s.io/queue-name=e2e-lq \
  -gang-scheduler-name=kueue \
  -gang-scheduler-namespace=ai-conformance-gang-scheduling \
  -hpa-custom-metric-name=ai_conformance_hpa_queue_depth \
  -accelerator-metrics-namespace=gpu-operator \
  -accelerator-metrics-service-name=nvidia-dcgm-exporter \
  -autoscaler-node-pool-label=uks.upcloud.com/gpu-node=true \
  -autoscaler-scale-up-timeout=30m \
  -autoscaler-scale-down-timeout=30m \
  -operator-reconcile-timeout=10m \
  -gateway-api-timeout=40m \
  -json > results.json
jq -j 'select(.Output != null) | .Output' results.json > e2e.log
go run gotest.tools/gotestsum@latest --junitfile junit.xml --raw-command -- cat results.json
```
