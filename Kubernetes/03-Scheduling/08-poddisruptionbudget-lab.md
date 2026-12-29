# PodDisruptionBudget, Copies Ki Hifazat

Pichle topic mein ahem Pod ne kam ahem Pod ko dhakka diya tha. Ab is ke ulta dekhte hain. PodDisruptionBudget, short mein PDB, ye kehta hai ke meri application ki copies mein se ek had se zyada ek saath band mat karo. Disruption ka matlab hai rukawat, jaan boojh kar ki gayi bandish, masalan node ki maintenance ke liye Pods nikaalna.

Production mein is ki wajah saaf hai. Aap ki application ki 3 copies chal rahi hain. Koi node band karne lage aur teeno copies ek saath band ho jayein, to application hi band ho jayegi. PDB kehta hai, kam se kam 2 copies har waqt chalti rehni chahiyein. Ek band kar sakte ho, doosri tab band hogi jab pehli kahin aur chal jaye.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Worker nodes par labels lage hain: `node-01` par `disktype=ssd` aur `zone=a`, `node-02` par `disktype=hdd` aur `zone=b`. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

`pdb.yaml` file banayein:

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: web
```

## Step 1b — web Deployment (3 replicas) (Dev Machine)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels: {app: web}
  template:
    metadata:
      labels: {app: web}
    spec:
      containers:
      - name: web
        image: nginx:alpine
```

## Step 2 — Command (Dev Machine)

```bash
kubectl apply -f pdb.yaml
kubectl get pdb
```

Output:

```
poddisruptionbudget.policy/web-pdb created
NAME      MIN AVAILABLE   MAX UNAVAILABLE   ALLOWED DISRUPTIONS   AGE
web-pdb   2               N/A               1                     10s
```

Matlab: ALLOWED DISRUPTIONS 1 hai, matlab ek waqt mein sirf 1 copy band ho sakti hai.

## Step 3 — Command (Dev Machine)

```bash
kubectl drain node-01 --ignore-daemonsets --delete-emptydir-data
```

Output:

```
node/node-01 cordoned
evicting pod default/web-7d9f8c6b5-abc12
error when evicting pods/"web-7d9f8c6b5-def34" -n "default": Cannot evict pod as it would violate the pod's disruption budget.
error: unable to drain node "node-01" due to error:[Cannot evict pod as it would violate the pod's disruption budget.], continuing command...
error: failed to drain node "node-01"
```

Matlab: PDB ne doosri copy nikaalne se rok diya. Drain abort ho gaya.

## Step 4 — Command (Dev Machine)

```bash
kubectl get nodes
```

Output:

```
NAME      STATUS                     ROLES           AGE   VERSION
node-01   Ready,SchedulingDisabled   <none>          1h    v1.38.0
node-02   Ready                      <none>          1h    v1.38.0
```

Matlab: node-01 SchedulingDisabled hai, naye Pods wahan nahi aayenge.

## Yaad rakhein

To aaj hum ne seekha, PDB copies ki kam se kam tadaad ki hifazat karta hai, drain us ki wajah se ruk sakta hai, aur ye sirf jaan boojh kar ki gayi bandish par laagu hota hai. Agle topic mein cordon aur drain ko theek se dekhenge, ke node ko maintenance ke liye khaali kaise karte hain.
