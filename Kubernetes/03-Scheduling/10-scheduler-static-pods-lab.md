# Scheduler Andar Se Aur Static Pods

Is chapter ke aakhri topic mein scheduler ko andar se dekhte hain. Ab tak hum ne scheduler ko shartein di hain, ab ye samajhte hain ke wo faisla karta kaise hai. Scheduler ke do marhalay hain. Pehla filter, doosra score.

Filter ka matlab hai chhanna. Scheduler har node ko dekhta hai aur jo node shartein poori nahi karta, usay bahar kar deta hai. Resources kam hain, taint hai aur toleration nahi, nodeSelector match nahi, ye sab filter mein bahar ho jate hain. Jo nodes bach jate hain, un par score lagta hai. Score ka matlab hai number, kis node par Pod rakhna sab se behtar hai. Jo node sab se zyada khaali hai ya jahan pasand poori hoti hai, us ka score zyada hota hai. Sab se zyada score wala node jeet-ta hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Worker nodes par labels lage hain: `node-01` par `disktype=ssd` aur `zone=a`, `node-02` par `disktype=hdd` aur `zone=b`. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

`static-pod.yaml` file banayein:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: static-pod
spec:
  containers:
  - name: web
    image: nginx:alpine
```

## Step 2 — Command (Dev Machine)

```bash
kubectl run my-pod --image=nginx:alpine --overrides='{"spec":{"schedulerName":"my-scheduler"}}'
kubectl get pods
kubectl describe pod my-pod
```

Output:

```
pod/my-pod created
NAME     READY   STATUS    RESTARTS   AGE
my-pod   0/1     Pending   0          1m
Events:                <none>
```

Matlab: my-scheduler naam ka koi scheduler cluster mein nahi, is liye Pod Pending hai aur Events khaali hain.

## Step 3 — Command (Worker Node)

```bash
sudo cp static-pod.yaml /etc/kubernetes/manifests/
```

Matlab: File manifests folder mein rakhte hi kubelet Pod chala deta hai. Scheduler beech mein nahi aata.

## Step 4 — Command (Dev Machine)

```bash
kubectl get pods -o wide
kubectl describe pod static-pod-node-01
```

Output:

```
NAME                 READY   STATUS    RESTARTS   AGE   IP            NODE      NOMINATED NODE   READINESS GATES
static-pod-node-01   1/1     Running   0          30s   10.244.1.23   node-01   <none>           <none>
Controlled By:  Node/node-01
```

Matlab: Mirror Pod ke naam mein node ka naam juda hai aur Controlled By mein Node likha hai.

## Step 5 — Command (Worker Node)

```bash
sudo rm /etc/kubernetes/manifests/static-pod.yaml
```

Matlab: File delete karte hi Pod gayab ho jata hai.

## Step 6 — Command (Dev Machine)

```bash
kubectl get pod static-pod-node-01
```

Output:

```
Error from server (NotFound): pods "static-pod-node-01" not found
```

Matlab: File gayi to Pod gaya. Na scheduler, na controller.

## Yaad rakhein

To is chapter mein hum ne poora safar kiya. nodeName ka trap, nodeSelector, node affinity, pod affinity aur anti-affinity, topology spread, taints aur tolerations, priority aur preemption, PodDisruptionBudget, cordon aur drain, aur aakhir mein scheduler ka filter-score khel aur static Pods. Ab aap ko pata hai Pod kahan jayega, kyun jayega, aur na jaye to Events mein wajah kahan mile gi. Agle chapter mein Deployments aur scaling dekhenge, jahan ek Pod ki jagah poori application ki copies sambhalna seekhenge.
