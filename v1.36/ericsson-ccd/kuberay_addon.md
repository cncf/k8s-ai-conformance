# KubeRay Installation and Validation Guide

This guide covers uploading Ray images to Kubernetes registry, installing KubeRay operator and
cluster, and validating with two methods.
(Method 1: Using Existing RayCluster, Method 2: Using RayJob with Ephemeral Cluster)

Note: All the commands in the following steps are to be executed on a control plane node of the
Ericsson CCD deployment.

## Overview

KubeRay is a Kubernetes operator that simplifies deploying, managing, and scaling Ray applications
(AI/ML workloads) on Kubernetes. It automates the lifecycle of Ray clusters, including auto-scaling,
fault tolerance, and support for heterogeneous hardware (GPUs). KubeRay manages the RayCluster,
RayJob, and RayService custom resources.

On Ericsson Cloud Container Distribution (ECCD) 2.35, KubeRay is provided as the `kuberay` add-on,
which is delivered in a separate product package. The add-on deploys the KubeRay CRDs and the
KubeRay operator in the `ccd-ai` namespace, and the package ships the Ray cluster image to the
internal registry.

## Step 1: Enable the KubeRay Add-on

Add the add-on to the CCDADM configuration file. The KubeRay product package must be provided in the
CCDADM configuration alongside the add-on configuration.

```yaml
addons:
  # ...other add-ons...
  - name: kuberay
    spec: {}
```

On Bare Metal and Single Server deployments, the operator is scheduled on control plane nodes. On
Virtual Machine deployments, it is scheduled on worker nodes. The `deploy_in_workers` field
overrides this placement.

## Step 2: Verify the KubeRay Operator and CRDs

```bash
kubectl get deployment -n ccd-ai -l app.kubernetes.io/name=kuberay-operator

kubectl get crd | grep ray.io
```

The operator Deployment is ready, and the output lists the `rayclusters.ray.io`,
`raycronjobs.ray.io`, `rayjobs.ray.io`, and `rayservices.ray.io` CRDs.

## Step 2: Install RayCluster

```bash
helm install raycluster-test kuberay/ray-cluster \
  --version 1.7.0 \
  --set 'head.tolerations[0].key=node-role.kubernetes.io/control-plane' \
  --set 'head.tolerations[0].operator=Exists' \
  --set 'head.tolerations[0].effect=NoSchedule' \
  --set 'worker.tolerations[0].key=node-role.kubernetes.io/control-plane' \
  --set 'worker.tolerations[0].operator=Exists' \
  --set 'worker.tolerations[0].effect=NoSchedule' \
```

Verify that the RayCluster is ready and that the head and worker pods are running

```bash
kubectl get raycluster raycluster-test-kuberay
kubectl get pods -l ray.io/cluster=raycluster-test-kuberay
```

Run a distributed task on the cluster from the head pod

```bash
HEAD_POD=$(kubectl get pods \
  -l ray.io/cluster=raycluster-test-kuberay,ray.io/node-type=head \
  -o jsonpath='{.items[0].metadata.name}')

kubectl exec ${HEAD_POD} -- python -c "
import ray
import time

ray.init(address='auto')

@ray.remote
def distributed_task(x):
    time.sleep(1)
    return x * x

futures = [distributed_task.remote(i) for i in range(10)]
results = ray.get(futures)

print(f'Distributed task results: {results}')
print(f'Cluster resources: {ray.cluster_resources()}')
print('VALIDATION SUCCESS: Existing cluster validated')
"
```

**Expected Output:**

```bash
Distributed task results: [0, 1, 4, 9, 16, 25, 36, 49, 64, 81]
Cluster resources: {'CPU': ..., 'memory': ..., 'node:10.244.0.5': 1.0, ...}
VALIDATION SUCCESS: Existing cluster validated
```

## Validation Method 2: Using a RayJob with an Ephemeral Cluster

This method creates a RayJob that provisions its own ephemeral cluster, runs the validation, and
deletes the cluster after the job finishes.

### Step 1: Create Validation Script ConfigMap

Create the validation script as a ConfigMap

