# AI Service Metrics Validation

## Overview

This guide validates that the metrics exposed by the NVIDIA DCGM Exporter can be scraped and
consumed by Victoria Metrics.
The monitoring solution in Ericsson Cloud Container Distribution 2.36 is Victoria Metrics.

## Step 1: Install the GPU Operator

Refer to Step 1 in driver_runtime_management_addon.md

## Step 2: Enable the DCGM Exporter

See Step 2 and 3 in accelerator_metrics_addon.md

## Step 3: Verify the DCGM Metrics Are Being Scraped

Query the metrics through the Prometheus-compatible API of Victoria Metrics. The exporter endpoint
itself requires an authorized service account, so the metrics are read from the monitoring stack
that scrapes it.

```bash
#Query VMSelect for the DCGM Metrics
curl -s https://eric-victoria-metrics-cluster-vmselect.monitoring.svc.cluster.local:8481/select/0/prometheus/api/v1/query?query=DCGM_FI_DEV_PCIE_REPLAY_COUNTER | jq .

{
  "status": "success",
  "isPartial": false,
  "data": {
    "resultType": "vector",
    "result": [
      {
        "metric": {
          "__name__": "DCGM_FI_DEV_PCIE_REPLAY_COUNTER",
          "DCGM_FI_DRIVER_VERSION": "590.48.01",
          "Hostname": "cp-bm14r7",
          "UUID": "GPU-6d5c0ac5-74d7-3130-46f1-e93ed57f469a",
          "app": "nvidia-dcgm-exporter",
          "device": "nvidia0",
          "gpu": "0",
          "instance": "192.168.139.179:9400",
          "job": "kubernetes-service-endpoints",
          "kubernetes_name": "nvidia-dcgm-exporter",
          "kubernetes_namespace": "gpu-operator",
          "modelName": "Tesla T4",
          "nodename": "cp-bm14r7",
          "pci_bus_id": "00000000:37:00.0"
        },
        "value": [
          1772536457,
          "0"
        ]
      }
    ]
  },
  "stats": {
    "seriesFetched": "1",
    "executionTimeMsec": 1
  }
}
```

```bash
#List the DCGM metrics collected from the exporter
curl -sk "https://eric-victoria-metrics-cluster-vmselect.monitoring.svc.cluster.local:8481/select/0/prometheus/api/v1/label/__name__/values" | jq -r '.data[]' | grep '^DCGM_FI_'
```

The output lists the `DCGM_FI_DEV_` and `DCGM_FI_PROF_` metrics exposed by the exporter.

Query the metrics for per-accelerator utilization, memory usage, temperature, power draw, and
interconnect bandwidth

```bash
for METRIC in DCGM_FI_DEV_GPU_UTIL DCGM_FI_DEV_MEM_COPY_UTIL DCGM_FI_DEV_FB_USED DCGM_FI_DEV_FB_FREE \
  DCGM_FI_DEV_GPU_TEMP DCGM_FI_DEV_POWER_USAGE DCGM_FI_PROF_PCIE_TX_BYTES DCGM_FI_PROF_PCIE_RX_BYTES; do
  curl -sk "https://eric-victoria-metrics-cluster-vmselect.monitoring.svc.cluster.local:8481/select/0/prometheus/api/v1/query" --data-urlencode "query=${METRIC}" \
    | jq -r '.data.result[] | "\(.metric.__name__) gpu=\(.metric.gpu) model=\(.metric.modelName) node=\(.metric.Hostname) value=\(.value[1])"'
done
```

**Expected Output (example from a Tesla T4):**

```bash
DCGM_FI_DEV_GPU_UTIL gpu=0 model=NVIDIA L4 node=cp-bm17r24 value=0
DCGM_FI_DEV_MEM_COPY_UTIL gpu=0 model=NVIDIA L4 node=cp-bm17r24 value=0
DCGM_FI_DEV_FB_USED gpu=0 model=NVIDIA L4 node=cp-bm17r24 value=0
DCGM_FI_DEV_FB_FREE gpu=0 model=NVIDIA L4 node=cp-bm17r24 value=22565
DCGM_FI_DEV_GPU_TEMP gpu=0 model=NVIDIA L4 node=cp-bm17r24 value=37
DCGM_FI_DEV_POWER_USAGE gpu=0 model=NVIDIA L4 node=cp-bm17r24 value=16.561
DCGM_FI_PROF_PCIE_TX_BYTES gpu=0 model=NVIDIA L4 node=cp-bm17r24 value=174192
DCGM_FI_PROF_PCIE_RX_BYTES gpu=0 model=NVIDIA L4 node=cp-bm17r24 value=19813
```

The output contains one line for each GPU in the cluster for each metric.

**The above test confirms that the DCGM Exporter deployed by the NVIDIA DRA add-on exposes
per-accelerator utilization, memory usage, temperature, power draw, and PCIe bandwidth metrics in
the Prometheus exposition format, and that the metrics are collected by the cluster monitoring
stack.**
