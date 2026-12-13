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
2. Generate **at least 70%** of your YAML imperatively with `kubectl`.
3. Use `kubectl explain` and the official documentation as references.

---

## 3. Phase 0: Environment (30 min)

**Goal:** a local 3-node cluster so scheduling features (taints, affinity) can actually be observed.

Create a local cluster named `ckad` with one control-plane node and two workers. Save the cluster configuration as `kind-config.yaml` if using kind. Make NodePorts 30080 and 30081 accessible from your host.

### Tasks
- [x] Identify the control-plane node and both workers.
- [x] **Core Concepts revision:** identify the control-plane components, how they run, and where their manifests live on the node.
- [x] Which component runs on workers as a process rather than a Pod?
- [x] Write 3 sentences in a `NOTES.md` explaining what happens, component by component, when you run `kubectl run nginx --image=nginx`.

---

## 4. Phase 1: Namespaces and Pods (35 min)

### Tasks
1. Create two namespaces: `dev` and `prod` (imperatively).
2. Set your current context's namespace to `dev`.
3. Run a single **Pod** `redis` with image `redis:7-alpine`, label `app=redis,tier=backend`, and container port 6379. Generate the YAML imperatively, save it as `redis-pod.yaml`, then apply it.
4. Run a **debug Pod** `toolbox` using `busybox:1.36` that sleeps for 1 hour, using a `command`/`args` override.
5. From `toolbox`, test TCP connectivity to the Redis Pod IP on port 6379.
6. Delete the `redis` Pod and record what happens in `NOTES.md`.

### Questions to answer in `NOTES.md`
- What is the difference between `command` and `args`, and how do they map to Docker's `ENTRYPOINT` and `CMD`?
- What's the difference between `kubectl create` and `kubectl apply`? When does each fail?
- Which `kubectl` command shows the *events* that explain why a Pod is stuck in `Pending`?

---

## 5. Phase 2: ReplicaSets, Deployments, Services (50 min)

### Tasks
1. Replace the redis Pod with a **Deployment** `redis` (1 replica, same labels, image `redis:7-alpine`).
2. Expose it with a **ClusterIP Service** named `redis` on port 6379. Verify the Service targets the Redis Pod.
3. From `toolbox`, resolve and connect to Redis using its short and fully qualified Service names. Repeat from a Pod in `prod` using a name that includes the namespace. Explain why each form works.
4. Create the **podinfo Deployment** `podinfo`:
   - image `ghcr.io/stefanprodan/podinfo:6.7.1`
   - 3 replicas
   - container port 9898
   - label `app=podinfo,tier=frontend`
5. Expose it with a **NodePort Service** `podinfo` (port 80 → targetPort 9898, nodePort **30080**).
6. Request the app at `localhost:30080` several times. Compare the `hostname` values in the JSON responses and explain what you observe.
7. **Break things on purpose:**
   - Scale podinfo to 5, then to 2.
   - Delete a podinfo Pod and observe what happens.
   - Change the Service selector to a label that matches no Pods. Investigate the effect, then restore the selector.
   - Take one of the Pods created by the Deployment, remove its `app=podinfo` label; what happens, and why?

### Questions for `NOTES.md`
- What's the relationship Deployment → ReplicaSet → Pod? Verify the relationship in your cluster.
- What happens to the ReplicaSet when you change the Deployment's image? Test it in your cluster.

---

## 6. Phase 3: ConfigMaps and Env Vars (45 min)

### Tasks
1. Create a **ConfigMap** `podinfo-config` from literals:
   - `UI_MESSAGE="Hello from dev"`
   - `UI_COLOR="#2a7de1"`
   - `CACHE_SERVER="tcp://redis:6379"`
