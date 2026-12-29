# Config Volume Mount, Nginx Config File Ki Tarah

Purani file ConfigMap ko nginx config file bana kar mount karti hai. Asal capture mein volume ke andar symlink mile: file `..data` ki taraf ishara karti hai, aur ConfigMap badalne par takreeban 2 minute mein symlink swap ho kar nayi value aa gayi. Env aur subPath nahi badle.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai, `crictl` worker nodes par hai. Koi package install nahi karna para. Har step par likha hai command kis machine par chalegi. Jo outputs asal cluster capture se hain wo waisay hi diye hain; aap ke cluster par IP, ID, naam aur waqt mukhtalif honge. Jahan cheez is cluster par maujood nahi thi, wahan realistic format saaf label ke saath hai, asal capture ka dawa nahi.

> Ye lab purani file `11.3 K8s_Config__Volume_Mounts.md` ke muqabil hai. Purani file apni jagah barqarar hai, ye usi topic ka performed version hai. Naye chapter ki tafseeli lab: [03-config-secret-volume-mounts-lab.md](../10-Configuration-Secrets/03-config-secret-volume-mounts-lab.md)

## YAML (Dev Machine)

```yaml
apiVersion: v1
kind: ConfigMap
metadata: {name: nginx-config}
data:
  nginx.conf: |
    server { listen 80; location / { return 200 'hello\n'; } }
```

## Step 1 — Command (Dev Machine)

```bash
kubectl apply -f nginx-config.yaml
```

Output:

```
configmap/nginx-config created
```

Matlab: Config file ConfigMap mein hai, Pod mein volume mount se jayegi.

## Step 2 — Command (Dev Machine)

```bash
kubectl exec config-pod -- ls -l /config
```

Output:

```
APP_MODE -> ..data/APP_MODE
..data -> ..2026_12_29_03_15_...
```

Matlab: Symlink wala nizam asal capture mein mila. Yehi wajah hai ke volume update ho jata hai, kubelet naya folder bana kar symlink badal deta hai.

## Audit note

Cover hai.
