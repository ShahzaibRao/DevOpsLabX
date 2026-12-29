# Services & DNS

Service stable address hai, endpoints asal Pods hain, DNS naam ko address banata hai, aur kube-proxy host par rules likh kar packet asal Pod tak pohonchata hai. ClusterIP se kube-proxy iptables tak, har topic asal cluster par perform kar ke.

> **Setup:** Cluster mein 1 control plane aur 2 worker nodes hain. `kubectl` Dev Machine par configured hai. Koi package install nahi karna para. Har step ke saath likha hai ke command kis machine par chalegi. Outputs asal cluster par perform kar ke liye gaye hain; aap ke cluster par IP, ID aur waqt mukhtalif honge.

## Topics

- [ClusterIP Service, Pod Badalta Hai Address Nahi](01-clusterip-endpoints-lab.md)
- [NodePort, Har Node Par Ek Darwaza](02-nodeport-lab.md)
- [LoadBalancer, ExternalName Aur Headless Service](03-loadbalancer-externalname-headless-lab.md)
- [EndpointSlices, Session Affinity Aur Traffic Policy](04-endpointslices-affinity-trafficpolicy-lab.md)
- [publishNotReadyAddresses, Tayyar Na Ho Phir Bhi Naam Mile](05-publish-not-ready-lab.md)
- [Service DNS, Naam Se Address Kaise Banta Hai](06-service-dns-fqdn-lab.md)
- [CoreDNS, Cluster Ke Naamon Ka Daftar](07-coredns-lab.md)
- [kube-proxy Aur iptables, Packet Asal Mein Jata Kaise Hai](08-kube-proxy-iptables-lab.md)

Purani health-services files `../05-Health-Services/` mein apni jagah barqarar hain, delete nahi ki gayeen. Is chapter ki labs unhi topics ko naye 17-chapter map ke hisaab se asal outputs ke saath dobara perform kar ke banayi gayi hain.
