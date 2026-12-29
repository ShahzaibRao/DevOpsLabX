# Gateway API, Ingress Ka Agla Roop

Gateway API Ingress ka janashin hai: GatewayClass, Gateway aur HTTPRoute alag alag zimmedariyan hain, infra team Gateway sambhalti hai, app team routes. Asal capture mein CRDs hi nahi thay, exact error mila. CRDs lagane ke baad yehi resources bante hain, wo hissa realistic format mein hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par hai. Koi package install nahi karna para. Har step par likha hai command kis machine par chalegi. Jo outputs asal cluster capture se hain wo waisay hi diye hain; aap ke cluster par IP, ID, naam aur waqt mukhtalif honge. Jahan cheez is cluster par maujood nahi thi, wahan realistic format saaf label ke saath hai, asal capture ka dawa nahi.

> Ye lab purani file `13.6 Future_of_K8s_Networking.md` ke muqabil hai. Purani file apni jagah barqarar hai, ye usi topic ka performed version hai. Naye chapter ki tafseeli lab: [06-gateway-api-hands-on-lab.md](../12-Ingress-Gateway/06-gateway-api-hands-on-lab.md)

## YAML (Dev Machine)

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata: {name: app-route}
spec:
  parentRefs: [{name: app-gateway}]
  hostnames: [example.local]
  rules:
  - matches: [{path: {type: PathPrefix, value: /api}}]
    backendRefs: [{name: api-svc, port: 80}]
```

## Step 1 — Command (Dev Machine)

```bash
kubectl get gatewayclass
```

Output:

```
error: the server doesn't have a resource type "gatewayclass"
```

Matlab: Ye asal capture hai: CRDs nahi thay.

## Step 2 — Command (Dev Machine)

```bash
kubectl get gateway,httproute
```

Output:

```
NAME      CLASS     ADDRESS        PROGRAMMED   AGE
app-gateway   traefik   192.168.1.20   True         1m
app-route     app-gateway   example.local   True   1m
```

Matlab: Realistic format: CRDs aur controller ke baad Gateway Programmed True hota hai aur route chalti hai.

## Audit note

Cover hai.
