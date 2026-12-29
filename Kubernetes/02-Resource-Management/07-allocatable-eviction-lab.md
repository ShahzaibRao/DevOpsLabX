# Node Allocatable, Reserved Aur Eviction Ka Faisla

Capacity ka matlab hai node ki kul taaqat, jitni CPU aur memory machine mein asal mein hai. Allocatable ka matlab hai us kul mein se wo hissa jo Pods ko dene ke liye hai. Scheduler hamesha allocatable ka hisaab lagata hai, capacity ka nahi.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par maujood hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur PID mukhtalif honge.

## Step 1 — Node ki Capacity aur Allocatable dekhein (Dev Machine)

```bash
kubectl describe node node-02
```

Output ka ahem hissa:

```
Capacity:
  cpu:                1
  ephemeral-storage:  31620370432
  memory:             2027068Ki
  pods:               110
Allocatable:
  cpu:                1
  ephemeral-storage:  28458333342
  memory:             1924668Ki
  pods:               110
```

Matlab: memory ki Capacity `2027068Ki` hai lekin Allocatable `1924668Ki`, matlab `100Mi` kam. Ye katauti kubelet apne aur system ke kaam ke liye rakhta hai, taake node ka apna system dabao mein na mare. CPU yahan barabar hai, ephemeral storage mein bhi katauti nazar aa rahi hai. To scheduler ke hisaab mein node utna bara nahi jitna machine asal mein hai.

## Step 2 — Eviction thresholds (Worker Node)

Jab node par memory ya disk ka dabao barhta hai to kubelet eviction thresholds par faisla karta hai ke ab Pods nikaalna shuru karo. Kubelet ki config mein `evictionHard`, `systemReserved` aur `kubeReserved` likhe ja sakte hain; agar na likhe hon to defaults laagu hote hain, masalan:

```
evictionHard:
  memory.available: "100Mi"
  nodefs.available: "10%"
  nodefs.inodesFree: "5%"
  imagefs.available: "15%"
```

Matlab: node par available memory `100Mi` se neeche jaye ya disk `10%` se kam reh jaye to kubelet Pods nikaalna shuru kar deta hai, taake node khud zinda rahe.

## Step 3 — Eviction ka order

Dabao aane par kubelet har Pod ko ek jaisa nahi samajhta. Order ye hota hai:

1. Pehle wo Pods jo apni requests se zyada istemal kar rahe hon, aur un mein bhi BestEffort sab se pehle.
2. Phir Burstable Pods jo request se aage barhe hue hon.
3. Guaranteed Pods, aur jo apni request ke andar hon, sab se aakhir mein, kyun ke unhon ne jitna manga tha utna hi le rahe hain.

Matlab: requests sirf scheduler ka hisaab nahi hain, dabao ke waqt yehi aap ki hifazat hain. Jis Pod ki request asal istemal ke qareeb hogi, wo eviction se utna hi mehfooz rahe ga.

## Yaad rakhein

Node ki kul taaqat dekh kar hisaab na lagayein, Allocatable dekhein. Aur production Pods par requests hamesha asal istemal ke mutabiq rakhein, warna dabao mein sab se pehle wohi Pod nikle ga.
