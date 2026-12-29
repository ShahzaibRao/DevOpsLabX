# Health & Services (Purana Chapter, Performed Labs Ke Saath)

Purani files apni jagah barqarar hain. Har purani file ke muqabil ek performed lab file add ki gayi hai jis mein copy-paste commands, machine label (kubectl hamesha Dev Machine se, Worker Node sirf host-level proof ke liye) aur asal captured outputs hain. Jahan cheez cluster mein maujood nahi thi wahan realistic format saaf label ke saath hai.

Naye map mein ye topics [Health, Probes & Lifecycle](../06-Health-Probes/README.md) aur [Services & DNS](../07-Services-DNS/README.md) mein hain.

| Purani file | Performed lab | Coverage |
|---|---|---|
| [7.1 Kubernetes_Liveness_Probes.md](7.1%20Kubernetes_Liveness_Probes.md) | [lab-7.1-liveness-probes.md](lab-7.1-liveness-probes.md) | Cover hai. Purani file ka index-delete wala break script mein add kar diya hai. |
| [7.2 K8s_Health_Probes.md](7.2%20K8s_Health_Probes.md) | [lab-7.2-readiness-liveness.md](lab-7.2-readiness-liveness.md) | Gap tha: purani file ka iptables DROP + process kill wala break. Script mein add kar diya hai, realistic format label ke saath kyun ke capture file-test se hua tha. |
| [7.3 Mastering_Lifecycle_Hooks.md](7.3%20Mastering_Lifecycle_Hooks.md) | [lab-7.3-lifecycle-hooks.md](lab-7.3-lifecycle-hooks.md) | Cover hai, postStart user-banana wala variant script mein note kar diya hai. |
| [7.4 Mastering_ClusterIP_Service.md](7.4%20Mastering_ClusterIP_Service.md) | [lab-7.4-clusterip-service.md](lab-7.4-clusterip-service.md) | Cover hai. |
| [7.5 Unlocking_k3s_with_NodePort.md](7.5%20Unlocking_k3s_with_NodePort.md) | [lab-7.5-nodeport-k3s.md](lab-7.5-nodeport-k3s.md) | Gap tha: k3s ka khaas zikr. Lab aur script dono mein add kar diya hai, realistic label ke saath kyun ke capture k3s par nahi hua. |
