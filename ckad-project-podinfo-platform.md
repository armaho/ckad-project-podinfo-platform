# CKAD Practice Project: "Podinfo Platform"

**Covers:** Introduction, Core Concepts, Configuration sections of the CKAD course
**Time budget:** ~5.5 hours (hard cap 6h)
**Level:** Hands-on, no application code to write. Everything is YAML + `kubectl`.

---

## 1. The Idea

You are the developer deploying a small multi-tier app to a multi-node cluster:

```
 you (curl) ──► Service (NodePort) ──► podinfo Deployment (3 replicas)
                                              │
                                              ▼
                                       Service (ClusterIP) ──► redis Pod/Deployment
```

- **podinfo**: a tiny public web app (`ghcr.io/stefanprodan/podinfo`) that is perfect for practice because it:
  - is configured through environment variables (`PODINFO_UI_MESSAGE`, `PODINFO_UI_COLOR`, `PODINFO_CACHE_SERVER`)
  - exposes `/env` (shows the env vars the container sees), `/healthz`, `/readyz`
  - exposes `/cache/<key>` (POST to store, GET to read) backed by Redis
- **redis**: the data store for podinfo's cache endpoint.
- **busybox**: a throwaway debugging Pod.

You will build it step by step, first imperatively (speed), then declaratively (YAML you keep in Git).

---

## 2. Rules (to make this exam-like)

1. Put every manifest in a folder `ckad-project/` and `git init` it. One file per resource (or logical group).
2. Use `kubectl run/create/expose --dry-run=client -o yaml` to generate **at least 70%** of your YAML. Typing YAML from scratch is slow on the exam.
3. Set up your shell once:
   ```bash
   alias k=kubectl
   export do="--dry-run=client -o yaml"
   source <(kubectl completion bash) && complete -o default -F __start_kubectl k
   ```
4. Don't copy-paste from this document's "hints" unless you are stuck for more than 10 minutes. Use `kubectl explain` and the official docs (the only thing allowed in the exam).

---

## 3. Phase 0: Environment (30 min)

**Goal:** a local 3-node cluster so scheduling features (taints, affinity) can actually be observed.

Install `kind` (or `minikube --nodes 3`) and create:

```yaml
# kind-config.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    extraPortMappings:
      - containerPort: 30080   # NodePort we'll use later
        hostPort: 30080
  - role: worker
  - role: worker
```

```bash
kind create cluster --name ckad --config kind-config.yaml
```

### Tasks
- [x] `kubectl get nodes -o wide`: identify the control-plane and both workers.
- [x] **Core Concepts revision:** find the control-plane components (`kube-apiserver`, `etcd`, `kube-scheduler`, `kube-controller-manager`) as **static Pods** in `kube-system`. Where do their manifests live on the node? (`docker exec -it ckad-control-plane ls /etc/kubernetes/manifests`)
- [x] Which component runs on workers as a process rather than a Pod? (kubelet; check with `docker exec ckad-worker systemctl status kubelet`)
- [x] Write 3 sentences in a `NOTES.md` explaining what happens, component by component, when you run `kubectl run nginx --image=nginx`.

---

## 4. Phase 1: Namespaces and Pods (35 min)

### Tasks
1. Create two namespaces: `dev` and `prod` (imperatively).
2. Set your current context's namespace to `dev` so you don't need `-n dev` every time:
   `kubectl config set-context --current --namespace=dev`
3. Run a single **Pod** `redis` with image `redis:7-alpine`, label `app=redis,tier=backend`, and container port 6379. Generate the YAML with `$do`, save it as `redis-pod.yaml`, then apply it.
4. Run a **debug Pod** `toolbox` using `busybox:1.36` that sleeps for 1 hour, using a `command`/`args` override (no `sleep` baked into the image, so you must set it yourself).
5. Exec into `toolbox` and try `nc -zv <redis-pod-ip> 6379` using the Pod IP from `kubectl get pod -o wide`.
6. Delete `redis` Pod. It does **not** come back. Note this in `NOTES.md` (this is why we use controllers).

