# Kubernetes Examples

A collection of beginner-friendly Kubernetes manifest examples covering Pods,
Deployments, ReplicaSets, DaemonSets, Services, Namespaces, and multi-container
Pods.

The manifests deploy NGINX for demonstration purposes. They are intended for
learning and can be applied to a local or cloud Kubernetes cluster.

## Repository structure

| Directory | Example |
| --- | --- |
| `Democluster/` | A basic Pod with labels |
| `Replicas/` | A ReplicaSet managing three NGINX Pods |
| `DaemonSet/` | A DaemonSet that runs one Pod per node |
| `multi-container-pod/` | A Deployment with NGINX and a log collector container |
| `ClusterIP-svc/` | An internal ClusterIP Service |
| `Nodeport-svc/` | A Deployment and NodePort Service |
| `Loadbalancer/` | A Deployment and LoadBalancer Service |
| `Namespaces/` | A Namespace and a Deployment in that Namespace |

## Prerequisites

- A working Kubernetes cluster
- `kubectl` configured to access the cluster
- Internet access for pulling container images:
  - `nginx:latest`
  - `busybox`

For a local environment, Docker Desktop Kubernetes, kind, or Minikube can be
used.

Verify the cluster connection:

```powershell
kubectl cluster-info
kubectl get nodes
```

## Quick start

Create the basic Pod:

```powershell
kubectl apply -f .\Democluster\first-pod.yml
kubectl get pods
kubectl describe pod first-pod
```

Most examples use the label `app: nginx`, so they can select resources created
in the same example directory.

## Examples

### Pod

Creates a single Pod named `first-pod`.

```powershell
kubectl apply -f .\Democluster\first-pod.yml
kubectl get pod first-pod --show-labels
kubectl delete -f .\Democluster\first-pod.yml
```

### ReplicaSet

Creates three replicas of an NGINX Pod.

```powershell
kubectl apply -f .\Replicas\ReplicaSet.yml
kubectl get replicaset nginx-rs
kubectl get pods --selector app=nginx
```

Scale the ReplicaSet:

```powershell
kubectl scale replicaset nginx-rs --replicas=5
```

### DaemonSet

Creates an NGINX DaemonSet. A DaemonSet Pod is scheduled on every eligible
cluster node.

```powershell
kubectl apply -f .\DaemonSet\file.yml
kubectl get daemonset my-daemonset
kubectl get pods --selector app=nginx
```

### Multi-container Pod

Deploys two containers in one Pod:

- `application`: serves NGINX
- `log-collector`: tails the shared NGINX access log

The containers share an `emptyDir` volume mounted at `/var/log/nginx`.

```powershell
kubectl apply -f .\multi-container-pod\deployment.yml
kubectl get deployment my-app
kubectl get pods --selector app=nginx
kubectl logs <pod-name> -c log-collector
```

Replace `<pod-name>` with a Pod name returned by `kubectl get pods`.

### ClusterIP Service

Creates an internal Service for Pods labeled `app: nginx`.

```powershell
kubectl apply -f .\ClusterIP-svc\deployment.yml
kubectl apply -f .\ClusterIP-svc\clusterip.yml

kubectl get deployment my-app
kubectl get service my-app-svc
kubectl run curl-test --rm -it --image=curlimages/curl --restart=Never -- `
  curl http://my-app-svc
```

A ClusterIP Service is reachable inside the cluster only.

### NodePort Service

Exposes the NGINX Deployment on NodePort `30007`.

```powershell
kubectl apply -f .\Nodeport-svc\deployment.yml
kubectl apply -f .\Nodeport-svc\nodeport.yml

kubectl get service my-app-svc
kubectl get nodes -o wide
```

Open `http://<node-address>:30007` in a browser. Ensure port `30007` is allowed
by the cluster's firewall or local network configuration.

### LoadBalancer Service

Creates a LoadBalancer Service for the NGINX Deployment.

```powershell
kubectl apply -f .\Loadbalancer\deployment.yml
kubectl apply -f .\Loadbalancer\LoadBalancer.yml

kubectl get service my-app-svc
kubectl get service my-app-svc --watch
```

Minikube may require `minikube tunnel` to assign or route a LoadBalancer address.
Docker Desktop and cloud Kubernetes providers usually expose the service
according to their own networking configuration.

### Namespace

Creates a `dev` Namespace and deploys NGINX inside it.

```powershell
kubectl apply -f .\Namespaces\namespace.yml
kubectl apply -f .\Namespaces\deployment.yml

kubectl get all -n dev
kubectl get pods -n dev
kubectl describe deployment my-app -n dev
```

## Inspect and troubleshoot

```powershell
# List resources
kubectl get pods,deployments,replicasets,daemonsets,services --all-namespaces

# View resource details
kubectl describe pod <pod-name>

# View container logs
kubectl logs <pod-name>

# Print or validate a manifest locally
kubectl apply --dry-run=client -f .\Replicas\ReplicaSet.yml
```

Common issues:

- **ImagePullBackOff**: verify network access and the image name.
- **Pending Pods**: inspect events with `kubectl describe pod <pod-name>`.
- **No Endpoints**: confirm that Service selectors match the Pod labels.
- **NodePort unavailable**: verify firewall rules and node accessibility.
- **LoadBalancer pending**: confirm that the cluster environment supports
  LoadBalancer Services.

## Cleanup

Remove individual examples with the matching manifest:

```powershell
kubectl delete -f .\Democluster\first-pod.yml
kubectl delete -f .\Replicas\ReplicaSet.yml
kubectl delete -f .\DaemonSet\file.yml
kubectl delete -f .\multi-container-pod\deployment.yml
kubectl delete -f .\ClusterIP-svc
kubectl delete -f .\Nodeport-svc
kubectl delete -f .\Loadbalancer
kubectl delete -f .\Namespaces
```

To remove the example Namespace and everything deployed in it:

```powershell
kubectl delete namespace dev
```

## Notes

- Each file contains one Kubernetes resource.
- Deployments, ReplicaSets, and DaemonSets use NGINX with the `latest` tag.
- The examples use simple labels and do not include persistent storage,
  autoscaling, ingress, secrets, or production-grade security settings.
- Service and Deployment manifests that share a name are designed to be
  applied separately with matching labels.
