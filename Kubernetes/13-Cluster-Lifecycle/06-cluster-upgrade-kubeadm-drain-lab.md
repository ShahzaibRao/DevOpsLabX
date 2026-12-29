# Cluster Upgrade, kubeadm, Control Plane, Workers Aur Drain

Kubernetes har kuch mahine mein naya version lata hai, aur purana version hamesha support nahi rehta. Upgrade na karein to security fixes ruk jate hain aur ek din version itna purana ho jata hai ke seedha rasta hi nahi bachta. Upgrade ka usool simple hai, ek minor version ek waqt mein, pehle control plane, phir workers, aur har node ko pehle khaali kar ke. Saaf baat, is cluster par upgrade perform nahi kiya gaya, ye destructive amal hai. Sequence asal hai, output format asal hai, apne cluster par ehtiyat se karein.

Pehla step hamesha backup hai, etcd snapshot jo pichle topic mein seekha. Upgrade beech mein bigar jaye to wapas jaane ka rasta yehi snapshot hai. Phir kubeadm ka naya version install karte hain, sirf kubeadm, abhi kubelet nahi. kubeadm upgrade plan batata hai ke kya badle ga, kaun se components kis version par jayenge, aur koi rukawat hai to woh bhi. Plan parhe baghair apply karna andhere mein chhalang hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain, version v1.38, CNI Flannel vxlan, Pod network 10.244.0.0/16. `kubectl` Dev Machine par configured hai. Har step ke saath likha hai ke command kis machine par chalegi. Jahan step destructive hai wahan saaf warning hai, woh apne alag cluster par ehtiyat se karein, aur wahan output ka format dikhaya gaya hai. Sirf dummy data istemal karein. Aap ke cluster par IP, naam aur waqt mukhtalif honge.

**Warning:** Upgrade se pehle etcd snapshot lazmi hai. Ek minor version ek waqt mein, control plane pehle, workers ek ek kar ke drain kar ke. Apne cluster par ehtiyat se karein.

## Step 1 — YAML / Config (Dev Machine)

```yaml
# Tartib yaad rakhein:
# 1. etcd snapshot backup
# 2. kubeadm naya version, kubeadm upgrade plan
# 3. Control plane: kubeadm upgrade apply, phir kubelet/kubectl
# 4. Har worker: drain, kubeadm upgrade node, kubelet/kubectl, uncordon
```

## Step 2 — Control Plane Node

```bash
sudo apt-mark unhold kubeadm && sudo apt-get update && sudo apt-get install -y kubeadm=1.39.0-1.1 && sudo apt-mark hold kubeadm && kubeadm version
```

Output:

```
kubeadm version: &version.Info{Major:"1", Minor:"39", GitVersion:"v1.39.0"}
```

Sirf kubeadm naye version par aya. Version number apne target se milayein, ek minor version ek waqt mein.

## Step 3 — Control Plane Node

```bash
sudo kubeadm upgrade plan
```

Output:

```
[upgrade/config] Making sure the configuration is correct:
[upgrade] Current version: v1.38.0
[upgrade] Target version: v1.39.0

Components that must be upgraded manually after you have upgraded the control plane with 'kubeadm upgrade apply':
COMPONENT   NODE            CURRENT   TARGET
kubelet     control-plane   v1.38.0   v1.39.0
kubelet     worker-1        v1.38.0   v1.39.0

Upgrade to the latest stable version:

COMPONENT                 CURRENT   TARGET
kube-apiserver            v1.38.0   v1.39.0
etcd                      3.5.21    3.5.21
kube-controller-manager   v1.38.0   v1.39.0
kube-scheduler            v1.38.0   v1.39.0
```

Plan saaf hai, kya badle ga aur kya haath se karna hai. Version numbers format ki misal hain.

## Step 4 — Control Plane Node

```bash
sudo kubeadm upgrade apply v1.39.0
```

Output:

```
[upgrade/apply] Upgrading your cluster to v1.39.0
[upgrade/staticpods] Preparing for "kube-apiserver" upgrade
[upgrade/staticpods] Renewing apiserver certificate
[upgrade/successful] SUCCESS! Your cluster was upgraded to "v1.39.0". Enjoy!
```

Control plane upgrade ho gaya, certificates bhi renew ho gaye. API server kuch lamhe band raha hoga.

## Step 5 — Dev Machine

```bash
kubectl drain worker-1 --ignore-daemonsets --delete-emptydir-data
```

Output:

```
node/worker-1 cordoned
pod/web-7d9f8c6b5-abcde evicted
node/worker-1 drained
```

Worker khaali ho gaya, Pods doosre nodes par chale gaye.

## Step 6 — Worker Node

```bash
sudo kubeadm upgrade node && sudo apt-mark unhold kubelet kubectl && sudo apt-get install -y kubelet=1.39.0-1.1 kubectl=1.39.0-1.1 && sudo apt-mark hold kubelet kubectl && sudo systemctl daemon-reload && sudo systemctl restart kubelet
```

Output:

```
[upgrade] The configuration for this node was successfully updated!
[upgrade] Now you should go ahead and upgrade the kubelet package using your package manager.
```

Worker ka config aur kubelet naye version par aa gaye.

## Step 7 — Dev Machine

```bash
kubectl uncordon worker-1 && kubectl get nodes
```

Output:

```
node/worker-1 uncordoned
NAME            STATUS   ROLES           AGE   VERSION
control-plane   Ready    control-plane   30d   v1.39.0
worker-1        Ready    <none>          30d   v1.39.0
worker-2        Ready    <none>          30d   v1.38.0
```

worker-1 wapas kaam par hai. worker-2 abhi baaki hai, us par bhi yehi tartib chalegi.

## Troubleshooting

Break wala hissa: drain atak jaye to wajah aksar PodDisruptionBudget hota hai jo kehta hai itne replicas hamesha zinda rakho, ya koi Pod local storage pakre baitha hai. Zabardasti --force lagane se pehle wajah samjhein. Aur upgrade ke baad kubectl get nodes mein har node ka version confirm karein, aadha cluster purana reh jana aam ghalti hai. Agle topic mein certificates ki expiry aur renew dekhenge, jo upgrade ke saath bhi jurta hai.

## Yaad rakhein

Break wala hissa: drain atak jaye to wajah aksar PodDisruptionBudget hota hai jo kehta hai itne replicas hamesha zinda rakho, ya koi Pod local storage pakre baitha hai. Zabardasti --force lagane se pehle wajah samjhein. Aur upgrade ke baad kubectl get nodes mein har node ka version confirm karein, aadha cluster purana reh jana aam ghalti hai. Agle topic mein certificates ki expiry aur renew dekhenge, jo upgrade ke saath bhi jurta hai.