```bash
kubectl create namespace ray-job

kubectl apply -f - <<'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: ray-validate-script
  namespace: ray-job
data:
  validate.py: |
    print("=== VALIDATE.PY STARTING ===")
    import ray
    import os
    import socket
    import time

    ray.init(address="auto")

    # Wait up to 30 seconds for the head and the two workers
    print("Waiting for workers to be available...")
    for i in range(30):
        resources = ray.cluster_resources()
        total_cpus = resources.get("CPU", 0)
        print(f"Available CPUs: {total_cpus}")
        if total_cpus >= 3:
            break
        time.sleep(1)
    else:
        print("Warning: Not all workers may be available")

    # Submit more tasks than the head node has CPUs to force distribution
    @ray.remote(num_cpus=1)
    def task(x):
        import socket
        import os
        import time
        time.sleep(1)
        return {
            "result": x * 2,
            "node": socket.gethostname(),
            "pid": os.getpid()
        }

    print("Submitting distributed tasks...")
    futures = [task.remote(i) for i in range(20)]
    results = ray.get(futures)

    nodes = set(r["node"] for r in results)
    workers = set((r["node"], r["pid"]) for r in results)
    print(f"Results: {[r['result'] for r in results]}")
    print(f"Nodes used: {len(nodes)} -> {list(nodes)}")
    print(f"Workers used: {len(workers)}")
    print(f"Cluster resources: {ray.cluster_resources()}")
    print(f"Available resources: {ray.available_resources()}")

    if len(nodes) >= 2 and len(workers) >= 2:
        print("VALIDATION SUCCESS: Distributed across multiple nodes and workers")
    else:
        print(f"VALIDATION FAILED: Only {len(nodes)} nodes and {len(workers)} workers used")
    print("=== VALIDATE.PY COMPLETED ===")
EOF
```

### Step 2: Create and Run RayJob

```bash
kubectl apply -f - <<EOF
apiVersion: ray.io/v1
kind: RayJob
metadata:
  name: ray-distributed-validate
  namespace: ray-job
spec:
  entrypoint: python /tmp/scripts/validate.py
  rayClusterSpec:
    rayVersion: "2.52.0"
    headGroupSpec:
      rayStartParams:
        num-cpus: "1"
      template:
        spec:
          tolerations:
            - key: node-role.kubernetes.io/control-plane
              operator: Exists
              effect: NoSchedule
          containers:
            - name: ray-head
              image: rayproject/ray:2.52.0
              volumeMounts:
                - name: script
                  mountPath: /tmp/scripts
          volumes:
            - name: script
              configMap:
                name: ray-validate-script
    workerGroupSpecs:
      - groupName: workers
        replicas: 2
        minReplicas: 2
        maxReplicas: 2
        rayStartParams:
          num-cpus: "1"
        template:
          spec:
            affinity:
              podAntiAffinity:
                preferredDuringSchedulingIgnoredDuringExecution:
                  - weight: 100
                    podAffinityTerm:
                      labelSelector:
                        matchExpressions:
                          - key: ray.io/node-type
                            operator: In
                            values: ["worker"]
                      topologyKey: kubernetes.io/hostname
            tolerations:
              - key: node-role.kubernetes.io/control-plane
                operator: Exists
                effect: NoSchedule
            containers:
              - name: ray-worker
                image: rayproject/ray:2.52.0
  shutdownAfterJobFinishes: true
  ttlSecondsAfterFinished: 30
EOF
```

### Step 3: Monitor RayJob Completion

```bash
# Watch job status
kubectl get rayjob ray-distributed-validate -n ray-job -w

# Check job logs
kubectl logs -n ray-job job/ray-distributed-validate --tail=100
```

**Expected Output:**

```bash
=== VALIDATE.PY STARTING ===
Waiting for workers to be available...
Available CPUs: 3.0
Submitting distributed tasks...
Results: [0, 2, 4, 6, 8, 10, 12, 14, 16, 18, 20, 22, 24, 26, 28, 30, 32, 34, 36, 38]
Nodes used: 3 -> ['ray-distributed-validate-xxx-head-xxx', 'ray-distributed-validate-xxx-workers-worker-xxx', ...]
Workers used: 3
Cluster resources: {'node:192.168.8.188': 1.0,'CPU': 3.0, 'memory': 138017004341.0, ...}
Available resources: {'node:192.168.8.188': 1.0, 'CPU': 3.0, 'memory': 138017004341.0, ...}
VALIDATION SUCCESS: Distributed across multiple nodes and workers
=== VALIDATE.PY COMPLETED ===
```

**The above test confirms that the KubeRay add-on operator and its CRDs are installed on ECCD, and
that the operator reconciles RayCluster and RayJob resources into working distributed Ray
clusters.**

## Cleanup

```bash
# Method 1: Delete existing cluster
helm uninstall raycluster-test -n default

# Method 2: RayJob auto-cleans, but delete namespace if needed
kubectl delete namespace ray-job
```
