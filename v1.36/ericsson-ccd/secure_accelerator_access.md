# Secure Accelerator Access Validation

## Overview

This guide covers the validation of secure accelerator access using the NVIDIA Dynamic Resource
Allocation (DRA) plugin on Ericsson Cloud Container Distribution (ECCD) 2.35.

DRA is a Kubernetes feature that enables fine-grained, claim-based allocation of hardware resources
such as GPUs to workloads. This guide validates that resource isolation is enforced correctly
ensuring that pods cannot access accelerator devices that have not been explicitly allocated to
them.

## Step 1: Install the required DRA Add-on

See Step 1, 2, and 3 in driver_runtime_management_addon.md

## Tests

### Test 1: Verify Pod Cannot Access Unallocated GPU Resources

#### 1. Create the testing namespace and a DRA ResourceClaimTemplate with Accelerator device

```bash
kubectl apply -f - << 'EOF'
---
apiVersion: v1
kind: Namespace
metadata:
  name: testing
---
apiVersion: resource.k8s.io/v1
kind: ResourceClaimTemplate
metadata:
  name: single-gpu
  namespace: testing
spec:
  spec:
    devices:
      requests:
      - name: req-0
        exactly:
          deviceClassName: gpu.nvidia.com
          allocationMode: ExactCount
          count: 1
EOF
```

#### 2. Create a test application claiming the resource

```bash
export IMAGE_TAG=$(curl -s -q https://registry.eccd.local:5000/v2/httpd/tags/list | jq '.tags[]' -r | grep -v 'sha256')

cat <<EOF | envsubst | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: test-app
  namespace: testing
spec:
  replicas: 1
  selector:
    matchLabels:
      app: test-app
  template:
    metadata:
      labels:
        app: test-app
    spec:
      containers:
        - name: test-app
          image: registry.eccd.local:5000/httpd:${IMAGE_TAG}
          command: ["/bin/sh", "-c"]
          args:
            - |
              while true; do
                nvidia-smi -L
                sleep 30
              done
          resources:
            claims:
              - name: single-gpu
      resourceClaims:
        - name: single-gpu
          resourceClaimTemplateName: single-gpu
EOF
```

#### 3. Check the resource claim

```bash
kubectl get resourceclaim -n testing
```

Example output:

```bash
NAME                                         STATE                AGE
test-app-57db6d8576-xvq6d-single-gpu-nvk62   allocated,reserved   8s
```

#### 4. Check that the Accelerator is accessible in the pod

```bash
#Logs show the nvidia-smi tool listing the device
kubectl logs -n testing test-app-57db6d8576-xvq6d
```

Output:

```bash
GPU 0: NVIDIA L4 (UUID: GPU-56348138-8ad8-86c1-2a2a-a6278acaa04e)
```

Devices are also mounted in the pod

```bash
kubectl exec -it -n testing test-app-57db6d8576-xvq6d  -- ls -la /dev/nvidia*
```

```bash
crw-rw-rw-. 1 root root 505,   0 Dec 21 08:39 /dev/nvidia-uvm
crw-rw-rw-. 1 root root 505,   1 Dec 21 08:39 /dev/nvidia-uvm-tools
crw-rw-rw-. 1 root root 195,   0 Dec 21 08:39 /dev/nvidia0
crw-rw-rw-. 1 root root 195, 255 Dec 21 08:39 /dev/nvidiactl

/dev/nvidia-caps:
total 0
drwxr-xr-x. 2 root root     80 Dec 21 08:39 .
drwxr-xr-x. 6 root root    460 Dec 21 08:39 ..
cr--------. 1 root root 237, 1 Dec 21 08:39 nvidia-cap1
cr--r--r--. 1 root root 237, 2 Dec 21 08:39 nvidia-cap2
```

#### 5. Delete the deployment and apply it without the resource claim

```bash
#Delete the deployment
kubectl delete deployment -n testing test-app

#Create the deployment without resource claims
cat <<EOF | envsubst | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: test-app
  namespace: testing
spec:
  replicas: 1
  selector:
    matchLabels:
      app: test-app
  template:
    metadata:
      labels:
        app: test-app
    spec:
      containers:
        - name: test-app
          image: registry.eccd.local:5000/httpd:${IMAGE_TAG}
          command: ["/bin/sh", "-c"]
          args:
            - |
              while true; do
                nvidia-smi -L
                sleep 30
              done
         #resources:
         #   claims:
         #     - name: single-gpu
      resourceClaims:
        - name: single-gpu
          resourceClaimTemplateName: single-gpu
EOF
```

#### 6. Verify that the pod cannot access the accelerator

```bash
#Get the pod
kubectl get pods -n testing
```

```bash
NAME                       READY   STATUS    RESTARTS   AGE
test-app-58474dd4fb-mqhw4   1/1     Running   0          33s
```

```bash
kubectl logs -n testing test-app-58474dd4fb-mqhw4
```

Output:

```bash
/bin/sh: line 1: nvidia-smi: command not found
```

