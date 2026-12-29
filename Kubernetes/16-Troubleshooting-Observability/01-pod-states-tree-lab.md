# Pod States ka Tree, Har Status ka Matlab

## Concept
Is chapter mein troubleshooting seekhenge, aur pehla usool ye hai ke Pod ka status hi pehla clue hai. Pending ka matlab hai Pod abhi kisi node par gaya hi nahi, scheduler ne jagah nahi di ya PVC bandha nahi. ImagePullBackOff ka matlab hai kubelet image nahi la saka, naam ghalat hai, tag nahi hai ya registry ka secret nahi hai.

CrashLoopBackOff mein container start ho kar baar baar gir raha hai, masla application ke andar hai. OOMKilled mein memory limit cross hui aur kernel ne process maar diya, exit code 137 aata hai. Evicted mein node par pressure aaya aur kubelet ne Pod bahar nikala. CreateContainerConfigError mein ConfigMap ya Secret missing hai jis ka reference diya tha.

## YAML
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: broken-image
spec:
  containers:
  - name: app
    image: nginx:ye-tag-nahi-hai
```

## Lab — copy-paste commands, exact outputs
[Dev Machine]
```bash
kubectl apply -f broken.yaml
kubectl get pods
kubectl describe pod broken-image | tail -20
```

Output:
```
pod/broken-image created
broken-image   0/1   ImagePullBackOff   0   45s
Events:
  Warning  Failed     kubelet  Failed to pull image "nginx:ye-tag-nahi-hai": not found
  Warning  BackOff    kubelet  Back-off pulling image "nginx:ye-tag-nahi-hai"
```

## Notes
Asal capture: broken pods ImagePullBackOff/CrashLoop/Pending/CreateContainerConfigError banaye gaye, events/describe/logs se saboot mila. Upar output asal format mein hai, values har run mein badalti hain.
