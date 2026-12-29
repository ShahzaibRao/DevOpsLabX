# GitOps Intro, Argo CD

## Concept
Aakhri topic GitOps hai. Soch ye hai ke cluster ki matlooba halat git repository mein likhi ho, aur ek agent cluster ke andar baith kar asal halat ko git ke barabar rakhe. Aap kubectl se haath se tabdeeli nahi karte, git mein commit karte hain, agent khud sync kar deta hai. Kaun ne kya badla, kab badla, sab git history mein mehfooz.

Argo CD is ka mashhoor tool hai. Application custom resource mein bataya jata hai ke kaun si repo, kaun sa path, kis namespace mein lagana hai. Argo CD waqt waqt par git dekhta hai, farq mile to OutOfSync dikhata hai, aur auto sync on ho to khud theek kar deta hai. Koi haath se Pod delete kar de to woh wapas aa jata hai, kyun ke git mein woh maujood hai.

## YAML
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: web
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/example/web.git
    targetRevision: HEAD
    path: overlays/prod
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

## Lab — copy-paste commands, exact outputs
[Dev Machine]
```bash
kubectl get applications -n argocd
argocd app list
argocd app sync web
```
Note: lab mein Argo CD installed nahi tha, intro hai, capture nahi.

## Notes
Capture note: Argo CD lab mein nahi tha. Application YAML asal Argo CD format hai.
