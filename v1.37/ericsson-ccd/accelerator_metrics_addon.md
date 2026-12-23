# Accelerator Metrics Validation

## Overview

Accelerator metrics from NVIDIA GPUs are exposed by the NVIDIA DCGM Exporter, which collects GPU
telemetry through the Data Center GPU Manager (DCGM) and exposes it as Prometheus-compatible metrics
on a `/metrics` endpoint.

On Ericsson Cloud Container Distribution (ECCD) 2.36, the DCGM Exporter is deployed by the
`nvidia-dra` add-on, which is delivered in a separate product package. The add-on deploys the NVIDIA
driver installer, the NVIDIA DRA driver, and, when enabled, the `nvidia-dcgm-exporter` DaemonSet in
the `ccd-ai` namespace. The DCGM Exporter image is not included in the ECCD software package and is
uploaded to the cluster registry before the exporter is enabled. The cluster monitoring stack
scrapes the exporter automatically.

This guide enables the DCGM Exporter in the `nvidia-dra` add-on and validates the metrics it exposes
through the Victoria Metrics API. All commands are executed on a control plane node of the ECCD
deployment.

## Step 1: Enable the NVIDIA DRA Add-on

Add the add-on to the CCDADM configuration file, without the DCGM Exporter. The NVIDIA DRA product
package must be provided in the CCDADM configuration alongside the add-on configuration. The GPU
worker nodes must carry the `nvidia.com/dra-kubelet-plugin=true` label in the node pool
configuration.

See Step 1 in driver_runtime_management_addon.md

## Step 2: Upload the DCGM Exporter Image to the Cluster Registry

Copy the NVIDIA DCGM Exporter image to the application registry. Replace `<user>` and `<password>`
with the application registry credentials from the `cr-registry` add-on configuration.

```bash
export DCGM_IMAGE=dcgm-exporter:4.4.2-4.7.0-distroless

user="<user>"
pass="<password>"

skopeo copy \
  --dest-creds=${user}:${pass} \
  docker://nvcr.io/nvidia/k8s/${DCGM_IMAGE} \
  docker://k8s-registry.eccd.local/${DCGM_IMAGE}
```

## Step 3: Enable the DCGM Exporter

Update the add-on configuration with the uploaded image, then apply the updated configuration with
CCDADM

```yaml
addons:
  # ...other add-ons...
  - name: nvidia-dra
    spec:
      dcgm_exporter:
        enabled: true
        image: "k8s-registry.eccd.local/dcgm-exporter:4.4.2-4.7.0-distroless"
```

## Step 4: Verify the DCGM Exporter

```bash
kubectl get daemonset nvidia-dcgm-exporter -n ccd-ai
kubectl get pods -n ccd-ai -o wide | grep dcgm-exporter
```

The DaemonSet has one ready pod on each GPU node, and the pods are in the `Running` state.

## Step 5: Read the Metrics from the DCGM Exporter Endpoint

The exporter serves its metrics over HTTPS on port 9400 through a `kube-rbac-proxy` sidecar. The
proxy forwards a request only when the caller presents a bearer token that is authorized to `get`
the `/metrics` URL.

Create a service account with read access to the metrics endpoint, and a short-lived token for it

```bash
kubectl create namespace metric-test
kubectl create serviceaccount metrics-reader -n metric-test

kubectl apply -f - <<'EOF'
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: dcgm-metrics-reader
rules:
  - nonResourceURLs: ["/metrics"]
    verbs: ["get"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: dcgm-metrics-reader
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: dcgm-metrics-reader
subjects:
  - kind: ServiceAccount
    name: metrics-reader
    namespace: metric-test
EOF

TOKEN=$(kubectl create token metrics-reader -n metric-test --duration=10m)
```

Read the metrics for per-accelerator utilization, memory usage, temperature, power draw, and
interconnect bandwidth from an exporter pod.

```bash
curl -s -H "Authorization: Bearer ${TOKEN}" "https://nvidia-dcgm-exporter.ccd-ai.svc.cluster.local:9400/metrics"
```

Example output:

