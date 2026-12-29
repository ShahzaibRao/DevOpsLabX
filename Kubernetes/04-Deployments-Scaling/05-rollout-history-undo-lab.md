# Rollout History, Undo Aur Pause, Kharab Update Se Wapsi

Naya version kharab nikal aaye to wapas kaise jayein? Har update ek revision hai, purana ReplicaSet sambhala hota hai, aur undo ek command hai. Is lab mein kharab image de kar update atkayenge, phir undo aur pause/resume kar ke dekhenge.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — Command (Dev Machine)

```bash
kubectl rollout history deployment/web
```

Output:

```
deployment.apps/web
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
```

Matlab: Har update ek revision hai, har revision ke peeche sambhala hua purana ReplicaSet hai.

## Step 2 — Command (Dev Machine)

```bash
kubectl set image deployment/web web=nginx:doesnotexist123
kubectl rollout status deployment/web --timeout=30s
kubectl get pods
```

Output:

```
deployment.apps/web image updated
Waiting for deployment "web" rollout to finish: 1 out of 3 new replicas have been updated...
error: timed out waiting for the condition
NAME                       READY   STATUS             RESTARTS   AGE
web-7d9f8c6b5-m4tzp       1/1     Running            0          5m
web-7d9f8c6b5-q7vbn       1/1     Running            0          5m
web-7d9f8c6b5-z3rwd       1/1     Running            0          5m
web-9c8b7a6d5-x1abc       0/1     ImagePullBackOff   0          30s
```

Matlab: Kharab image wala Pod atka hai lekin 3 purane Pods Running hain, website band nahi hui. Ye maxUnavailable 0 ki hifazat hai.

## Step 3 — Command (Dev Machine)

```bash
kubectl rollout undo deployment/web
kubectl rollout status deployment/web
kubectl rollout history deployment/web
```

Output:

```
deployment.apps/web rolled back
deployment "web" successfully rolled out
deployment.apps/web
REVISION  CHANGE-CAUSE
2         <none>
3         <none>
```

Matlab: Undo ek command mein purane version par le gaya, aur khud ek nayi revision 3 ban gaya.

## Step 4 — Command (Dev Machine)

```bash
kubectl rollout pause deployment/web
kubectl set image deployment/web web=nginx:alpine
kubectl get pods
kubectl rollout resume deployment/web
kubectl rollout status deployment/web
```

Output:

```
deployment.apps/web paused
deployment.apps/web image updated
NAME                       READY   STATUS    RESTARTS   AGE
web-7d9f8c6b5-m4tzp       1/1     Running   0          8m
web-7d9f8c6b5-q7vbn       1/1     Running   0          8m
web-7d9f8c6b5-z3rwd       1/1     Running   0          8m
deployment.apps/web resumed
deployment "web" successfully rolled out
```

Matlab: Pause mein image badalne par bhi Pods nahi badle, resume karte hi rollout ho gaya.

## Recap

To aaj hum ne seekha, har update ek revision hai, kharab image par bhi purane Pods website sambhale rakhte hain, undo ek command mein wapas le jata hai aur khud nayi revision banta hai, aur pause update ko rok kar resume par chhor deta hai.

Agle topic mein hum is se aage barhenge, naya version sab ko ek saath nahi, pehle thore se users ko dikhana, canary aur blue-green.
