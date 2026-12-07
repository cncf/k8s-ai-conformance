# GPU sharing (time-slicing)

NVIDIA L40S does not support MIG, so it is shared by time-slicing, using the
NVIDIA GPU Operator's device plugin. One physical GPU is advertised as N
schedulable replicas, so the GPU can be oversubscribed.

## Prerequisites
* Have UKS cluster running
* Have a node group that has Nvidia L40S accelerator
* NVIDIA GPU Operator installed, see [automated-tests.md](automated-tests.md#setup)

## Enable time-slicing

```bash
kubectl apply -f - <<EOF
apiVersion: v1
kind: ConfigMap
metadata:
  name: time-slicing-config
  namespace: gpu-operator
data:
  L40S: |
    version: v1
    sharing:
      timeSlicing:
        renameByDefault: true
        resources:
          - name: nvidia.com/gpu
            replicas: 10
EOF

kubectl patch clusterpolicies.nvidia.com/cluster-policy --type merge \
  -p '{"spec": {"devicePlugin": {"config": {"name": "time-slicing-config", "default": "L40S"}}}}'
```

The node now advertises 10 shared GPUs:

```bash
$ kubectl get node <GPU-NODE> -o json | jq '{allocatable: (.status.allocatable|with_entries(select(.key|startswith("nvidia")))), labels: (.metadata.labels|with_entries(select(.key|test("replicas|sharing-strategy|product"))))}'
{
  "allocatable": {
    "nvidia.com/gpu": "0",
    "nvidia.com/gpu.shared": "10"
  },
  "labels": {
    "nvidia.com/gpu.product": "NVIDIA-L40S",
    "nvidia.com/gpu.replicas": "10",
    "nvidia.com/gpu.sharing-strategy": "time-slicing"
  }
}
```

## Run several pods on one physical GPU

```bash
kubectl apply -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: time-slicing-demo
spec:
  replicas: 4
  selector:
    matchLabels: {app: time-slicing-demo}
  template:
    metadata:
      labels: {app: time-slicing-demo}
    spec:
      containers:
      - name: cuda
        image: nvidia/cuda:12.4.1-base-ubuntu22.04
        command: ["bash","-c","nvidia-smi -L; sleep 3600"]
        resources:
          limits:
            nvidia.com/gpu.shared: 1
EOF
```

All four pods run at the same time and see the same physical GPU (same UUID):

```
NAME                                 READY   STATUS    NODE
time-slicing-demo-565c99cdbf-dngpc   1/1     Running   gpu1-4pjx2-zk98w
time-slicing-demo-565c99cdbf-gp65j   1/1     Running   gpu1-4pjx2-zk98w
time-slicing-demo-565c99cdbf-jbxlt   1/1     Running   gpu1-4pjx2-zk98w
time-slicing-demo-565c99cdbf-nxwwl   1/1     Running   gpu1-4pjx2-zk98w

pod/time-slicing-demo-565c99cdbf-dngpc: GPU 0: NVIDIA L40S (UUID: GPU-3954ee34-7d85-96a2-8755-8586744d85dc)
pod/time-slicing-demo-565c99cdbf-gp65j: GPU 0: NVIDIA L40S (UUID: GPU-3954ee34-7d85-96a2-8755-8586744d85dc)
pod/time-slicing-demo-565c99cdbf-jbxlt: GPU 0: NVIDIA L40S (UUID: GPU-3954ee34-7d85-96a2-8755-8586744d85dc)
pod/time-slicing-demo-565c99cdbf-nxwwl: GPU 0: NVIDIA L40S (UUID: GPU-3954ee34-7d85-96a2-8755-8586744d85dc)

Allocated resources:
  nvidia.com/gpu         0            0
  nvidia.com/gpu.shared  4            4
```

## MIG

GPU node plans with MIG-capable accelerators can be partitioned with the GPU
Operator's MIG manager instead. See https://upcloud.com/docs/guides/nvidia-mig-on-kubernetes
