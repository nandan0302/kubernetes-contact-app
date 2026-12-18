# Gateway API and NGINX Gateway Fabric Installation

This guide adds Gateway API to the existing kubeadm Contact App cluster. It records the project-specific installation and routing configuration.

## 1. Environment and prerequisites

Project-final environment:

- Kubernetes v1.37.4
- Ubuntu 26.04.1 LTS
- containerd 2.4.3
- Calico CNI
- Helm v4.3.0
- NGINX Gateway Fabric v2.9.2
- Application namespace: `contact-app-helm-lab`
- Gateway namespace: `nginx-gateway`

Gateway API defines GatewayClass, Gateway and HTTPRoute resources. A controller such as NGINX Gateway Fabric must be installed to implement them.

Before changing anything, inspect the existing cluster:

```bash
kubectl get nodes -o wide
kubectl get pods -A
kubectl get crd | grep gateway.networking.k8s.io
helm list -A
```

Do not reinstall CRDs or the controller blindly on an already configured cluster.

## 2. Install Gateway API standard CRDs

The CRDs must be installed before Kubernetes can accept Gateway API custom resources. Use the bundle version matched to NGINX Gateway Fabric v2.9.2:

```bash
kubectl kustomize "https://github.com/nginx/nginx-gateway-fabric/config/crd/gateway-api/standard?ref=v2.9.2" | kubectl apply -f -
```

Wait for the key CRDs to become Established:

```bash
kubectl wait --for=condition=Established --timeout=60s crd/gatewayclasses.gateway.networking.k8s.io
kubectl wait --for=condition=Established --timeout=60s crd/gateways.gateway.networking.k8s.io
kubectl wait --for=condition=Established --timeout=60s crd/httproutes.gateway.networking.k8s.io
```

Verify:

```bash
kubectl get crd | grep gateway.networking.k8s.io
```

**Project note:** The Gateway API CRDs were already present when this cluster reached the Gateway integration stage. The above is the reproducible installation step for a fresh cluster.

## 3. Install NGINX Gateway Fabric

Install the pinned controller chart with NodePort service exposure:

```bash
helm install nginx-gateway oci://ghcr.io/nginx/charts/nginx-gateway-fabric \
  --version 2.9.2 \
  --namespace nginx-gateway \
  --create-namespace \
  --set nginx.service.type=NodePort
```

If the release already exists, inspect it rather than running install again:

```bash
helm list -n nginx-gateway
helm status nginx-gateway -n nginx-gateway
kubectl get pods -n nginx-gateway -o wide
kubectl get svc -n nginx-gateway
```

The controller reconciles Gateway API resources. The NGINX data plane receives the application traffic. Verify both controller health and the data-plane Service.

## 4. Verify GatewayClass

NGINX Gateway Fabric creates the GatewayClass named `nginx`:

```bash
kubectl get gatewayclass
kubectl describe gatewayclass nginx
```

The expected controller name is:

```text
gateway.nginx.org/nginx-gateway-controller
```

Confirm the GatewayClass reports `Accepted=True`.

## 5. Create the Gateway

The project Gateway is named `nginx-gateway` in namespace `nginx-gateway`. It exposes HTTP on port 80 and permits routes from the application namespace.

Save as `gateway.yaml`:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: nginx-gateway
  namespace: nginx-gateway
spec:
  gatewayClassName: nginx
  listeners:
    - name: http
      protocol: HTTP
      port: 80
      allowedRoutes:
        namespaces:
          from: All
```

Apply and inspect:

```bash
kubectl apply -f gateway.yaml
kubectl get gateway -n nginx-gateway
kubectl describe gateway nginx-gateway -n nginx-gateway
```

Check listener conditions such as `Accepted=True`, `Programmed=True` and `ResolvedRefs=True`. Also inspect attached route counts.

## 6. Configure application HTTPRoutes with Helm

The Helm-managed application runs in `contact-app-helm-lab`. Its release is `contact-helm`. The Gateway lives in a different namespace, so each HTTPRoute references it using a cross-namespace parentRef.

Project route intent:

| Route | Hostname | Path prefix | Backend Service | Service port |
|---|---|---|---|---|
| Frontend | contact-helm.local | / | contact-helm-contact-app-frontend | 80 |
| Backend | contact-helm.local | /api | contact-helm-contact-app-backend | 80 |

The backend Service maps Service port 80 to container targetPort 5000. The HTTPRoute references Service port 80, not container port 5000.

The chart contains route templates and values. Make route changes in the Helm chart, not by manually editing generated resources.

Example upgrade after reviewing the chart values:

```bash
helm upgrade contact-helm . -n contact-app-helm-lab --reuse-values \
  --set gateway.enabled=true \
  --set-string gateway.hostname=contact-helm.local
