# Cross-Cluster Service Discovery Aur Load Balancing

Pichle topic mein ek cluster ka IP bahar announce hua, ab kai clusters ki baat karte hain. Production mein aksar ek se zyada cluster hote hain, ek sheher mein, ek doosre sheher mein, ya ek cloud par ek apni machineon par. Application ek cluster mein hai, database ya doosri service doosre cluster mein. Sawal ye hai ke Pod doosre cluster ki Service ko naam se kaise dhoonde, aur traffic dono clusters mein barabar kaise bante. Yehi cross-cluster service discovery hai.

Sab se saada tareeqa DNS aur bahar ke IP hain. Har cluster ki Service ko LoadBalancer IP dein, DNS mein naam us IP par lagayein, application naam se bulaye. Kaam chal jata hai lekin kamzoriyan hain: IP badle to DNS badalna parta hai, health check alag se karna parta hai, aur ek cluster gir jaye to DNS ka TTL khatam hone tak traffic mare hue IP par jata rehta hai. Chhote setup ke liye theek, bare ke liye nahi.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Har step ke saath likha hai ke command kis machine par chalegi. Ek sach pehle: jis cluster par asal capture hua wahan IngressClass koi nahi thi, Gateway API ki CRDs nahi theen, aur na Ingress controller tha na cert-manager. Ingress bana, host example.local, path / par web aur /api par api, TLS secret bhi bana, lekin ADDRESS khaali raha, controller ke baghair routing serve nahi hoti. Jahan install ke commands diye hain woh asal official tareeqe hain aur outputs un ka realistic format hain; apne cluster par asal output, naam, IP aur waqt mukhtalif honge. Sirf dummy data istemal karein.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: multicluster.x-k8s.io/v1alpha1
kind: ServiceExport
metadata:
  name: api
  namespace: default
---
# Doosre cluster mein ye ServiceImport khud banta hai
apiVersion: multicluster.x-k8s.io/v1alpha1
kind: ServiceImport
metadata:
  name: api
  namespace: default
spec:
  type: ClusterSetIP
  ports:
  - port: 80
    protocol: TCP
```

## Step 2 — Dev Machine

```bash
kubectl --context cluster-a apply -f serviceexport.yaml
```

Output:

```
serviceexport.multicluster.x-k8s.io/api created
```

Ye install output ka realistic format hai. Hamare capture wale cluster par ye install asal mein nahi hua tha, is liye apne cluster par asal output, naam, IP aur waqt mukhtalif honge. Cluster A mein api Service export ho gayi. Ye tab chalega jab MCS API wala setup, masalan Submariner, maujood ho.

## Step 3 — Dev Machine

```bash
kubectl --context cluster-b get serviceimport api
```

Output:

```
NAME   TYPE           IP              AGE
api    ClusterSetIP   10.100.20.30    1m
```

Ye install output ka realistic format hai. Hamare capture wale cluster par ye install asal mein nahi hua tha, is liye apne cluster par asal output, naam, IP aur waqt mukhtalif honge. Cluster B mein wohi Service import ho kar nazar aa rahi hai, apne ClusterSet IP ke saath.

## Step 4 — Dev Machine

```bash
kubectl --context cluster-b exec client -- curl -s http://api.default.svc.clusterset.local/health
```

Output:

```
{"status":"ok","cluster":"cluster-a"}
```

Ye install output ka realistic format hai. Hamare capture wale cluster par ye install asal mein nahi hua tha, is liye apne cluster par asal output, naam, IP aur waqt mukhtalif honge. Naam clusterset.local wala hai, jawab cluster A se aaya. Application ko pata bhi nahi chala ke Service doosre cluster mein hai.

## Break / Troubleshoot

ServiceImport nazar na aaye to pehle dekhein dono clusters mein namespace aur Service ka naam ek jaisa hai ya nahi, MCS API naam aur namespace dono match karti hai. Phir Submariner ya implementation ke status mein dekhein clusters jude hue hain ya nahi.

## Cleanup

```bash
kubectl --context cluster-a delete serviceexport api
```

## Yaad rakhein

To khulasa ye hai: cross-cluster discovery ka matlab hai doosre cluster ki Service naam se mil jaye, MCS API ServiceExport aur ServiceImport se ye karti hai, aur global load balancing sehatmand qareebi cluster chunti hai. Agle aur aakhri topic mein ek nayi duniya dekhenge, LLM traffic, jahan Gateway API inference routing se AI models tak traffic akalmandi se bheja jata hai.
