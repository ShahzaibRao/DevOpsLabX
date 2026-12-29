# DaemonSet, Har Node Par Ek Pod

Log agent, monitoring agent, network plugin, ye cheezein har node par chalni chahiyein. DaemonSet yehi guarantee deta hai: har node par 1 Pod, naya node aaye to wahan bhi khud ban jaye.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

`node-agent-daemonset.yaml` file banayein:

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-agent
spec:
  selector:
    matchLabels:
      app: node-agent
  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
  template:
    metadata:
      labels:
        app: node-agent
    spec:
      containers:
      - name: agent
        image: busybox:1.36
        command: ["sh", "-c", "while true; do echo agent-alive; sleep 30; done"]
```

## Step 2 — Command (Dev Machine)

```bash
kubectl apply -f node-agent-daemonset.yaml
kubectl get daemonset node-agent
```

Output:

```
daemonset.apps/node-agent created
NAME         DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR   AGE
node-agent   3         3         3       3            3           <none>          20s
```

Matlab: 3 nodes hain to DESIRED 3 hai. Is lab cluster mein control plane par taint nahi tha, is liye wahan bhi Pod gaya; aam cluster mein control plane taint ki wajah se wahan Pod nahi jayega jab tak toleration na di jaye.

## Step 3 — Command (Dev Machine)

```bash
kubectl get pods -l app=node-agent -o wide
```

Output:

```
NAME               READY   STATUS    RESTARTS   AGE   IP            NODE
node-agent-xxxxx   1/1     Running   0          20s   <pod-ip>      <node-1>
node-agent-yyyyy   1/1     Running   0          20s   <pod-ip>      <node-2>
node-agent-zzzzz   1/1     Running   0          20s   <pod-ip>      <node-3>
```

Matlab: Teeno Pods alag alag nodes par hain. Pod naam ke aakhir wale harf aap ke cluster par mukhtalif honge.

## Step 4 — Command (Dev Machine)

```bash
kubectl delete pod <ek-pod-ka-naam>
kubectl get pods -l app=node-agent -o wide
```

Output:

```
pod "<ek-pod-ka-naam>" deleted from default namespace
NAME               READY   STATUS    RESTARTS   AGE   IP            NODE
node-agent-wwwww   1/1     Running   0          8s    <pod-ip>      <wahi-node>
```

Matlab: Delete hua Pod usi node par wapas bana, kyun ke DaemonSet jagah bhar raha hai, gintee nahi.

## Recap

To DaemonSet yaad rakhein, gintee nahi jagah. Har node par 1 Pod, naya node aaye to khud, update ek ek node kar ke. Agle topic mein StatefulSet dekhenge, jahan Pod ka naam aur pehchan hi sab kuch hai.
