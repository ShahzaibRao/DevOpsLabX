# Taints Aur Tolerations, Node Ka Inkaar

Ab tak Pod shartein laga raha tha ke mujhe kaisa node chahiye. Ab ulta rukh hai. Taint ka matlab hai node par laga hua daagh ya rok. Node kehta hai, mere paas har Pod nahi aa sakta, sirf wo aayega jis ke paas is rok ki ijazat ho. Us ijazat ko toleration kehte hain. Toleration ka matlab hai bardasht, Pod kehta hai main is taint ko bardasht kar sakta hun.

Production mein ye kyun chahiye? Sochiye kuch nodes GPU wale hain aur mehnge hain. Aap nahi chahte ke aam web Pods wahan ja kar jagah gher lein. Un nodes par taint laga dein, sirf GPU wale Pods ko toleration dein. Baaki saare Pods wahan se door rahenge. Yehi tareeqa khaas nodes ko khaas kaam ke liye mehfooz rakhne ka hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Worker nodes par labels lage hain: `node-01` par `disktype=ssd` aur `zone=a`, `node-02` par `disktype=hdd` aur `zone=b`. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

`gpu-pod.yaml` file banayein:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: gpu-pod
spec:
  tolerations:
  - key: "dedicated"
    operator: "Equal"
    value: "gpu"
    effect: "NoSchedule"
  nodeSelector:
    disktype: hdd
  containers:
  - name: web
    image: nginx:alpine
```

## Step 2 — Command (Dev Machine)

```bash
kubectl taint nodes node-02 dedicated=gpu:NoSchedule
```

Output:

```
node/node-02 tainted
```

Matlab: node-02 par rok lag gayi. Bina ijazat wala Pod yahan schedule nahi hoga.

## Step 3 — Command (Dev Machine)

```bash
kubectl run plain-pod --image=nginx:alpine --overrides='{"spec":{"nodeSelector":{"disktype":"hdd"}}}'
kubectl describe pod plain-pod
```

Output:

```
pod/plain-pod created
Events:
  Type     Reason            Age   From               Message
  ----     ------            ----   ----               -------
  Warning  FailedScheduling  4s    default-scheduler  0/3 nodes are available: 1 node(s) had untolerated taint {dedicated: gpu}, 2 node(s) didn't match Pod's node affinity/selector.
```

Matlab: plain-pod ke paas toleration nahi, is liye wo Pending hai aur event wajah bata raha hai.

## Step 4 — Command (Dev Machine)

```bash
kubectl apply -f gpu-pod.yaml
kubectl get pods -o wide
```

Output:

```
pod/gpu-pod created
NAME        READY   STATUS    RESTARTS   AGE   IP            NODE      NOMINATED NODE   READINESS GATES
gpu-pod     1/1     Running   0          9s    10.244.2.17   node-02   <none>           <none>
plain-pod   0/1     Pending   0          40s   <none>        <none>    <none>           <none>
```

Matlab: Toleration wala gpu-pod node-02 par Running hai, bina ijazat wala plain-pod ab bhi Pending hai.

## Step 5 — Command (Dev Machine)

```bash
kubectl taint nodes node-02 dedicated=gpu:NoSchedule-
kubectl get pods
```

Output:

```
node/node-02 untainted
NAME        READY   STATUS    RESTARTS   AGE
gpu-pod     1/1     Running   0          1m
plain-pod   1/1     Running   0          55s
```

Matlab: Taint hat-te hi Pending Pod khud schedule ho gaya.

## Yaad rakhein

Ek ahem ghalat fehmi door kar dein. Toleration sirf ijazat hai, ye Pod ko us node par jaane par majboor nahi karti. Pod toleration ke bawajood kisi aur node par bhi ja sakta hai. Agar aap chahte hain ke Pod sirf GPU node par hi jaye aur koi aur wahan na jaye, to dono cheezein chahiyein, node par taint aur Pod mein toleration ke saath node affinity bhi.

To aaj hum ne seekha, taint node ki rok hai, toleration Pod ki ijazat hai, NoSchedule rokta hai, NoExecute nikaalta bhi hai, aur tolerationSeconds nikaalne mein dair tay karta hai. Agle topic mein PriorityClass dekhenge, jahan jagah kam ho to ahem Pod kam ahem Pod ko dhakka de kar jagah le leta hai.
