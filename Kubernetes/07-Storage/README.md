# Storage (Purana Chapter, Performed Labs Ke Saath)

Purani files apni jagah barqarar hain. Har purani file ke muqabil ek performed lab file add ki gayi hai jis mein copy-paste commands, machine label (kubectl hamesha Dev Machine se, Worker Node sirf host-level proof ke liye) aur asal captured outputs hain. Jahan cheez cluster mein maujood nahi thi wahan realistic format saaf label ke saath hai.

Naye map mein ye topic [Storage](../09-Storage/README.md) mein hai, NodePort wala hissa [Services & DNS](../07-Services-DNS/README.md) se bhi jura hai.

| Purani file | Performed lab | Coverage |
|---|---|---|
| [9.1 Kubernetes__The_emptyDir_Volume.md](9.1%20Kubernetes__The_emptyDir_Volume.md) | [lab-9.1-emptydir.md](lab-9.1-emptydir.md) | Cover hai, port-forward/kill wala variant note kar diya hai. |
| [9.2 Kubernetes__The_Shared_Mailbox.md](9.2%20Kubernetes__The_Shared_Mailbox.md) | [lab-9.2-shared-emptydir.md](lab-9.2-shared-emptydir.md) | Cover hai. |
| [9.3 hostPath__A_Double-Edged_Sword.md](9.3%20hostPath__A_Double-Edged_Sword.md) | [lab-9.3-hostpath.md](lab-9.3-hostpath.md) | Cover hai. |
| [9.4 Kubernetes_hostPath_Deception.md](9.4%20Kubernetes_hostPath_Deception.md) | [lab-9.4-pv-nfs.md](lab-9.4-pv-nfs.md) | Gap tha: NFS PV ki tafseel aur hostPath dhoka wali baat. Lab aur script mein add kar di hai, NFS hissa realistic label ke saath. |
| [9.5 PVC__Storage_Matchmaker.md](9.5%20PVC__Storage_Matchmaker.md) | [lab-9.5-pvc-binding.md](lab-9.5-pvc-binding.md) | Cover hai, NFS PVC variant note kar diya hai. |
| [9.6 Dynamic_Kubernetes_Storage.md](9.6%20Dynamic_Kubernetes_Storage.md) | [lab-9.6-dynamic-provisioning.md](lab-9.6-dynamic-provisioning.md) | Gap tha: NFS dynamic provisioner ka poora workflow. Realistic label ke saath add kar diya hai. |
| [9.7 The_K8s_Scaling_Trap.md](9.7%20The_K8s_Scaling_Trap.md) | [lab-9.7-deployment-pvc-trap.md](lab-9.7-deployment-pvc-trap.md) | Cover hai, Multi-Attach error realistic label ke saath add kar diya hai. |
| [9.8 The_Ultimate_NodePort_Guide.md](9.8%20The_Ultimate_NodePort_Guide.md) | [lab-9.8-nodeport-pvc-app.md](lab-9.8-nodeport-pvc-app.md) | Gap tha: NodePort + PVC end-to-end jorna. Lab aur script note add kar diya hai. |
