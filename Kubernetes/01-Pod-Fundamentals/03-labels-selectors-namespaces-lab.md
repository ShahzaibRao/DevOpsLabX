# Labels, Selectors, Annotations aur Namespaces

Kubernetes cheezon ko naam se nahi, labels se dhoondhta hai. Label Pod par laga hua tag hai, jaise `app=web`. Selector wo sawal hai jo poochta hai: jin Pods par ye tag hai, wo lao. Service, Deployment, sab isi tareeqe se apne Pods dhoondhte hain. Annotation label jaisi hi maloomat hai lekin selector ke kaam nahi aati, sirf note hai. Namespace cluster ke andar khana hai: ek namespace ke Pods doosre namespace ke selector ko nazar nahi aate.

Is lab mein hum labels, selector ki ghalti, aur namespace delete karne ka asar asal cluster par dekhenge.

> **Setup:** Saari commands Dev Machine par chalengi jahan `kubectl` configured hai. Koi package install nahi karna para. Outputs asal cluster par perform kar ke liye gaye hain.

## Step 1 — Labels wale Pods banayein (Dev Machine)

```bash
kubectl run wrong-port --image=nginx:alpine --labels=app=web
kubectl run hostport-pod --image=nginx:alpine --labels=app=web
kubectl run typo-pod --image=nginx:alpine --labels=app=weeb
```

Teesre Pod mein jaan kar ghalti ki hai: `app=weeb` likha hai, `app=web` nahi. Asal zindagi mein yehi ghalti sab se zyada hoti hai.

## Step 2 — Selector se Pods dhoondhein (Dev Machine)

```bash
kubectl get pods -l app=web
```

Output mein `wrong-port` aur `hostport-pod` aayenge, lekin `typo-pod` nazar nahi aayega. Pod zinda hai, Running hai, lekin selector ke liye gayab hai, kyun ke us ka label match nahi karta.

Ghalat label se dhoondhein to wohi Pod mil jata hai:

```bash
kubectl get pods -l app=weeb
```

Output mein sirf `typo-pod` aayega.

## Step 3 — Label theek karein (Dev Machine)

```bash
kubectl label pod typo-pod app=web --overwrite
```

Output:

```
pod/typo-pod labeled
```

Ab labels ke saath saare Pods dekhein:

```bash
kubectl get pods -l app=web --show-labels
```

Output mein teeno Pods aayenge, har ek ke saath `app=web` label nazar aayega.

Matlab: label badalne se container restart nahi hota, process waisa ka waisa rehta hai. Label kagaz par laga tag hai; tag badla to selector ki nazar badal gayi, Pod nahi badla.

## Step 4 — Namespace banayein aur us mein Pod chalaye (Dev Machine)

```bash
kubectl create namespace demo
kubectl run ns-pod --image=nginx:alpine -n demo --labels=app=web
kubectl get pods -n demo -o wide
```

Output:

```
namespace/demo created
pod/ns-pod created
NAME     READY  STATUS   RESTARTS  AGE  IP          NODE     NOMINATED NODE  READINESS GATES
ns-pod   1/1    Running  0         6s   10.244.1.4  node-01  <none>          <none>
```

Ab default namespace mein selector chalaye:

```bash
kubectl get pods -l app=web
```

`ns-pod` is list mein nahi aayega, halanke us ka label bhi `app=web` hai. Selector sirf apne namespace ke andar dekhta hai.

## Step 5 — Tor kar dekhein: namespace delete karein (Dev Machine)

```bash
kubectl delete namespace demo
kubectl get pods -n demo
kubectl get namespace demo
```

Output:

```
namespace "demo" deleted from cluster
No resources found in demo namespace.
Error from server (NotFound): namespaces "demo" not found
```

Matlab: namespace delete karne se us ke andar ki har cheez ek saath saaf ho jati hai. Ye taqat bhi hai aur khatra bhi: ghalat namespace delete kar diya to us ki saari applications ek saath gayi.

## Cleanup (Dev Machine)

```bash
kubectl delete pod wrong-port hostport-pod typo-pod
```

## Recap

- Label tag hai, selector sawal hai. Kubernetes cheezon ko labels se dhoondhta hai.
- Label mein ek harf ki ghalti (`weeb`) Pod ko selector se gayab kar deti hai, Pod phir bhi Running rehta hai.
- Annotation note hai, selector nahi banti.
- Namespace cluster ka khana hai; selector sirf apne khane mein dekhta hai, aur namespace delete karne se andar ki sab cheezein jati hain.
