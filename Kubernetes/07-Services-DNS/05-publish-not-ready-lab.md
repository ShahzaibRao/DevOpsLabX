# publishNotReadyAddresses, Tayyar Na Ho Phir Bhi Naam Mile

Pichle chapter mein readiness probe dekha tha. Pod ready na ho to Service usay traffic nahi bhejti, endpoints se nikaal deti hai. Ye aam application ke liye sahi hai. Lekin kuch halaton mein Pod ko ready hone se pehle hi doosre Pods se milna parta hai. Misal database cluster, jahan members ko ek doosre ko dhoondhna hai taake cluster bane, aur cluster bane baghair koi ready hi nahi hoga. Ye band gali hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-headless
spec:
  clusterIP: None
  publishNotReadyAddresses: true
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 80
```

## Step 2 — Command (Dev Machine)

```bash
kubectl get endpoints web-headless
```

Output:

```
NAME           ENDPOINTS   AGE
web-headless   <none>      15s
```

Matlab: publishNotReadyAddresses false: not-ready Pod endpoints mein nahi.

## Step 3 — Command (Dev Machine)

```bash
kubectl patch service web-headless -p '{"spec":{"publishNotReadyAddresses":true}}'
```

Output:

```
service/web-headless patched
```

Matlab: Field true kiya.

## Step 4 — Command (Dev Machine)

```bash
kubectl get endpointslice -l kubernetes.io/service-name=web-headless -o yaml | grep -A3 conditions
```

Output:

```
conditions:
        ready: false
        serving: false
```

Matlab: Not-ready Pod endpoint mein aa gaya, ready false saaf likha hai.

## Yaad rakhein

To readiness traffic ka darwaza hai, aur publishNotReadyAddresses us darwaze mein khaas halat ke liye chhoti si khirki hai. Agle topic mein Service DNS ko poora kholenge, ke naam se IP banta kaise hai.
