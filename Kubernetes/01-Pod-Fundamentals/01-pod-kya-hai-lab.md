# Pod Kya Hai, Pehla Pod Andar Se

Pod Kubernetes ki sab se chhoti deployable unit hai. Scheduler node chunta hai Pod ke liye, kubelet Pod chalata hai, aur Pod ke andar ek ya zyada containers hote hain. Pod ke saare containers ek hi network namespace share karte hain: ek hi IP, ek hi port space, ek hi localhost. Ye namespace pause container ke paas rehta hai, isiliye application container restart ho jaye to bhi Pod ka IP wahi rehta hai.

Is lab mein hum pehla Pod banayenge aur host par ja kar saboot dekhenge ke dono containers asal mein ek hi network namespace share kar rahe hain.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par maujood hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur PID mukhtalif honge.

## Step 1 — Pod ki YAML file (Dev Machine)

`pod.yaml` file banayein:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pehla-pod
  labels:
    app: web
spec:
  containers:
  - name: web
    image: nginx:alpine
    ports:
    - containerPort: 80
```

- `apiVersion: v1` — Pod core API ka hissa hai.
- `kind: Pod` — hum jo cheez bana rahe hain wo Pod hai.
- `metadata.name` — Pod ka naam, `labels.app=web` — is label se aage Service aur Deployment Pod ko dhoondhenge.
- `spec.containers` — ek container, naam `web`, image `nginx:alpine`, `containerPort: 80` sirf declaration hai (is par alag topic hai).

## Step 2 — Pod banayein (Dev Machine)

```bash
kubectl apply -f pod.yaml
```

Output:

```
pod/pehla-pod created
```

## Step 3 — Pod ka IP aur node dekhein (Dev Machine)

```bash
kubectl get pods -o wide
```

Output:

```
NAME        READY  STATUS   RESTARTS  AGE  IP          NODE     NOMINATED NODE  READINESS GATES
pehla-pod   1/1    Running  0         21s  10.244.2.2  node-02  <none>          <none>
```

Matlab: Pod `Running` hai, us ka apna IP `10.244.2.2` hai jo poore cluster mein unique hai, aur wo `node-02` worker node par chal raha hai. Har Pod ka apna IP, bina NAT ke — ye Kubernetes networking ka pehla usool hai.

## Step 4 — Container ke andar ja kar IP dekhein (Dev Machine se, container ke andar)

```bash
kubectl exec -it pehla-pod -- sh
hostname
ip addr
```

Output:

```
pehla-pod
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: eth0@if9: <BROADCAST,MULTICAST,UP,LOWER_UP,M-DOWN> mtu 1450 qdisc noqueue state UP
    link/ether 6e:0f:d3:4e:d3:cb brd ff:ff:ff:ff:ff:ff
    inet 10.244.2.2/24 brd 10.244.2.255 scope global eth0
       valid_lft forever preferred_lft forever
    inet6 fe80::6c0f:d3ff:fe4e:d3cb/64 scope link
       valid_lft forever preferred_lft forever
