# Gateway API Validation

## Overview

The Kubernetes Gateway API is a role-oriented, extensible API for managing ingress and network
traffic. Compared to traditional Ingress, it provides advanced traffic management capabilities such
as weighted traffic splitting, header-based routing, and traffic mirroring, which makes it well
suited for inference service deployments where fine-grained control over request routing is
required.

On Ericsson Cloud Container Distribution (ECCD) 2.36, the Gateway API is provided as the
`gateway-api` add-on, with Traefik as the Gateway API controller. The add-on deploys the following
in the `gateway-api` namespace:

- The Traefik Gateway API controller and the `ccd-gateway` GatewayClass.
- The `gateway-controller` Service, which exposes the gateway outside the cluster. The Service type
  is `LoadBalancer` by default, and HTTPS is exposed on port 443.
- The `ccd-gateway` Gateway, which has a TLS passthrough listener for the platform services.

The `ccd-gateway` Gateway only accepts TLS passthrough routes. This guide therefore creates a
separate Gateway with the `ccd-gateway` GatewayClass and an HTTP listener, and validates
hostname-based (L7) routing with an `HTTPRoute`. All commands are executed on a control plane node
of the ECCD deployment.

## Step 1: Enable the Gateway API Add-on

Add the add-on to the CCDADM configuration file. If the ECFE add-on is not deployed, set
`service.type` to `NodePort`.

```yaml
addons:
  # ...other add-ons...
  - name: gateway-api
    spec:
      service:
        annotations:
          metallb.io/address-pool: system-pool
```

## Step 2: Verify the Gateway API Components

Confirm that the Gateway API CRDs are present and read their bundle version

```bash
kubectl get crd gatewayclasses.gateway.networking.k8s.io gateways.gateway.networking.k8s.io \
  httproutes.gateway.networking.k8s.io \
  -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.metadata.annotations.gateway\.networking\.k8s\.io/bundle-version}{"\n"}{end}'
```

The output lists the three CRDs with the bundle version `v1.6.1`.

Confirm that the GatewayClass is accepted and that the controller and the `ccd-gateway` Gateway are
running

```bash
kubectl get gatewayclass ccd-gateway
kubectl get pods,svc -n gateway-api
kubectl get gateway ccd-gateway -n gateway-api
```

**Expected Output:**

```bash
NAME          CONTROLLER                      ACCEPTED   AGE
ccd-gateway   traefik.io/gateway-controller   True       26h
NAME                                     READY   STATUS    RESTARTS      AGE
pod/gateway-controller-5db5bd984-vzhqj   1/1     Running   1 (26h ago)   26h

NAME                         TYPE           CLUSTER-IP       EXTERNAL-IP   PORT(S)                       AGE
service/gateway-controller   LoadBalancer   10.106.210.184   4.3.2.0       443:31162/TCP,161:31428/UDP   26h
NAME          CLASS         ADDRESS   PROGRAMMED   AGE
ccd-gateway   ccd-gateway   4.3.2.0   True         26h
```

## Step 3: Create a Gateway

Create a testing namespace

```bash
kubectl create namespace testing
```

Create a Gateway for the test with the `ccd-gateway` GatewayClass. The ECCD Traefik has a `web`
entrypoint on port 8000 for HTTP, and a `websecure` entrypoint on port 8443 that enforces TLS. The
HTTP listener therefore uses port 8000.

```bash
kubectl apply -f - <<EOF
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: traefik-gateway
  namespace: testing
spec:
  gatewayClassName: ccd-gateway
  listeners:
    - name: web
      protocol: HTTP
      port: 8000
      allowedRoutes:
        namespaces:
          from: Same
EOF
```

Verify that the Gateway is programmed

```bash
kubectl wait --for=condition=Programmed --timeout=120s gateway/traefik-gateway -n testing
```

## Step 4: Create a test webserver with a service

Export the image tag for the test image

```bash
export IMAGE_TAG=$(curl -s -q https://registry.eccd.local:5000/v2/ccd-task-exec-job/tags/list | jq '.tags[]' -r | grep -v 'sha256')
```

Deploy the test webserver

```bash
cat <<EOF | envsubst | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: test-dep
  namespace: testing
spec:
  selector:
    matchLabels:
      app: test
  template:
    metadata:
      labels:
        app: test
    spec:
      containers:
        - name: test
          image: registry.eccd.local:5000/ccd-task-exec-job:${IMAGE_TAG}
          command: ["python3", "-c"]
          args:
          - |
            from http.server import HTTPServer, BaseHTTPRequestHandler
            class Handler(BaseHTTPRequestHandler):
              def do_GET(self):
                self.send_response(200)
                self.end_headers()
                self.wfile.write(b'Hello from test app')
            HTTPServer(('0.0.0.0', 80), Handler).serve_forever()
---
apiVersion: v1
kind: Service
metadata:
  name: test-svc
  namespace: testing
spec:
  selector:
    app: test
  ports:
    - port: 80
      targetPort: 80
EOF
```

Ensure that the webserver is running

```bash
kubectl get po,service -n testing
```

Expected output:

```bash
NAME                            READY   STATUS    RESTARTS   AGE
pod/test-dep-6c568bf575-qzh96   1/1     Running   0          81s

NAME               TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
service/test-svc   ClusterIP   10.108.205.55   <none>        80/TCP    81s
```

## Step 5: Create an HTTPRoute to map traffic

The HTTPRoute maps all traffic from the gateway's web listener to the backend service(test-svc)

```bash
kubectl apply -f - <<'EOF'
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: test-http
  namespace: testing
spec:
  parentRefs:
    - name: traefik-gateway
      sectionName: web
  hostnames:
    - test.localhost
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: test-svc
          port: 80
EOF
```

Verify that the route is accepted by the Gateway and that its backend is resolved

```bash
kubectl get httproute test-http -n testing -o yaml \
  | grep -E 'type: Accepted|type: ResolvedRefs|status: "True"'
```

## Step 6: Test traffic flow through the Gateway

The `gateway-controller` Service exposes only the `websecure` entrypoint. Forward traffic from a
local port directly to the `web` entrypoint of the Gateway API controller

Terminal 1

```bash
kubectl -n gateway-api port-forward deploy/gateway-controller --address 127.0.0.1 18080:8000
Forwarding from 127.0.0.1:18080 -> 8000
```

Send an HTTP request to the localhost port with the hostname "test.localhost" from a different
terminal to test L7 routing.

Terminal 2

```bash
curl -H 'Host: test.localhost' http://127.0.0.1:18080
#Response from test app
Hello from test app
```

**The above test confirms that an HTTP request with hostname "test.localhost" sent to the Gateway
API controller is routed to the test service (L7 routing).**

## Cleanup

```bash
kubectl delete namespace testing
```
