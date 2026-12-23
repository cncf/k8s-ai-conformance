# Coredge Kubernetes Platform (CKP) v1.35.6-ckp: AI Conformance for Kubernetes v1.35

CKP is Coredge's Kubernetes distribution. It is installed and managed with `ckpctl`, Coredge's command-line tool, on machines that the customer provides.

## Files

- [PRODUCT.yaml](PRODUCT.yaml): the checklist
- [e2e.log](e2e.log) and [junit.xml](junit.xml): results of the upstream AI Conformance test suite
- [pod_autoscaling.md](pod_autoscaling.md): evidence for `pod_autoscaling`
- [dra_support.md](dra_support.md): evidence for `dra_support`

## Test environment

| Item | Value |
|---|---|
| Kubernetes | v1.35.6-ckp |
| Installer | ckpctl v1.4.0 |
| Control plane | 1 node, AWS m6i.xlarge |
| GPU worker | 1 node, AWS g4dn.xlarge, one NVIDIA Tesla T4 |
| Operating system | Ubuntu 24.04.5 LTS, kernel 7.0.0-1021-aws |
| Container runtime | containerd 2.2.5 |
| Network | Calico v3.33.1 |
| NVIDIA driver | 580.196.07 |
| GPU allocation | NVIDIA device plugin 0.20.2 |

## How to set up the cluster

1. Install CKP on two Ubuntu 24.04 machines. The GPU machine is given with `--gpu-workers`, and `ckpctl` installs the NVIDIA driver and container toolkit on it.

   ```bash
   ckpctl deploy --byoh --os ubuntu --k8s-version 1.35.6 --cni calico \
     --masters <control-plane-ip> --gpu-workers <gpu-node-ip> \
     --ssh-user ubuntu --ssh-key <path-to-key>
   ```

2. Allow ordinary pods on the control plane, because the test cluster has only two nodes.

   ```bash
   kubectl taint nodes --all node-role.kubernetes.io/control-plane:NoSchedule-
   ```

3. Install the CKP GPU add-on. It contains the NVIDIA device plugin, dcgm-exporter and node-feature-discovery.

   ```bash
   ckpctl addon install nvidia-gpu
   ```

4. Install the AI components with the setup scripts of the test suite (`test/e2e/setup.d`).

   | Component | Version |
   |---|---|
   | cert-manager | v1.19.2 |
   | Kubeflow Trainer | 2.3.0 |
   | Gateway API | v1.6.3 |
   | Gateway API Inference Extension | v1.6.2 |
   | agentgateway | v1.7.0 |
   | Kueue | v0.18.2 |
   | kube-prometheus-stack | 91.9.0 |
   | prometheus-adapter | 5.3.0 |

## Test results

We ran [kubernetes-sigs/ai-conformance](https://github.com/kubernetes-sigs/ai-conformance) at commit [`c36274a`](https://github.com/kubernetes-sigs/ai-conformance/tree/c36274a921e73a8f7cef968703fc1a779fafc937/test) on 22 December 2026. No test failed.

| Test | Requirement | Level | Result |
|---|---|---|---|
| `TestAcceleratorPerformanceMetrics` | `accelerator_metrics` | MUST | Passed |
| `TestGatewayAPIInference` | `ai_inference` | MUST | Passed |
| `TestAIServiceMetrics` | `ai_service_metrics` | MUST | Passed |
| `TestAcceleratorClusterAutoscaling` | `cluster_autoscaling` | MUST | Skipped: not applicable, see the notes in `PRODUCT.yaml` |
| `TestGangScheduling` | `gang_scheduling` | MUST | Passed |
| `TestHPAAutoscaling` | `pod_autoscaling` | MUST | Skipped: needs two GPUs, see [pod_autoscaling.md](pod_autoscaling.md) |
| `TestRobustCRDControllerOperation` | `robust_controller` | MUST | Passed |
| `TestSecureAcceleratorAccess` | `secure_accelerator_access` | MUST | Passed |
| `TestAdvancedInferenceIngress` | `advanced_inference_ingress` | not in the v1.35 checklist | Passed |
| `TestAcceleratorDriverRuntimeManagement` | `driver_runtime_management` | SHOULD | Passed |
| `TestWorkloadSandboxing` | `workload_sandboxing` | not in the v1.35 checklist | Skipped: optional |

TestHPAAutoscaling was left unconfigured, so the log shows it as skipped, because the test needs at least two GPUs free at once (-hpa-max-replicas must be 2 or more) and our test cluster had one. See [pod_autoscaling.md](pod_autoscaling.md).
