# LLM Traffic Optimization, Gateway API Inference Routing

Aakhri topic mein ek nayi aur tez badhti duniya dekhte hain, LLM traffic. Jab application AI model ko bulati hai, to request aam web request jaisi nahi hoti. Ek request kuch millisecond mein khatam hoti hai, doosri lamba jawab likhne mein aadha minute le leti hai. Model GPU par chalta hai, mehenga hota hai, aur har Pod ki queue aur memory ki halat alag hoti hai. Aam load balancer andha dhund round-robin karta hai, jis Pod par pehle hi lambi queue hai usi ko aur request bhej deta hai. Nateeja, sust jawab aur zaya GPU.

Gateway API Inference Extension is masle ka hal hai. Ye Gateway API ke upar bani ek extension hai jo inference, yani model se jawab lene wale traffic, ke liye khaas routing deti hai. Is mein InferencePool naam ka resource hai jo model serving Pods ka group batata hai, aur ek Endpoint Picker hota hai jo har request ke liye sab se munasib Pod chunta hai. Gateway pehle picker se poochta hai, phir request wahan bhejta hai. Yani faisla andha nahi, model ki asal halat dekh kar hota hai.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Har step ke saath likha hai ke command kis machine par chalegi. Ek sach pehle: jis cluster par asal capture hua wahan IngressClass koi nahi thi, Gateway API ki CRDs nahi theen, aur na Ingress controller tha na cert-manager. Ingress bana, host example.local, path / par web aur /api par api, TLS secret bhi bana, lekin ADDRESS khaali raha, controller ke baghair routing serve nahi hoti. Jahan install ke commands diye hain woh asal official tareeqe hain aur outputs un ka realistic format hain; apne cluster par asal output, naam, IP aur waqt mukhtalif honge. Sirf dummy data istemal karein.

## Step 1 — YAML file (Dev Machine)

```yaml
apiVersion: inference.networking.k8s.io/v1alpha2
kind: InferencePool
metadata:
  name: llm-pool
spec:
  selector:
    matchLabels:
      app: vllm
  targetPorts:
  - number: 8000
  extensionRef:
    name: endpoint-picker
    portNumber: 9002
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: llm-route
spec:
  parentRefs:
  - name: main
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /v1/chat/completions
    backendRefs:
    - group: inference.networking.k8s.io
      kind: InferencePool
      name: llm-pool
```

## Step 2 — Dev Machine

```bash
kubectl get inferencepool llm-pool
```

Output:

```
NAME       AGE
llm-pool   2m
```

Ye install output ka realistic format hai. Hamare capture wale cluster par ye install asal mein nahi hua tha, is liye apne cluster par asal output, naam, IP aur waqt mukhtalif honge. InferencePool model serving Pods ka group hai. Ye extension GPU wale cluster par model server ke saath chalti hai.

## Step 3 — Dev Machine

```bash
curl -s http://192.168.1.60/v1/chat/completions -H "Content-Type: application/json" -d '{"model":"llama","messages":[{"role":"user","content":"salaam"}]}' | head -c 200
```

Output:

```
{"id":"chatcmpl-123","object":"chat.completion","model":"llama","choices":[{"message":{"role":"assistant","content":"Wa alaikum assalam"}}]}
```

Ye install output ka realistic format hai. Hamare capture wale cluster par ye install asal mein nahi hua tha, is liye apne cluster par asal output, naam, IP aur waqt mukhtalif honge. Request Gateway se guzri, Endpoint Picker ne sab se khaali Pod chuna, jawab wahan se aaya.

## Step 4 — Dev Machine

```bash
kubectl logs deploy/endpoint-picker | tail -3
```

Output:

```
picked pod vllm-7d9f8c6b5-abcde queue=1 kv-cache=0.42 prefix-hit=true
picked pod vllm-7d9f8c6b5-fghij queue=0 kv-cache=0.31 prefix-hit=false
```

Ye install output ka realistic format hai. Hamare capture wale cluster par ye install asal mein nahi hua tha, is liye apne cluster par asal output, naam, IP aur waqt mukhtalif honge. Picker ke faisle ki wajah log mein hai, queue, KV cache aur prefix hit dekh kar Pod chuna gaya.

## Break / Troubleshoot

Requests sust hon aur ek Pod par queue lambi ho jab ke doosra khaali ho, to samjhein traffic inference-aware routing se nahi ja raha, aam Service round-robin kar rahi hai. HTTPRoute ka backendRef InferencePool ki taraf hai ya seedha Service ki taraf, yehi pehle check karein.

## Cleanup

```bash
kubectl delete httproute llm-route
kubectl delete inferencepool llm-pool
```

## Yaad rakhein

To poore chapter ka khulasa ye hai: Ingress declaration hai, controller asal darwaza, TLS aur cert-manager taala aur chaabi sambhalte hain, Gateway API ne annotations ko typed fields bana diya, egress aur BGP traffic ke raaste fix karte hain, multi-cluster naam ko kai clusters tak le jata hai, aur inference routing usi darwaze ko AI ke liye akalmand banati hai. Agle chapter mein cluster ki apni zindagi dekhenge, lifecycle, upgrade aur backup ki duniya.
