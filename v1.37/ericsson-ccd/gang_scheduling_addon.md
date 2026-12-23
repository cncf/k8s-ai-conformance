# Gang Scheduling Validation

This guide covers installing Kueue via ECCD add-on,
configuring queue infrastructure, and validating gang scheduling (all-or-nothing)
behavior on CCD clusters.

## Overview

Gang scheduling ensures that a group of related pods are scheduled together
or not at all. This prevents resource fragmentation and deadlocks in distributed
workloads. Kueue is the Kubernetes SIGs job queueing system that provides this
capability through its workload admission and quota management pipeline.

## Prerequisites

- CCD cluster with Kubernetes 1.29+ (ECCD 2.36 is compatible)
- kubectl and helm access to the cluster

This guide enables the add-on, creates the queue infrastructure, and validates the all-or-nothing
admission of a Job. All commands are executed on a control plane node of the ECCD deployment.

## Step 1: Enable the Gang Scheduling Add-on

Add the add-on to the CCDADM configuration file. The gang scheduling product package must be
provided in the CCDADM configuration alongside the add-on configuration.

```yaml
addons:
  # ...other add-ons...
  - name: gang-scheduling
    spec: {}
```

## Step 2: Verify the Kueue Controller

```bash
kubectl get deployment kueue-controller-manager -n ccd-ai
kubectl get crd | grep kueue.x-k8s.io
```

The Deployment is ready, and the output lists the Kueue CRDs

## Step 3: Create the Test Namespace and the Queue Infrastructure

```bash
kubectl create namespace gang-scheduling-test

kubectl apply -f - <<'EOF'
apiVersion: kueue.x-k8s.io/v1beta2
kind: ResourceFlavor
metadata:
  name: default-flavor
---
apiVersion: kueue.x-k8s.io/v1beta2
kind: ClusterQueue
metadata:
  name: gang-test-cq
spec:
  namespaceSelector: {}
  queueingStrategy: BestEffortFIFO
  resourceGroups:
    - coveredResources: ["cpu", "memory"]
      flavors:
        - name: default-flavor
          resources:
            - name: cpu
              nominalQuota: "10"
            - name: memory
              nominalQuota: "10Gi"
---
apiVersion: kueue.x-k8s.io/v1beta2
kind: LocalQueue
metadata:
  name: gang-test-lq
  namespace: gang-scheduling-test
spec:
  clusterQueue: gang-test-cq
EOF
```

Verify that the ClusterQueue is active

```bash
kubectl get clusterqueue gang-test-cq \
  -o jsonpath='{.status.conditions[?(@.type=="Active")].status}{"\n"}'
```

## Validation Method 1: Gang Scheduling Job (All-or-Nothing)

The Job runs three pods in parallel. Kueue admits the Job as one workload when the quota for all
three pods is available. The Job uses an image from the ECCD internal registry.

```bash
export IMAGE_TAG=$(curl -s -q https://registry.eccd.local:5000/v2/httpd/tags/list | jq '.tags[]' -r | grep -v 'sha256')
```

```bash
cat <<EOF | kubectl apply -f -
apiVersion: batch/v1
kind: Job
metadata:
  name: gang-test-job
  namespace: gang-scheduling-test
  labels:
    kueue.x-k8s.io/queue-name: gang-test-lq
spec:
  completions: 3
  parallelism: 3
  suspend: true
  template:
    spec:
      tolerations:
        - key: node-role.kubernetes.io/control-plane
          operator: Exists
          effect: NoSchedule
      containers:
        - name: worker
          image: registry.eccd.local:5000/httpd:${IMAGE_TAG}
          command: ["sh", "-c"]
          args:
            - |
              echo "=== GANG SCHEDULING VALIDATION ==="
              echo "Pod: \$HOSTNAME"
              echo "Start time: \$(date -u +%Y-%m-%dT%H:%M:%SZ)"
              sleep 5
              echo "GANG MEMBER COMPLETED"
          resources:
            requests:
              cpu: "100m"
              memory: "64Mi"
            limits:
              cpu: "200m"
              memory: "128Mi"
      restartPolicy: Never
  backoffLimit: 0
EOF
```

Verify that the workload is admitted and that the three pods run and complete

```bash
kubectl get workloads -n gang-scheduling-test
kubectl wait --for=condition=complete --timeout=120s job/gang-test-job -n gang-scheduling-test
kubectl logs -n gang-scheduling-test -l job-name=gang-test-job
```

**Expected Output:**

```bash
NAME                      QUEUE          RESERVED IN    ADMITTED   FINISHED   AGE
job-gang-test-job-ed96e   gang-test-lq   gang-test-cq   True       True       26s

job.batch/gang-test-job condition met

=== GANG SCHEDULING VALIDATION ===
Pod: gang-test-job-xxxxx
Start time: 2026-12-09T10:25:35Z
GANG MEMBER COMPLETED
=== GANG SCHEDULING VALIDATION ===
Pod: gang-test-job-xxxxx
Start time: 2026-12-09T10:25:35Z
GANG MEMBER COMPLETED
=== GANG SCHEDULING VALIDATION ===
Pod: gang-test-job-xxxxx
Start time: 2026-12-11T19:46:56Z
GANG MEMBER COMPLETED
```

The log contains one block for each of the three pods, with start times within the same second.

## Validation Method 2: Gang Rejection (Insufficient Resources)

The Job requests five pods with 5 CPUs each, 25 CPUs in total, which exceeds the ClusterQueue quota
of 10 CPUs. Kueue does not admit the workload, so no pod is created, even though the quota is
sufficient for two of the pods.

```bash
cat <<EOF | kubectl apply -f -
apiVersion: batch/v1
kind: Job
metadata:
  name: gang-oversized-job
  namespace: gang-scheduling-test
  labels:
    kueue.x-k8s.io/queue-name: gang-test-lq
spec:
  completions: 5
  parallelism: 5
  suspend: true
  template:
    spec:
      tolerations:
        - key: node-role.kubernetes.io/control-plane
          operator: Exists
          effect: NoSchedule
      containers:
        - name: worker
          image: registry.eccd.local:5000/httpd:${IMAGE_TAG}
          command: ["sleep", "10"]
          resources:
            requests:
              cpu: "5"
              memory: "1Gi"
      restartPolicy: Never
  backoffLimit: 0
EOF
```

Verify that the workload is not admitted and that no pod is created for the Job

```bash
kubectl get workloads -n gang-scheduling-test
kubectl get pods -n gang-scheduling-test -l job-name=gang-oversized-job
kubectl get workloads -n gang-scheduling-test \
  -o jsonpath='{range .items[?(@.metadata.ownerReferences[0].name=="gang-oversized-job")]}{.status.conditions[?(@.type=="QuotaReserved")].message}{"\n"}{end}'
```

**Expected Output:**

```bash
NAME                            QUEUE          RESERVED IN    ADMITTED   FINISHED   AGE
job-gang-oversized-job-xxxxx    gang-test-lq                                        10s
job-gang-test-job-xxxxx         gang-test-lq   gang-test-cq   True       True       2m

No resources found in gang-scheduling-test namespace.

couldn't assign flavors to pod set main: insufficient quota for cpu in flavor default-flavor, previously considered podsets requests (0) + current podset request (25) > maximum capacity (10)

```

## Cleanup

The Kueue controller is managed by the add-on and is not removed.

```bash
kubectl delete namespace gang-scheduling-test
kubectl delete clusterqueue gang-test-cq
kubectl delete resourceflavor default-flavor
```
