# LoadBalancer, ExternalName Aur Headless Service

NodePort ke baad 3 aur Service types hain aur teeno ka kaam alag hai. Pehli LoadBalancer. Cloud par ye type cloud provider se asal load balancer banwati hai, ek public IP milta hai, user usi par aata hai. Lekin hamare cluster mein cloud nahi hai, to lab mein EXTERNAL-IP pending raha. Ye ghalti nahi hai, cloud controller hi nahi jo load balancer banaye. Andar se ye NodePort jaisi hi hai, darwaza node par khul gaya, bas bahar wala public address nahi mila.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-lb
spec:
  type: LoadBalancer
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: bahar-wali
spec:
  type: ExternalName
  externalName: example.com
  ports:
  - port: 80
---
apiVersion: v1
kind: Service
metadata:
  name: web-headless
spec:
  clusterIP: None
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 80
```

## Step 2 — Command (Dev Machine)

```bash
kubectl get service web-lb
```

Output:

```
NAME     TYPE           CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
web-lb   LoadBalancer   10.96.30.40    <pending>     80:31xxx/TCP   20s
```

Matlab: Cloud nahi, is liye EXTERNAL-IP pending. Andar NodePort khul gaya hai.

## Step 3 — Command (Dev Machine)

```bash
kubectl exec deploy/web -- nslookup bahar-wali
```

Output:

```
bahar-wali.default.svc.cluster.local   canonical name = example.com
```

Matlab: ExternalName CNAME hai, koi Pod peeche nahi.

## Step 4 — Command (Dev Machine)

```bash
kubectl exec deploy/web -- nslookup web-headless
```

Output:

```
Name:      web-headless.default.svc.cluster.local
Address 1: 10.244.1.5
Address 2: 10.244.2.5
Address 3: 10.244.1.6
```

Matlab: Headless: DNS se teeno Pod IPs, koi virtual IP nahi.

## Yaad rakhein

Agle topic mein EndpointSlices dekhenge, ke endpoints ki list asal mein rakhi kahan jati hai, aur sessionAffinity se ek hi user ko ek hi Pod par kaise rakha jata hai.
