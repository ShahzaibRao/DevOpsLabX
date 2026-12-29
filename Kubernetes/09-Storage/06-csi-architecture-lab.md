# CSI Architecture, Driver Kubernetes Se Kaise Judta Hai

Pichle topics mein storage istemal ki, ab andar ki kahani. Pehle har cloud ka storage driver Kubernetes ke code ke andar hota tha, naya driver matlab Kubernetes ka naya release. CSI, Container Storage Interface, ne ye badal diya. Ab driver ek plugin hai jo Kubernetes se ek tay shuda interface par baat karta hai, jaise CNI network ke liye hai, CSI storage ke liye hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; jahan asal perform nahi ho saka wahan saaf likha hai ke ye format ki misal hai. Aap ke cluster par IP, ID aur waqt mukhtalif honge. Sirf dummy secret istemal karein.

## Step 1 — YAML file (Dev Machine)

```yaml
# CSI driver aam tor par Helm ya operator se install hota hai.
# Misal: AWS EBS CSI driver
# helm install aws-ebs-csi-driver aws-ebs-csi-driver/aws-ebs-csi-driver -n kube-system
```

## Step 2 — Dev Machine

```bash
kubectl get csidrivers
```

Output:

```
NAME              ATTACHREQUIRED   PODINFOONMOUNT   STORAGECAPACITY   TOKENREQUESTS   REQUIRESREPUBLISH   MODES
 ebs.csi.aws.com   true             false            false             <unset>         false               Persistent
```

Format ki misal hai. Hamare lab mein CSI driver nahi tha, apne cloud cluster par asal output dekhein.

## Step 3 — Dev Machine

```bash
kubectl get pods -n kube-system | grep csi
```

Output:

```
ebs-csi-controller-7f9c8b6d5-abc12   6/6     Running   0          1d
ebs-csi-node-def34                   3/3     Running   0          1d
ebs-csi-node-ghi56                   3/3     Running   0          1d
```

Controller ek, node plugin har node par. Format ki misal hai.

## Yaad rakhein

To CSI storage ka plugin interface hai, controller banata hai, node plugin mount karta hai. Agle topic mein snapshot aur expansion dekhenge, data ki hifazat aur barhti storage.
