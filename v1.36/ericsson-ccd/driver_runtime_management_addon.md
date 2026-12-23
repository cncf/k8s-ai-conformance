# Accelerator Driver and Runtime Management Validation

## Overview

On Ericsson Cloud Container Distribution (ECCD) 2.35, the NVIDIA DRA add-on installs and maintains
the accelerator drivers and the container runtime configuration on GPU nodes. The add-on deploys the
following components in the `ccd-ai` namespace:

- A driver installer DaemonSet that installs the NVIDIA userspace drivers and the NVIDIA container
  toolkit on the GPU nodes. The installer runs an init container for the installation and a sidecar
  container that monitors the health of the installation.
- The NVIDIA DRA driver, which publishes the GPU devices to the Kubernetes API.
- A DRA kubelet plugin on each GPU node.

The NVIDIA DRA driver exposes the driver version and the CUDA driver version as device attributes in
the `ResourceSlice` objects. The installed driver and runtime can therefore be verified through the
DRA mechanism, without logging on to the nodes. All commands are executed on a control plane node of
the ECCD deployment.

## Step 1: Enable the NVIDIA DRA Add-on

Add the add-on to the CCDADM configuration file. The GPU worker nodes must carry the
`nvidia.com/dra-kubelet-plugin=true` label in the node pool configuration.

```yaml
addons:
  # ...other add-ons...
  - name: nvidia-dra
    spec: {}
```

## Step 2: Verify the Driver Installer and the DRA Components

```bash
kubectl get pods -n ccd-ai -o wide | grep -i nvidia
```

The output lists the driver installer, the DRA driver, and the DRA kubelet plugin pods in the
`Running` state on the GPU nodes.

## Step 3: Verify That the Driver Is Published as a DeviceClass

```bash
kubectl get deviceclasses
```

The output contains at least the `gpu.nvidia.com` device class.

Example output:

```bash
NAME                  AGE
gpu.nvidia.com        11h
mig.nvidia.com        11h
vfio.gpu.nvidia.com   11h
```

## Step 4: Read the Driver and Runtime Versions from the DRA Device Attributes

```bash
kubectl get resourceslices -o yaml
```

Example output:

```bash
apiVersion: v1
items:
- apiVersion: resource.k8s.io/v1
  kind: ResourceSlice
  metadata:
    creationTimestamp: "2026-12-18T06:56:24Z"
    generateName: 00000-gpu.nvidia.com-cp-bm17r24-
    generation: 1
    name: 00000-gpu.nvidia.com-cp-bm17r24-w6lrd
    ownerReferences:
    - apiVersion: v1
      controller: true
      kind: Node
      name: cp-bm17r24
      uid: 55e5b373-4397-4db1-97cd-4c7f88c8bda3
    resourceVersion: "9372"
    uid: 7b648021-6bd0-416f-b77c-97cb7c4affc1
  spec:
    devices:
    - attributes:
        architecture:
          string: Ada Lovelace
        brand:
          string: Nvidia
        cudaComputeCapability:
          version: 8.x.
        cudaDriverVersion:
          version: 13.x.x
        driverVersion:
          version: 595.x.x
        productName:
          string: NVIDIA L4
        resource.kubernetes.io/numaNode:
          int: 0
        resource.kubernetes.io/pciBusID:
          string: 0000:c1:00.0
        resource.kubernetes.io/pcieRoot:
          string: pci0000:c0
        type:
          string: gpu
        uuid:
          string: GPU-xxxxx
      capacity:
        memory:
          value: 23034Mi
      name: gpu-0
    driver: gpu.nvidia.com
    nodeName: cp-bm17r24
    pool:
      generation: 1
      name: cp-bm17r24
      resourceSliceCount: 1
kind: List
metadata:
  resourceVersion: ""
```

## Step 5: Verify That a Workload Is Bound to the Verified Device

A pod references a `ResourceClaimTemplate`. The scheduler binds a device from the published
`ResourceSlice` to the generated claim before the pod starts.

Create a namespace, a `ResourceClaimTemplate` for one GPU, and a test pod that uses the claim

```bash
#Get the image tag for the httpd image
export IMAGE_TAG=$(curl -s -q https://registry.eccd.local:5000/v2/httpd/tags/list | jq '.tags[]' -r | grep -v 'sha256')

cat <<EOF | envsubst | kubectl apply -f -
apiVersion: v1
kind: Namespace
metadata:
  name: driver-test
---
apiVersion: resource.k8s.io/v1
kind: ResourceClaimTemplate
metadata:
  name: single-gpu
  namespace: driver-test
spec:
  spec:
    devices:
      requests:
        - name: gpu
          exactly:
            deviceClassName: gpu.nvidia.com
            allocationMode: ExactCount
            count: 1
---
apiVersion: v1
kind: Pod
metadata:
  name: driver-test-pod
  namespace: driver-test
spec:
  containers:
    - name: test
      image: registry.eccd.local:5000/httpd:${IMAGE_TAG}
      command: ["/bin/sh", "-c", "trap : TERM INT; sleep infinity & wait"]
      resources:
        claims:
          - name: gpu
  resourceClaims:
    - name: gpu
      resourceClaimTemplateName: single-gpu
EOF
```

Verify that the pod is running and that the generated claim is allocated

```bash
kubectl get pod,resourceclaim -n driver-test
```

The pod is in the `Running` state and the claim is in the `allocated,reserved` state.

Confirm that the container runtime exposes the allocated GPU and the installed driver to the
container

```bash
kubectl exec -n driver-test driver-test-pod -- nvidia-smi --query-gpu=name,uuid,driver_version --format=csv
```

Example output:

```bash
name, uuid, driver_version
NVIDIA L4, GPU-56348138-8ad8-86c1-2a2a-a6278acaa04e, 595.x.x
```

**The above test confirms that the accelerator driver and container runtime are installed and
maintained by the NVIDIA DRA add-on, which includes a health monitoring sidecar on each GPU node,
and that the installed driver and CUDA versions are discoverable through the DRA ResourceSlice
attributes.**

## Cleanup

```bash
kubectl delete namespace driver-test
```
