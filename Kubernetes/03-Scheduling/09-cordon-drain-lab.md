# Cordon Aur Drain, Node Khaali Karna

Pichle topic mein drain PDB se takra kar ruka tha. Ab cordon aur drain ko theek se samajhte hain. Ye dono node ki maintenance ke auzaar hain. Jab aap ko kisi node ko band karna ho, upgrade karna ho ya theek karna ho, to pehle usay khaali karna parta hai, warna wahan chalte Pods achanak mar jayenge.

Cordon ka matlab hai node par naye Pods ki aamad rokna. Jo Pods pehle se chal rahe hain wo chalte rehte hain, lekin scheduler naya Pod wahan nahi bhejega. Drain is se aage hai. Drain pehle cordon karta hai, phir wahan ke Pods ko ek ek kar ke nikaalta hai, taake wo doosre nodes par dobara ban jayein.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Worker nodes par labels lage hain: `node-01` par `disktype=ssd` aur `zone=a`, `node-02` par `disktype=hdd` aur `zone=b`. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Step 1 — Command (Dev Machine)

```bash
kubectl cordon node-01
kubectl get nodes
```

Output:

```
node/node-01 cordoned
NAME      STATUS                     ROLES           AGE   VERSION
node-01   Ready,SchedulingDisabled   <none>          1h    v1.38.0
node-02   Ready                      <none>          1h    v1.38.0
```

Matlab: node-01 naye Pods ke liye band hai, purane Pods chalte rahenge.

## Step 2 — Command (Dev Machine)

```bash
kubectl uncordon node-01
kubectl get nodes
```

Output:

```
node/node-01 uncordoned
NAME      STATUS   ROLES           AGE   VERSION
node-01   Ready    <none>          1h    v1.38.0
node-02   Ready    <none>          1h    v1.38.0
```

Matlab: Node dobara khul gaya, status sirf Ready hai.

## Step 3 — Command (Dev Machine)

```bash
kubectl drain node-01 --ignore-daemonsets --delete-emptydir-data
```

Output:

```
node/node-01 cordoned
evicting pod default/web-7d9f8c6b5-abc12
pod/web-7d9f8c6b5-abc12 evicted
node/node-01 drained
```

Matlab: Drain pehle cordon karta hai, phir Pods nikaalta hai. Controller ke peeche wale Pods doosre nodes par dobara bante hain.

## Yaad rakhein

Ek aur baat, drain mein nikaale gaye Pods doosre nodes par dobara bante hain sirf tab jab un ke peeche koi controller ho, masalan Deployment. Akela Pod drain mein nikaala jaye to wo wapas nahi aata, bilkul pehle chapter wali baat. Is liye production mein application hamesha controller ke peeche chalti hai.

To aaj hum ne seekha, cordon naye Pods rokta hai, drain node khaali karta hai, uncordon node dobara kholta hai, aur PDB is poori karwai ko rok sakta hai. Agle aur aakhri topic mein scheduler ko andar se dekhenge, filter aur score ka khel, schedulerName, aur static Pods jo scheduler ke baghair chalte hain.
