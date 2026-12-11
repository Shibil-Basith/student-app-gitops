# TaskFlow – Kubernetes and GitOps Repository

This repository contains the Kubernetes manifests and Argo CD Application for the TaskFlow application. The application source, Dockerfile, Jenkinsfile, and SonarQube scanner configuration are maintained in the separate [`TaskFlow`](https://github.com/Shibil-Basith/TaskFlow) repository.

**Application namespace:** `taskflow`  
**Deployment / Service / Ingress:** `taskflow`  
**Docker image:** `shibilbasith11/taskflow`  
**Application repository:** `https://github.com/Shibil-Basith/TaskFlow.git`

## 1. What is deployed

- Three TaskFlow application replicas.
- ClusterIP Service on port 80, forwarding to container port 5000.
- NGINX Ingress for browser access.
- ConfigMap for the RDS endpoint and non-secret database settings.
- Kubernetes Secret for the RDS username and password (created outside Git).
- Liveness, startup, and database-readiness probes.
- ServiceMonitor for Prometheus Operator.
- Argo CD Application with automated sync, prune, and self-heal.

## 2. Repository structure

```text
student-app-gitops/
├── argocd/
│   └── application.yaml
├── base/
│   ├── configmap.yaml
│   ├── deployment.yaml
│   ├── ingress.yaml
│   ├── kustomization.yaml
│   ├── namespace.yaml
│   ├── servicemonitor.yaml
│   └── service.yaml
└── README.md
```

The real database Secret is deliberately not stored in this repository. `base/secret.yaml` is not required; create the Secret directly in Kubernetes as described below.

## 3. Prerequisites

The learner should already know how to create an EC2 instance and connect to it. Before continuing, have these items ready:

1. A working Kubernetes cluster and `kubectl` configured to access it.
2. Argo CD installed in the cluster, normally in namespace `argocd`.
3. NGINX Ingress Controller installed with IngressClass `nginx`.
4. A Docker image already pushed to Docker Hub by a successful Jenkins pipeline. The expected image is `shibilbasith11/taskflow:<build>-<commit>`.
5. Amazon RDS PostgreSQL reachable from the Kubernetes worker nodes / pod network.
6. Prometheus Operator installed if you want the ServiceMonitor resource to be accepted and scraped (for example, kube-prometheus-stack).
7. GitHub access to `https://github.com/Shibil-Basith/student-app-gitops.git`. If the repository is private, configure repository credentials in Argo CD before creating the Application.

Check cluster access:

```bash
kubectl get nodes
kubectl get pods -n argocd
kubectl get pods -n ingress-nginx
```

The namespace for NGINX Ingress may differ in your cluster. Use the namespace where you installed it.

## 4. Configure the RDS endpoint

Edit `base/configmap.yaml` before deploying:

```yaml
data:
  DB_HOST: "your-rds-instance.xxxxxx.ap-south-1.rds.amazonaws.com"
  DB_PORT: "5432"
  DB_NAME: "taskflow"
  DB_SSLMODE: "require"
  AUTO_CREATE_DB: "true"
```

Use the endpoint hostname only. Do not add `https://` or a port to `DB_HOST`. Set `DB_NAME` to the database that exists in RDS. Commit and push this ConfigMap change to the GitOps repository.

### RDS security group and network

- Allow inbound TCP `5432` to RDS from the Kubernetes worker-node security group or the exact network source used by your cluster.
- Keep RDS private. Do not allow `0.0.0.0/0` for PostgreSQL.
- Ensure the cluster nodes can route to the RDS VPC/subnet and resolve the RDS endpoint.
- The database and user must exist. The user must have permission to create the initial `tasks` table.
- The application uses PostgreSQL SSL mode `require` by default through `DB_SSLMODE`.

## 5. Create the Kubernetes Secret

Do this before Argo CD deploys the application. Never commit the real username or password to Git.

```bash
kubectl create namespace taskflow

kubectl -n taskflow create secret generic taskflow-secret \
  --from-literal=DB_USER='YOUR_RDS_USERNAME' \
  --from-literal=DB_PASSWORD='YOUR_RDS_PASSWORD'
```

Replace both values with the RDS database credentials. Keep the password private; do not paste it into a public terminal recording or commit it to GitHub.

Verify that the Secret exists without printing its values:

```bash
kubectl get secret taskflow-secret -n taskflow
```

If you need to change the credentials later, delete and recreate the Secret or use `kubectl create secret ... --dry-run=client -o yaml | kubectl apply -f -` with your values kept private. For a production setup, use AWS Secrets Manager with External Secrets Operator or another approved secret-management solution.

## 6. Run the application CI pipeline first

The GitOps Deployment initially references `shibilbasith11/taskflow:latest` so the manifest is valid before the first build. The Jenkins pipeline builds and scans a unique image tag, pushes it to Docker Hub only after the Trivy scan succeeds, and updates the Deployment manifest to that unique tag.

Follow the Jenkins setup instructions in the TaskFlow application repository README. Run the Jenkins pipeline and confirm that it:

1. Builds the Docker image.
2. Passes the Trivy scan.
3. Pushes the versioned image to Docker Hub.
4. Commits a new versioned image tag to `base/deployment.yaml` in this repository.

Confirm the latest GitOps commit contains a real image tag before creating the Argo CD Application:

```bash
grep 'image:' base/deployment.yaml
```

## 7. Configure browser access (Ingress)

Edit `base/ingress.yaml` and replace `taskflow.example.com` with the DNS hostname you control, for example `taskflow.yourdomain.com`.

Create or update a DNS A record pointing that hostname to the external IP address of your NGINX Ingress Controller / load balancer. Find the ingress address with:

```bash
kubectl get svc -n ingress-nginx
kubectl get ingress -A
```

For a lab without a domain name, you can test using the Ingress controller's external IP and a Host header:

```bash
curl -H 'Host: taskflow.example.com' http://YOUR_INGRESS_EXTERNAL_IP/
```

The included Ingress is HTTP-only to make the first deployment straightforward. For HTTPS, configure cert-manager or create a TLS Secret and add a `tls` section to `base/ingress.yaml`. Then enable the NGINX SSL redirect annotation. Do not reference a TLS Secret that has not been created.

## 8. Deploy with Argo CD

Make sure the Secret exists, the ConfigMap has the real RDS endpoint, the Ingress host is configured, and Jenkins has pushed an image tag to the Deployment manifest.

If the GitOps repository is public, apply the Argo CD Application:

```bash
kubectl apply -f argocd/application.yaml
```

If it is private, first add the repository credentials in Argo CD, then apply the Application. Argo CD watches the `base/` directory on the `main` branch and automatically synchronizes changes.

Check the Application and resources:

```bash
kubectl get applications -n argocd
kubectl get all -n taskflow
kubectl get ingress -n taskflow
kubectl describe application taskflow -n argocd
```

If you want to use the Argo CD UI, open the Argo CD server using your configured access method and check the `taskflow` Application. The expected state is **Synced** and **Healthy**.

## 9. Validate the application

```bash
kubectl get pods -n taskflow -w
kubectl rollout status deployment/taskflow -n taskflow
kubectl logs -n taskflow deployment/taskflow
kubectl get svc,ingress -n taskflow
```

Open the DNS hostname configured in the Ingress. Create a task, mark it complete, refresh the browser, and confirm that the task remains. Persistence after refresh confirms that the data is being stored in PostgreSQL rather than only in browser memory.

Test the application endpoints through the Ingress hostname:

```bash
curl http://taskflow.yourdomain.com/healthz
curl http://taskflow.yourdomain.com/readyz
curl http://taskflow.yourdomain.com/tasks
curl http://taskflow.yourdomain.com/metrics
```

`/readyz` should return HTTP 200 and `{"status":"ready","database":"connected"}` when the database is reachable.

## 10. Prometheus monitoring

`base/servicemonitor.yaml` tells Prometheus Operator to scrape the TaskFlow `/metrics` endpoint every 30 seconds.

Requirements:

- Prometheus Operator CRDs must already be installed.
- The ServiceMonitor selector label `release: kube-prometheus-stack` must match the Prometheus installation's ServiceMonitor selector.
- The ServiceMonitor is created in namespace `monitoring`; that namespace must exist. The target application Service is in namespace `taskflow`.

Check the resource:

```bash
kubectl get servicemonitor -n monitoring
kubectl describe servicemonitor taskflow -n monitoring
```

If you do not have Prometheus Operator installed, remove `- servicemonitor.yaml` from `base/kustomization.yaml` before syncing. Install the monitoring stack first if you want this resource included.

## 11. How GitOps updates work

After a successful Jenkins run, Jenkins changes only the image tag in `base/deployment.yaml` and pushes a commit to GitHub. Argo CD detects the Git change and applies the new desired state. Kubernetes performs a rolling update according to the Deployment strategy.

Jenkins does not connect to the Kubernetes API and does not execute `kubectl apply`. Git is the source of truth for the deployed image version.

To deploy a new application version:

1. Make and test a code change in the `TaskFlow` repository.
2. Commit and push the code to GitHub.
3. Wait for Jenkins to build, scan, and push the image.
4. Confirm Jenkins committed the new image tag to this GitOps repository.
5. Confirm Argo CD synchronized the commit and Kubernetes completed the rollout.

## 12. Troubleshooting

| Problem | Checks |
|---|---|
| Pods show `CreateContainerConfigError` | Confirm `taskflow-secret` exists in namespace `taskflow` and contains keys `DB_USER` and `DB_PASSWORD`. |
| Pods show `ImagePullBackOff` | Confirm the image tag in `base/deployment.yaml` exists in Docker Hub and is publicly pullable, or configure image-pull credentials. |
| Pods are not Ready | Check RDS endpoint, credentials, security group, routing, DB name, and `/readyz` logs. |
| Pods show `CrashLoopBackOff` | Run `kubectl logs -n taskflow deployment/taskflow` and inspect the database connection error. |
| Ingress has no address | Check NGINX Ingress Controller Service and external load balancer. |
| Ingress returns 404 | Check the Ingress host, DNS/Host header, IngressClass `nginx`, and Service name/port. |
| Argo CD reports comparison or sync errors | Check repository URL, branch `main`, path `base`, credentials, YAML validity, and whether the ServiceMonitor CRD exists. |
| ServiceMonitor is not discovered | Check Prometheus Operator, selector labels, namespace selector, and monitoring namespace. |

Useful commands:

```bash
kubectl get pods -n taskflow
kubectl describe deployment taskflow -n taskflow
kubectl describe pod -n taskflow -l app=taskflow
kubectl logs -n taskflow deployment/taskflow --all-pods=true
kubectl get events -n taskflow --sort-by=.lastTimestamp
kubectl get applications -n argocd
```

## 13. Important security and operations notes

- Never commit real database credentials or a populated Secret manifest.
- Do not expose RDS publicly. Permit database access only from the required cluster network source.
- Keep GitHub and Docker Hub tokens in Jenkins Credentials / Argo CD repository credentials.
- The demo enables `AUTO_CREATE_DB=true` to create the first table automatically. Use database migrations for production schema changes.
- Three application replicas share the same RDS database. Do not use container-local storage for task data.
- `kubectl delete namespace taskflow` removes the application resources and the Kubernetes Secret, but does not delete the external RDS database.
