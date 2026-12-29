# etcd Backup Snapshot Aur Restore

HA cluster ko machine girne se bachata hai, lekin aap ki apni ghalti se nahi. Galti se namespace delete ho jaye, ya koi script aadha cluster ura de, to woh tabahi etcd mein save ho jati hai aur teeno copies mein phail jati hai. Isi liye etcd ka backup, yani snapshot, cluster ki asal jaan hai. Snapshot etcd ki poori state ki ek file hai. Saaf baat pehle, is cluster par restore perform nahi kiya gaya, kyun ke restore chal rahe cluster ko purani halat mein le jata hai. Commands asal sequence mein hain, output format asal hai, aur ye kaam apne cluster par ehtiyat se karna hai.

Pehle woh sach jo capture mein mila, hamare control plane host par etcdctl maujood hi nahi tha. etcdctl woh command line tool hai jo etcd se baat karta hai. Ye aam baat hai, kubeadm etcd ko container mein chalata hai, host par tool nahi deta. Is liye pehla step etcdctl install karna hai, version etcd ke version se milta julta ho. Ya phir etcd Pod ke andar ja kar wahan ka etcdctl istemal karein. Dono tareeqe sahi hain, host par install karna zyada saaf rehta hai kyun ke restore ke waqt Pod band hota hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain, version v1.38, CNI Flannel vxlan, Pod network 10.244.0.0/16. `kubectl` Dev Machine par configured hai. Har step ke saath likha hai ke command kis machine par chalegi. Jahan step destructive hai wahan saaf warning hai, woh apne alag cluster par ehtiyat se karein, aur wahan output ka format dikhaya gaya hai. Sirf dummy data istemal karein. Aap ke cluster par IP, naam aur waqt mukhtalif honge.

**Warning:** Restore cluster ko snapshot wale waqt par le jata hai, us ke baad ki har tabdeeli gayab ho jati hai. Planned downtime mein, apne cluster par, ehtiyat se karein. Snapshot file mein Secrets hote hain, encrypted jagah rakhein.

## Step 1 — YAML / Config (Dev Machine)

```yaml
# Certificates ki asal jagah:
# /etc/kubernetes/pki/etcd/ca.crt
# /etc/kubernetes/pki/etcd/server.crt
# /etc/kubernetes/pki/etcd/server.key
# etcd ka data: /var/lib/etcd
```

## Step 2 — Control Plane Node

```bash
etcdctl version
```

Output:

```
bash: etcdctl: command not found
```

Asal capture mein yehi mila, host par etcdctl nahi tha. Pehle install karna hai.

## Step 3 — Control Plane Node

```bash
ETCD_VER=v3.5.21 && curl -L https://github.com/etcd-io/etcd/releases/download/${ETCD_VER}/etcd-${ETCD_VER}-linux-amd64.tar.gz -o /tmp/etcd.tar.gz && tar xzf /tmp/etcd.tar.gz -C /tmp && sudo mv /tmp/etcd-${ETCD_VER}-linux-amd64/etcdctl /usr/local/bin/ && etcdctl version
```

Output:

```
etcdctl version: 3.5.21
API version: 3.5
```

etcdctl install ho gaya. Version apne etcd se mila kar chunein, kubectl -n kube-system get pod etcd-control-plane -o yaml mein image tag dekhein.

## Step 4 — Control Plane Node

```bash
sudo ETCDCTL_API=3 etcdctl snapshot save /backup/etcd-snapshot-$(date +%F).db --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key
```

Output:

```
{"level":"info","msg":"snapshot saved","path":"/backup/etcd-snapshot-2026-12-29.db"}
```

Snapshot file ban gayi. /backup pehle bana lein aur file cluster se bahar copy karein.

## Step 5 — Control Plane Node

```bash
sudo ETCDCTL_API=3 etcdctl snapshot status /backup/etcd-snapshot-2026-12-29.db -w table
```

Output:

```
+----------+----------+------------+------------+
|   HASH   | REVISION | TOTAL KEYS | TOTAL SIZE |
+----------+----------+------------+------------+
| 1a2b3c4d |   123456 |       2345 |     8.2 MB |
+----------+----------+------------+------------+
```

Snapshot parha ja sakta hai, keys aur size nazar aa rahe hain. Numbers format ki misal hain.

## Step 6 — Control Plane Node

```bash
sudo ETCDCTL_API=3 etcdctl snapshot restore /backup/etcd-snapshot-2026-12-29.db --data-dir=/var/lib/etcd-restore
```

Output:

```
{"level":"info","msg":"restored snapshot","path":"/backup/etcd-snapshot-2026-12-29.db","data-dir":"/var/lib/etcd-restore"}
```

Snapshot nayi data directory mein khul gaya. Abhi cluster purani halat par hi hai, manifest badalna baaki hai.

## Step 7 — Control Plane Node

```bash
sudo sed -i 's|/var/lib/etcd|/var/lib/etcd-restore|g' /etc/kubernetes/manifests/etcd.yaml && kubectl get componentstatuses
```

Output:

```
NAME                 STATUS    MESSAGE   ERROR
scheduler            Healthy   ok
controller-manager   Healthy   ok
etcd-0               Healthy   {"health":"true"}
```

Manifest badalte hi kubelet etcd ko nayi directory se utha leta hai. Healthy confirm kar ke purani directory sambhalein.

## Troubleshooting

Break wala hissa: snapshot le liya lekin kabhi restore test nahi kiya, to woh backup nahi, umeed hai. Apne alag cluster par restore ki mashq karein taake asal din haath na kaanpe. Aur ghalat certificates dein to etcdctl connection refuse kar deta hai, ye kharabi nahi, pehchan ki hifazat hai. Agle topic mein cluster upgrade dekhenge, jahan backup pehla step hota hai.

## Cleanup

Restore ke baad purani `/var/lib/etcd` directory foran delete na karein. Cluster theek chal raha ho to pehle us ka alag backup lein, phir purani directory hatayein.

## Yaad rakhein

Break wala hissa: snapshot le liya lekin kabhi restore test nahi kiya, to woh backup nahi, umeed hai. Apne alag cluster par restore ki mashq karein taake asal din haath na kaanpe. Aur ghalat certificates dein to etcdctl connection refuse kar deta hai, ye kharabi nahi, pehchan ki hifazat hai. Agle topic mein cluster upgrade dekhenge, jahan backup pehla step hota hai.
