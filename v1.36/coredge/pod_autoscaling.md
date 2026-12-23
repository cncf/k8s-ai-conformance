# Pod autoscaling for GPU workloads on CKP 1.36.6

Requirement: `pod_autoscaling`. The HorizontalPodAutoscaler (HPA) must work for pods that use accelerators, including scaling on custom metrics.

CKP serves the upstream `autoscaling/v2` API and runs the upstream HPA controller. Pods that request `nvidia.com/gpu` are ordinary pods to the HPA, so no CKP-specific setting is needed. This guide shows how to scale a GPU Deployment on GPU utilization.

> **About the test run:** `TestHPAAutoscaling` was skipped in our run, because it needs two GPUs at the same time and the test cluster had one. This requirement is therefore supported by this guide and not by a test result. The prerequisites below (metrics-server, dcgm-exporter, Prometheus and prometheus-adapter) were running on the test cluster.

## How it works

1. `dcgm-exporter`, part of the CKP `nvidia-gpu` add-on, reports the utilization of each GPU and the pod that uses it.
2. Prometheus collects the metric.
3. prometheus-adapter serves it through the `custom.metrics.k8s.io` API.
4. The HPA reads it for each pod and changes the number of replicas.

## Prerequisites

- A CKP 1.36.6 cluster with at least two free NVIDIA GPUs, because each replica in this example uses one GPU
- GPU nodes added with `ckpctl` (`--gpu-workers`)
- `kubectl` and `helm`

## 1. Install the GPU add-on

```bash
ckpctl addon install nvidia-gpu
kubectl get nodes -o custom-columns='NODE:.metadata.name,GPUS:.status.allocatable.nvidia\.com/gpu'
```

## 2. Install Prometheus

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update prometheus-community
helm upgrade --install kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  --version 91.9.0 --namespace monitoring --create-namespace --wait --timeout 10m
```

## 3. Collect the GPU metrics

This ServiceMonitor tells Prometheus to read the `dcgm-exporter` of the add-on.

```bash
kubectl apply -f - <<'YAML'
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: dcgm-exporter
  namespace: nvidia-gpu
  labels:
    release: kube-prometheus-stack
spec:
  selector:
    matchLabels:
      app.kubernetes.io/name: dcgm-exporter
  endpoints:
  - port: metrics
    path: /metrics
    interval: 15s
YAML
```

Prometheus keeps the labels of the GPU pod as `exported_namespace` and `exported_pod`. The adapter uses them in the next step.

## 4. Serve the metric to the HPA

```bash
cat > adapter-values.yaml <<'YAML'
prometheus:
  url: http://prometheus-operated.monitoring.svc
  port: 9090
metricsRelistInterval: 30s
rules:
  default: false
  custom:
  - seriesQuery: 'DCGM_FI_DEV_GPU_UTIL{exported_namespace!="",exported_pod!=""}'
    resources:
      overrides:
        exported_namespace: {resource: "namespace"}
        exported_pod: {resource: "pod"}
    name:
      matches: "^DCGM_FI_DEV_GPU_UTIL$"
      as: "gpu_utilization"
    metricsQuery: 'avg(<<.Series>>{<<.LabelMatchers>>}) by (<<.GroupBy>>)'
YAML

helm upgrade --install prometheus-adapter prometheus-community/prometheus-adapter \
  --version 5.3.0 --namespace monitoring --values adapter-values.yaml --wait --timeout 10m
kubectl wait apiservice/v1beta1.custom.metrics.k8s.io --for=condition=Available --timeout=5m
```

## 5. Deploy a GPU workload

Each pod requests one GPU and keeps it busy with NVIDIA's `nbody` sample.

```bash
kubectl create namespace gpu-hpa
kubectl apply -f - <<'YAML'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: gpu-load
  namespace: gpu-hpa
spec:
  replicas: 1
  selector:
    matchLabels:
      app: gpu-load
  template:
    metadata:
      labels:
        app: gpu-load
    spec:
      containers:
      - name: nbody
        image: nvcr.io/nvidia/k8s/cuda-sample:nbody-cuda11.7.1-ubuntu18.04
        command: ["/bin/sh", "-c"]
        args: ["while true; do /cuda-samples/nbody -benchmark -numbodies=100000 -i=1000; done"]
        resources:
          limits:
            nvidia.com/gpu: 1
YAML
kubectl -n gpu-hpa rollout status deployment/gpu-load --timeout=5m
```

Check that the custom metrics API reports a value for the pod. It can take a minute or two to appear.

```bash
kubectl get --raw '/apis/custom.metrics.k8s.io/v1beta1/namespaces/gpu-hpa/pods/*/gpu_utilization'
```

## 6. Create the HPA

```bash
kubectl apply -f - <<'YAML'
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: gpu-load
  namespace: gpu-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: gpu-load
  minReplicas: 1
  maxReplicas: 2
  metrics:
  - type: Pods
    pods:
      metric:
        name: gpu_utilization
      target:
        type: AverageValue
        averageValue: "60"
YAML
```

## 7. Watch it scale

```bash
kubectl -n gpu-hpa get hpa gpu-load --watch
kubectl -n gpu-hpa describe hpa gpu-load
kubectl -n gpu-hpa get pods -o wide
```

**Expected result:** when the average GPU utilization is above 60, the HPA raises the Deployment to two replicas, and each pod gets its own GPU. When the average falls well below 60, the HPA returns to one replica after its stabilization window (five minutes by default).

If there is no free GPU, the new pod stays `Pending` until one is available.

The same steps work for other metrics. For an inference server, use a metric such as queue depth: add a ServiceMonitor for the server, add a rule to the adapter, and use the metric's name in the HPA.

## Clean up

```bash
kubectl delete namespace gpu-hpa
```