2. Update the podinfo Deployment so the container gets:
   - `PODINFO_UI_MESSAGE` from the ConfigMap key `UI_MESSAGE` using an individual ConfigMap key reference
   - `PODINFO_UI_COLOR` from `UI_COLOR` using an individual ConfigMap key reference
   - `PODINFO_CACHE_SERVER` from `CACHE_SERVER` by importing a ConfigMap's entries as environment variables. You may change the starting ConfigMap keys to meet this requirement.
   - A plain env var `APP_ENV=dev` hard-coded in the manifest.
3. Verify the environment variables through `/env` and check the displayed message and color in the browser.
4. Use `/cache/hello` to store `world`, then verify that the value can be read back across replicas.
5. **Config change behaviour experiment:**
   - Change the ConfigMap entry that supplies `PODINFO_UI_MESSAGE`. Check whether the environment changes in an existing Pod, then make the new value take effect.
6. Create a **second ConfigMap from a file**: `nginx.conf` or any `app.properties`. Mount it as a **volume** into the `toolbox` Pod at `/etc/app/`. Edit the ConfigMap and observe the mounted file in the running Pod. Compare its behavior with the environment variable experiment and explain the difference.

---

## 7. Phase 4: Secrets (30 min)

### Tasks
1. Create a **generic Secret** `podinfo-secret` with `API_TOKEN=s3cr3t-token-123` and `DB_PASSWORD=hunter2`.
2. Inject `API_TOKEN` into podinfo as env var `APP_API_TOKEN`. Confirm it appears in `/env`.
3. Mount the whole Secret as a volume in podinfo at `/etc/secrets` (read-only). Verify the mounted files from inside the container.
4. Inspect the Secret's stored representation and recover the original values.
5. Write down in `NOTES.md`:
   - Why is base64 **not** encryption?
   - Where are Secrets stored?
   - What's the difference between `data` and `stringData` in a Secret manifest?

**Stretch:** Redis with a password.
- Create `redis-secret` with `REDIS_PASSWORD`.
- Configure Redis to require the password supplied by the Secret.
- Test podinfo's cache endpoint, use logs to investigate any change in behavior, then revert the Redis password requirement.

---

## 8. Phase 5: Resources, Security Context, ServiceAccounts (45 min)

### Tasks
1. **Resources:** Add to podinfo:
   - requests: `cpu: 50m`, `memory: 64Mi`
   - limits: `cpu: 200m`, `memory: 128Mi`
   
   Then:
   - Find podinfo's QoS class.
   - Make a copy of the Deployment with requests equal to limits and compare its QoS class.
   - Create a Pod `hungry` with a CPU request of 100 cores. Record its status and the scheduler message.
   - Create a Pod `oom-test` with a 20 MiB memory limit. Use `polinux/stress` to keep one worker allocating 100 MiB of memory. Record the container termination reason and subsequent Pod behavior.
2. **Namespace quotas (course covers LimitRange/ResourceQuota in Configuration/Resource requirements):** In `prod`, create a `ResourceQuota` limiting Pods to 4 and total `requests.cpu` to `500m`. Try to deploy 5 replicas of something in `prod` and observe what happens.
3. **Security Context:**
   - On the `toolbox` Pod, set `runAsUser: 1000`, `runAsNonRoot: true`. Verify the user ID inside the Pod.
   - On podinfo's container, add `allowPrivilegeEscalation: false` and drop all capabilities.
   - Try `readOnlyRootFilesystem: true` on `toolbox`; try writing a file in `/tmp` and record what happens. Make `/tmp` writable while keeping the root filesystem read-only.
   - Explain the difference between Pod-level and container-level `securityContext` and which wins on conflict.
4. **ServiceAccounts:**
   - Create ServiceAccount `podinfo-sa` and assign it to the podinfo Deployment.
   - Look at what gets mounted at `/var/run/secrets/kubernetes.io/serviceaccount` in a Pod.
   - Set `automountServiceAccountToken: false` on podinfo and verify what changes inside the Pod.

---

## 9. Phase 6: Scheduling (taints, tolerations, selectors, affinity) (40 min)

Use your 2 worker nodes: `ckad-worker` and `ckad-worker2`.

