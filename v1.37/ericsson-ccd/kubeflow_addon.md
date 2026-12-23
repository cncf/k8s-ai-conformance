# Kubeflow Validation

This guide enables the add-on and validates that the operator pods run, that their admission
webhooks are operational, and that the operators reconcile their custom resources.
Method 1 validates the LeaderWorkerSet (LWS) operator, and Method 2 validates the KServe
`LLMInferenceService` operator.

Note: All the commands in the following steps are to be executed on a control plane node of the
Ericsson CCD deployment.

## Overview

KServe is provided by the `kubeflow` add-on. The add-on is the model-serving control plane of ECCD
and deploys the following operators in the `ccd-ai` namespace:

- The KServe `LLMInferenceService` controller, which reconciles `LLMInferenceService` resources into
  model serving workloads. This capability is enabled by default.
- The LeaderWorkerSet (LWS) controller, which schedules groups of leader and worker pods for
  multi-node model serving. The controller is always installed, because the LLM inference controller
  depends on the LWS resources.
- Optionally, the KServe `InferenceService` controller for predictive models, and the KServe
  `LocalModel` controller for caching models on nodes.

## Step 1: Enable the Kubeflow Add-on

Add the add-on to the CCDADM configuration file. The AI value pack path must be provided in the
CCDADM configuration alongside the add-on configuration.

```yaml
addons:
  # ...other add-ons...
  - name: kubeflow
    spec: {}
```

With the default settings, the LLM Inference capability and the LWS controller are deployed.

## Step 2: Verify the Operators and CRDs

```bash
kubectl get deployment -n ccd-ai llmisvc-controller-manager lws-controller-manager

kubectl get crd llminferenceservices.serving.kserve.io llminferenceserviceconfigs.serving.kserve.io leaderworkersets.leaderworkerset.x-k8s.io
```

Expected Output:

```bash
NAME                                           SCOPE        VERSIONS                     CREATED AT
llminferenceservices.serving.kserve.io         Namespaced   v1alpha1,v1alpha2(storage)   2026-12-18T06:56:23Z
llminferenceserviceconfigs.serving.kserve.io   Namespaced   v1alpha1,v1alpha2(storage)   2026-12-18T06:56:23Z
leaderworkersets.leaderworkerset.x-k8s.io      Namespaced   v1(storage)                  2026-12-18T06:56:19Z
```

Both Deployments are ready, and the output lists the three CRDs.

## Step 3: Verify the Admission Webhooks

List the webhook configurations of the operators and their failure policy

```bash
kubectl get validatingwebhookconfigurations,mutatingwebhookconfigurations \
  -o custom-columns='NAME:.metadata.name,FAILURE-POLICY:.webhooks[*].failurePolicy' \
  | grep -iE 'NAME|lws|llmisvc|kserve'
```

Expected Output:

```bash
NAME                                                FAILURE-POLICY
clusterservingruntime.serving.kserve.io             Fail
inferencegraph.serving.kserve.io                    Fail
inferenceservice.serving.kserve.io                  Fail
llminferenceservice.serving.kserve.io               Fail,Fail
llminferenceserviceconfig.serving.kserve.io         Fail,Fail
localmodelcache.serving.kserve.io                   Fail
lws-validating-webhook-configuration                Fail,Fail
servingruntime.serving.kserve.io                    Fail
trainedmodel.serving.kserve.io                      Fail
inferenceservice.serving.kserve.io                  Fail,Fail
llminferenceservice.serving.kserve.io               Fail,Fail
lws-mutating-webhook-configuration                  Fail,Fail
```

The output lists the webhook configurations of the LWS and KServe operators. A webhook with the
`Fail` failure policy must respond before the API server accepts a resource, so each successful
create in the following methods also confirms that the webhook is operational.

Confirm that the webhook Services have endpoints

```bash
kubectl get endpointslices -n ccd-ai -l kubernetes.io/service-name=lws-webhook-service
kubectl get endpointslices -n ccd-ai -l kubernetes.io/service-name=llmisvc-webhook-server-service
```

Expected Output:

```bash
NAME                        ADDRESSTYPE   PORTS   ENDPOINTS        AGE
lws-webhook-service-58qq2   IPv4          9443    192.168.45.211   4d6h

NAME                                   ADDRESSTYPE   PORTS   ENDPOINTS        AGE
llmisvc-webhook-server-service-rv5dn   IPv4          9443    192.168.45.207   4d6h
```

## Step 4: Create the Test Namespace

```bash
kubectl create namespace kubeflow-test

export IMAGE_TAG=$(curl -s -q https://registry.eccd.local:5000/v2/httpd/tags/list | jq '.tags[]' -r | grep -v 'sha256')
```

## Validation Method 1: LeaderWorkerSet

Create a LeaderWorkerSet with two groups, each with one leader and two workers

```bash
cat <<EOF | kubectl apply -f -
apiVersion: leaderworkerset.x-k8s.io/v1
kind: LeaderWorkerSet
metadata:
  name: lws-test
  namespace: kubeflow-test
spec:
  replicas: 2
  leaderWorkerTemplate:
    size: 3
    workerTemplate:
      spec:
        tolerations:
          - key: node-role.kubernetes.io/control-plane
            operator: Exists
            effect: NoSchedule
        containers:
          - name: worker
            image: registry.eccd.local:5000/httpd:${IMAGE_TAG}
            command: ["/bin/sh", "-c", "trap : TERM INT; sleep infinity & wait"]
EOF
```

Verify that the LeaderWorkerSet is available and that the operator created the leader and worker
pods

