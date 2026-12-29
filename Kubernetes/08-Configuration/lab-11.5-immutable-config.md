# Immutable ConfigMap Aur Secret, Taala Laga Do

immutable: true lagao to ConfigMap ya Secret badla nahi ja sakta, naya banana parta hai. Galti se config badal jane ka khatra khatam, aur kubelet ko bar bar check bhi nahi karna parta. Asal capture mein patch Forbidden error ke saath reject hua.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par hai. Koi package install nahi karna para. Har step par likha hai command kis machine par chalegi. Jo outputs asal cluster capture se hain wo waisay hi diye hain; aap ke cluster par IP, ID, naam aur waqt mukhtalif honge. Jahan cheez is cluster par maujood nahi thi, wahan realistic format saaf label ke saath hai, asal capture ka dawa nahi.

> Ye lab purani file `11.5 Lock_Down_K8s_Configs.md` ke muqabil hai. Purani file apni jagah barqarar hai, ye usi topic ka performed version hai. Naye chapter ki tafseeli lab: [05-immutable-configmap-secret-lab.md](../10-Configuration-Secrets/05-immutable-configmap-secret-lab.md)

## YAML (Dev Machine)

```yaml
apiVersion: v1
kind: ConfigMap
metadata: {name: immutable-config}
immutable: true
data:
  APP_VERSION: v1
```

## Step 1 — Command (Dev Machine)

```bash
kubectl apply -f immutable.yaml
```

Output:

```
configmap/immutable-config created
```

Matlab: Taala lag gaya.

## Step 2 — Command (Dev Machine)

```bash
kubectl patch configmap immutable-config -p '{"data":{"APP_VERSION":"v2"}}'
```

Output:

```
The ConfigMap "immutable-config" is invalid: data: Forbidden: field is immutable when `immutable` is set
```

Matlab: Badalna mana hai. Nayi value chahiye to naya ConfigMap banao aur Deployment us ki taraf kar do, rollback bhi asaan rahega.

## Audit note

Cover hai.
