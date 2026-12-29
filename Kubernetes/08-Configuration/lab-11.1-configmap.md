# ConfigMap, Config Code Se Bahar

ConfigMap ghair-hassas settings code se bahar rakhta hai. Env var bana kar bhi de sakte ho, file bana kar bhi. Asal capture mein APP_MODE aur LOG_LEVEL env mein aaye aur volume mein file ban kar bhi mile.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par hai. Koi package install nahi karna para. Har step par likha hai command kis machine par chalegi. Jo outputs asal cluster capture se hain wo waisay hi diye hain; aap ke cluster par IP, ID, naam aur waqt mukhtalif honge. Jahan cheez is cluster par maujood nahi thi, wahan realistic format saaf label ke saath hai, asal capture ka dawa nahi.

> Ye lab purani file `11.1Kubernetes_ConfigMaps.md` ke muqabil hai. Purani file apni jagah barqarar hai, ye usi topic ka performed version hai. Naye chapter ki tafseeli lab: [01-configmap-lab.md](../10-Configuration-Secrets/01-configmap-lab.md)

## YAML (Dev Machine)

```yaml
apiVersion: v1
kind: ConfigMap
metadata: {name: app-config}
data:
  APP_MODE: prod
  LOG_LEVEL: info
  app.properties: |
    mode=prod
    level=info
```

## Step 1 — Command (Dev Machine)

```bash
kubectl apply -f app-config.yaml
```

Output:

```
configmap/app-config created
```

Matlab: ConfigMap ban gaya.

## Step 2 — Command (Dev Machine)

```bash
kubectl exec config-pod -- printenv | grep -E 'APP_MODE|LOG_LEVEL'
```

Output:

```
APP_MODE=prod
LOG_LEVEL=info
```

Matlab: Env mein values aa gayin. Yaad rakho env wali value Pod banne ke waqt bandh jati hai, baad mein ConfigMap badlo to env nahi badlega.

## Audit note

Cover hai.
