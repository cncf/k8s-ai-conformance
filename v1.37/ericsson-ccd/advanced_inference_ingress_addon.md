# Advanced Inference Ingress Validation

## Overview

The [Gateway API Inference Extension](https://gateway-api-inference-extension.sigs.k8s.io/) (GAIE)
defines the `InferencePool` API and the protocol between a gateway and an endpoint picker (EPP). An
`InferencePool` groups model server pods into a routable Gateway API backend, and its
`endpointPickerRef` names the EPP that selects a pod for each request. The EPP is key-value cache
aware and prefix aware: it scores the model server pods on signals such as prefix-cache affinity and
current load, and routes each request to the highest-scoring pod.

This guide validates the inference routing path on Ericsson Cloud Container Distribution (ECCD) 2.36
using the following components:

- [agentgateway](https://agentgateway.dev/) add-on shipped as part of ECCD.
- Three replicas of the [llm-d-inference-sim](https://github.com/llm-d/llm-d-inference-sim) model
  server simulator. The simulator mimics a vLLM model server, including its metrics, without model
  weights or GPUs. Several replicas give the EPP a choice of endpoints.

The guide uses similar approach as in the upstream [agentgateway inference routing
documentation](https://agentgateway.dev/docs/kubernetes/latest/documentation/llm/inference/).

All commands are executed on a control plane node of the ECCD deployment.

## Step 1: Enable the Add-ons

Add the add-ons to the CCDADM configuration file.

```yaml
addons:
  # ...other add-ons...
  - name: kubeflow
    spec: {}
  - name: agentgateway
    spec:
      gateways:
        - name: ai-gateway
```

With the default settings, the `kubeflow` add-on enables the LLM Inference capability, and the
`ai-gateway` Gateway has an HTTPS listener.

## Step 2: Verify the Inference Platform Components

Confirm that the KServe, LeaderWorkerSet, and Gateway API Inference Extension CRDs are present

```bash
kubectl get crd llminferenceservices.serving.kserve.io leaderworkersets.leaderworkerset.x-k8s.io inferencepools.inference.networking.k8s.io
```

Confirm that the KServe controller is running and that the agentgateway Gateway is programmed

```bash
kubectl get deployment llmisvc-controller-manager -n ccd-ai

kubectl get gatewayclass agentgateway
kubectl get gateway ai-gateway -n ccd-ai
```

**Expected Output:**

```bash
NAME                         READY   UP-TO-DATE   AVAILABLE   AGE
llmisvc-controller-manager   1/1     1            1           5d

NAME           CONTROLLER                      ACCEPTED   AGE
agentgateway   agentgateway.dev/agentgateway   True       5d

NAME         CLASS          ADDRESS   PROGRAMMED   AGE
ai-gateway   agentgateway   4.3.2.1   True         5d
```

## Step 3: Create the Namespace

Create the namespace. The namespace label admits the routes of the namespace to the Gateway when the
Gateway is configured with `allowed_routes_namespace_label`.

```bash
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Namespace
metadata:
  name: inference-test
  labels:
    agentgateway.ericsson.com/tenant: "true"
EOF
```

## Step 4: Deploy the Model Server Simulator using llm-d-inference-sim v1.2.0

```bash
kubectl apply -f - <<'EOF'
apiVersion: serving.kserve.io/v1alpha2
kind: LLMInferenceService
metadata:
  name: qwen
  namespace: inference-test
spec:
  model:
    name: mock-llm
    uri: hf://mock/mock-llm
  replicas: 3
  storageInitializer:
    enabled: false
  router:
    scheduler: {}
    route: {}
    gateway:
      refs:
        - name: ai-gateway
          namespace: ccd-ai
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
          - --max-loras
          - "2"
          - --lora-modules
          - '{"name": "food-review-1"}'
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

Wait for the model server pods to become ready

```bash
kubectl wait llminferenceservice/qwen -n inference-test --for=condition=Ready --timeout=200s
```

## Step 5: Verify the Generated Inference Routing Objects

List the objects that KServe created from the `LLMInferenceService`

```bash
kubectl get llminferenceservice,inferencepool,httproute,deployment,pods -n inference-test
```

The output contains the following objects:

- The `qwen-inference-pool` InferencePool for the model server pods.
- The `qwen-kserve-route` HTTPRoute.
- The model server workload Deployment with three ready pods, and the EPP Deployment.

Confirm that the InferencePool references the EPP, and that the HTTPRoute has the InferencePool as
its backend and is accepted by the Gateway

```bash
kubectl get inferencepool qwen-inference-pool -n inference-test \
  -o jsonpath='{.spec.endpointPickerRef.name}{"\n"}'

kubectl get httproute qwen-kserve-route -n inference-test -o yaml \
  | grep -E 'kind: InferencePool|type: Accepted|type: ResolvedRefs|status: "True"'
```

## Step 6: Send a Request Through the Gateway to ensure that the setup works end to end

Read the address and the listener port of the Gateway, and the path of the generated route. The
listener port is set by the `port` field of the Gateway in the add-on configuration, so it is read
from the Gateway.

```bash
GW=$(kubectl get gateway ai-gateway -n ccd-ai -o jsonpath='{.status.addresses[0].value}')
GW_PORT=$(kubectl get gateway ai-gateway -n ccd-ai -o jsonpath='{.spec.listeners[0].port}')

ROUTE_PATH=$(kubectl get httproute qwen-kserve-route -n inference-test \
  -o jsonpath='{.spec.rules[0].matches[0].path.value}')

echo "https://${GW}:${GW_PORT}${ROUTE_PATH}"
```

Send a completion request to the llm-d inference simulator:

```bash
curl -sk -i https://${GW}:${GW_PORT}${ROUTE_PATH%/} \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "Qwen/Qwen3-32B",
    "prompt": "What is the warmest city in the USA?",
    "max_tokens": 100,
    "temperature": 0.5
  }'
```

You should receive a response with HTTP `200 OK` status.

For example:

```bash
HTTP/2 200
server: fasthttp
date: Mon, 21 Dec 2026 15:07:30 GMT
content-type: application/json
x-went-into-resp-headers: true
x-inference-pod: qwen-kserve-55f5f58f66-6hl99
x-inference-port: 8000

{"id":"cmpl-a19eeab4-6d3b-599c-991a-66b38be9bce2-0","model":"Qwen/Qwen3-32B","object":"text_completion","created":1797865650,"usage":{"prompt_tokens":9,"completion_tokens":89,"total_tokens":98,"prompt_tokens_details":{"cached_tokens":0}},"choices":[{"index":0,"finish_reason":"stop","text":"To be or not to be that is the question. The temperature here is twenty-five degrees centigrade. Today it is partially cloudy and raining. Give a man a fish and you feed him for a day; teach a man to fish and you feed him for a lifetime I am your AI assistant, how can I help you today? I am fine, how are you today? Testing@, #testing 1$ ,2%,3^"}]}
```

## Step 7: Verify Endpoint Selection Across the Replicas

Send a series of requests with different prompts and count the model server replica that served each
request. The simulator returns its pod name in the `x-inference-pod` response header.

```bash
for i in $(seq 1 20); do
  curl -sk -o /dev/null -D - https://${GW}:${GW_PORT}${ROUTE_PATH%/}\
    -H 'Content-Type: application/json' \
    -d "{\"model\":\"Qwen/Qwen3-32B\",\"prompt\":\"Request number $i\",\"max_tokens\":10}" \
    | grep -i '^x-inference-pod'
done | sort | uniq -c
```

Output:

```bash
      6 x-inference-pod: qwen-kserve-55f5f58f66-6hl99
      7 x-inference-pod: qwen-kserve-55f5f58f66-rxx42
      7 x-inference-pod: qwen-kserve-55f5f58f66-x5lv5
```

The output lists the model server pods of the `LLMInferenceService`, which confirms that the EPP
selects the endpoint for each request from the replicas in the `InferencePool`.

Read the EPP log to see the request handling.

```bash
kubectl logs -n inference-test deployments/qwen-kserve-router-scheduler | jq .
```

```json
{
  "Name": "gateway.request",
  "SpanContext": {
    "TraceID": "f33d0f3e7c39e4b4142bcac3969ea7a5",
    "SpanID": "00ac1142bed80995",
    "TraceFlags": "01",
    "TraceState": "",
    "Remote": false
  },
  "Parent": {
    "TraceID": "00000000000000000000000000000000",
    "SpanID": "0000000000000000",
    "TraceFlags": "00",
    "TraceState": "",
    "Remote": false
  },
  "SpanKind": 2,
  "StartTime": "2026-12-22T13:29:44.519443404Z",
  "EndTime": "2026-12-22T13:29:44.521044482Z",
  "Attributes": null,
  "Events": null,
  "Links": null,
  "Status": {
    "Code": "Unset",
    "Description": ""
  },
  "DroppedAttributes": 0,
  "DroppedEvents": 0,
  "DroppedLinks": 0,
  "ChildSpanCount": 1,
  "Resource": [
    {
      "Key": "service.name",
      "Value": {
        "Type": "STRING",
        "Value": "llm-d-epp"
      }
    },
    {
      "Key": "service.version",
      "Value": {
        "Type": "STRING",
        "Value": "v0.10.0"
      }
    }
  ],
  "InstrumentationScope": {
    "Name": "llm-d-router/pkg/epp/handlers",
    "Version": "v0.10.0",
    "SchemaURL": "",
    "Attributes": [
      {
        "Key": "commit-sha",
        "Value": {
          "Type": "STRING",
          "Value": "71f4f0999f95b96c49a9d0c4afbd18dfdb943c26"
        }
      }
    ]
  },
  "InstrumentationLibrary": {
    "Name": "llm-d-router/pkg/epp/handlers",
    "Version": "v0.10.0",
    "SchemaURL": "",
    "Attributes": [
      {
        "Key": "commit-sha",
        "Value": {
          "Type": "STRING",
          "Value": "71f4f0999f95b96c49a9d0c4afbd18dfdb943c26"
        }
      }
    ]
  }
}
```

**The above test confirms that an inference request sent to the agentgateway Gateway is routed
through the `InferencePool` and the endpoint picker that KServe creates from an
`LLMInferenceService`, and that the endpoint picker selects the serving replica from several model
server replicas.**

## Cleanup

```bash
kubectl delete llminferenceservice qwen -n inference-test
kubectl delete namespace inference-test
```