```

Inspect generated routes:

```bash
kubectl get httproutes -n contact-app-helm-lab
kubectl describe httproute contact-helm-contact-app-frontend -n contact-app-helm-lab
kubectl describe httproute contact-helm-contact-app-backend -n contact-app-helm-lab
```

For each route, inspect `status.parents.conditions`. Confirm `Accepted=True` and `ResolvedRefs=True`, and verify that the parentRef points to `nginx-gateway` in namespace `nginx-gateway`.

## 7. Verify NodePort and traffic

Inspect the actual data-plane Service and NodePort rather than assuming values:

```bash
kubectl get svc nginx-gateway-nginx -n nginx-gateway -o wide
```

The project-final external entry used NodePort TCP **32514**. Permit that port only from the intended client source in the EC2 Security Group. The Gateway listener port 80 is the in-cluster listener; NodePort 32514 is the external entry.

Test with a reachable EC2 node IP and the required Host header:

```bash
curl -i -H 'Host: contact-helm.local' http://<NODE_IP>:32514/
curl -i -H 'Host: contact-helm.local' http://<NODE_IP>:32514/health
curl -i -H 'Host: contact-helm.local' http://<NODE_IP>:32514/api/contacts
```

Expected behavior: `/` reaches the frontend; `/health` and `/api/contacts` reach the backend according to the configured route matches. Use POST only when intentionally creating test data.

The hostname `contact-helm.local` is not public DNS. Configure a temporary hosts-file entry or equivalent local name resolution for client testing.

## 8. Troubleshooting checklist

- Gateway API CRDs are Established and compatible with NGF v2.9.2.
- NGINX Gateway Fabric controller Pod is Running and Deployment is Available.
- GatewayClass `nginx` reports `Accepted=True`.
- Gateway listener `http` reports accepted/programmed/resolved conditions.
- HTTPRoute parentRefs use Gateway `nginx-gateway`, namespace `nginx-gateway`, section `http`.
- HTTPRoute hostname exactly matches `contact-helm.local`.
- Frontend and backend Services exist in `contact-app-helm-lab`.
- Backend HTTPRoute references Service port 80 (targetPort 5000).
- NodePort Service exposes the expected port and the EC2 Security Group permits TCP 32514 from the test client.

Useful diagnostics:

```bash
kubectl get pods -n nginx-gateway -o wide
kubectl logs -n nginx-gateway deployment/<CONTROLLER_DEPLOYMENT> --tail=100
kubectl describe gateway nginx-gateway -n nginx-gateway
kubectl describe httproute <HTTPROUTE_NAME> -n contact-app-helm-lab
kubectl get events -A --sort-by=.metadata.creationTimestamp
kubectl get endpointslices -n contact-app-helm-lab
```

Do not restart controllers or control-plane components without first checking events, status conditions and logs. A Programmed Gateway does not by itself prove that each HTTPRoute is accepted.

## 9. Project-specific limitations

- No AWS Application Load Balancer was deployed; traffic entered through NodePort 32514.
- The master node showed memory pressure and intermittent control-plane restarts during later troubleshooting. The captured low available memory is evidence of pressure, not proof of the root cause of every restart.
- MongoDB uses node-local storage on worker-node-2; it is not replicated or node-independent.
- The original non-Helm deployment in namespace `contact-app` is separate from the Helm-managed `contact-app-helm-lab`. Keep their resources and storage distinct.

## Official references

- [NGINX Gateway Fabric v2.9.2 Helm installation](https://docs.f5.com/nginx-gateway-fabric/2/install/helm/)
- [NGINX Gateway Fabric v2.9.2 manifest installation](https://docs.f5.com/nginx-gateway-fabric/2/install/manifests/open-source/)
- [NGINX Gateway Fabric releases](https://github.com/nginx/nginx-gateway-fabric)
- [Gateway API getting started](https://gateway-api.sigs.k8s.io/guides/getting-started/introduction/)
- [Gateway API CRD management](https://gateway-api.sigs.k8s.io/guides/crd-management/)
