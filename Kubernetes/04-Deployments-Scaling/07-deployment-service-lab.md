# Deployment Aur Service, Pods Badalte Hain Address Nahi

Pods badalte rehte hain lekin address mustaqil chahiye. Service label se Pods dhoondhti hai aur Endpoints fehrist khud taaza rakhti hai. Is lab mein Pod delete kar ke endpoints badalte dekhenge aur selector immutable wala error bhi lenge.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

`web-service.yaml` file banayein:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 80
```

## Step 2 — Command (Dev Machine)

```bash
kubectl apply -f web-deployment.yaml
kubectl apply -f web-service.yaml
kubectl get service web
kubectl get endpoints web
```

Output:

```
deployment.apps/web created
service/web created
NAME   TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)   AGE
web    ClusterIP   10.96.45.12    <none>        80/TCP    10s
NAME   ENDPOINTS                                          AGE
web    10.244.1.15:80,10.244.1.16:80,10.244.2.15:80      10s
```

Matlab: Service ka ClusterIP mustaqil address hai, endpoints mein 3 Pods ke IP hain jo label app=web se mile.

## Step 3 — Command (Dev Machine)

```bash
kubectl delete pod web-67c964f674-8x2kq
kubectl get endpoints web
```

Output:

```
pod "web-67c964f674-8x2kq" deleted from default namespace
NAME   ENDPOINTS                                          AGE
web    10.244.1.16:80,10.244.2.15:80,10.244.2.18:80      1m
```

Matlab: Naya Pod bana to endpoints mein naya IP aa gaya, purana nikal gaya. Service ka address wohi raha.

## Step 4 — Command (Dev Machine)

```bash
kubectl patch deployment web -p '{"spec":{"selector":{"matchLabels":{"app":"web2"}}}}'
```

Output:

```
The Deployment "web" is invalid: spec.selector: Invalid value: v1.LabelSelector{MatchLabels:map[string]string{"app":"web2"}}: field is immutable
```

Matlab: Deployment ka selector immutable hai, badla nahi ja sakta. Service ka selector badla ja sakta hai, blue-green mein yehi kiya tha.

## Recap

To aaj hum ne seekha, Service mustaqil address hai, peeche Pods label se judte aur nikalte rehte hain, Endpoints wo fehrist hai jo khud taaza rehti hai, aur Deployment ka selector immutable hai jabke Service ka badla ja sakta hai.

Agle topic mein hum copies ko khud bakhud barhana seekhenge, jab traffic barhe to Pods bhi barhein, HPA.
