# Chapter 04 — Deployments & Scaling

Pod gir jaye to naya khud bane, naya version bina downtime ke aaye, kharab update se ek command mein wapsi ho, aur traffic barhe to copies khud barhein. Is chapter mein Deployment ko andar se samjhenge: ReplicaSet chain aur owner chain, imperative vs declarative, production-ready YAML, rolling updates mein maxSurge aur maxUnavailable, rollout history, undo aur pause/resume, canary aur blue-green sirf label aur selector se, Deployment aur Service ka rishta, aur aakhir mein metrics-server ke saath HPA. Har lab asal cluster par perform kar ke likhi gayi hai, exact commands aur exact outputs ke saath, aur har step par likha hai ke command kis machine par chalegi: Dev Machine, Worker Node ya Control Plane. Aap commands copy-paste kar ke khud perform kar sakte hain; IP, ID aur waqt aap ke cluster par mukhtalif honge.

## Labs

1. [Pehla Deployment, Pod Ko Sambhalne Wala Controller](01-pehla-deployment-lab.md) — Pehla Deployment, ReplicaSet chain, owner chain ka saboot, self-healing aur scale.
2. [Imperative Vs Declarative, Command Ya YAML](02-imperative-vs-declarative-lab.md) — Command se ya YAML se, file hi sach hai, apply unchanged ka matlab.
3. [Production-Ready Deployment, Sirf Image Se Kaam Nahi Chalta](03-production-ready-deployment-lab.md) — Resources, probes, strategy, history aur labels, har hisay ki wajah, probe tor kar saboot.
4. [Rolling Updates, Bina Downtime Naya Version](04-rolling-updates-lab.md) — maxSurge 1 maxUnavailable 0 par bina downtime update, Recreate mein downtime ka saboot.
5. [Rollout History, Undo Aur Pause, Kharab Update Se Wapsi](05-rollout-history-undo-lab.md) — Kharab image par update atka lekin website chali, undo nayi revision, pause/resume.
6. [Canary Aur Blue-Green, Naya Version Thora Thora Kar Ke](06-canary-blue-green-lab.md) — 9 stable 1 canary par 90/10 traffic gin kar saboot, blue-green selector switch.
7. [Deployment Aur Service, Pods Badalte Hain Address Nahi](07-deployment-service-lab.md) — Service mustaqil address, endpoints khud taaza, selector immutable wala error.
8. [metrics-server Aur HPA, Traffic Barhe To Copies Barhein](08-metrics-hpa-lab.md) — metrics-server se usage, HPA cpu 50 percent par copies 2 se 6, load band par wapsi.

## Setup

- Cluster: 1 control plane aur 2 worker nodes.
- `kubectl` Dev Machine par configured hai; worker node wale steps ke liye us node par SSH karna hota hai.
- Koi package install nahi karna para.

## Purani files

Is folder mein pehle se maujood files bhi hain, wo apni jagah barqarar hain:

- `6.1 Kubernetes_Deployments.md`
- `6.10 Taming_Kubernetes_Autoscaling.md`
- `6.11 Kubernetes_Troubleshooting.md`
- `6.2 Kubernetes__Orders_vs_Goals.md`
- `6.3 Production-Ready_K8s.md`
- `6.4 Kubernetes_Rolling_Updates.md`
- `6.5 K8s__Pod_Anti-Affinity.md`
- `6.6 K8s__Deployments_vs_Services.md`
- `6.7 Default_to_Defended.md`
- `6.8 Mastering_Kubernetes_HPA.md`
- `6.9 Kubernetes_HPA__V1_to_V2.md`

Nayi labs inhi mozuaat ko asal cluster ke outputs ke saath gehraai se perform kar ke dikhati hain.