### Tasks
1. **Label** nodes: `ckad-worker` → `disk=ssd`, `ckad-worker2` → `disk=hdd`.
2. **nodeSelector:** Schedule the Redis Deployment only on `disk=ssd` nodes. Verify its placement.
3. **Taint** `ckad-worker2` with `workload=batch:NoSchedule`.
   - Scale podinfo to 6 and record where the new Pods land.
   - Create a Pod `batch-job` that tolerates the taint and must run on `ckad-worker2`. Verify its placement.
   - Add a `NoExecute` taint to `ckad-worker2` and check what happens to existing Pods there. Remove the taints you added after the experiment.
4. **Node affinity:**
   - Use node affinity to require podinfo Pods to run on nodes with `disk=ssd` or `disk=hdd`.
   - Use a preference of weight 80 for `disk=ssd`.
   - Observe where Pods are placed.
5. Explain in `NOTES.md` why you might use both taints and tolerations and node affinity to dedicate a node to a workload.
6. Investigate why the control-plane node is skipped when scheduling the project workloads.

---

## 10. Phase 7: Production Namespace and Clean YAML (25 min)

Now replicate everything to `prod`.

### Tasks
1. Produce reusable manifests from the live resources for ConfigMap, Secret, redis Deployment+Service, podinfo Deployment+Service+ServiceAccount.
2. Put them in `manifests/` and apply to `prod` with different values:
   - `UI_MESSAGE="Hello from PROD"`, `UI_COLOR="#d9363e"`
   - Service NodePort **30081**.
3. Write a different value to `/cache/env` in each namespace and read both back to verify that each podinfo deployment uses its own Redis.
4. Apply the manifests as a group. Select the namespace with `kubectl` and keep the YAML reusable across namespaces.

---

## 11. Phase 8: Exam-Style Speed Round (30 min, timed)

Delete the namespace `dev` and `prod` and observe what gets deleted, then complete these from a blank state with a timer. Target: **under 30 minutes total**, using only `kubectl`, `kubectl explain` and the official docs.

1. Create namespace `speed`. Create a ConfigMap `app-cfg` (`MODE=fast`) and a Secret `app-sec` (`KEY=abc`).
2. Create a Deployment `web` (nginx:1.25, 3 replicas) consuming both as env vars (`MODE`, `KEY`), requests `cpu 10m / mem 16Mi`, limits `cpu 50m / mem 64Mi`, running as user `101`.
3. Expose `web` as a NodePort Service.
4. Pod `sleeper` (busybox) running `sh -c "echo started; sleep 3600"` with the ServiceAccount `sleeper-sa`, tolerating taint `key=value:NoSchedule`.
5. Pod `ssd-only` (nginx) with node affinity requiring `disk=ssd`.
6. Update `web` image to `nginx:1.26`, check the rollout status, then roll it back.
7. Across all namespaces, list Pods labeled `tier=frontend` in creation order. Output only their names.

---

## 12. Deliverables / Self-check

By the end you should have:

- [ ] A Git repo with `kind-config.yaml`, `manifests/*.yaml`, and `NOTES.md`
- [ ] `/env` on podinfo showing values from ConfigMap + Secret + hard-coded env
- [ ] A working Redis-backed cache shared by 3 replicas
- [ ] Command output in `NOTES.md` showing what happened in the `oom-test`, `hungry`, taint, and ResourceQuota experiments
- [ ] Speed round completed in under 30 minutes

---

## 13. Follow-up topics

- Probes
- Rolling updates and rollbacks
- Labels, selectors, annotations (deep dive)
- Jobs and CronJobs
- Persistent storage
- Ingress
- NetworkPolicy
- Init containers and multi-container Pods
- LimitRange
- Helm and Kustomize
- Debugging
- Pod Security Standards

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

Delete the local cluster after saving your manifests and notes.

Good luck. When you finish the later sections of the course, come back and do the follow-up tasks in section 13.
