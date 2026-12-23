# Advanced Inference Ingress Validation

## Overview

The [Gateway API Inference Extension](https://gateway-api-inference-extension.sigs.k8s.io/) (GAIE)
defines the `InferencePool` API and the protocol between a gateway and an endpoint picker (EPP). An
`InferencePool` groups model server pods into a routable Gateway API backend, and its
`endpointPickerRef` names the EPP that selects a pod for each request. The [llm-d
Router](https://github.com/llm-d/llm-d-router) provides the EPP implementation, which selects a
model server replica based on metrics advertised by the model servers, such as queue depth and K/V
cache utilization.

This guide validates the inference routing path on Ericsson Cloud Container Distribution (ECCD) 2.35
using the following components:

- The Gateway API v1.5.1 CRDs, which are shipped with ECCD gateway-api extension.
- The Gateway API Inference Extension v1.6.2 CRDs, installed in this guide.
- [agentgateway](https://agentgateway.dev/) v1.4.1, installed in this guide with Inference Extension
  support.
- The llm-d Router EPP, installed with the llm-d Router Gateway Helm chart.
- Three replicas of the [llm-d-inference-sim](https://github.com/llm-d/llm-d-inference-sim) model
  server simulator. The simulator mimics a vLLM model server, including its metrics, without model
  weights or GPUs. Several replicas give the EPP a choice of endpoints.

The guide uses similar approach as in the upstream [agentgateway inference routing
documentation](https://agentgateway.dev/docs/kubernetes/latest/documentation/llm/inference/).

All commands are executed on a control plane node of the ECCD deployment.

## Step 1: Enable the gateway-api Add-on

Add the add-on to the CCDADM configuration file.

```yaml
addons:
  # ...other add-ons...
  - name: gateway-api
    spec: {}
```

## Step 2: Verify the Gateway API CRDs

```bash
kubectl get crd gateways.gateway.networking.k8s.io -o jsonpath='{.metadata.annotations.gateway\.networking\.k8s\.io/bundle-version}'
```

For ECCD 2.35 the output should be `v1.5.1`

## Step 3: Install the Gateway API Inference Extension CRDs

```bash
kubectl apply -f https://github.com/kubernetes-sigs/gateway-api-inference-extension/releases/download/v1.6.2/manifests.yaml
```

Verify that the `InferencePool` CRD is installed:

```bash
kubectl get crd inferencepools.inference.networking.k8s.io
```

## Step 3: Install agentgateway

Install the agentgateway CRDs

```bash
helm upgrade -i agentgateway-crds oci://cr.agentgateway.dev/charts/agentgateway-crds \
  --create-namespace --namespace agentgateway-system \
  --version v1.4.1
```

Install agentgateway v1.4.1 with Inference Extension support

```bash
helm upgrade -i --namespace agentgateway-system \
  --version v1.4.1 agentgateway oci://cr.agentgateway.dev/charts/agentgateway \
  -f - <<EOF
controller:
  replicaCount: 1
  image:
    repository: controller
    tag: "v1.4.1"
proxy:
  image:
    repository: agentgateway
    tag: "v1.4.1"
inferenceExtension:
  enabled: true
agentgatewayModels:
  enabled: false
resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 500m
    memory: 512Mi
securityContext:
  allowPrivilegeEscalation: false
  capabilities:
    drop:
      - ALL
  seccompProfile:
    type: RuntimeDefault
EOF
```

Verify that the agentgateway controller is running and that the `agentgateway` GatewayClass is
accepted

```bash
kubectl get pods -n agentgateway-system

kubectl get gatewayclass agentgateway -o jsonpath='{.status.conditions[?(@.type=="Accepted")].status}{"\n"}'
```

The pods are in the `Running` state and the second command prints `True`.

## Step 4: Deploy the Model Server Simulator using llm-d-inference-sim v1.2.0

Create the test namespace and deploy the simulator in it

```bash
kubectl create namespace inference-test

kubectl apply -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: vllm-qwen3-32b-sim
  namespace: inference-test
spec:
  replicas: 3
  selector:
    matchLabels:
      app: vllm-qwen3-32b-sim
  template:
    metadata:
      labels:
        app: vllm-qwen3-32b-sim
        inference.networking.k8s.io/engine-type: vllm
    spec:
      containers:
        - name: vllm-sim
          image: ghcr.io/llm-d/llm-d-inference-sim:v1.2.0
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
          resources:
            requests:
              cpu: 10m
EOF
```

Verify that the simulator Deployment is available

```bash
kubectl wait --for=condition=available --timeout=120s deployment/vllm-qwen3-32b-sim -n inference-test
```

## Step 5: Create a Gateway

```bash
kubectl apply -f - <<EOF
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: inference-gateway
  namespace: inference-test
spec:
  gatewayClassName: agentgateway
  listeners:
    - name: http
      port: 80
      protocol: HTTP
EOF
```

Verify that the Gateway is programmed

```bash
kubectl wait --for=condition=Programmed --timeout=120s gateway/inference-gateway -n inference-test
```

## Step 6: Install the llm-d Router

The llm-d Router Gateway v1.0.0 chart creates the `InferencePool`, the EPP Deployment and Service,
and an `HTTPRoute` that attaches to the Gateway. The `none` provider value prevents the chart from
creating resources for another gateway implementation.

```bash
helm upgrade -i vllm-qwen3-32b \
  oci://ghcr.io/llm-d/charts/llm-d-router-gateway \
  --version 'v1.0.0' \
  --namespace inference-test \
  --set router.modelServers.matchLabels.app=vllm-qwen3-32b-sim \
  --set router.epp.resources.requests.cpu=100m \
  --set router.epp.resources.requests.memory=128Mi \
  --set router.epp.resources.limits.memory=512Mi \
  --set provider.name=none \
  --set httpRoute.create=true \
  --set httpRoute.inferenceGatewayName=inference-gateway
```

Verify the InferencePool, the EPP image, and the HTTPRoute

```bash
kubectl get inferencepool vllm-qwen3-32b -n inference-test

kubectl get deployment vllm-qwen3-32b-epp -n inference-test

kubectl get httproute vllm-qwen3-32b -n inference-test
```

## Step 7: Send a Request Through the Gateway to ensure that the setup works end to end

Forward a local port to the Gateway service

```bash
kubectl port-forward -n inference-test service/inference-gateway 8080:80
```

Send a completion request to the llm-d inference simulator:

```bash
curl http://localhost:8080/v1/completions \
  -i -H 'Content-Type: application/json' \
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
HTTP/1.1 200 OK
Server: fasthttp
Date: Fri, 04 Dec 2026 15:56:46 GMT
Content-Type: application/json
x-went-into-resp-headers: true
X-Inference-Pod: vllm-qwen3-32b-sim-79cbb54dbb-bsnc7
X-Inference-Port: 8000
transfer-encoding: chunked

{"id":"cmpl-a2b9fbe9-26f4-5641-9132-fbe5bb261911-0","model":"Qwen/Qwen3-32B","object":"text_completion","created":1796399807,"usage":{"prompt_tokens":9,"completion_tokens":28,"total_tokens":37,"prompt_tokens_details":{"cached_tokens":0}},"choices":[{"index":0,"finish_reason":"stop","text":"Testing, testing 1,2,3. Give a man a fish and you feed him for a day; teach a man to fish and "}]}
```

## Step 8: Verify Endpoint Selection Across the Replicas

Send a series of requests with different prompts and count the model server replica that served each
request. The simulator returns its pod name in the `x-inference-pod` response header.

```bash
for i in $(seq 1 20); do
  curl -s -o /dev/null -D - http://localhost:8080/v1/completions \
    -H 'Content-Type: application/json' \
    -d "{\"model\":\"Qwen/Qwen3-32B\",\"prompt\":\"Request number $i\",\"max_tokens\":10}" \
    | grep -i '^x-inference-pod'
done | sort | uniq -c
```

The output lists pods from the `vllm-qwen3-32b` Deployment, which confirms that the EPP selects the
endpoint for each request from the replicas in the `InferencePool`.

Read the EPP log to see the scheduling decisions

```bash
kubectl logs -n inference-test deploy/vllm-qwen3-32b-epp
```

## Cleanup

```bash
helm uninstall vllm-qwen3-32b -n inference-test
kubectl delete namespace inference-test

helm uninstall agentgateway agentgateway-crds -n agentgateway-system
kubectl delete namespace agentgateway-system

kubectl delete -f https://github.com/kubernetes-sigs/gateway-api-inference-extension/releases/download/v1.6.2/manifests.yaml
```
