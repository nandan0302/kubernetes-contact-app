# Multi-Tier Contact Application on Kubernetes

## 1. Project overview

This project deploys a multi-tier Contact application on a self-managed Kubernetes cluster running on AWS EC2. The application contains a frontend, an Express backend API and MongoDB. Kubernetes Services provide internal connectivity, Helm packages the resources, and Gateway API HTTPRoutes direct incoming HTTP requests.

**Scope:** kubeadm on EC2 (not Amazon EKS). No AWS Application Load Balancer was deployed. External access used an EC2 node's NodePort 32514.

### Objectives

- Provision a three-node kubeadm cluster on AWS EC2.
- Deploy frontend, backend and MongoDB workloads.
- Use Deployments and Services for workload management and connectivity.
- Package the application in Helm.
- Configure NGINX Gateway Fabric with Gateway API resources.
- Persist MongoDB data using a PersistentVolume and PersistentVolumeClaim.
- Validate workload health, HTTP routing and database Create/Read behavior.

## 2. Architecture

### Request flow

1. A client connects to an EC2 node through NodePort 32514.
2. The NodePort Service exposes the NGINX Gateway data plane.
3. The Gateway listener accepts HTTP on port 80.
4. HTTPRoutes match hostname `contact-helm.local`: path `/` goes to the frontend Service and `/api` goes to the backend Service.
5. The backend connects to MongoDB through its ClusterIP Service on port 27017.
6. MongoDB stores its files on a 5Gi local persistent volume.

### Technology stack

| Layer | Technology |
|---|---|
| Cloud | AWS EC2 |
| Kubernetes | kubeadm v1.37.4 |
| OS | Ubuntu 26.04.1 LTS |
| Container runtime | containerd 2.4.3 |
| Networking | Calico CNI, VXLAN |
| Gateway | NGINX Gateway Fabric v2.9.2; Gateway API |
| Packaging | Helm v4.3.0; chart contact-app 0.1.0 |
| Frontend | nandan0328/contact-frontend:v2 |
| Backend | nandan0328/contact-backend:v3 |
| Database | MongoDB 7.0.50-jammy |

## 3. Cluster and workload placement

| Node | Role / workload |
|---|---|
| master | Control plane |
| worker-node-1 | Frontend, 2 replicas |
| worker-node-2 | Backend, 2 replicas; MongoDB, 1 replica |

Useful inventory commands:

```bash
kubectl get nodes -o wide
kubectl version
containerd --version
kubectl get pods -n kube-system -o wide
```

## 4. Helm deployment

The Helm release is `contact-helm`, installed in namespace `contact-app-helm-lab`. The supplied final evidence records revision 2 deployed after enabling Gateway API routing.

```bash
helm lint .
helm list -n contact-app-helm-lab
helm status contact-helm -n contact-app-helm-lab
helm history contact-helm -n contact-app-helm-lab
helm get values contact-helm -n contact-app-helm-lab
```

The chart contains configurable values and templates for frontend, backend, MongoDB and HTTPRoutes.

## 5. Gateway API

NGINX Gateway Fabric v2.9.2 is installed in namespace `nginx-gateway`. The GatewayClass is `nginx`; the Gateway is `nginx-gateway`, with HTTP listener `http` on port 80. Application HTTPRoutes are managed by Helm in namespace `contact-app-helm-lab`.

Route intent:

| Route | Path | Destination |
|---|---|---|
| Frontend | / | Frontend Service, port 80 |
| Backend | /api | Backend Service, port 80 |

The backend process listens on container port 5000, but the HTTPRoute references the Kubernetes Service port 80.

Verify:

```bash
kubectl get gatewayclass,gateway -A
kubectl get httproutes -A
kubectl describe gateway nginx-gateway -n nginx-gateway
kubectl describe httproute contact-helm-contact-app-frontend -n contact-app-helm-lab
kubectl describe httproute contact-helm-contact-app-backend -n contact-app-helm-lab
```

Inspect each HTTPRoute's parent status conditions. A Programmed Gateway does not alone prove that every route is Accepted and its references resolved.

## 6. Persistent storage

MongoDB runs as a single Pod on worker-node-2. Its 5Gi PVC is bound to a local PV using StorageClass `local-storage`; the recorded local path is `/mnt/contact-app-helm-data`.

Local PV data is tied to the node and its disk. It is not equivalent to replicated or cloud-managed storage and does not provide automatic node failover.

## 7. Application validation

The supplied evidence documents:

- Frontend and backend Pods running with the intended placement.
- MongoDB Pod running and its 5Gi PVC bound.
- Backend `/health` returning HTTP 200.
- Backend logs confirming MongoDB connection.
- Contact form submission and database Create/Read verification.

The available evidence does not establish full CRUD coverage: Update and Delete were not documented.

## 8. Limitations and accurate claims

- No AWS ALB; external access used NodePort TCP 32514.
- Frontend ran on worker-node-1; backend and MongoDB ran on worker-node-2.
- MongoDB used node-local storage and had no node-independent failover.
- The master experienced memory pressure and control-plane restarts during later troubleshooting.
- The project is a learning/lab implementation, not production-grade high availability.

## 9. Security and operational notes

- Do not commit Kubernetes Secrets, passwords, tokens, private keys or unrestricted Security Group details.
- The original non-Helm namespace `contact-app` and Helm namespace `contact-app-helm-lab` are separate deployments. Keep their Services, routes, PVs and PVCs distinct.
- The hostname `contact-helm.local` is not public DNS.
- Backend Service port is 80; its targetPort is 5000.

## 10. Further reading

- [Kubernetes documentation](https://kubernetes.io/docs/)
- [Calico documentation](https://docs.tigera.io/calico/latest/)
- [Gateway API documentation](https://gateway-api.sigs.k8s.io/)
- [NGINX Gateway Fabric](https://github.com/nginx/nginx-gateway-fabric)