```bash
kubectl exec -it -n testing test-app-58474dd4fb-mqhw4  -- ls -la /dev/nvidia*
```

Output:

```bash
#Ensure that the container cannot access the GPU
kubectl exec -it -n testing test-app-86d7dbc84-bzh6v  -- ls -la /dev/nvidia*
ls: cannot access '/dev/nvidia0': No such file or directory
ls: cannot access '/dev/nvidia-caps': No such file or directory
ls: cannot access '/dev/nvidiactl': No such file or directory
ls: cannot access '/dev/nvidia-modeset': No such file or directory
ls: cannot access '/dev/nvidia-uvm': No such file or directory
ls: cannot access '/dev/nvidia-uvm-tools': No such file or directory
command terminated with exit code 2
```

The logs show that both the nvidia-smi tool and the GPU devices are not mounted and are not
accessible from the container.

#### Test 1 Cleanup

```bash
kubectl delete deployment -n testing test-app
```

### Test 2: Verify Pod Cannot Access GPU Devices Allocated to Another Pod

This scenario is covered by the Kubernetes upstream ai-conformance test for
TestSecureAcceleratorAccess (KAR-0049) at
(https://github.com/kubernetes-sigs/ai-conformance/blob/c36274a921e73a8f7cef968703fc1a779fafc937/test/ai_conformance_test.go#L14).
Successful execution of this test on the platform confirms that GPU isolation between pods is
enforced correctly.

#### 1. Clone repo and run the test in a pod with kubeconfig sourced

```bash
kubectl apply -f - <<'EOF'
  apiVersion: v1
  kind: Pod
  metadata:
    name: dra-ai-conformance
    namespace: testing
  spec:
    restartPolicy: Never
    tolerations:
      - key: node-role.kubernetes.io/control-plane
        operator: Exists
        effect: NoSchedule
    containers:
      - name: e2e
        image: golang:1.26
        env:
          - name: KUBECONFIG
            value: /kubeconfig/config
        command: ["/bin/bash", "-c"]
        args:
          - |
            set -e
            git clone --depth 1 https://github.com/kubernetes-sigs/ai-conformance /work/ai-conformance
            cd /work/ai-conformance
            go test -v ./test -run TestSecureAcceleratorAccess
        volumeMounts:
          - name: kubeconfig
            mountPath: /kubeconfig
            readOnly: true
          - name: work
            mountPath: /work
    volumes:
      - name: kubeconfig
        secret:
          secretName: testing-kubeconfig
      - name: work
        emptyDir: {}
EOF
```

Output:

```bash
=== RUN   TestSecureAcceleratorAccess
    util_test.go:406: Checking environment: Found ResourceSlice: 00000-gpu.nvidia.com-cp-bm17r24-w6lrd (Node: cp-bm17r24, Driver: gpu.nvidia.com, Devices: 1)
    util_test.go:311: Auto-detected allocation mode: dra
    util_test.go:278: Secure accelerator access test running with allocation mode: dra (accelerator node: cp-bm17r24)
=== RUN   TestSecureAcceleratorAccess/PositiveAccessTest
    util_test.go:750: Waiting for Pod pos-pod to be running...
    util_test.go:951: Waiting to see if Pod pos-pod/prober logs contain 'RESULT: ACCELERATOR_COUNT=1'...
    util_test.go:967: PASS: prober sees exactly 1 accelerator device(s).
=== RUN   TestSecureAcceleratorAccess/NegativeIsolationTest
    util_test.go:750: Waiting for Pod neg-pod to be running...
    util_test.go:951: Waiting to see if Pod neg-pod/prober logs contain 'RESULT: ACCELERATOR_COUNT=0'...
    util_test.go:967: PASS: prober sees exactly 0 accelerator device(s).
=== RUN   TestSecureAcceleratorAccess/MultiContainerIsolationTest
    util_test.go:750: Waiting for Pod multi-container-pod to be running...
    util_test.go:951: Waiting to see if Pod multi-container-pod/authorized logs contain 'RESULT: ACCELERATOR_COUNT=1'...
    util_test.go:967: PASS: authorized sees exactly 1 accelerator device(s).
    util_test.go:951: Waiting to see if Pod multi-container-pod/unauthorized logs contain 'RESULT: ACCELERATOR_COUNT=0'...
    util_test.go:967: PASS: unauthorized sees exactly 0 accelerator device(s).
=== NAME  TestSecureAcceleratorAccess
    ai_conformance_test.go:28: Cleaning up namespace ai-conformance-pq5rp...
--- PASS: TestSecureAcceleratorAccess (111.13s)
    --- PASS: TestSecureAcceleratorAccess/PositiveAccessTest (35.04s)
    --- PASS: TestSecureAcceleratorAccess/NegativeIsolationTest (35.03s)
    --- PASS: TestSecureAcceleratorAccess/MultiContainerIsolationTest (35.03s)
PASS
ok      github.com/kubernetes-sigs/ai-conformance/test  111.147s
```

## Cleanup

```bash
kubectl delete namespace testing
```
