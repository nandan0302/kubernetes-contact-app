# Architecture notes

## Logical components

- **Client:** accesses the application through an EC2 node's NodePort.
- **NGINX Gateway data plane:** receives HTTP traffic through NodePort TCP 32514 and listens inside the cluster on port 80.
- **Gateway API:** GatewayClass `nginx`, Gateway `nginx-gateway`, and two Helm-managed HTTPRoutes.
- **Frontend:** two replicas on worker-node-1.
- **Backend:** two replicas on worker-node-2. The Express process listens on container port 5000; its Kubernetes Service exposes port 80.
- **MongoDB:** one replica on worker-node-2, reached through its ClusterIP Service on port 27017.
- **Persistent storage:** 5Gi local PV/PVC backed by worker-node-2 local disk.

## Request flow

```mermaid
flowchart TD
    U[Browser / Client] -->|HTTP :32514| NP[EC2 NodePort Service]
    NP --> NG[NGINX Gateway data plane]
    NG --> GW[Gateway: nginx-gateway :80]
    GW -->|Path /| FS[Frontend Service :80]
    GW -->|Path /api| BS[Backend Service :80]
    BS -->|targetPort 5000| API[Express backend]
    API -->|MongoDB Service :27017| DB[(MongoDB)]
    DB --> PV[5Gi local PV / PVC]
```

```text
Browser / Client
      |
      | HTTP to EC2 node :32514
      v
NodePort Service (NGINX data plane)
      |
      | Gateway listener :80
      v
Gateway: nginx-gateway
      |
      +---- HTTPRoute path / ----> Frontend Service :80
      |
      +---- HTTPRoute path /api -> Backend Service :80 -> container :5000
                                                    |
                                                    | MongoDB Service :27017
                                                    v
                                                 MongoDB
                                                    |
                                                    v
                                           5Gi local PV/PVC
```

## Namespaces

| Namespace | Responsibility |
|---|---|
| nginx-gateway | NGINX Gateway Fabric controller/data plane and Gateway |
| contact-app-helm-lab | Helm-managed frontend, backend, MongoDB, Services, PVC and HTTPRoutes |
| contact-app | Separate earlier non-Helm deployment; do not conflate with Helm lab |

## Boundaries

- The cluster is self-managed kubeadm on EC2, not EKS.
- No AWS ALB is part of this implementation.
- MongoDB local storage is tied to worker-node-2 and is not high-availability storage.
- Captured validation supports backend health and database Create/Read checks, not full CRUD.