```bash
kubectl wait --for=condition=Available --timeout=120s leaderworkerset/lws-test -n kubeflow-test

kubectl get pods -n kubeflow-test -l leaderworkerset.sigs.k8s.io/name=lws-test \
  -L leaderworkerset.sigs.k8s.io/group-index,leaderworkerset.sigs.k8s.io/worker-index
```

Expected Output:

```bash
NAME           READY   STATUS    RESTARTS   AGE   GROUP-INDEX   WORKER-INDEX
lws-test-0     1/1     Running   0          23s   0             0
lws-test-0-1   1/1     Running   0          23s   0             1
lws-test-0-2   1/1     Running   0          23s   0             2
lws-test-1     1/1     Running   0          23s   1             0
lws-test-1-1   1/1     Running   0          23s   1             1
lws-test-1-2   1/1     Running   0          23s   1             2
```

The LWS pod webhook injects the group information into each pod. Confirm the environment variables
in a worker pod

```bash
kubectl exec -n kubeflow-test lws-test-0-1 -- env | grep '^LWS_'
```

Expected Output:

```bash
LWS_LEADER_ADDRESS=lws-test-0.lws-test.kubeflow-test
LWS_GROUP_SIZE=3
LWS_WORKER_INDEX=1
```

Verify that the operator reconciles changes. Scale the LeaderWorkerSet to three groups, and delete a
worker pod

```bash
kubectl patch leaderworkerset lws-test -n kubeflow-test --type=merge -p '{"spec":{"replicas":3}}'

kubectl delete pod lws-test-0-1 -n kubeflow-test

kubectl wait --for=condition=Available --timeout=120s leaderworkerset/lws-test -n kubeflow-test
kubectl get pods -n kubeflow-test -l leaderworkerset.sigs.k8s.io/name=lws-test
```

Expected output:

```bash
NAME           READY   STATUS    RESTARTS   AGE
lws-test-0     1/1     Running   0          10s
lws-test-0-1   1/1     Running   0          10s
lws-test-0-2   1/1     Running   0          10s
lws-test-1     1/1     Running   0          4m40s
lws-test-1-1   1/1     Running   0          4m40s
lws-test-1-2   1/1     Running   0          4m40s
lws-test-2     1/1     Running   0          54s
lws-test-2-1   1/1     Running   0          54s
lws-test-2-2   1/1     Running   0          54s
```

The output contains nine pods: the new group `lws-test-2` with its leader and two workers, and group
0 recreated. With the default `RecreateGroupOnPodRestart` restart policy, the operator recreates all
pods of a group when one of its pods is deleted.

## Validation Method 2: LLMInferenceService

The `LLMInferenceService` in this method runs the
[llm-d-inference-sim](https://github.com/llm-d/llm-d-inference-sim) v1.2.0 model server simulator,
which mimics a vLLM model server without model weights or GPUs.

Create the `LLMInferenceService`

```bash
kubectl apply -f - <<'EOF'
apiVersion: serving.kserve.io/v1alpha2
kind: LLMInferenceService
metadata:
  name: qwen
  namespace: kubeflow-test
spec:
  model:
    name: mock-llm
    uri: hf://mock/mock-llm
  replicas: 2
  storageInitializer:
    enabled: false
  template:
    containers:
      - name: main
        image: ghcr.io/llm-d/llm-d-inference-sim:v1.2.0
        command:
          - /app/llm-d-inference-sim
        args:
          - --model
          - Qwen/Qwen3-32B
          - --port
          - "8000"
        env:
          - name: POD_NAME
            valueFrom:
              fieldRef:
                fieldPath: metadata.name
          - name: NAMESPACE
            valueFrom:
              fieldRef:
                fieldPath: metadata.namespace
        ports:
          - containerPort: 8000
            name: http
            protocol: TCP
EOF
```

Verify that the operator reconciles the `LLMInferenceService` into a serving workload

```bash
kubectl get llminferenceservice,deployment,service,pods -n kubeflow-test | grep -E 'NAME|qwen'
```

The `LLMInferenceService` is `Ready`, and the output contains the workload Deployment with two ready
pods and the workload Service that KServe created.

Send a completion request to a model server pod. Open a new terminal.

Terminal 1

```bash
QWEN_POD=$(kubectl get pods -n kubeflow-test -o name | grep qwen | head -1)

kubectl port-forward -n kubeflow-test ${QWEN_POD} 9000:8000
```

Terminal 2

```bash
curl -s http://localhost:9000/v1/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"Qwen/Qwen3-32B","prompt":"What is the warmest city in the USA?","max_tokens":20}' \
  | jq -r '.choices[0].text'
```

The request returns a generated text.

Verify that the operator restores the serving workload. Delete the workload Deployment and confirm
that KServe recreates it

```bash
QWEN_DEPLOY=$(kubectl get deployment -n kubeflow-test -o name | grep qwen | head -1)

kubectl delete -n kubeflow-test ${QWEN_DEPLOY}

kubectl wait llminferenceservice/qwen -n kubeflow-test --for=condition=Ready --timeout=200s
kubectl get -n kubeflow-test ${QWEN_DEPLOY}
```

Expected output

```bash
NAME          READY   UP-TO-DATE   AVAILABLE   AGE
qwen-kserve   2/2     2            2           25s
```

The Deployment is recreated with a new age and two ready pods.

**The above test confirms that the Kubeflow add-on operators and their CRDs are installed on ECCD,
that their admission webhooks are operational, and that the operators reconcile LeaderWorkerSet and
LLMInferenceService resources into working workloads.**

## Cleanup

The KServe and LWS operators are managed by the add-on and are not removed.

```bash
kubectl delete llminferenceservice qwen -n kubeflow-test
kubectl delete namespace kubeflow-test
```