```bash
# HELP DCGM_FI_DEV_SM_CLOCK SM clock frequency (in MHz).
# TYPE DCGM_FI_DEV_SM_CLOCK gauge
DCGM_FI_DEV_SM_CLOCK{gpu="0",UUID="GPU-56348138-8ad8-86c1-2a2a-a6278acaa04e",pci_bus_id="00000000:C1:00.0",device="nvidia0",modelName="NVIDIA L4",Hostname="cp-bm17r24",DCGM_FI_DRIVER_VERSION="595.71.05"} 210
# HELP DCGM_FI_DEV_MEM_CLOCK Memory clock frequency (in MHz).
# TYPE DCGM_FI_DEV_MEM_CLOCK gauge
DCGM_FI_DEV_MEM_CLOCK{gpu="0",UUID="GPU-56348138-8ad8-86c1-2a2a-a6278acaa04e",pci_bus_id="00000000:C1:00.0",device="nvidia0",modelName="NVIDIA L4",Hostname="cp-bm17r24",DCGM_FI_DRIVER_VERSION="595.71.05"} 405
# HELP DCGM_FI_DEV_MEMORY_TEMP Memory temperature (in C).
# TYPE DCGM_FI_DEV_MEMORY_TEMP gauge
DCGM_FI_DEV_MEMORY_TEMP{gpu="0",UUID="GPU-56348138-8ad8-86c1-2a2a-a6278acaa04e",pci_bus_id="00000000:C1:00.0",device="nvidia0",modelName="NVIDIA L4",Hostname="cp-bm17r24",DCGM_FI_DRIVER_VERSION="595.71.05"} 0
# HELP DCGM_FI_DEV_GPU_TEMP GPU temperature (in C).
# TYPE DCGM_FI_DEV_GPU_TEMP gauge
DCGM_FI_DEV_GPU_TEMP{gpu="0",UUID="GPU-56348138-8ad8-86c1-2a2a-a6278acaa04e",pci_bus_id="00000000:C1:00.0",device="nvidia0",modelName="NVIDIA L4",Hostname="cp-bm17r24",DCGM_FI_DRIVER_VERSION="595.71.05"} 37
# HELP DCGM_FI_DEV_POWER_USAGE Power draw (in W).
# TYPE DCGM_FI_DEV_POWER_USAGE gauge
DCGM_FI_DEV_POWER_USAGE{gpu="0",UUID="GPU-56348138-8ad8-86c1-2a2a-a6278acaa04e",pci_bus_id="00000000:C1:00.0",device="nvidia0",modelName="NVIDIA L4",Hostname="cp-bm17r24",DCGM_FI_DRIVER_VERSION="595.71.05"} 16.561000
# HELP DCGM_FI_DEV_TOTAL_ENERGY_CONSUMPTION Total energy consumption since boot (in mJ).
# TYPE DCGM_FI_DEV_TOTAL_ENERGY_CONSUMPTION counter
DCGM_FI_DEV_TOTAL_ENERGY_CONSUMPTION{gpu="0",UUID="GPU-56348138-8ad8-86c1-2a2a-a6278acaa04e",pci_bus_id="00000000:C1:00.0",device="nvidia0",modelName="NVIDIA L4",Hostname="cp-bm17r24",DCGM_FI_DRIVER_VERSION="595.71.05"} 14616697
# HELP DCGM_FI_DEV_PCIE_REPLAY_COUNTER Total number of PCIe retries.
# TYPE DCGM_FI_DEV_PCIE_REPLAY_COUNTER counter
DCGM_FI_DEV_PCIE_REPLAY_COUNTER{gpu="0",UUID="GPU-56348138-8ad8-86c1-2a2a-a6278acaa04e",pci_bus_id="00000000:C1:00.0",device="nvidia0",modelName="NVIDIA L4",Hostname="cp-bm17r24",DCGM_FI_DRIVER_VERSION="595.71.05"} 0
# HELP DCGM_FI_DEV_GPU_UTIL GPU utilization (in %).
# TYPE DCGM_FI_DEV_GPU_UTIL gauge
DCGM_FI_DEV_GPU_UTIL{gpu="0",UUID="GPU-56348138-8ad8-86c1-2a2a-a6278acaa04e",pci_bus_id="00000000:C1:00.0",device="nvidia0",modelName="NVIDIA L4",Hostname="cp-bm17r24",DCGM_FI_DRIVER_VERSION="595.71.05"} 0
# HELP DCGM_FI_DEV_MEM_COPY_UTIL Memory utilization (in %).
# TYPE DCGM_FI_DEV_MEM_COPY_UTIL gauge
DCGM_FI_DEV_MEM_COPY_UTIL{gpu="0",UUID="GPU-56348138-8ad8-86c1-2a2a-a6278acaa04e",pci_bus_id="00000000:C1:00.0",device="nvidia0",modelName="NVIDIA L4",Hostname="cp-bm17r24",DCGM_FI_DRIVER_VERSION="595.71.05"} 0
# HELP DCGM_FI_DEV_ENC_UTIL Encoder utilization (in %).
# TYPE DCGM_FI_DEV_ENC_UTIL gauge
DCGM_FI_DEV_ENC_UTIL{gpu="0",UUID="GPU-56348138-8ad8-86c1-2a2a-a6278acaa04e",pci_bus_id="00000000:C1:00.0",device="nvidia0",modelName="NVIDIA L4",Hostname="cp-bm17r24",DCGM_FI_DRIVER_VERSION="595.71.05"} 0
# HELP DCGM_FI_DEV_DEC_UTIL Decoder utilization (in %).
# TYPE DCGM_FI_DEV_DEC_UTIL gauge
DCGM_FI_DEV_DEC_UTIL{gpu="0",UUID="GPU-56348138-8ad8-86c1-2a2a-a6278acaa04e",pci_bus_id="00000000:C1:00.0",device="nvidia0",modelName="NVIDIA L4",Hostname="cp-bm17r24",DCGM_FI_DRIVER_VERSION="595.71.05"} 0
# HELP DCGM_FI_DEV_FB_FREE Framebuffer memory free (in MiB).
# TYPE DCGM_FI_DEV_FB_FREE gauge
DCGM_FI_DEV_FB_FREE{gpu="0",UUID="GPU-56348138-8ad8-86c1-2a2a-a6278acaa04e",pci_bus_id="00000000:C1:00.0",device="nvidia0",modelName="NVIDIA L4",Hostname="cp-bm17r24",DCGM_FI_DRIVER_VERSION="595.71.05"} 22565
# HELP DCGM_FI_DEV_FB_USED Framebuffer memory used (in MiB).
# TYPE DCGM_FI_DEV_FB_USED gauge
DCGM_FI_DEV_FB_USED{gpu="0",UUID="GPU-56348138-8ad8-86c1-2a2a-a6278acaa04e",pci_bus_id="00000000:C1:00.0",device="nvidia0",modelName="NVIDIA L4",Hostname="cp-bm17r24",DCGM_FI_DRIVER_VERSION="595.71.05"} 0
# HELP DCGM_FI_DEV_FB_RESERVED Framebuffer memory reserved (in MiB).
# TYPE DCGM_FI_DEV_FB_RESERVED gauge
DCGM_FI_DEV_FB_RESERVED{gpu="0",UUID="GPU-56348138-8ad8-86c1-2a2a-a6278acaa04e",pci_bus_id="00000000:C1:00.0",device="nvidia0",modelName="NVIDIA L4",Hostname="cp-bm17r24",DCGM_FI_DRIVER_VERSION="595.71.05"} 468
# HELP DCGM_FI_DEV_UNCORRECTABLE_REMAPPED_ROWS Number of remapped rows for uncorrectable errors
# TYPE DCGM_FI_DEV_UNCORRECTABLE_REMAPPED_ROWS counter
DCGM_FI_DEV_UNCORRECTABLE_REMAPPED_ROWS{gpu="0",UUID="GPU-56348138-8ad8-86c1-2a2a-a6278acaa04e",pci_bus_id="00000000:C1:00.0",device="nvidia0",modelName="NVIDIA L4",Hostname="cp-bm17r24",DCGM_FI_DRIVER_VERSION="595.71.05"} 0
# HELP DCGM_FI_DEV_CORRECTABLE_REMAPPED_ROWS Number of remapped rows for correctable errors
# TYPE DCGM_FI_DEV_CORRECTABLE_REMAPPED_ROWS counter
DCGM_FI_DEV_CORRECTABLE_REMAPPED_ROWS{gpu="0",UUID="GPU-56348138-8ad8-86c1-2a2a-a6278acaa04e",pci_bus_id="00000000:C1:00.0",device="nvidia0",modelName="NVIDIA L4",Hostname="cp-bm17r24",DCGM_FI_DRIVER_VERSION="595.71.05"} 0
# HELP DCGM_FI_DEV_ROW_REMAP_FAILURE Whether remapping of rows has failed
# TYPE DCGM_FI_DEV_ROW_REMAP_FAILURE gauge
DCGM_FI_DEV_ROW_REMAP_FAILURE{gpu="0",UUID="GPU-56348138-8ad8-86c1-2a2a-a6278acaa04e",pci_bus_id="00000000:C1:00.0",device="nvidia0",modelName="NVIDIA L4",Hostname="cp-bm17r24",DCGM_FI_DRIVER_VERSION="595.71.05"} 0
# HELP DCGM_FI_DEV_VGPU_LICENSE_STATUS vGPU License status
# TYPE DCGM_FI_DEV_VGPU_LICENSE_STATUS gauge
DCGM_FI_DEV_VGPU_LICENSE_STATUS{gpu="0",UUID="GPU-56348138-8ad8-86c1-2a2a-a6278acaa04e",pci_bus_id="00000000:C1:00.0",device="nvidia0",modelName="NVIDIA L4",Hostname="cp-bm17r24",DCGM_FI_DRIVER_VERSION="595.71.05"} 0
# HELP DCGM_FI_PROF_GR_ENGINE_ACTIVE Ratio of time the graphics engine is active.
# TYPE DCGM_FI_PROF_GR_ENGINE_ACTIVE gauge
DCGM_FI_PROF_GR_ENGINE_ACTIVE{gpu="0",UUID="GPU-56348138-8ad8-86c1-2a2a-a6278acaa04e",pci_bus_id="00000000:C1:00.0",device="nvidia0",modelName="NVIDIA L4",Hostname="cp-bm17r24",DCGM_FI_DRIVER_VERSION="595.71.05"} 0.000000
# HELP DCGM_FI_PROF_PIPE_TENSOR_ACTIVE Ratio of cycles the tensor (HMMA) pipe is active.
# TYPE DCGM_FI_PROF_PIPE_TENSOR_ACTIVE gauge
DCGM_FI_PROF_PIPE_TENSOR_ACTIVE{gpu="0",UUID="GPU-56348138-8ad8-86c1-2a2a-a6278acaa04e",pci_bus_id="00000000:C1:00.0",device="nvidia0",modelName="NVIDIA L4",Hostname="cp-bm17r24",DCGM_FI_DRIVER_VERSION="595.71.05"} 0.000000
# HELP DCGM_FI_PROF_DRAM_ACTIVE Ratio of cycles the device memory interface is active sending or receiving data.
# TYPE DCGM_FI_PROF_DRAM_ACTIVE gauge
DCGM_FI_PROF_DRAM_ACTIVE{gpu="0",UUID="GPU-56348138-8ad8-86c1-2a2a-a6278acaa04e",pci_bus_id="00000000:C1:00.0",device="nvidia0",modelName="NVIDIA L4",Hostname="cp-bm17r24",DCGM_FI_DRIVER_VERSION="595.71.05"} 0.000000
# HELP DCGM_FI_PROF_PCIE_TX_BYTES The rate of data transmitted over the PCIe bus - including both protocol headers and data payloads - in bytes per second.
# TYPE DCGM_FI_PROF_PCIE_TX_BYTES gauge
DCGM_FI_PROF_PCIE_TX_BYTES{gpu="0",UUID="GPU-56348138-8ad8-86c1-2a2a-a6278acaa04e",pci_bus_id="00000000:C1:00.0",device="nvidia0",modelName="NVIDIA L4",Hostname="cp-bm17r24",DCGM_FI_DRIVER_VERSION="595.71.05"} 174384
# HELP DCGM_FI_PROF_PCIE_RX_BYTES The rate of data received over the PCIe bus - including both protocol headers and data payloads - in bytes per second.
# TYPE DCGM_FI_PROF_PCIE_RX_BYTES gauge
DCGM_FI_PROF_PCIE_RX_BYTES{gpu="0",UUID="GPU-56348138-8ad8-86c1-2a2a-a6278acaa04e",pci_bus_id="00000000:C1:00.0",device="nvidia0",modelName="NVIDIA L4",Hostname="cp-bm17r24",DCGM_FI_DRIVER_VERSION="595.71.05"} 19882
```

**The above test confirms that the DCGM Exporter deployed by the NVIDIA DRA add-on exposes
per-accelerator utilization, memory usage, temperature, power draw, and PCIe bandwidth metrics in
the Prometheus exposition format, and that the metrics are collected by the DCGM and DRA add-on
monitoring stack.**

## Cleanup

```bash
kubectl delete clusterrolebindings.rbac.authorization.k8s.io dcgm-metrics-reader
kubectl delete clusterroles.rbac.authorization.k8s.io dcgm-metrics-reader
kubectl delete namespace metric-test
```
