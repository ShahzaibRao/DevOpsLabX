# nodeSelector, Label Se Node Chunna

Pichle topic mein hum ne nodeName ka trap dekha, jahan scheduler bypass ho jata tha. Ab sahi tareeqa dekhte hain. nodeSelector ka matlab hai, aap Pod mein shart likhte hain ke mujhe aisa node chahiye jis par ye label ho. Node chunna phir bhi scheduler ka kaam rehta hai. Aap shart dete hain, faisla scheduler karta hai.

Ye production mein kyun chahiye? Sochiye aap ki database ko tez disk chahiye, SSD wali. Ya koi Pod sirf usi zone mein jana chahiye jahan us ka data hai. Ya kuch nodes par GPU hai aur aap ka kaam sirf wahin chal sakta hai. In sab halaton mein aap node ka naam hardcode nahi karte, label ki shart lagate hain. Kal ko ek aur SSD node aa jaye to Pod wahan bhi ja sakta hai, YAML badalne ki zaroorat nahi.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Worker nodes par labels lage hain: `node-01` par `disktype=ssd` aur `zone=a`, `node-02` par `disktype=hdd` aur `zone=b`. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

`ssd-pod.yaml` file banayein:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: ssd-pod
spec:
  nodeSelector:
    disktype: ssd
  containers:
  - name: web
    image: nginx:alpine
```

## Step 2 — Command (Dev Machine)

```bash
kubectl get nodes --show-labels
```

Output:

```
NAME      STATUS   ROLES           AGE   VERSION   LABELS
node-01   Ready    <none>          1h    v1.38.0   disktype=ssd,zone=a,...
node-02   Ready    <none>          1h    v1.38.0   disktype=hdd,zone=b,...
```

Matlab: node-01 par `disktype=ssd`, node-02 par `disktype=hdd` label hai.

## Step 3 — Command (Dev Machine)

```bash
kubectl apply -f ssd-pod.yaml
kubectl get pods -o wide
```

Output:

```
pod/ssd-pod created
NAME      READY   STATUS    RESTARTS   AGE   IP            NODE      NOMINATED NODE   READINESS GATES
ssd-pod   1/1     Running   0          10s   10.244.1.13   node-01   <none>           <none>
```

Matlab: Scheduler ne shart sirf node-01 par poori hoti dekhi, Pod wahin gaya.

## Step 4 — Command (Dev Machine)

```bash
kubectl describe pod ssd-pod
```

Output:

```
Events:
  Type    Reason     Age   From               Message
  ----    ------     ----  ----               -------
  Normal  Scheduled  10s   default-scheduler  Successfully assigned default/ssd-pod to node-01
  Normal  Pulled     10s   kubelet            Container image "nginx:alpine" already present on machine
  Normal  Created    10s   kubelet            Created container: web
  Normal  Started    10s   kubelet            Started container: web
```

Matlab: `Successfully assigned` wali Scheduled event maujood hai. Ye scheduler ke faisle ka saboot hai.

## Step 5 — Command (Dev Machine)

```bash
kubectl run nvme-pod --image=nginx:alpine --overrides='{"spec":{"nodeSelector":{"disktype":"nvme"}}}'
kubectl describe pod nvme-pod
```

Output:

```
pod/nvme-pod created
Events:
  Type     Reason            Age   From               Message
  ----     ------            ----   ----               -------
  Warning  FailedScheduling  5s    default-scheduler  0/3 nodes are available: 3 node(s) didn't match Pod's node affinity/selector.
```

Matlab: Kisi node par `disktype=nvme` nahi hai, is liye Pod Pending hai aur event wajah bata raha hai.

## Yaad rakhein

nodeSelector ki had ye hai ke ye sirf barabar wali shart hai. Label ki value bilkul yehi ho, bas. Agar aap ko kehna ho ke SSD ho ya NVMe, dono chalenge, ya HDD par bilkul na jaye, ya SSD pasand hai lekin majboori nahi, to nodeSelector ye nahi kar sakta. Us ke liye node affinity hai, jo agla topic hai.

To aaj hum ne seekha, nodeSelector label ki shart hai, faisla scheduler karta hai, shart poori na ho to Pod Pending rehta hai aur FailedScheduling event wajah batata hai. Agle topic mein node affinity dekhenge, jahan required aur preferred, In aur NotIn jaisi taqatwar shartein aati hain.