### Questions to answer in `NOTES.md`
- What is the difference between `command` and `args`, and how do they map to Docker's `ENTRYPOINT` and `CMD`?
- What's the difference between `kubectl create` and `kubectl apply`? When does each fail?
- Which `kubectl` command shows the *events* that explain why a Pod is stuck in `Pending`?

---

## 5. Phase 2: ReplicaSets, Deployments, Services (50 min)

> **Note:** If your course version covers Services later, do a quick read of the Kubernetes docs page "Service" first. You only need ClusterIP and NodePort for now.

### Tasks
1. Replace the redis Pod with a **Deployment** `redis` (1 replica, same labels, image `redis:7-alpine`). Delete the Pod first.
2. Expose it with a **ClusterIP Service** named `redis` on port 6379. Check `kubectl get endpoints redis` and confirm it lists the Pod IP.
3. From `toolbox`, resolve and reach it by name: `nslookup redis` and `nc -zv redis 6379`. Then try the full DNS name: `redis.dev.svc.cluster.local`. Then try from a Pod in the `prod` namespace using `redis.dev`. Understand why each form works.
4. Create the **podinfo Deployment** `podinfo`:
   - image `ghcr.io/stefanprodan/podinfo:6.7.1`
   - 3 replicas
   - container port 9898
   - label `app=podinfo,tier=frontend`
5. Expose it with a **NodePort Service** `podinfo` (port 80 → targetPort 9898, nodePort **30080**).
6. `curl localhost:30080`; you should get a JSON response. Refresh several times and note the `hostname` changes (load balancing across replicas).
7. **Break things on purpose:**
   - Scale podinfo to 5, then to 2 with `kubectl scale`.
   - Delete a podinfo Pod; watch it come back (`k get po -w`).
   - Edit the Service selector to a wrong label; check `k get endpoints podinfo`; fix it.
   - Take one of the Pods created by the Deployment, remove its `app=podinfo` label with `kubectl label pod <name> app-`; what happens, and why?

### Questions for `NOTES.md`
- What's the relationship Deployment → ReplicaSet → Pod? Show it with `kubectl get all` and `kubectl describe rs`.
- What happens to the ReplicaSet when you change the Deployment's image? (Do `kubectl set image` and then `k get rs`.)

---

## 6. Phase 3: ConfigMaps and Env Vars (45 min)

### Tasks
1. Create a **ConfigMap** `podinfo-config` from literals:
   - `UI_MESSAGE="Hello from dev"`
   - `UI_COLOR="#2a7de1"`
   - `CACHE_SERVER="tcp://redis:6379"`
2. Update the podinfo Deployment so the container gets:
   - `PODINFO_UI_MESSAGE` from the ConfigMap key `UI_MESSAGE` (using `valueFrom.configMapKeyRef`)
   - `PODINFO_UI_COLOR` from `UI_COLOR` (same approach)
   - `PODINFO_CACHE_SERVER` from `CACHE_SERVER` using **`envFrom`**-style wiring (do this one with a *different* method than the other two. Think about how the key names would need to be named for `envFrom` to work directly, and rename keys if necessary).
   - A plain env var `APP_ENV=dev` hard-coded in the manifest.
3. Verify with: `curl localhost:30080/env | grep -i podinfo`, and in the browser the message/color should change.
4. Verify Redis integration:
   ```bash
   curl -X POST localhost:30080/cache/hello -d 'world'
   curl localhost:30080/cache/hello
   ```
   Do the GET several times (hits different replicas). All must return the value (that proves they share Redis).
5. **Config change behaviour experiment:**
   - Change `UI_MESSAGE` in the ConfigMap with `kubectl edit`. Does the running Pod's env change? (No.) Make the change take effect using `kubectl rollout restart deployment podinfo`.
