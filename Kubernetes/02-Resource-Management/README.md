# Chapter 02 — Resource Management

Pod node ke resources kitne istemal kare ga, ye faisla requests aur limits karte hain. Is chapter mein hum resources ko andar se samjhenge: request scheduler ka hisaab hai, limit Linux cgroup ki deewar hai, QoS darja inhi se khud banta hai, zyada request Pod ko Pending mein atka deti hai, memory limit OOMKilled karti hai, CPU limit throttling karti hai, aur node par dabao aaye to eviction ka faisla kaise hota hai. Har lab asal cluster par perform kar ke likhi gayi hai, exact commands aur exact outputs ke saath, aur har step par likha hai ke command kis machine par chalegi: Dev Machine, Worker Node ya Control Plane. Aap commands copy-paste kar ke khud perform kar sakte hain; IP, ID aur PID aap ke cluster par mukhtalif honge.

## Labs

1. [Requests vs Limits, Pod Kitna Mangta Hai Kitna Le Sakta Hai](01-requests-vs-limits-lab.md) — request aur limit ka farq, node par allocated resources aur overcommit, `kubectl top`, aur worker node par cgroup files `cpu.max`, `memory.max`, `cpu.weight` ka saboot.
2. [QoS Classes, Guaranteed Burstable aur BestEffort](02-qos-classes-lab.md) — teen Pods, teen darje, `status.qosClass` se verify, aur host par `kubepods.slice` vs `kubepods-burstable.slice`.
3. [CPU Request Zyada, Pod Pending Mein Kyun Atka Hai](03-cpu-request-pending-lab.md) — 100 CPU ki request, `FailedScheduling` aur `Insufficient cpu` Events, phir request theek kar ke Pod Running.
4. [Memory Limit aur OOMKilled, Pod Mara Kyun](04-memory-limit-oomkilled-lab.md) — memory khane wala Pod, `OOMKilled` status, Exit Code 137, aur CPU khaali hone par QoS Burstable rehne ki wajah.
5. [CPU Throttling, Pod Marta Nahi Ruk Ruk Kar Chalta Hai](05-cpu-throttling-lab.md) — CPU loop, container ke andar `cpu.stat` mein `nr_throttled`, aur host cgroup par wohi saboot.
6. [Ephemeral Storage, Pod Ki Aarzi Disk Aur Eviction](06-ephemeral-storage-lab.md) — writable layer, logs aur `emptyDir` ki disk par request/limit, aur limit cross hone par `Evicted` status.
7. [Node Allocatable, Reserved Aur Eviction Ka Faisla](07-allocatable-eviction-lab.md) — Capacity vs Allocatable, memory mein 100Mi ki katauti, eviction thresholds aur darje ke hisaab se eviction order.
8. [In-Place Pod Resize, Bina Restart Resources Badalna](08-inplace-pod-resize-lab.md) — `resize` subresource se chalte Pod ki CPU badalna, Restart Count 0, aur host par `cpu.max` ka badalna.

## Setup

- Cluster: 1 control plane aur 2 worker nodes.
- `kubectl` Dev Machine par configured hai; worker node wale steps ke liye us node par SSH karna hota hai jahan Pod chal raha ho (`kubectl get pods -o wide` ke `NODE` column se pata chalta hai).
- `crictl` worker nodes par maujood hai. Koi package install nahi karna para.

## Purani files

Is folder mein pehle se maujood files bhi hain, wo apni jagah barqarar hain:

- `3.1 K8s__Taming_App_Resources.md`
- `3.1 Requests vs. Limits.md`
- `3.2 K8s_QoS__BestEffort_s_Risk.md`
- `3.3 Kubernetes__Burstable_Pods.md`
- `3.4 Guaranteed_QoS_Class.md`
- `4.1 The_Pending_Pod.md`
- `4.2 Kubernetes_OOMKilled_Guide.md`
- `4.2 The_Case_of_the_Pending_Pod.md`

Nayi labs inhi mozuaat ko asal cluster ke outputs ke saath gehraai se perform kar ke dikhati hain.
