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


## 9. AWS EC2 Security Group Configuration

The kubeadm cluster runs on three EC2 instances and uses two security groups:

| Security group | Security group ID | Attached to |
|---|---|---|
| Master-Node | `sg-0c571ab3e3a2fa009` | Control-plane instance |
| Worker-Node | `sg-043073addb8bb2aba` | Worker instances |

The following tables document the inbound rules supplied for this project. Private-subnet rules use the VPC CIDR `172.31.0.0/16`, unless a security-group reference is shown.

### 9.1 Worker-Node security group

| Type | Protocol | Port | Source | Purpose / notes |
|---|---|---:|---|---|
| Custom TCP | TCP | 5473 | `172.31.0.0/16` | Calico Typha secure communication, if Typha is deployed/configured |
| Custom TCP | TCP | 10256 | `172.31.0.0/16` | kube-proxy health-check port, where enabled |
| Custom TCP | TCP | 30000–32767 | `172.31.0.0/16` | Kubernetes NodePort range |
| Custom UDP | UDP | 30000–32767 | `172.31.0.0/16` | UDP NodePort range |
| Custom TCP | TCP | 32514 | `0.0.0.0/0` | Project NGINX Gateway NodePort |
| Custom TCP | TCP | 10250 | `172.31.0.0/16` | Kubelet API / node management |
| Custom UDP | UDP | 4789 | `172.31.0.0/16` | Calico VXLAN overlay traffic |
| SSH | TCP | 22 | `106.206.104.27/32` | Administrative SSH access |
| Custom TCP | TCP | 179 | `172.31.0.0/16` | Calico BGP, only if BGP mode is used |
| Custom TCP | TCP | 9153 | `172.31.0.0/16` | Component metrics endpoint, if enabled |
| All ICMP - IPv4 | ICMP | All | Worker-Node SG (`sg-043073addb8bb2aba`) | Node-to-node ICMP |
| All ICMP - IPv4 | ICMP | All | Master-Node SG (`sg-0c571ab3e3a2fa009`) | Worker-to-control-plane ICMP |

### 9.2 Master-Node security group

| Type | Protocol | Port | Source | Purpose / notes |
|---|---|---:|---|---|
| Custom UDP | UDP | 4789 | Worker-Node SG (`sg-043073addb8bb2aba`) | Calico VXLAN from workers |
| All ICMP - IPv4 | ICMP | All | Master-Node SG (`sg-0c571ab3e3a2fa009`) | Control-plane ICMP |
| All ICMP - IPv4 | ICMP | All | Worker-Node SG (`sg-043073addb8bb2aba`) | Worker-to-control-plane ICMP |
| Custom TCP | TCP | 6443 | `172.31.0.0/16` | Kubernetes API server |
| Custom TCP | TCP | 10259 | `172.31.0.0/16` | kube-scheduler secure endpoint |
| Custom TCP | TCP | 10257 | `172.31.0.0/16` | kube-controller-manager secure endpoint |
| SSH | TCP | 22 | `0.0.0.0/0` | Administrative SSH; **currently open to all IPv4 sources** |
| Custom TCP | TCP | 2379–2380 | `172.31.0.0/16` | etcd client and peer communication |
| HTTP | TCP | 80 | Default security group (`sg-04e2557b5e296a1de`) | HTTP access from instances using the default SG |
| Custom TCP | TCP | 179 | `172.31.0.0/16` | Calico BGP, only if BGP mode is used |
| Custom TCP | TCP | 10250 | Master-Node SG (`sg-0c571ab3e3a2fa009`) | Kubelet API / node management |
| Custom TCP | TCP | 5473 | `172.31.0.0/16` | Calico Typha secure communication, if Typha is deployed/configured |
| Custom TCP | TCP | 9153 | `172.31.0.0/16` | Component metrics endpoint, if enabled |

### 9.3 Application traffic through the Gateway NodePort

The NGINX Gateway Fabric Service is exposed using NodePort TCP `32514`. The worker security group contains both the general NodePort range rule for private VPC traffic and a separate rule for TCP `32514` from `0.0.0.0/0`.

The project traffic path is:

```text
External client
    |
    | TCP 32514
    v
Worker EC2 NodePort
    |
    v
NGINX Gateway Fabric
    |
    +---- HTTPRoute /      --> Frontend Service
    |
    +---- HTTPRoute /api   --> Backend Service
                                  |
                                  v
                               MongoDB
```

No AWS Application Load Balancer was deployed for this project. The Gateway is reached through the NodePort.

### 9.4 Security review and operational notes

- **Restrict Master-Node SSH:** the supplied Master-Node rule allows TCP 22 from `0.0.0.0/0`. For safer administration, change the source to the administrator's trusted public IP in CIDR `/32` form. The Worker-Node SSH rule is already restricted to `106.206.104.27/32`; confirm that this address is still the intended administrator IP before relying on it.
- **Restrict public NodePort access where possible:** the Worker-Node TCP 32514 rule currently allows `0.0.0.0/0`. Limit it to trusted client IP ranges if public access from everywhere is not required. A suitably configured load balancer or reverse proxy is a more controlled public entry point for a production deployment.
- **Calico mode matters:** this cluster's documented Calico dataplane uses VXLAN with encapsulation set to Always, so UDP 4789 between nodes is the essential overlay rule. TCP 179 is used for BGP peering and is not required merely because Calico is installed in VXLAN mode.
- **Optional component ports:** TCP 5473 is relevant when Calico Typha is used; TCP 9153 and TCP 10256 depend on the deployed components and enabled metrics/health-check configuration. Verify actual component configuration before removing or retaining these rules.
- **NodePort range:** the Kubernetes default NodePort range is TCP/UDP 30000–32767. The project uses TCP 32514 specifically. Do not expose the entire range publicly unless there is a clear requirement.
- **Control-plane access:** TCP 6443 is allowed from the VPC CIDR for cluster API communication. Restrict administrative API access further if the operational model permits.
- **Stateful rules:** EC2 security groups are stateful, so response traffic for permitted connections is automatically allowed.
- **Outbound rules:** this section records the inbound rules supplied for the Master-Node and Worker-Node security groups. Their outbound rules were not provided and have not been independently verified; inspect the AWS console before documenting them.
- **Rule IDs:** AWS rule IDs were supplied during review but are omitted from these summary tables because rule IDs can change when rules are recreated. The security group IDs and configured ports/sources above identify the documented configuration.

To inspect the effective rules in AWS, open **EC2 → Security Groups**, select each security group ID above, and review both **Inbound rules** and **Outbound rules**. After any security-group change, validate node readiness, CNI connectivity and application access:

```bash
kubectl get nodes -o wide
kubectl get pods -A -o wide
kubectl get svc -n nginx-gateway
kubectl get gateway,httproute -A
```
