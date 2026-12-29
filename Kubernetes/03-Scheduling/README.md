# Chapter 03 — Scheduling

Pod kis node par jayega, ye faisla scheduler karta hai. Is chapter mein hum scheduling ko andar se samjhenge: `nodeName` ka trap jahan scheduler bypass ho jata hai, `nodeSelector` aur node affinity ki shartein, pod affinity aur anti-affinity, topology spread se copies barabar phailana, taints aur tolerations jahan node khud inkaar karta hai, PriorityClass aur preemption, PodDisruptionBudget ki hifazat, cordon aur drain se node khaali karna, aur aakhir mein scheduler ka filter-score khel aur static Pods. Har lab asal cluster par perform kar ke likhi gayi hai, exact commands aur exact outputs ke saath, aur har step par likha hai ke command kis machine par chalegi: Dev Machine, Worker Node ya Control Plane. Aap commands copy-paste kar ke khud perform kar sakte hain; IP, ID aur waqt aap ke cluster par mukhtalif honge.

## Labs

1. [nodeName Ka Trap, Scheduler Ko Bypass Karna](01-nodename-trap-lab.md) — node ka naam hardcode karna, Events mein Scheduled line ka ghayab hona, aur ghalat node naam par Pod Pending.
2. [nodeSelector, Label Se Node Chunna](02-nodeselector-lab.md) — `disktype=ssd` wali shart, scheduler ka faisla, aur `nvme` par `FailedScheduling`.
3. [Node Affinity, Required Aur Preferred Shartein](03-node-affinity-lab.md) — required sakht, preferred weight ke saath naram, `In`/`NotIn` operators aur OR logic.
4. [Pod Affinity Aur Anti-Affinity, Saath Ya Door](04-pod-affinity-anti-affinity-lab.md) — cache ke saath ek node, replicas alag nodes par, `topologyKey` ka daira.
5. [topologySpreadConstraints, Copies Barabar Phailana](05-topology-spread-lab.md) — `maxSkew: 1` ke saath 4 copies ki 2/1/1 taqseem, `DoNotSchedule` vs `ScheduleAnyway`.
6. [Taints Aur Tolerations, Node Ka Inkaar](06-taints-tolerations-lab.md) — `dedicated=gpu:NoSchedule`, bina toleration Pending, toleration ke saath Running, `NoExecute` aur `tolerationSeconds`.
7. [PriorityClass Aur Preemption, Ahem Pod Ka Dhakka](07-priority-preemption-lab.md) — low `-100`, high `1000`, bhare nodes par high Pod ke liye low Pod preempt.
8. [PodDisruptionBudget, Copies Ki Hifazat](08-poddisruptionbudget-lab.md) — `minAvailable: 2`, drain par `Cannot evict pod as it would violate the pod's disruption budget`.
9. [Cordon Aur Drain, Node Khaali Karna](09-cordon-drain-lab.md) — `SchedulingDisabled`, drain ke flags, aur uncordon se node dobara kholna.
10. [Scheduler Andar Se Aur Static Pods](10-scheduler-static-pods-lab.md) — filter phir score, `schedulerName` ghalat ho to khaamosh Pending, manifests folder se static Pod.

## Setup

- Cluster: 1 control plane aur 2 worker nodes.
- Worker nodes par labels: `node-01` par `disktype=ssd`, `zone=a`; `node-02` par `disktype=hdd`, `zone=b`.
- `kubectl` Dev Machine par configured hai; worker node wale steps ke liye us node par SSH karna hota hai.
- Koi package install nahi karna para.

## Purani files

Is folder mein pehle se maujood files bhi hain, wo apni jagah barqarar hain:

- `5.1 The_`nodeName`_Trap.md`
- `5.2 K8s_Node_Selection.md`
- `5.3 Required_Node_Affinity.md`
- `5.4 Preferred_Node_Affinity.md`
- `5.5 Kubernetes__The_NotIn_Operator.md`
- `5.6 K8s_Pod_Anti-Affinity.md`
- `5.7 Kubernetes_Affinity__Power_of_OR.md`
- `5.8 Taints___Tolerations.md`
- `5.9 Pod_Priority_&_Preemption.md`

Nayi labs inhi mozuaat ko asal cluster ke outputs ke saath gehraai se perform kar ke dikhati hain.