6. Create a **second ConfigMap from a file**: `nginx.conf` or any `app.properties`. Mount it as a **volume** into the `toolbox` Pod at `/etc/app/`. Edit the ConfigMap and watch the mounted file update inside the Pod after a minute (unlike env vars). Document why.

---

## 7. Phase 4: Secrets (30 min)

### Tasks
1. Create a **generic Secret** `podinfo-secret` with `API_TOKEN=s3cr3t-token-123` and `DB_PASSWORD=hunter2`.
2. Inject `API_TOKEN` into podinfo as env var `APP_API_TOKEN` (secretKeyRef). Confirm it appears in `/env`.
3. Mount the whole Secret as a volume in podinfo at `/etc/secrets` (read-only). `kubectl exec` and `cat` the files.
4. Inspect the stored value: `kubectl get secret podinfo-secret -o yaml`, then decode with `base64 -d`.
5. Write down in `NOTES.md`:
   - Why is base64 **not** encryption?
   - Where are Secrets stored? (etcd; encryption at rest is a cluster-level setting.)
   - What's the difference between `data` and `stringData` in a Secret manifest?

**Stretch:** Redis with a password.
- Create `redis-secret` with `REDIS_PASSWORD`.
- Change the Redis container to start with `args: ["--requirepass", "$(REDIS_PASSWORD)"]` using an env var from the secret (Kubernetes expands `$(VAR)` in `args`).
- Observe that podinfo's cache endpoint now fails (it doesn't send a password). Then revert. This shows how a Secret change can break a dependent service and how to read logs (`k logs`) to debug it.

---

## 8. Phase 5: Resources, Security Context, ServiceAccounts (45 min)

### Tasks
1. **Resources:** Add to podinfo:
   - requests: `cpu: 50m`, `memory: 64Mi`
   - limits: `cpu: 200m`, `memory: 128Mi`
   
   Then:
   - Run `k describe pod` and find the QoS class (`Burstable`).
   - Make a copy of the Deployment with requests = limits and observe `Guaranteed`.
   - Create a Pod `hungry` with a ridiculous request (`cpu: "100"`). It stays `Pending`. Find the exact scheduler message in the events.
   - Create a Pod `oom-test` with `memory limit: 20Mi` running `polinux/stress` (`command: ["stress"]`, `args: ["--vm","1","--vm-bytes","100M","--vm-hang","1"]`). Observe `OOMKilled` and `CrashLoopBackOff`.
2. **Namespace quotas (course covers LimitRange/ResourceQuota in Configuration/Resource requirements):** In `prod`, create a `ResourceQuota` limiting Pods to 4 and total `requests.cpu` to `500m`. Try to deploy 5 replicas of something in `prod` and observe what happens (check `k describe rs` events).
3. **Security Context:**
   - On the `toolbox` Pod, set `runAsUser: 1000`, `runAsNonRoot: true`. Check `id` inside the Pod.
   - On podinfo's container, add `allowPrivilegeEscalation: false` and drop all capabilities (`capabilities.drop: ["ALL"]`).
   - Try `readOnlyRootFilesystem: true` on `toolbox`; try writing a file in `/tmp` and observe the failure. Fix it by mounting an `emptyDir` volume at `/tmp`.
   - Explain the difference between Pod-level and container-level `securityContext` and which wins on conflict.
4. **ServiceAccounts:**
   - Create ServiceAccount `podinfo-sa` and assign it to the podinfo Deployment (`serviceAccountName`).
   - Look at what gets mounted at `/var/run/secrets/kubernetes.io/serviceaccount` in a Pod (since 1.24, tokens are projected and short-lived).
   - Set `automountServiceAccountToken: false` on podinfo (it never talks to the API) and confirm the directory is gone.

---

## 9. Phase 6: Scheduling (taints, tolerations, selectors, affinity) (40 min)

Use your 2 worker nodes: `ckad-worker` and `ckad-worker2`.

