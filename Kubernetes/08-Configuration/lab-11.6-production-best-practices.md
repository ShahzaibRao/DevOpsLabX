# Production Best Practices, Config Aur Secret Ke Usool

Purani file 6 golden rules deti hai aur External Secrets ka workflow dikhati hai. Asal capture se jo sabit hua: base64 encryption nahi, env update nahi hota, volume update hota hai, immutable taala lagata hai. External Secrets is cluster mein nahi tha, wo hissa realistic format mein hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par hai. Koi package install nahi karna para. Har step par likha hai command kis machine par chalegi. Jo outputs asal cluster capture se hain wo waisay hi diye hain; aap ke cluster par IP, ID, naam aur waqt mukhtalif honge. Jahan cheez is cluster par maujood nahi thi, wahan realistic format saaf label ke saath hai, asal capture ka dawa nahi.

> Ye lab purani file `11.6 K8s_Config___Secrets.md` ke muqabil hai. Purani file apni jagah barqarar hai, ye usi topic ka performed version hai. Naye chapter ki tafseeli lab: [06-production-best-practices-lab.md](../10-Configuration-Secrets/06-production-best-practices-lab.md)

## YAML (Dev Machine)

```yaml
# ExternalSecret ki shakl (realistic format, operator chahiye)
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata: {name: app-external}
spec:
  secretStoreRef: {name: vault-store, kind: ClusterSecretStore}
  target: {name: app-secret}
  data:
  - secretKey: password
    remoteRef: {key: prod/app, property: password}
```

## Step 1 — Command (Dev Machine)

```bash
kubectl auth can-i get secrets -n prod
```

Output:

```
no
```

Matlab: Realistic format: har kisi ko Secret parhne ki ijazat nahi honi chahiye. RBAC se band karo.

## Step 2 — Command (Dev Machine)

```bash
kubectl rollout restart deployment/web
```

Output:

```
deployment.apps/web restarted
```

Matlab: Config badlo to rollout restart se naye Pods nayi env values lete hain. Checksum annotation wala tareeqa script mein hai.

## Audit note

Cover hai, golden rules script mein gin diye hain.
