# Kubernetes Contact App on AWS EC2

A multi-tier Contact application deployed on a self-managed Kubernetes cluster built with **kubeadm on AWS EC2**. The project demonstrates Kubernetes workload management, Calico networking, Helm packaging, persistent storage, and Kubernetes Gateway API routing with NGINX Gateway Fabric.

> **Project scope:** This is a kubeadm cluster on EC2, not Amazon EKS. External access uses the NGINX Gateway data-plane Service through NodePort **32514**. An AWS Application Load Balancer (ALB) was not deployed.

## Architecture

See the [architecture diagram and request flow](architecture/architecture.md).

### Request flow

1. A client connects to an EC2 node using NodePort `32514`.
2. The NodePort Service exposes the NGINX Gateway data plane. The Gateway listener accepts HTTP on port `80`.
3. Gateway API HTTPRoutes match hostname `contact-helm.local`.
   - `/` routes to the frontend Service.
   - `/api` routes to the backend Service.
4. The backend connects to MongoDB through its in-cluster Service on port `27017`.
5. MongoDB stores database files on a 5Gi node-local PersistentVolume.

## Environment

| Component | Project configuration |
|---|---|
| Cloud | AWS EC2 |
| Cluster | kubeadm, 1 control-plane + 2 workers |
| Kubernetes | v1.37.4 |
| OS | Ubuntu 26.04.1 LTS |
| Container runtime | containerd 2.4.3 (project-final state) |
| CNI | Calico, VXLAN mode |
| Gateway controller | NGINX Gateway Fabric v2.9.2 |
| Gateway API | Standard CRDs compatible with NGF v2.9.2 |
| Helm | v4.3.0 |
| Helm chart | contact-app 0.1.0 |
| Helm release | contact-helm |
| Application namespace | contact-app-helm-lab |
| Gateway namespace | nginx-gateway |

### Workload placement

| Node | Workloads |
|---|---|
| master | Kubernetes control plane |
| worker-node-1 | Frontend (2 replicas) |
| worker-node-2 | Backend (2 replicas), MongoDB (1 replica) |

### Application images

- Frontend: `nandan0328/contact-frontend:v2`
- Backend: `nandan0328/contact-backend:v3`
- MongoDB: `mongo:7.0.50-jammy`

## Repository contents

- [Project documentation](docs/project-documentation.md) — architecture, environment, Helm deployment, Gateway API routing, storage and validation evidence.
- [Kubernetes cluster installation guide](docs/kubernetes-cluster-installation-guide.md) — cluster build guide with the Gateway API installation addendum.
- [Gateway API installation guide](docs/gateway-api-installation-guide.md) — focused, project-specific Gateway API procedure.
- [Architecture notes](architecture/architecture.md) — request flow and component responsibilities.
- [Screenshots](screenshots/) — selected evidence from the final Helm-managed implementation.

## Implementation highlights

### Kubernetes and application

- Three-node kubeadm cluster on AWS EC2.
- Calico provides Pod networking; VXLAN uses UDP port 4789 between nodes.
- Frontend, backend API and MongoDB run as Kubernetes workloads.
- Services provide in-cluster service discovery and connectivity.
- Node placement is controlled so frontend Pods run on worker-node-1, while backend and MongoDB run on worker-node-2.

### Helm

The application is packaged in the `contact-app` Helm chart. The release is `contact-helm` in namespace `contact-app-helm-lab`. The recorded project state reached revision 2 after enabling Gateway API routes.

Useful commands:

```bash
helm lint .
helm list -n contact-app-helm-lab
helm status contact-helm -n contact-app-helm-lab
helm history contact-helm -n contact-app-helm-lab
helm get values contact-helm -n contact-app-helm-lab
```

### Gateway API

NGINX Gateway Fabric v2.9.2 provides the Gateway API controller. The `nginx` GatewayClass is used by Gateway `nginx-gateway` in namespace `nginx-gateway`. The Gateway exposes an HTTP listener named `http` on port 80. Helm manages two HTTPRoutes in the application namespace for the frontend and backend.

### Persistent storage

MongoDB uses a 5Gi PersistentVolumeClaim bound to a local PersistentVolume on worker-node-2. The recorded local path is `/mnt/contact-app-helm-data`. This is node-local storage; it is not replicated storage and does not provide automatic failover to another node.

## Validation performed

The project evidence documents:

- Three Kubernetes nodes reporting Ready in the captured cluster inventory.
- Helm release revision 2 deployed.
- Frontend, backend and MongoDB Pods running with the intended node placement.
- GatewayClass and Gateway inventory, plus the two application HTTPRoutes.
- Backend `/health` returning HTTP 200.
- Backend logs showing a successful MongoDB connection.
- Contact submission and database Create/Read verification.

**Testing boundary:** the recorded evidence supports Create and Read checks. It does not establish full CRUD coverage because Update and Delete were not documented. Do not interpret a Gateway being Programmed as proof that every HTTPRoute is accepted; inspect each route's status conditions.

## Engineering challenges and troubleshooting notes

These are summarized as project lessons. They are intentionally documented as text rather than presented as screenshot evidence.

### 1. Calico VXLAN networking

**Challenge:** Cross-node Pod communication depends on the Calico overlay dataplane and the underlying EC2 network allowing VXLAN traffic.