### Tasks
1. **Label** nodes: `ckad-worker` → `disk=ssd`, `ckad-worker2` → `disk=hdd`.
2. **nodeSelector:** Schedule the Redis Deployment only on `disk=ssd` nodes. Verify with `k get po -o wide`.
3. **Taint** `ckad-worker2` with `workload=batch:NoSchedule`.
   - Scale podinfo to 6 and confirm **no** Pod lands on `ckad-worker2`.
   - Create a Pod `batch-job` with a **toleration** for that taint *and* verify it can land there (add a nodeSelector for `disk=hdd` so it must).
   - Add a `NoExecute` taint to `ckad-worker2` and see existing Pods without tolerations get evicted. Remove all taints afterwards (`kubectl taint nodes ckad-worker2 workload-`).
4. **Node affinity:**
   - For podinfo, add `requiredDuringSchedulingIgnoredDuringExecution` affinity: node must have `disk` in (`ssd`,`hdd`).
   - Add `preferredDuringScheduling...` with weight 80 to prefer `disk=ssd`.
   - Observe where Pods are placed.
5. Explain in `NOTES.md`: "Taints and tolerations *repel*, affinity *attracts*. Why do you often need both to dedicate a node to a workload?"
6. Why is the control-plane node never used? (It has a `NoSchedule` taint, so check `k describe node ckad-control-plane | grep -i taint`.)

---

## 10. Phase 7: Production Namespace and Clean YAML (25 min)

Now replicate everything to `prod`.

### Tasks
1. Use `kubectl get ... -o yaml` and tidy up (remove `status`, `uid`, `resourceVersion`, `creationTimestamp`, etc.) to produce clean manifests for: ConfigMap, Secret, redis Deployment+Service, podinfo Deployment+Service+ServiceAccount.
2. Put them in `manifests/` and apply to `prod` with different values:
   - `UI_MESSAGE="Hello from PROD"`, `UI_COLOR="#d9363e"`
   - Service NodePort **30081** (30080 is taken by dev; this requires you to add that port mapping to the kind config, or just use `kubectl port-forward svc/podinfo 8081:80 -n prod`).
3. Prove the namespaces are isolated: the same Service name `redis` exists in both namespaces; each podinfo talks to its own Redis. Write a different value to `/cache/env` in each namespace, then read it back.
4. Kustomize-lite: use `kubectl apply -f manifests/ -n prod` only. Don't edit the `namespace:` field in YAML. Think about why leaving it out is better for reuse.

---

## 11. Phase 8: Exam-Style Speed Round (30 min, timed)

Delete the namespace `dev` and `prod` (`kubectl delete ns dev prod`; observe what gets deleted), then complete these from a blank state with a timer. Target: **under 30 minutes total**, using only `kubectl`, `kubectl explain` and the official docs.

1. Create namespace `speed`. Create a ConfigMap `app-cfg` (`MODE=fast`) and a Secret `app-sec` (`KEY=abc`).
2. Create a Deployment `web` (nginx:1.25, 3 replicas) consuming both as env vars (`MODE`, `KEY`), requests `cpu 10m / mem 16Mi`, limits `cpu 50m / mem 64Mi`, running as user `101`.
3. Expose `web` as a NodePort Service.
4. Pod `sleeper` (busybox) running `sh -c "echo started; sleep 3600"` with the ServiceAccount `sleeper-sa`, tolerating taint `key=value:NoSchedule`.
5. Pod `ssd-only` (nginx) with node affinity requiring `disk=ssd`.
6. Update `web` image to `nginx:1.26`, check the rollout status, then roll it back.
7. Find all Pods in the cluster with label `tier=frontend` sorted by creation time, output only their names:
   `k get po -A -l tier=frontend --sort-by=.metadata.creationTimestamp -o custom-columns=NAME:.metadata.name`

---

## 12. Deliverables / Self-check

By the end you should have:

