# Gateway API Hands-On, GatewayClass Se ReferenceGrant Tak

Pichle topic mein annotations ki hadd dekhi, ab Gateway API haath se banate hain. Pehle ek sach: hamare capture wale cluster par Gateway API ki CRDs hi nahi theen. kubectl get gateway chalaya to jawab aaya, server doesn't have a resource type gateway. Yani ye API Kubernetes ke saath pehle se nahi aati, pehle CRDs install karni parti hain, phir koi implementation, jaise Envoy Gateway, NGINX Gateway Fabric ya Traefik. CRD matlab API server ko nayi resource type sikhana.

Gateway API ki soch roles mein banti hai. GatewayClass cluster admin banata hai, ye batata hai kaun si implementation istemal hogi, bilkul IngressClass ki tarah. Gateway woh asal darwaza hai, listeners ke saath, kaun sa port, kaun sa protocol, kaun sa hostname, TLS kahan hai. HTTPRoute application team likhti hai, path aur header ke rules, kis Service ko bhejna hai, kitna wazan kis ko. Yani infrastructure wali team darwaza banati hai, application wali team apne routes khud likhti hai, ek doosre ke kaam mein dakhal nahi.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Har step ke saath likha hai ke command kis machine par chalegi. Ek sach pehle: jis cluster par asal capture hua wahan IngressClass koi nahi thi, Gateway API ki CRDs nahi theen, aur na Ingress controller tha na cert-manager. Ingress bana, host example.local, path / par web aur /api par api, TLS secret bhi bana, lekin ADDRESS khaali raha, controller ke baghair routing serve nahi hoti. Jahan install ke commands diye hain woh asal official tareeqe hain aur outputs un ka realistic format hain; apne cluster par asal output, naam, IP aur waqt mukhtalif honge. Sirf dummy data istemal karein.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: eg
spec:
  controllerName: gateway.envoyproxy.io/gatewayclass-controller
---
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: main
  namespace: default
spec:
  gatewayClassName: eg
  listeners:
  - name: http
    protocol: HTTP
    port: 80
    hostname: example.local
    allowedRoutes:
      namespaces:
        from: All
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: web
  namespace: default
spec:
  parentRefs:
  - name: main
  hostnames:
  - example.local
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /
    backendRefs:
    - name: web
      port: 80
---
apiVersion: gateway.networking.k8s.io/v1beta1
kind: ReferenceGrant
metadata:
  name: allow-web-route
  namespace: backend-ns
spec:
  from:
  - group: gateway.networking.k8s.io
    kind: HTTPRoute
    namespace: default
  to:
  - group: ""
    kind: Service
    name: api
```

## Step 2 — Dev Machine

```bash
kubectl get gateway
```

Output:

```
error: the server doesn't have a resource type "gateway"
```

Ye asal capture hai. Gateway API ki CRDs cluster mein nahi theen, is liye ye resource type API server ko maloom hi nahi.

## Step 3 — Dev Machine

```bash
kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.2.1/standard-install.yaml
```

Output:

```
customresourcedefinition.apiextensions.k8s.io/gatewayclasses.gateway.networking.k8s.io created
customresourcedefinition.apiextensions.k8s.io/gateways.gateway.networking.k8s.io created
customresourcedefinition.apiextensions.k8s.io/httproutes.gateway.networking.k8s.io created
customresourcedefinition.apiextensions.k8s.io/referencegrants.gateway.networking.k8s.io created
```

Ye install output ka realistic format hai. Hamare capture wale cluster par ye install asal mein nahi hua tha, is liye apne cluster par asal output, naam, IP aur waqt mukhtalif honge. Pehle CRDs, phir implementation. CRDs ke baghair Gateway likhna mumkin hi nahi.

## Step 4 — Dev Machine

```bash
helm install eg oci://docker.io/envoyproxy/gateway-helm --version v1.2.4 -n envoy-gateway-system --create-namespace
```

Output:

```
NAME: eg
NAMESPACE: envoy-gateway-system
STATUS: deployed
REVISION: 1
```

Ye install output ka realistic format hai. Hamare capture wale cluster par ye install asal mein nahi hua tha, is liye apne cluster par asal output, naam, IP aur waqt mukhtalif honge. Envoy Gateway implementation hai, ye Gateway dekh kar asal Envoy proxy chalata hai.

## Step 5 — Dev Machine

```bash
kubectl apply -f gateway.yaml && kubectl get gateway,httproute
```

Output:

```
gatewayclass.gateway.networking.k8s.io/eg created
gateway.gateway.networking.k8s.io/main created
httproute.gateway.networking.k8s.io/web created
NAME                                CLASS   ADDRESS        PROGRAMMED   AGE
gateway.gateway.networking.k8s.io/main   eg      192.168.1.60   True         30s
NAME                                      HOSTNAMES         AGE
httproute.gateway.networking.k8s.io/web   ["example.local"]   30s
```

Ye install output ka realistic format hai. Hamare capture wale cluster par ye install asal mein nahi hua tha, is liye apne cluster par asal output, naam, IP aur waqt mukhtalif honge. PROGRAMMED True matlab darwaza tayyar hai aur ADDRESS mil gaya hai.

## Break / Troubleshoot

HTTPRoute ko doosre namespace ki Service se jodein aur ReferenceGrant na banayein. Route ban jaye ga lekin status mein ResolvedRefs False aaye ga aur message mein ReferenceGrant ka zikr hoga. Fix: Service wale namespace mein ReferenceGrant banayein, phir status dobara dekhein.

## Cleanup

```bash
kubectl delete httproute web
kubectl delete gateway main
kubectl delete gatewayclass eg
```

## Yaad rakhein

To khulasa ye hai: GatewayClass implementation chunti hai, Gateway darwaza hai, HTTPRoute application ke rules hain, aur ReferenceGrant cross-namespace ijazat hai. Agle topic mein rukh ulta karenge, bahar se andar ki bajaye andar se bahar jaane wala traffic, egress gateway, jahan cluster se nikalne wale traffic par qaboo paya jata hai.
