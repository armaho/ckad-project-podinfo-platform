# Phase 1

**Q1:**
commands -> ENTRYPOINT
args -> CMD

**Q2:**
kubectl create -> new resource
kubectl apply -> change the properties of an already existing resource

**Q3:**
kubectl describe

# Phase 2

**Q1:** deployment creates replicaset, and replicaset creates pods. the names 
from `kubectl get ...` also support these.

**Q2:** The last ReplicaSet remained in the cluster, while another one was created.
