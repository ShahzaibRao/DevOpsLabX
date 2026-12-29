# NetworkPolicy Troubleshooting, Pehle CNI Check Karo

Policy kaam na kare to pehla sawal ye hai: CNI enforce karta bhi hai ya nahi? Flannel nahi karta, Calico aur Cilium karte hain. Asal capture mein yehi sab se bari seekh mili: policy sahi thi, traffic phir bhi gaya, host par policy chains hi nahi theen, sirf vxlan aur masquerade tha.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par hai. Koi package install nahi karna para. Har step par likha hai command kis machine par chalegi. Jo outputs asal cluster capture se hain wo waisay hi diye hain; aap ke cluster par IP, ID, naam aur waqt mukhtalif honge. Jahan cheez is cluster par maujood nahi thi, wahan realistic format saaf label ke saath hai, asal capture ka dawa nahi.

> Ye lab purani file `12.6 NetworkPolicy_Troubleshooting.md` ke muqabil hai. Purani file apni jagah barqarar hai, ye usi topic ka performed version hai. Naye chapter ki tafseeli lab: [06-troubleshooting-policies-lab.md](../11-NetworkPolicy/06-troubleshooting-policies-lab.md)

## YAML (Dev Machine)

```yaml
# koi YAML nahi, ye jaanch ke commands hain
```

## Step 1 — Command (Dev Machine)

```bash
kubectl get pods -n kube-system | grep -iE 'calico|cilium|flannel'
```

Output:

```
kube-flannel-ds-4p6k6   1/1   Running
kube-flannel-ds-5l7w9   1/1   Running
kube-flannel-ds-dg5zb   1/1   Running
```

Matlab: Flannel hai, matlab NetworkPolicy enforce nahi hogi. Ye pehla check hai.

## Step 2 — Command (Dev Machine)

```bash
kubectl describe netpol backend-deny-all && kubectl get pods -l app=backend --show-labels
```

Output:

```
Ingress: <none> (Selected pods are isolated for ingress connectivity)
backend-abc   1/1   Running   app=backend
```

Matlab: Policy aur labels theek hain, masla CNI ka hai.

## Step 3 — Command (Worker Node)

```bash
sudo iptables -t nat -L -n | grep -iE 'flannel|policy' | head
```

Output:

```
Chain FLANNEL-POSTRTG (2 references)
MASQUERADE  all  --  10.244.0.0/16  0.0.0.0/0
```

Matlab: Host par sirf masquerade hai, policy chains nahi. Ye host-level saboot hai.

## Audit note

Cover hai.
