# Ingress Controller, Traefik Aur k3s

Pichle topic mein Ingress banaya lekin ADDRESS khaali raha, kyun ke controller nahi tha. Aaj wohi controller samjhenge. Ingress controller ek asal process hai, aam tor par ek reverse proxy, jo cluster ke andar Pod ki shakal mein chalta hai. Ye Kubernetes API ko watch karta hai, Ingress aur Service aur Endpoints ki tabdeeli sunta hai, aur apni proxy configuration dobara bana kar traffic route karta hai. Yani YAML declaration hai, controller us declaration ko zinda traffic mein badalta hai.

Andar se dekhein to mashhoor controllers do hisson mein hote hain. Ek control hissa jo API watch kar ke config banata hai, aur ek data hissa jo asal proxy hai, jaise NGINX, Envoy ya Traefik ka apna engine. Config badalne par kuch controllers proxy ko reload karte hain, kuch bina reload ke nayi config apply kar dete hain. Controller ke Pod ke saath ek Service hoti hai, aksar LoadBalancer type ki, jis ka IP Ingress ke ADDRESS column mein likha jata hai. Wahi IP DNS mein domain ke saamne lagta hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Har step ke saath likha hai ke command kis machine par chalegi. Ek sach pehle: jis cluster par asal capture hua wahan IngressClass koi nahi thi, Gateway API ki CRDs nahi theen, aur na Ingress controller tha na cert-manager. Ingress bana, host example.local, path / par web aur /api par api, TLS secret bhi bana, lekin ADDRESS khaali raha, controller ke baghair routing serve nahi hoti. Jahan install ke commands diye hain woh asal official tareeqe hain aur outputs un ka realistic format hain; apne cluster par asal output, naam, IP aur waqt mukhtalif honge. Sirf dummy data istemal karein.

## Step 1 — YAML file (Dev Machine)

```yaml
# k3s par Traefik pehle se hota hai, IngressClass: traefik
# Bare cluster par ingress-nginx ka official manifest:
# kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.11.3/deploy/static/provider/cloud/deploy.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: example
spec:
  ingressClassName: traefik
  rules:
  - host: example.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web
            port:
              number: 80
```

## Step 2 — Dev Machine

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.11.3/deploy/static/provider/cloud/deploy.yaml
```

Output:

```
namespace/ingress-nginx created
serviceaccount/ingress-nginx created
configmap/ingress-nginx-controller created
clusterrole.rbac.authorization.k8s.io/ingress-nginx created
deployment.apps/ingress-nginx-controller created
service/ingress-nginx-controller created
ingressclass.networking.k8s.io/nginx created
```

Ye install output ka realistic format hai. Hamare capture wale cluster par ye install asal mein nahi hua tha, is liye apne cluster par asal output, naam, IP aur waqt mukhtalif honge. Controller apna namespace, RBAC aur IngressClass khud banata hai.

## Step 3 — Dev Machine

```bash
helm repo add traefik https://traefik.github.io/charts && helm install traefik traefik/traefik -n traefik --create-namespace
```

Output:

```
"traefik" has been added to your repositories
NAME: traefik
NAMESPACE: traefik
STATUS: deployed
REVISION: 1
```

Ye install output ka realistic format hai. Hamare capture wale cluster par ye install asal mein nahi hua tha, is liye apne cluster par asal output, naam, IP aur waqt mukhtalif honge. Traefik Helm se lagta hai; k3s mein yehi kaam pehle se hua hota hai, kube-system namespace mein.

## Step 4 — Dev Machine

```bash
kubectl get ingressclass && kubectl get ingress
```

Output:

```
NAME      CONTROLLER                      PARAMETERS   AGE
traefik   traefik.io/ingress-controller   <none>       2m
NAME      CLASS     HOSTS           ADDRESS        PORTS     AGE
example   traefik   example.local   192.168.1.50   80, 443   5m
```

Ye install output ka realistic format hai. Hamare capture wale cluster par ye install asal mein nahi hua tha, is liye apne cluster par asal output, naam, IP aur waqt mukhtalif honge. Controller aate hi ADDRESS bhar gaya, yehi IP DNS mein example.local ke saamne lage ga.

## Step 5 — Dev Machine

```bash
curl -s -H "Host: example.local" http://192.168.1.50/ | head -5
```

Output:

```
<!DOCTYPE html>
<html>
<head><title>Welcome to nginx!</title></head>
```

Ye install output ka realistic format hai. Hamare capture wale cluster par ye install asal mein nahi hua tha, is liye apne cluster par asal output, naam, IP aur waqt mukhtalif honge. Host header se controller ne rule match kiya aur request web Service tak gayi.

## Break / Troubleshoot

Controller install karne ke baad bhi ADDRESS khaali rahe to pehle kubectl get pods -n ingress-nginx ya traefik namespace dekhein, Pod Pending hai to aksar LoadBalancer IP ka intezaar hota hai, khaas kar bare-metal par jahan cloud load balancer nahi hota. Wahan MetalLB jaisi cheez IP deti hai, jis ki baat aage routing wale topic mein hogi.

## Cleanup

```bash
kubectl delete ingress example
helm uninstall traefik -n traefik
```

## Yaad rakhein

To khulasa ye hai: controller asal reverse proxy process hai jo Ingress rules ko zinda config mein badalta hai, k3s mein Traefik pehle se milta hai, aur bare cluster par controller khud install karna parta hai. Agle topic mein is darwaze par taala lagayenge, TLS, aur dekhenge ke cert-manager certificate khud-ba-khud kaise banata aur renew karta hai.