**Investigation and resolution:** The project used Calico VXLAN mode with encapsulation set to `Always`. UDP port `4789` must be permitted between the cluster nodes, and EC2 source/destination checks must be disabled for the participating instances when using this overlay design. The final cluster configuration recorded VXLAN Always and UDP 4789.

**Lesson:** Validate the CNI dataplane, node-to-node security rules and source/destination checks together. A healthy Pod on each node does not by itself prove cross-node networking works.

### 2. Container runtime and node compatibility

**Challenge:** The cluster required a consistent, working CRI runtime across the control-plane and worker nodes. Runtime changes and ingress-controller troubleshooting also exposed host security compatibility issues.

**Investigation and resolution:** The earlier environment snapshot recorded containerd 2.4.2; the project-final inventory recorded containerd 2.4.3 on the nodes. During earlier ingress-nginx troubleshooting, AppArmor denied a controller reload operation on the Ubuntu/containerd environment. That older ingress-nginx path was not retained; the project proceeded with NGINX Gateway Fabric.

**Lesson:** Record runtime versions per node, validate CRI connectivity after upgrades, and distinguish a container-runtime problem from a host security-policy or controller compatibility problem. The final documented runtime is 2.4.3.

### 3. MongoDB startup, filesystem permissions and user authentication

**Challenge:** The MongoDB Pod was reported as Running, but the MongoDB server was not listening on its expected port (27017). This showed that Pod status alone was not enough to confirm that the database process was ready to accept connections. The investigation also identified a permissions mismatch between the container process and the mounted persistent-volume directory.

**Investigation and resolution:** The MongoDB container needed the correct Linux user/group ownership to access its data directory on the mounted volume. We added a Kubernetes Pod security context with `runAsUser: 999` and `fsGroup: 999`, matching the MongoDB image's expected user/group identity. This allowed the process to access the mounted database directory correctly. MongoDB credentials and the backend Secret/environment configuration were then kept consistent.

Example security-context configuration used for the MongoDB workload:

```yaml
spec:
  template:
    spec:
      securityContext:
        runAsUser: 999
        fsGroup: 999
      containers:
        - name: mongodb
          image: mongo:7.0.50-jammy
```

**Verification:** Check more than the Pod phase. Confirm the MongoDB process is listening on port 27017, inspect its logs, and verify the Service endpoint and backend connection:

```bash
kubectl get pod -n contact-app-helm-lab -o wide
kubectl logs -n contact-app-helm-lab <mongodb-pod-name>
kubectl exec -n contact-app-helm-lab <mongodb-pod-name> -- id
kubectl exec -n contact-app-helm-lab <mongodb-pod-name> -- sh -c 'ss -lntp | grep 27017'
kubectl get svc,endpoints -n contact-app-helm-lab
```

The final project validation recorded the backend connecting successfully to MongoDB and successful Create/Read checks against the `contactdb` database.

**Lesson:** A Pod in `Running` state does not guarantee that the application inside it is listening or healthy. Check container logs, process state, listening ports, mounted-volume permissions, security context, Service endpoints and application-level connectivity. Keep Secret key names, environment-variable references and MongoDB credentials consistent. Never commit actual Secret values, passwords or encoded credentials to Git.

### 4. AWS infrastructure limitations

**Challenge:** The small EC2 control-plane instance experienced memory pressure and control-plane component restarts during the later troubleshooting period. The project also did not include a managed external load balancer or replicated database storage.

**Observed constraints and design choices:**
- No AWS ALB was deployed; external access used NodePort TCP 32514 on an EC2 node.
- The control-plane host had approximately 1.9 GiB RAM, with a captured `free -h` output showing roughly 126 MiB available. This indicates memory pressure, but does not alone prove the root cause of every restart.
- MongoDB used a local PV on worker-node-2. The data is tied to that node's local disk.
- The design is a learning/lab environment, not a production high-availability architecture.

**Lesson:** Size EC2 instances for the control plane and add resource monitoring. For production, evaluate a managed load balancer, resilient storage, backups, node failure recovery and control-plane availability.

## Screenshots and evidence policy

The screenshot folders are organized by evidence category. Their README files describe what belongs in each folder; the original screenshot image files have not yet been uploaded. Add only genuine final-state screenshots from the project documentation. Historical troubleshooting screenshots are intentionally excluded. Do not commit secret values, private keys, tokens or unrestricted security-group details.

## Important operational notes

- The original non-Helm deployment in namespace `contact-app` and the Helm-managed deployment in `contact-app-helm-lab` are separate. Do not confuse or remove the original namespace or its MongoDB storage when cleaning up the Helm lab.
- Backend container port is 5000; the backend Kubernetes Service and HTTPRoute backend reference use Service port 80.
- `contact-helm.local` is a route hostname, not automatically registered public DNS. Use suitable local name resolution when testing.
- Local PersistentVolumes do not provide node-independent failover.

## Further reading

- [Kubernetes documentation](https://kubernetes.io/docs/)
- [Calico documentation](https://docs.tigera.io/calico/latest/)
- [Gateway API documentation](https://gateway-api.sigs.k8s.io/)
- [NGINX Gateway Fabric v2.9.2](https://github.com/nginx/nginx-gateway-fabric)
- [NGINX Gateway Fabric Helm installation](https://docs.f5.com/nginx-gateway-fabric/2/install/helm/)

---
