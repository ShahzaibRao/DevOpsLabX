# nodeName Ka Trap, Scheduler Ko Bypass Karna

Pichle chapter mein hum ne dekha ke Pod kitne resources mangta hai aur kitne le sakta hai. Ab is chapter ka sawal hai, Pod kis node par jayega, ye faisla kaun karta hai? Aam tor par ye faisla scheduler karta hai. Scheduler Pod ki requests, node ki halat aur aap ki shartein dekh kar sab se munasib node chunta hai. Lekin ek field aisi hai jo scheduler ko poori tarah bypass kar deti hai, aur usi ka naam hai nodeName.

nodeName ka matlab hai, aap khud YAML mein node ka naam likh dein. Phir Kubernetes scheduler se poochta hi nahi, Pod seedha usi node par bhej diya jata hai. Sunne mein ye asaan lagta hai, lekin yehi is ka trap hai. Agar wo node bhara hua ho, band ho, ya us par jagah hi na ho, to bhi Pod wahin jayega ya wahin atka rahe ga. Scheduler ki aqal, us ka hisaab, sab side par reh jata hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Worker nodes par labels lage hain: `node-01` par `disktype=ssd` aur `zone=a`, `node-02` par `disktype=hdd` aur `zone=b`. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — YAML file (Dev Machine)

`nodename-pod.yaml` file banayein:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nodename-pod
spec:
  nodeName: node-01
  containers:
  - name: web
    image: nginx:alpine
```

## Step 2 — Command (Dev Machine)

```bash
kubectl label nodes node-01 disktype=ssd zone=a
kubectl label nodes node-02 disktype=hdd zone=b
```

Output:

```
node/node-01 labeled
node/node-02 labeled
```

Matlab: Worker nodes ko pehchan mil gayi. Ye labels aane wale saare topics mein istemal honge.

## Step 3 — Command (Dev Machine)

```bash
kubectl apply -f nodename-pod.yaml
kubectl get pods -o wide
```

Output:

```
pod/nodename-pod created
NAME           READY   STATUS    RESTARTS   AGE   IP            NODE      NOMINATED NODE   READINESS GATES
nodename-pod   1/1     Running   0          12s   10.244.1.12   node-01   <none>           <none>
```

Matlab: Pod seedha node-01 par Running hai, bilkul wohi node jo YAML mein likha tha.

## Step 4 — Command (Dev Machine)

```bash
kubectl describe pod nodename-pod
```

Output:

```
Events:
  Type    Reason     Age   From     Message
  ----    ------     ----  ----     -------
  Normal  Pulled     12s   kubelet  Container image "nginx:alpine" already present on machine
  Normal  Created    12s   kubelet  Created container: web
  Normal  Started    12s   kubelet  Started container: web
```

Matlab: Saboot ye hai: Events mein sirf kubelet ki lines hain, `Successfully assigned` wali Scheduled event ghayab hai. Scheduler beech mein aaya hi nahi.

## Step 5 — Command (Dev Machine)

```bash
kubectl run ghost-pod --image=nginx:alpine --overrides='{"spec":{"nodeName":"node-99"}}'
kubectl get pods
```

Output:

```
pod/ghost-pod created
NAME           READY   STATUS    RESTARTS   AGE
ghost-pod      0/1     Pending   0          30s
nodename-pod   1/1     Running   0          2m
```

Matlab: node-99 cluster mein hai hi nahi, is liye ghost-pod Pending mein atka hai. Scheduler isay kisi asal node par nahi bhejega.

## Yaad rakhein

To aaj hum ne seekha, nodeName scheduler ko bypass kar deta hai, saboot Events mein Scheduled line ka ghayab hona hai, aur ghalat node naam Pod ko hamesha ke liye Pending mein atka sakta hai. Agle topic mein hum sahi tareeqa dekhenge, nodeSelector, jahan hum shart lagate hain aur node chunna scheduler ka kaam rehta hai.
