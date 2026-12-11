# Giant Swarm Platform: AI Conformance v1.37

`e2e.log`, `junit.xml` and `results.json` come from one run of the upstream
[AI Conformance test suite](https://github.com/kubernetes-sigs/ai-conformance/tree/9ffde80feace22e88603fb2a8b8d9832d5597b26/test)
at commit `9ffde80feace22e88603fb2a8b8d9832d5597b26` against a Giant Swarm
workload cluster on AWS. This page describes how to reproduce that run.

## Environment

- Giant Swarm release 37.0.0 for AWS, Kubernetes v1.37.3, Flatcar Container
  Linux, Cilium CNI.
- Two GPU node pools of `g5.xlarge` nodes (one NVIDIA A10G each): one node
  for the tests in general, and a pool that scales from 1 to 2 nodes for the
  cluster autoscaling test.
- GPUs are allocated through Dynamic Resource Allocation (DRA).

## Cluster setup

1. [Create a workload cluster](https://docs.giantswarm.io/getting-started/provision-your-first-workload-cluster/)
   with release 37.0.0 and these node pools on top of the default one:

   ```yaml
   global:
     nodePools:
       # Room for the controllers of the AI components, which don't tolerate
       # the taint of the GPU nodes.
       workers:
         instanceType: t3.2xlarge
         minSize: 2
         maxSize: 2
       gpu-static:
         instanceType: g4dn.xlarge
         # Other instance types with a single GPU to fall back to.
         instanceTypeOverrides: [g4dn.xlarge, g4dn.2xlarge, g5.xlarge, g4dn.4xlarge, g5.2xlarge]
         minSize: 1
         maxSize: 1
         rootVolumeSizeGB: 100
         customNodeTaints:
         - key: "nvidia.com/gpu"
           value: "Exists"
           effect: "NoSchedule"
       gpu-scale:
         instanceType: g4dn.xlarge
         instanceTypeOverrides: [g4dn.xlarge, g4dn.2xlarge, g5.xlarge, g4dn.4xlarge, g5.2xlarge]
         minSize: 1
         maxSize: 2
         rootVolumeSizeGB: 100
         customNodeLabels:
         - ai-conformance.giantswarm.io/pool=autoscaling
         customNodeTaints:
         - key: "nvidia.com/gpu"
           value: "Exists"
           effect: "NoSchedule"
   ```

2. Install these apps from the Giant Swarm catalog, for example with
   `kubectl gs template app`:

   | App | Version | Values |
   |---|---|---|
   | `gpu-operator` | 1.4.3 | see below |
   | `dra-driver-nvidia-gpu` | 26.0.0 | see below |
   | `kueue` | 0.5.0 | defaults |
   | `aws-lb-controller-bundle` | 6.3.0 | `clusterID` |
   | `gateway-api-bundle` | 2.3.0 | `clusterID`, `organization` |

   `gpu-operator`, without the device plugin as the GPUs are allocated
   through DRA. The `PATH` works around a problem of version 1.4.3, where the
   DCGM exporter and GPU Feature Discovery don't start without `/busybox`:

   ```yaml
   gpu-operator:
     validator:
       toolkit:
         env:
         - name: PATH
           value: /opt/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/busybox
     devicePlugin:
       enabled: false
   ```

   `dra-driver-nvidia-gpu`:

   ```yaml
   kubeletPlugin:
     tolerations:
     - key: "nvidia.com/gpu"
       operator: "Exists"
       effect: "NoSchedule"
   resources:
     gpus:
       enabled: true
     computeDomains:
       enabled: false
   gpuResourcesEnabledOverride: true
   ```

3. Allow the API server to reach the DCGM exporter, as the accelerator
   metrics test reads the metrics through the API server proxy and
   `kube-system` denies ingress by default:

   ```yaml
   apiVersion: cilium.io/v2
   kind: CiliumNetworkPolicy
   metadata:
     name: nvidia-dcgm-exporter-allow-scrape
     namespace: kube-system
   spec:
     endpointSelector:
       matchLabels:
         app: nvidia-dcgm-exporter
     ingress:
     - fromEntities:
       - kube-apiserver
       - remote-node
       - host
       toPorts:
       - ports:
         - port: "9400"
           protocol: TCP
   ```

4. Create the Kueue queues for the gang scheduling test:

   ```yaml
   apiVersion: kueue.x-k8s.io/v1beta2
   kind: ResourceFlavor
   metadata:
     name: e2e-flavor
   ---
   apiVersion: kueue.x-k8s.io/v1beta2
   kind: ClusterQueue
   metadata:
     name: e2e-cq
   spec:
     namespaceSelector: {}
     resourceGroups:
     - coveredResources: ["cpu", "memory"]
       flavors:
       - name: e2e-flavor
         resources:
         - name: "cpu"
           nominalQuota: 10
         - name: "memory"
           nominalQuota: 10Gi
   ---
   apiVersion: v1
   kind: Namespace
   metadata:
     name: ai-conformance-gang-scheduling
   ---
   apiVersion: kueue.x-k8s.io/v1beta2
   kind: LocalQueue
   metadata:
     name: e2e-lq
     namespace: ai-conformance-gang-scheduling
   spec:
     clusterQueue: e2e-cq
   ```

5. Giant Swarm clusters enforce the restricted Pod Security Standards with
   Kyverno. Kubeflow Trainer and the workloads of the tests (CUDA images
   running as root, among others) don't meet them, so create a Kyverno
   `PolicyException` for the restricted policies in `kubeflow-system` and in
   the namespaces of the tests. The baseline policies stay in force:

   ```yaml
   apiVersion: kyverno.io/v2
   kind: PolicyException
   metadata:
     name: ai-conformance-tests
     namespace: giantswarm
   spec:
     background: false
     match:
       any:
       - resources:
           kinds: [Pod, Deployment, StatefulSet, DaemonSet, ReplicaSet, Job, CronJob]
           namespaces:
           - kubeflow-system
           - ai-conformance*
           - accelerator-autoscaling-*
           - crd-controller-*
           - gang-scheduling-*
           - gateway-api-*
     exceptions:
     - policyName: disallow-capabilities-strict
       ruleNames: [require-drop-all, autogen-require-drop-all, autogen-cronjob-require-drop-all, adding-capabilities-strict, autogen-adding-capabilities-strict, autogen-cronjob-adding-capabilities-strict]
     - policyName: disallow-privilege-escalation
       ruleNames: [privilege-escalation, autogen-privilege-escalation, autogen-cronjob-privilege-escalation]
     - policyName: require-run-as-non-root-user
       ruleNames: [run-as-non-root-user, autogen-run-as-non-root-user, autogen-cronjob-run-as-non-root-user]
     - policyName: require-run-as-nonroot
       ruleNames: [run-as-non-root, autogen-run-as-non-root, autogen-cronjob-run-as-non-root]
     - policyName: restrict-seccomp-strict
       ruleNames: [check-seccomp-strict, autogen-check-seccomp-strict, autogen-cronjob-check-seccomp-strict]
     - policyName: restrict-volume-types
       ruleNames: [restricted-volumes, autogen-restricted-volumes, autogen-cronjob-restricted-volumes]
   ```

6. Install Kubeflow Trainer with Helm:

   ```bash
   helm upgrade -i kubeflow-trainer oci://ghcr.io/kubeflow/charts/kubeflow-trainer \
     --version 2.3.0 --namespace kubeflow-system --create-namespace \
     --set runtimes.defaultEnabled=true --wait
   ```

## Running the tests

```bash
git clone https://github.com/kubernetes-sigs/ai-conformance
cd ai-conformance
git checkout 9ffde80feace22e88603fb2a8b8d9832d5597b26

CGO_ENABLED=0 go run gotest.tools/gotestsum@latest \
  --format standard-verbose \
  --junitfile junit.xml \
  --jsonfile results.json \
  -- ./test -timeout 150m -args \
  -accelerator-type=nvidia \
  -gang-scheduler-name=kueue \
  -gang-scheduler-namespace=ai-conformance-gang-scheduling \
  -gang-job-labels=kueue.x-k8s.io/queue-name=e2e-lq \
  -gateway-api-class=giantswarm-default \
  -accelerator-metrics-namespace=kube-system \
  -accelerator-metrics-service-name=nvidia-dcgm-exporter \
  -autoscaler-node-pool-label=ai-conformance.giantswarm.io/pool=autoscaling \
  -operator-reconcile-timeout=15m 2>&1 | tee e2e.log
```

## Results

All tests that ran passed. Four tests were skipped:

| Test | Requirement | Reason |
|---|---|---|
| `TestHPAAutoscaling` | `pod_autoscaling` | Not configured for this run; verified through documentation. |
| `TestAIServiceMetrics` | `ai_service_metrics` | Not configured for this run; verified through documentation. |
| `TestAdvancedInferenceIngress` | `advanced_inference_ingress` | Not implemented. |
| `TestWorkloadSandboxing` | `workload_sandboxing` | Not implemented. |

`TestHPAMetricServer`, a unit test of the suite itself, was skipped as well
because the image the tests ran in has no `python3`.
