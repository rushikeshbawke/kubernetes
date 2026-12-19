# Kubernetes Scheduling Lab: NodeSelector, Taints, Tolerations and Affinity

A beginner-friendly hands-on lab using **kind (Kubernetes in Docker)** to understand how Kubernetes schedules Pods across worker nodes.

## Learning objectives

- Select nodes with `nodeSelector` and node affinity.
- Reserve nodes with taints and grant permission with tolerations.
- Place Pods together using pod affinity.
- Spread replicas with pod anti-affinity.
- Diagnose Pods stuck in `Pending`.

## Prerequisites

- Docker running
- `kind` and `kubectl` installed
- Enough resources for a local cluster with 1 control-plane and 3 workers

> **Note:** kind nodes run in Docker containers, not separate virtual machines. The examples are for learning, not a production-ready configuration.

## 1. Create the kind cluster

Open the cluster configuration directly: [kind-config.yml](./kind-config.yml)

Run:

```bash
kind create cluster --name scheduling-lab --config kind-config.yml
kubectl get nodes --show-labels
```

Expected worker labels (check the actual node names with `kubectl get nodes`):

| Node | Label |
| --- | --- |
| `scheduling-lab-worker` | `workload=frontend` |
| `scheduling-lab-worker2` | `workload=backend` |
| `scheduling-lab-worker3` | `workload=database` |

## 2. NodeSelector: choose nodes by labels

`nodeSelector` is a **hard requirement**: a Pod can run only on nodes matching all listed labels.

Open the frontend Pod manifest directly: [frontend-pod.yml](./frontend-pod.yml)

```bash
kubectl apply -f frontend-pod.yml
kubectl get pods -o wide
```

**Expected:** `frontend-pod` runs on `scheduling-lab-worker` if it is healthy and has enough resources. If no eligible node matches, the Pod stays `Pending`.

## 3. Taints and tolerations: reserve the database node

A **taint** is applied to a node and repels Pods. A **toleration** is applied to a Pod and lets it bypass a matching taint restriction; it does **not** select that node.

Apply a taint:

```bash
kubectl taint nodes scheduling-lab-worker3 dedicated=database:NoSchedule
kubectl describe node scheduling-lab-worker3
```

Look for `Taints: dedicated=database:NoSchedule`.

Open the database Pod manifest directly: [database-pod.yml](./database-pod.yml)

```bash
kubectl apply -f database-pod.yml
kubectl get pods -o wide
```

**Expected:** `database-pod` can run on `scheduling-lab-worker3`. The selector **targets** the database node; the toleration **permits** the Pod to use it.

### Three taint effects

| Effect | Behavior for Pods without a matching toleration |
| --- | --- |
| `NoSchedule` | Prevents new scheduling onto the node; existing Pods stay. |
| `PreferNoSchedule` | Scheduler tries to avoid the node, but may still use it. |
| `NoExecute` | Blocks new Pods and evicts existing Pods that do not tolerate it. |

Remove the lab taint when finished:

```bash
kubectl taint nodes scheduling-lab-worker3 dedicated=database:NoSchedule-
```

> **Caution:** Avoid trying `NoExecute` on a node with workloads you want to keep running.

## 4. Node affinity: advanced node selection

### Required node affinity (hard rule)

Open the required-affinity Pod manifest directly: [required-affinity.yml](./required-affinity.yml)

```bash
kubectl apply -f required-affinity.yml
kubectl get pods -o wide
```

**Expected:** `backend-pod` runs on the backend-labeled worker. `In` means that the node's label value must be one of the listed values.

### Preferred node affinity (soft rule)

Open the preferred-affinity Pod manifest directly: [preferred-affinity.yml](./preferred-affinity.yml)

```bash
kubectl apply -f preferred-affinity.yml
kubectl get pods -o wide
```

Kubernetes **prefers** the backend worker but can choose another eligible node. `weight` is an integer from 1 to 100 and influences the scheduler's preference score. `IgnoredDuringExecution` means a subsequent label change alone does not evict a running Pod.

Common node-affinity expression operators: `In`, `NotIn`, `Exists`, `DoesNotExist`, `Gt`, `Lt`.

## 5. Pod affinity: co-locate related Pods

Here `redis-pod` is required to share a node with a Pod labeled `app=backend` in the **same namespace**. The earlier `backend-pod` includes that label, so apply `required-affinity.yml` first.

Open the pod-affinity Pod manifest directly: [pod-affinity.yml](./pod-affinity.yml)

```bash
kubectl apply -f pod-affinity.yml
kubectl get pods -o wide
```

**Expected:** The Redis Pod shares a node with the matching backend Pod when scheduling requirements and resources permit. `kubernetes.io/hostname` defines the node-level grouping (topology domain).

## 6. Pod anti-affinity: separate replicas

Open the anti-affinity Deployment manifest directly: [anti-affinity-deployment.yml](./anti-affinity-deployment.yml)

```bash
kubectl apply -f anti-affinity-deployment.yml
kubectl get pods -l app=nginx -o wide
```

**Expected:** The three replicas use **different eligible nodes**. Because this is a hard anti-affinity rule, an extra replica may remain `Pending` when there are not enough eligible nodes. Your kind control-plane node is normally tainted to discourage ordinary workload scheduling.

## 7. Troubleshooting

```bash
kubectl get nodes --show-labels
kubectl describe node scheduling-lab-worker3
kubectl get pods -o wide
kubectl describe pod backend-pod
kubectl get events --sort-by=.lastTimestamp
```

If a Pod is `Pending`, inspect the **Events** section from `kubectl describe pod POD_NAME`. Check:

1. Do node labels satisfy the selector or required affinity?
2. Does the Pod tolerate all relevant `NoSchedule` / `NoExecute` taints on the target node?
3. Are enough CPU and memory available?
4. Is a required pod affinity/anti-affinity rule impossible to satisfy?

## 8. Quick comparison

| Feature | Configured on | Meaning |
| --- | --- | --- |
| NodeSelector | Pod | Must run on matching labeled node(s). |
| Required node affinity | Pod | Must match advanced node-label rules. |
| Preferred node affinity | Pod | Prefer matching node(s), but allow others. |
| Taint | Node | Repel Pods without matching tolerations. |
| Toleration | Pod | Permit, but do not force, placement on a tainted node. |
| Pod affinity | Pod | Place near matching Pods by topology. |
| Pod anti-affinity | Pod | Keep away from matching Pods by topology. |

**Interview memory aid:** Selectors/affinity **attract** Pods; taints **repel** Pods; tolerations **permit** otherwise-restricted placement.

## 9. Practice challenge

1. Keep the database node labeled `workload=database`.
2. Taint it with `dedicated=database:NoSchedule`.
3. Create a Pod selecting `workload=database` **without** a toleration. Observe `Pending` and inspect Events.
4. Add the matching toleration to its YAML and recreate the Pod.
5. Confirm the Pod now runs on the database worker.

> Pod scheduling fields generally cannot be changed on an existing Pod. Delete and recreate the lab Pod to test the updated spec.

## 10. Clean up

```bash
kind delete cluster --name scheduling-lab
```

## Further reading

- [Assigning Pods to Nodes](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)
- [Taints and Tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/)
- [kind Configuration](https://kind.sigs.k8s.io/docs/user/configuration/)
