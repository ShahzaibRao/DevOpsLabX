# EndpointSlices, Session Affinity Aur Traffic Policy

Endpoints ki list hum ne dekhi, lekin asal mein Kubernetes ye list EndpointSlice naam ke objects mein rakhta hai. Wajah scale hai. Hazaaron Pods wali Service ki ek lambi list har jagah bhejna mehnga parta hai, is liye list tukron mein bant jati hai. Har slice mein kuch endpoints, har endpoint ke saath ready hai ya nahi, ye halat bhi likhi hoti hai. Lab mein EndpointSlice dekha to har Pod ke saath ready true likha tha.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-sticky
spec:
  type: NodePort
  selector:
    app: web
  sessionAffinity: ClientIP
  externalTrafficPolicy: Local
  ports:
  - port: 80
    targetPort: 80
```

## Step 2 — Command (Dev Machine)

```bash
kubectl get endpointslices -l kubernetes.io/service-name=web-svc
```

Output:

```
NAME            ADDRESSTYPE   PORTS   ENDPOINTS                     AGE
web-svc-abc12   IPv4          80      10.244.1.5,10.244.2.5,...     5m
```

Matlab: Endpoints asal mein EndpointSlice objects mein rehte hain.

## Step 3 — Command (Dev Machine)

```bash
kubectl get endpointslice -l kubernetes.io/service-name=web-svc -o yaml | grep -A3 conditions
```

Output:

```
conditions:
        ready: true
        serving: true
        terminating: false
```

Matlab: Har endpoint ke saath ready halat likhi hai.

## Step 4 — Command (Dev Machine)

```bash
kubectl apply -f sticky.yaml && kubectl get service web-sticky -o yaml | grep -E 'sessionAffinity|externalTrafficPolicy'
```

Output:

```
sessionAffinity: ClientIP
externalTrafficPolicy: Local
```

Matlab: Dono fields Service par lag gaye.

## Step 5 — Command (Worker Node)

```bash
sudo iptables -t nat -L KUBE-SERVICES -n | grep -i recent
```

Output:

```
... recent: SET name: KUBE-SEP-...
```

Matlab: sessionAffinity ke recent rules host iptables mein bane.

## Yaad rakhein

To EndpointSlice endpoints ki asal kitaab hai, sessionAffinity client ko ek Pod se bandhta hai, aur externalTrafficPolicy tay karta hai ke bahar ka traffic node ke andar rahe ya poore cluster mein ghume. Agle topic mein dekhenge ke ready na hone wala Pod endpoints mein aata hai ya nahi.
