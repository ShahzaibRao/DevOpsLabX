# Chapter 05 — Workloads beyond Deployment

Har kaam Deployment ka nahi hota. Database ko naam aur disk ki pehchan chahiye, agent har node par chahiye, migration chal kar khatam hona chahiye, aur backup schedule par. Is chapter mein sahi workload chunne ka faisla, DaemonSet, StatefulSet ki pehchan aur headless Service, volumeClaimTemplates aur podManagementPolicy, Job ki completions aur backoffLimit, aur CronJob ka schedule, concurrencyPolicy aur suspend, sab asal cluster par perform kar ke seekhenge. Har lab mein exact commands aur exact outputs hain, aur har step par likha hai ke command kis machine par chalegi: Dev Machine, Worker Node ya Control Plane. Aap commands copy-paste kar ke khud perform kar sakte hain; IP, ID aur waqt aap ke cluster par mukhtalif honge.

## Labs

1. [Sahi Workload Chunna, Har Kaam Ke Liye Deployment Nahi](01-sahi-workload-chunna-lab.md) — Pichle chapter mein Deployment seekha, lekin har kaam Deployment ka nahi hota. Is lab mein 5 workload controllers ka faisla ek sawal se karna seekhenge: Pod ki pehchan, jagah aur zindagi kaisi chahiye.
2. [DaemonSet, Har Node Par Ek Pod](02-daemonset-lab.md) — Log agent, monitoring agent, network plugin, ye cheezein har node par chalni chahiyein. DaemonSet yehi guarantee deta hai: har node par 1 Pod, naya node aaye to wahan bhi khud ban jaye.
3. [StatefulSet, Naam Aur Pehchan Wala Pod](03-statefulset-identity-headless-lab.md) — Database ke members ek jaise nahi hote, har ek ka naam, address aur data apna hota hai. StatefulSet Pod ko mustaqil pehchan deta hai jo delete hone par bhi wapas milti hai.
4. [volumeClaimTemplates, Har Pod Ki Apni Disk](04-volumeclaimtemplates-podmanagementpolicy-lab.md) — StatefulSet ki pehchan adhoori hai jab tak data bhi usi pehchan ke saath na bandha ho. volumeClaimTemplates har Pod ke liye alag PVC banata hai jo Pod delete hone par bhi rehti hai.
5. [Job, Chal Kar Khatam Ho Jane Wala Kaam](05-job-lab.md) — Migration, report, backup, ye kaam chal kar khatam ho jate hain. Job inhein mukammal karne ki guarantee deta hai, fail hon to dobara koshish, aur aakhir mein saaf jawab: ho gaya ya nahi hua.
6. [CronJob, Schedule Par Chalne Wala Job](06-cronjob-lab.md) — Har raat backup, har ghante safai, har minute health report. CronJob schedule par Job banata hai, aur concurrency, miss hue schedule aur suspend jaisi asal zindagi ki uljhanein bhi sambhalta hai.

## Setup

- Cluster: 1 control plane aur 2 worker nodes.
- `kubectl` Dev Machine par configured hai; worker node wale steps ke liye us node par SSH karna hota hai.
- Koi package install nahi karna para.
- StatefulSet wali lab mein note parhein: lab cluster mein StorageClass nahi thi, volumes pehle se tayyar thay; production mein aam tor par StorageClass se volume khud provision hota hai.
