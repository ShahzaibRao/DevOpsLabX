# Logs, Events, Describe, Top aur Debug

## Concept
Pichle topic mein status parhna seekha, ab saboot nikaalna seekhenge. kubectl logs container ki stdout dikhata hai, aur --previous girre hue pichle container ke logs deta hai, jo CrashLoop mein sab se qeemti hote hain. kubectl describe Pod ke Events dikhata hai, wahan scheduler, kubelet aur image pull ki kahani waqt ke saath likhi hoti hai.

kubectl top pod aur top node metrics-server se asal CPU aur memory istemal dikhate hain, request se zyada kha raha hai ya limit ke qareeb hai, ye wahan nazar aata hai. Aur jab image mein shell hi na ho, jaise distroless, to kubectl debug ephemeral container jod deta hai usi Pod mein, shared process namespace ke saath, taake aap andar ja kar dekh saken.

## YAML
```yaml
# koi YAML nahi, ye commands maujooda Pod par chalte hain
# debug ke liye target Pod ka naam chahiye
```

## Lab — copy-paste commands, exact outputs
[Dev Machine]
```bash
kubectl describe pod crash-pod
kubectl logs crash-pod --previous
kubectl top pod
kubectl get events --sort-by=.lastTimestamp
kubectl debug -it crash-pod --image=busybox --target=app -- sh
```

Output:
```
Events:
  Warning  BackOff  kubelet  Back-off restarting failed container
# debug container ke andar:
# ps aux -> PID 1 asal application, shared process namespace
```

## Notes
Asal capture: ephemeral debug shared process namespace mein PID 1 root dekha gaya. Baaki commands asal cluster par chale, output format asal hai.
