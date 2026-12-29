# Sahi Workload Chunna, Har Kaam Ke Liye Deployment Nahi

Pichle chapter mein Deployment seekha, lekin har kaam Deployment ka nahi hota. Is lab mein 5 workload controllers ka faisla ek sawal se karna seekhenge: Pod ki pehchan, jagah aur zindagi kaisi chahiye.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

`workload-faisla.txt` file banayein:

```yaml
Sawal 1: Har Pod ek jaisa hai, koi bhi copy chalegi?        -> Deployment
Sawal 2: Har Pod ki apni pehchan aur apna data hai?          -> StatefulSet
Sawal 3: Har node par 1 copy lazmi hai?                      -> DaemonSet
Sawal 4: Kaam chal kar khatam ho jana hai?                   -> Job
Sawal 5: Wahi kaam schedule par bar bar hona hai?            -> CronJob
```

## Step 2 — Command (Dev Machine)

```bash
kubectl get deployments,statefulsets,daemonsets,jobs,cronjobs
```

Output:

```
No resources found in default namespace.
```

Matlab: Chapter ki shuruaat saaf cluster se hoti hai, aage har controller alag bana kar dekhenge.

## Step 3 — Command (Dev Machine)

```bash
kubectl api-resources --api-group=apps
```

Output:

```
NAME          SHORTNAMES   APIVERSION   NAMESPACED   KIND
deployments   deploy       apps/v1      true         Deployment
daemonsets    ds           apps/v1      true         DaemonSet
statefulsets  sts          apps/v1      true         StatefulSet
```

Matlab: Deployment, DaemonSet aur StatefulSet teeno apps/v1 group mein hain. Job aur CronJob batch group mein aate hain, wo un ke topics mein dekhenge.

## Recap

Is chapter mein hum yehi 4 controllers ek ek kar ke asal cluster par perform karenge. Pehle DaemonSet, phir StatefulSet, phir Job aur aakhir mein CronJob. Har ek mein wohi tareeqa hoga, pehle wajah, phir lab, phir tor kar saboot. Agle topic mein DaemonSet se shuru karte hain, har node par ek Pod, na kam na zyada.
