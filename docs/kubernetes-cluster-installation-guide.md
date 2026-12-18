# Kubernetes Cluster Installation Guide — Project Configuration

This Markdown companion records the cluster configuration and project-specific final values from the supplied installation document. Follow official installation documentation for repository setup and package commands, and verify current version-specific instructions before rebuilding.

## 1. Cluster topology

| EC2 instance | Hostname | Role |
|---|---|---|
| EC2 1 | master | Control plane |
| EC2 2 | worker-node-1 | Worker |
| EC2 3 | worker-node-2 | Worker |

Project-final inventory: Kubernetes v1.37.4, Ubuntu 26.04.1 LTS, containerd 2.4.3 and Calico CNI.

## 2. Validate prerequisites on every node

Check OS, kernel, runtime and connectivity before joining nodes:

```bash
cat /etc/os-release
uname -r
containerd --version
sudo systemctl status containerd
```

Confirm that nodes can reach one another over the required private network and that EC2 security rules permit required cluster traffic. Keep SSH restricted to trusted client addresses.

## 3. Kubernetes node verification

After control-plane initialization and worker joins, verify:

```bash
kubectl get nodes -o wide
kubectl version
kubectl get pods -n kube-system -o wide
```

The project cluster used kubeadm with one control-plane node and two workers. The final documented runtime was containerd 2.4.3; an earlier snapshot recorded 2.4.2, before the upgrade.

## 4. Calico networking

The project used Calico in VXLAN mode with encapsulation set to Always. VXLAN uses UDP destination port 4789 between nodes. Ensure EC2 source/destination checks are disabled for instances participating in this overlay and that the relevant node-to-node security rules permit the traffic.

Validate node and Pod networking rather than assuming that Running Pods prove cross-node connectivity:

```bash
kubectl get pods -n kube-system -o wide
kubectl get nodes -o wide
kubectl get ippools.crd.projectcalico.org -o yaml
```

## 5. Gateway API and NGINX Gateway Fabric

The full project-specific procedure is in [Gateway API installation guide](gateway-api-installation-guide.md).

At a high level:

1. Install the Gateway API standard CRDs matched to NGINX Gateway Fabric v2.9.2.
2. Wait for the Gateway API CRDs to become Established.
3. Install NGINX Gateway Fabric v2.9.2 with Helm and NodePort exposure.
4. Verify GatewayClass `nginx`.
5. Create Gateway `nginx-gateway` with HTTP listener `http` on port 80.
6. Configure the Helm-managed frontend and backend HTTPRoutes in `contact-app-helm-lab`.
7. Verify route status conditions and test through the actual NodePort.

The recorded external NodePort is TCP 32514. No AWS ALB was deployed.

## 6. Project-final version matrix

| Component | Earlier/reference value | Project-final value |
|---|---|---|
| Kubernetes | v1.37.4 | v1.37.4 |
| Ubuntu | Ubuntu-based EC2 nodes | Ubuntu 26.04.1 LTS |
| containerd | 2.4.2 | 2.4.3 |
| Calico dataplane | VXLAN configuration | VXLAN Always, UDP 4789 |
| Gateway controller | Not included in original guide | NGINX Gateway Fabric v2.9.2 |
| Gateway API | Not included in original guide | Standard CRDs compatible with NGF v2.9.2 |
| External access | Generic NodePort range | NodePort TCP 32514; no ALB |
| Helm | Application chart | Helm v4.3.0; release contact-helm |

## 7. Operational notes

- MongoDB in the Helm namespace uses a 5Gi local PV/PVC on worker-node-2.
- The original application in namespace `contact-app` and Helm deployment in `contact-app-helm-lab` are separate. Do not delete the original namespace or its MongoDB storage during Helm lab cleanup.
- Worker-node-1 hosts frontend workloads; worker-node-2 hosts backend and MongoDB.
- The backend process listens on container port 5000; the backend Service exposes port 80.
- Do not copy `admin.conf` to worker nodes or distribute it for routine use. It grants cluster-admin privileges.
- Do not publish passwords, tokens, private keys, Kubernetes Secret values or unrestricted security-group rules.

## 8. Official references

- [Kubernetes documentation](https://kubernetes.io/docs/)
- [Kubernetes releases](https://kubernetes.io/releases/)
- [containerd releases](https://github.com/containerd/containerd/releases)
- [Calico documentation](https://docs.tigera.io/calico/latest/)
- [NGINX Gateway Fabric v2.9.2 Helm installation](https://docs.f5.com/nginx-gateway-fabric/2/install/helm/)
- [NGINX Gateway Fabric v2.9.2 manifest installation](https://docs.f5.com/nginx-gateway-fabric/2/install/manifests/open-source/)
- [Gateway API CRD management](https://gateway-api.sigs.k8s.io/guides/crd-management/)