```

Matlab: hostname by default Pod ka naam hi hai. Andar do interfaces hain: loopback `127.0.0.1` aur `eth0` jis par wahi IP `10.244.2.2` hai jo bahar se `kubectl get pods -o wide` ne dikhaya tha. Jo IP Kubernetes ne Pod ko diya, wahi asal mein container ke network namespace ke andar laga hua hai.

Shell se bahar aayein:

```bash
exit
```

## Step 5 — Worker node par containers dekhein (Worker Node: node-02)

Us worker node par jayein jahan Pod chal raha hai (Step 3 ke `NODE` column se pata chalta hai), phir:

```bash
sudo crictl ps
```

Output (sirf hamare Pod wali row aur header):

```
CONTAINER      IMAGE          CREATED         STATE    NAME  ATTEMPT  POD ID         POD         NAMESPACE
0021582f71ec4  1ee6c31b82039  40 seconds ago  Running  web   0        60b6f63598ef3  pehla-pod   default
```

Matlab: host par hamara `web` container asal ID `0021582f71ec4` ke saath chal raha hai, aur us ka Pod ID `60b6f63598ef3` hai.

Ek ahem baat: pause container `crictl ps` mein nazar nahi aata. Wo Pod sandbox hai, use `crictl pods` se dekhte hain (Worker Node par):

```bash
sudo crictl pods --name pehla-pod
```

Output:

```
POD ID         CREATED         STATE  NAME       NAMESPACE  ATTEMPT  RUNTIME
60b6f63598ef3  43 seconds ago  Ready  pehla-pod  default    0        (default)
```

Matlab: hum ne YAML mein sirf ek container likha tha, lekin host par do cheezein chal rahi hain — `web` container aur pause sandbox. Network namespace isi pause ke paas hai.

## Step 6 — Dono processes ke PID dhoondhein (Worker Node)

```bash
sudo crictl inspect 0021582f71ec4 | grep -i -m2 '"pid"'
sudo crictl inspectp 60b6f63598ef3 | grep -i -m2 '"pid"'
```

Output:

```
"pid": 1
"pid": 2847
```

```
"pid": 1
"pid": 2802
```

Matlab: pehli `"pid": 1` container ke andar ka PID hai, doosri host par asal PID hai. `web` container ka host PID `2847` hai, pause ka `2802`.

Host par dono processes confirm karein (Worker Node):

```bash
ps -o pid,ppid,comm,args -p 2847,2802
```

Output:

```
    PID    PPID COMMAND  COMMAND
   2802       1 pause    /pause
   2847       1 nginx    nginx: master process nginx -g daemon off;
```

## Step 7 — Network namespace ka saboot (Worker Node)

```bash
sudo ls -l /proc/2847/ns/net /proc/2802/ns/net
```

Output:

```
lrwxrwxrwx 1 root root 0 Dec 29 02:27 /proc/2802/ns/net -> 'net:[4026532182]'
lrwxrwxrwx 1 root root 0 Dec 29 02:27 /proc/2847/ns/net -> 'net:[4026532182]'
```

Matlab: dono ka inode number ek hi hai, `4026532182`. Yehi saboot hai ke `web` container aur pause container ek hi network namespace share kar rahe hain, isiliye un ka IP aur localhost ek hai. Bina `sudo` ke ye command `Permission denied` degi, kyun ke ye doosre user ke process ki maloomat hai.

## Step 8 — Tor kar dekhein: Pod delete karein (Dev Machine)

Ye Pod hum ne khud direct banaya hai, is ke peeche koi controller nahi hai. Pehle ek terminal mein watch chalaye rakhein (Dev Machine):

```bash
kubectl get pods -w
```

Output:

```
NAME        READY  STATUS   RESTARTS  AGE
pehla-pod   1/1    Running  0         3m11s
```

Doosre terminal mein Pod delete karein (Dev Machine):

```bash
kubectl delete pod pehla-pod
```

Output:

```
pod "pehla-pod" deleted from default namespace
```

Watch wale terminal mein ye nazar aayega:

```
pehla-pod   1/1   Terminating   0   3m27s
pehla-pod   0/1   Completed     0   3m27s
```

Aur naya Pod wapas nahi aayega. Yehi Pod ki fitrat hai: Pod ephemeral hota hai, mar gaya to mar gaya, khud wapas nahi aata. Isiliye production mein Pod akela nahi chalate, Deployment chalate hain jo Pod marne par naya Pod bana deta hai.

## Recap

- Pod Kubernetes ki sab se chhoti deployable unit hai; scheduler Pod ke liye node chunta hai, kubelet Pod chalata hai.
- Pod ke containers ek hi network namespace share karte hain: ek IP, ek port space, ek localhost.
- Namespace pause container ke paas rehta hai, isiliye IP stable rehta hai. Host par is ka saboot `/proc/<pid>/ns/net` ke ek hi inode se milta hai.
- Controller ke baghair bana Pod delete ho to wapas nahi aata.
