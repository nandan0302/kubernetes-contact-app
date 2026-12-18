# Screenshot evidence

These screenshots are selected from the supplied project documentation and arranged by topic.

| Folder | Screenshot | Evidence |
|---|---|---|
| `architecture/` | `kubernetes-contact-app-architecture.png` | Final architecture and NodePort-based traffic path. |
| `screenshots/cluster/` | `01-kubernetes-nodes-ready.jpeg` | Three-node Kubernetes inventory and runtime versions. |
| `screenshots/application/` | `01-application-pods-running.jpeg` | Application Pod status and placement. |
| `screenshots/application/` | `02-contact-form-success.png` | Successful contact form submission. |
| `screenshots/application/` | `03-backend-health-check.jpeg` | Backend health endpoint returns HTTP 200. |
| `screenshots/application/` | `04-backend-mongodb-connection.jpeg` | Backend startup and MongoDB connection logs. |
| `screenshots/helm/` | `01-helm-chart-structure.jpeg` | Helm chart directory and templates. |
| `screenshots/helm/` | `02-helm-release-deployed.jpeg` | Helm release deployed at revision 2. |
| `screenshots/helm/` | `03-helm-release-history.jpeg` | Helm revision history. |
| `screenshots/gateway-api/` | `01-gatewayclass-and-gateway.jpeg` | GatewayClass and Gateway status. |
| `screenshots/gateway-api/` | `02-httproutes-configured.jpeg` | Frontend and backend HTTPRoutes. |
| `screenshots/storage/` | `01-mongodb-pvc-bound-and-helm-status.jpeg` | Bound 5Gi PVC and Helm resources. |
| `screenshots/storage/` | `02-mongodb-contact-records.jpeg` | MongoDB persisted contact records; sample email addresses are masked. |

Only final-state evidence is included. Historical troubleshooting captures and duplicate/older non-Helm deployment screenshots are excluded. Do not add Kubernetes Secrets, credentials, private keys, public IPs, or unrestricted security-group screenshots.
