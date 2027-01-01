# Health, Probes & Lifecycle

Pods ki sehat ke test aur band hone ka saleeqa: liveness, readiness, startupProbe, probe types aur timing, lifecycle hooks, aur graceful shutdown ki asal endpoint race.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har lab mein exact commands, exact outputs aur machine label hai.

## Topics

- [Liveness Probe, Zinda Hai Ya Atak Gaya Hai](01-liveness-probe-lab.md)
- [Readiness vs Liveness, Restart Ya Traffic Band](02-readiness-vs-liveness-lab.md)
- [startupProbe, Dair Se Shuru Hone Wali Application](03-startup-probe-lab.md)
- [Probe Types Aur Timing Ka Hisaab](04-probe-types-timing-lab.md)
- [Lifecycle Hooks, postStart Aur preStop](05-lifecycle-hooks-lab.md)
- [Graceful Shutdown, Request Adhoori Na Mare](06-graceful-shutdown-lab.md)

## Notes

- [7.1 Kubernetes_Liveness_Probes.md](7.1%20Kubernetes_Liveness_Probes.md)
- [7.2 K8s_Health_Probes.md](7.2%20K8s_Health_Probes.md)
- [7.3 Mastering_Lifecycle_Hooks.md](7.3%20Mastering_Lifecycle_Hooks.md)