- [ ] A Git repo with `kind-config.yaml`, `manifests/*.yaml`, and `NOTES.md`
- [ ] `/env` on podinfo showing values from ConfigMap + Secret + hard-coded env
- [ ] A working Redis-backed cache shared by 3 replicas
- [ ] Evidence (command output pasted in `NOTES.md`) of: `OOMKilled`, `Pending` due to resources, a taint-induced scheduling block, a ResourceQuota rejection
- [ ] Speed round completed in under 30 minutes

---

## 13. Things NOT covered in your sections, and you need them: search for these

These are the "you really need this for a real app (and for the exam)" gaps. Learn them right after this project (the course covers most of them in later sections):

| Topic | What to search for | Why you need it |
|---|---|---|
| **Probes** | `kubernetes liveness readiness startup probes httpGet` | podinfo has `/healthz` and `/readyz`. Without probes, Kubernetes sends traffic to Pods that aren't ready. This is the first thing to add to this project. |
| **Rolling updates and rollbacks** | `kubectl rollout status undo strategy maxSurge maxUnavailable` | Used in Phase 8. Course covers it in the "Pod Design" section. |
| **Labels, selectors, annotations (deep dive)** | `kubernetes labels selectors set-based matchExpressions` | Used constantly, and `matchExpressions` shows up in affinity. |
| **Jobs and CronJobs** | `kubernetes job cronjob completions parallelism backoffLimit` | Exam favorite; perfect for a "Redis backup" task. |
| **Persistent storage** | `kubernetes PersistentVolume PersistentVolumeClaim StorageClass accessModes` | Right now Redis loses data when the Pod is recreated. Fix that by mounting a PVC. |
| **Ingress** | `kubernetes ingress nginx controller pathType` | Real apps use Ingress, not NodePort. |
| **NetworkPolicy** | `kubernetes networkpolicy ingress egress podSelector namespaceSelector` | Restrict Redis so only podinfo can reach it. |
| **Init containers and multi-container Pods** | `kubernetes initContainers sidecar pattern shared volume` | E.g., an init container that waits for Redis (`nc -z redis 6379`). |
| **LimitRange** | `kubernetes LimitRange default requests limits` | Defaults per namespace; pairs with ResourceQuota. |
| **Helm and Kustomize** | `kustomize overlays base patches` / `helm basics chart values` | For avoiding the copy-paste you did in Phase 7. (Helm and Kustomize are part of the current CKAD curriculum.) |
| **Debugging** | `kubectl debug ephemeral containers` / `kubectl logs --previous` / `kubectl events` | Your debugging toolkit for the exam. |
| **Pod Security Standards** | `kubernetes pod security admission namespace labels restricted baseline` | The modern enforcement of the security context practices from Phase 5. |

### Suggested follow-up mini-tasks (once you've learned the above)
1. Add liveness/readiness probes to podinfo (`/healthz`, `/readyz`).
2. Give Redis a 1Gi PVC; delete the Pod and confirm `/cache/hello` still returns `world`.
3. Add a NetworkPolicy so only Pods labelled `app=podinfo` can reach Redis on 6379.
4. Add an init container to podinfo that waits for the Redis Service.
5. Add a CronJob that writes a heartbeat key to the cache every minute.

---

## 14. Time Plan

| Phase | Topic | Time |
|---|---|---|
| 0 | Environment, architecture | 0:30 |
| 1 | Namespaces, Pods | 0:35 |
| 2 | ReplicaSets, Deployments, Services | 0:50 |
| 3 | ConfigMaps, env vars | 0:45 |
| 4 | Secrets | 0:30 |
| 5 | Resources, security contexts, ServiceAccounts | 0:45 |
| 6 | Scheduling | 0:40 |
| 7 | Prod namespace, clean YAML | 0:25 |
| 8 | Speed round | 0:30 |
| | **Total** | **~5:30** |

Remaining 30 minutes are your buffer for debugging, which is where the actual learning happens.

---

## 15. Cleanup

```bash
kind delete cluster --name ckad
```

Good luck. When you finish the later sections of the course, come back and do the follow-up tasks in section 13.
