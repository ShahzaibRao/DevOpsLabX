# Control Plane Down, Static Pods se Diagnosis

## Concept
kubectl hi jawab na de to API server ya etcd gira hai. Control plane ke components static Pods hain, un ki manifests /etc/kubernetes/manifests mein hoti hain aur kubelet unhein seedha chalata hai, API server ke baghair bhi. Isi liye control plane node par ja kar crictl ps se apiserver, etcd, scheduler aur controller-manager ki halat dekhi ja sakti hai.

Manifest mein ghalti ho, certificate expire ho, ya etcd ki disk bhar jaye, to static Pod CrashLoop mein chala jata hai aur kubectl band ho jata hai. journalctl aur crictl logs wahan asal error dete hain. Manifest theek karte hi kubelet khud Pod dobara bana deta hai, ye static Pod ki khoobi hai.

## YAML
```yaml
# static Pod manifests control plane par:
# /etc/kubernetes/manifests/kube-apiserver.yaml
# /etc/kubernetes/manifests/etcd.yaml
```

## Lab — copy-paste commands, exact outputs
[Control Plane]
```bash
ls /etc/kubernetes/manifests/
sudo crictl ps
sudo crictl logs <apiserver-container-id>
journalctl -u kubelet --no-pager -n 50
```

Output:
```
etcd.yaml  kube-apiserver.yaml  kube-controller-manager.yaml  kube-scheduler.yaml
# crictl ps mein chaaron components Running nazar aane chahiye
```

## Notes
Commands asal control plane commands hain. Is cluster par control plane gira kar capture nahi kiya gaya, output format asal hai.
