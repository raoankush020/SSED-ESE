# Online Food Ordering System — Kubernetes Deployment & Monitoring (ESE Set B)

## 1. Project Overview

This repository contains the containerized, Kubernetes-deployed, and monitored implementation of the **Online Food Ordering System (Campus Eats)** for the **SSED (AI316B) ESE Set B** practical examination.

Customers can browse the demo food menu (`/api/menu`), place demo orders (`/api/orders`), and verify backend service health (`/health`), while Prometheus, `kube-state-metrics`, and Grafana continuously collect and visualize API throughput, p95 latency, 5xx error rates, and pod readiness.

---

## 2. Technology Stack

| Layer | Technology | Details |
|---|---|---|
| **Frontend** | Angular 18 + Nginx 1.27 | Standalone Angular SPA (`food-ui`) served via Nginx with reverse proxy for `/api/` and `/actuator/` |
| **Backend** | Java 17 + Spring Boot 3.3.5 | REST API (`/api/menu`, `/api/orders`, `/health`), Spring Boot Actuator, Micrometer Prometheus registry |
| **Database** | MySQL 8.0 | Persistent storage via Kubernetes `PersistentVolumeClaim` (`mysql-pvc`), internal `ClusterIP` only |
| **Containerization** | Docker + Docker Compose | Multi-stage Dockerfiles for Angular and Spring Boot; `docker-compose.yml` for local stack testing |
| **Orchestration** | Kubernetes | Namespace `food-ordering`, Deployments, Services, ConfigMap, Secret, PVC, NodePort, and Ingress |
| **Monitoring** | Prometheus + kube-state-metrics + Grafana | Scrapes `/actuator/prometheus` and cluster pod metrics; provisions dashboard and latency alert rule |

---

## 3. Prerequisites

- **Docker Desktop** (or Docker Engine + Docker Compose)
- **Kubernetes cluster** (Docker Desktop Kubernetes, Minikube, or Kind)
- **kubectl** CLI (`v1.28+`)
- Optional local build tools: **Java 17**, **Maven 3.9+**, **Node.js 20+ / npm**
- **Docker Hub account** (for pushing images)

---

## 4. Docker Image Build Commands

Your Docker Hub username is configured as `raoankush020` in `k8s/05-backend.yaml`, `k8s/06-frontend.yaml`, and `docker-compose.yml`.

### Build Backend and Frontend Images

```powershell
# Build Spring Boot backend image (multi-stage Maven -> JRE 17 Alpine)
docker build -t raoankush020/food-ordering-backend:latest ./backend

# Build Angular frontend image (multi-stage Node 20 -> Nginx Alpine)
docker build -t raoankush020/food-ordering-frontend:latest ./frontend

# Verify built images
docker images | Select-String "food-ordering"
```

### Optional Local Verification with Docker Compose

```powershell
Copy-Item .env.example .env
docker compose up -d --build
docker compose ps
```

- Local Frontend URL: `http://localhost:4200`
- Local Backend Health URL: `http://localhost:8080/health`
- Local Prometheus Metrics URL: `http://localhost:8080/actuator/prometheus`

---

## 5. Docker Hub Push Commands

```powershell
# Authenticate with Docker Hub
docker login

# Push tagged images
docker push raoankush020/food-ordering-backend:latest
docker push raoankush020/food-ordering-frontend:latest
```

---

## 6. Kubernetes Deployment Commands

All application manifests live in `k8s/` and target the `food-ordering` namespace.

```powershell
# Apply application manifests in order
kubectl apply -f k8s/00-namespace.yaml
kubectl apply -f k8s/01-configmap.yaml
kubectl apply -f k8s/02-secret.yaml
kubectl apply -f k8s/03-database-pvc.yaml
kubectl apply -f k8s/04-database.yaml
kubectl apply -f k8s/05-backend.yaml
kubectl apply -f k8s/06-frontend.yaml
kubectl apply -f k8s/07-ingress.yaml
```

> **Note for Minikube / Kind:**
> - On Minikube, load local images if not pulling from Docker Hub: `minikube image load raoankush020/food-ordering-backend:latest` and `minikube image load raoankush020/food-ordering-frontend:latest`.
> - On Kind: `kind load docker-image raoankush020/food-ordering-backend:latest` and `kind load docker-image raoankush020/food-ordering-frontend:latest`.

---

## 7. Port-Forward or Ingress Access URLs

| Access Method | Command / Resource | URL |
|---|---|---|
| **NodePort (Frontend)** | Service `frontend` (`nodePort: 30080`) | `http://localhost:30080` (or `http://<minikube-ip>:30080`) |
| **Ingress** | `k8s/07-ingress.yaml` (`food-ordering-ingress`) | `http://localhost/` (when Ingress controller is enabled) |
| **Port-Forward (Frontend)** | `kubectl port-forward -n food-ordering svc/frontend 8081:80` | `http://localhost:8081` |
| **Port-Forward (Backend)** | `kubectl port-forward -n food-ordering svc/backend 8080:8080` | `http://localhost:8080` |

---

## 8. Application Verification Commands

```powershell
# Check all resources in the food-ordering namespace
kubectl get all -n food-ordering
kubectl get pvc -n food-ordering
kubectl get ingress -n food-ordering
kubectl describe pods -n food-ordering
kubectl logs -n food-ordering deployment/backend

# Verify backend health, menu API, demo order submission, and Prometheus metrics
# (Assuming port-forward to frontend on 8081 or NodePort on 30080)
curl.exe -i http://localhost:30080/api/menu
curl.exe -i -X POST http://localhost:30080/api/orders -H "Content-Type: application/json" -d '{\"items\":[{\"id\":1,\"name\":\"Margherita Pizza\",\"price\":249}]}'

# Direct backend health & metrics check via port-forward
kubectl port-forward -n food-ordering svc/backend 8080:8080
curl.exe -i http://localhost:8080/health
curl.exe -s http://localhost:8080/actuator/prometheus | Select-String "http_server_requests_seconds"
```

---

## 9. Prometheus Configuration and Access URL

Prometheus configuration is stored in `monitoring/prometheus/prometheus.yml` and scrapes:
- `backend.food-ordering.svc.cluster.local:8080` at `/actuator/prometheus`
- `kube-state-metrics.monitoring.svc.cluster.local:8080` for Kubernetes pod/deployment readiness metrics
- `localhost:9090` for Prometheus self-monitoring

### Deploy Monitoring Stack (Prometheus + kube-state-metrics + Grafana)

```powershell
# Create monitoring namespace and RBAC + kube-state-metrics
kubectl apply -f monitoring/k8s/00-namespace.yaml
kubectl apply -f monitoring/k8s/01-kube-state-metrics.yaml

# Create ConfigMaps from source config files
kubectl create configmap prometheus-config -n monitoring --from-file=prometheus.yml=monitoring/prometheus/prometheus.yml --dry-run=client -o yaml | kubectl apply -f -
kubectl create configmap grafana-datasource -n monitoring --from-file=datasource.yml=monitoring/grafana/provisioning/datasources/datasource.yml --dry-run=client -o yaml | kubectl apply -f -
kubectl create configmap grafana-dashboards-provider -n monitoring --from-file=dashboard.yml=monitoring/grafana/provisioning/dashboards/dashboard.yml --dry-run=client -o yaml | kubectl apply -f -
kubectl create configmap grafana-alerting -n monitoring --from-file=alert-rules.yml=monitoring/grafana/provisioning/alerting/alert-rules.yml --dry-run=client -o yaml | kubectl apply -f -
kubectl create configmap grafana-dashboards -n monitoring --from-file=food-ordering-dashboard.json=monitoring/grafana/food-ordering-dashboard.json --dry-run=client -o yaml | kubectl apply -f -

# Deploy Prometheus and Grafana
kubectl apply -f monitoring/k8s/02-prometheus.yaml
kubectl apply -f monitoring/k8s/03-grafana.yaml

# Verify monitoring pods
kubectl get all -n monitoring
```

- **Prometheus URL (NodePort):** `http://localhost:30090`
- **Prometheus URL (Port-Forward):** `kubectl port-forward -n monitoring svc/prometheus 9090:9090` -> `http://localhost:9090`
- **Targets Page:** `http://localhost:30090/targets` (verify `food-ordering-backend` state is `UP`)

---

## 10. PromQL Queries and Explanations

Spring Boot 3.3.5 with `management.metrics.distribution.percentiles-histogram.http.server.requests=true` exposes standard Micrometer `http_server_requests_seconds_*` metrics at `/actuator/prometheus`.

### Query 1 — HTTP Request Rate
```promql
sum(rate(http_server_requests_seconds_count[5m]))
```
- **Explanation:** Computes the per-second rate of incoming HTTP requests over a 5-minute sliding window (`rate(...[5m])`) across all endpoints, HTTP methods, and status codes, then sums them (`sum(...)`) into total requests per second (`req/s`) handled by the backend.

### Query 2 — 95th Percentile HTTP Response Latency
```promql
histogram_quantile(0.95, sum by (le) (rate(http_server_requests_seconds_bucket[5m])))
```
- **Explanation:** Aggregates the per-second bucket increase rates across all backend instances grouped by histogram bucket upper bound `le`, then estimates the 95th percentile (`0.95`) response duration in seconds. This means 95% of HTTP requests completed faster than the returned value.

### Query 3 — HTTP 5xx Error Rate
```promql
sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m]))
```
- **Explanation:** Filters `http_server_requests_seconds_count` to HTTP status codes matching `5..` (500–599 server errors), computes the per-second error rate over 5 minutes, and sums across all endpoints to track server-side failures.

---

## 11. Grafana Access URL

- **Grafana URL (NodePort):** `http://localhost:30300`
- **Grafana URL (Port-Forward):** `kubectl port-forward -n monitoring svc/grafana 3000:3000` -> `http://localhost:3000`
- **Default Credentials:** Username `admin` / Password `admin`

---

## 12. Dashboard Setup and Import Instructions

The dashboard is automatically provisioned via `monitoring/grafana/provisioning/` when deploying Grafana, and is also exported in `monitoring/grafana/food-ordering-dashboard.json` for manual import:

1. Open Grafana and log in (`admin` / `admin`).
2. Confirm **Connections -> Data sources -> Prometheus** points to `http://prometheus.monitoring.svc.cluster.local:9090`.
3. To verify or import manually: go to **Dashboards -> New -> Import**, upload `monitoring/grafana/food-ordering-dashboard.json`, and select the `Prometheus` data source.
4. Open **Food Ordering Application Performance** (auto-refresh `10s`) containing four panels:
   - **HTTP Request Rate** (Time series, `req/s`)
   - **HTTP Response Latency (95th Percentile)** (Time series, `s`)
   - **HTTP 5xx Error Rate** (Time series, `req/s`)
   - **Backend Pod Availability / Readiness** (Stat panel using `kube_pod_status_ready` from `kube-state-metrics`)

---

## 13. Alert Configuration

The alert rule is defined in `monitoring/grafana/provisioning/alerting/alert-rules.yml`:

- **Rule Name:** `High API Response Latency`
- **Folder / Group:** `Food Ordering` / `food-ordering-alerts`
- **Evaluation Interval:** `30s`
- **Pending Period (`for`):** `2m` (must remain true for 2 consecutive minutes)
- **Queries & Condition:**
  - **Query A (p95 latency):** `histogram_quantile(0.95, sum by (le) (rate(http_server_requests_seconds_bucket[5m])))`
  - **Query B (minimum traffic):** `sum(rate(http_server_requests_seconds_count[5m]))`
  - **Expression C:** `($A > 1) && ($B > 0.01)` with `noDataState: OK`
- **False-Alert Prevention:** Combining `$B > 0.01` with `noDataState: OK` prevents false alerts when there is zero traffic or `histogram_quantile` evaluates to `NaN`/no data.

---

## 14. Troubleshooting Guide

| Symptom | Likely Cause | Fix |
|---|---|---|
| Backend pod `CrashLoopBackOff` / DB error | MySQL pod not ready or wrong secret/JDBC URL | Check `kubectl logs -n food-ordering deployment/mysql` and verify `SPRING_DATASOURCE_URL` includes `allowPublicKeyRetrieval=true&useSSL=false` |
| `ImagePullBackOff` on backend/frontend | Images only built locally or wrong registry tag | Set `imagePullPolicy: IfNotPresent` and load local images into Minikube/Kind, or push to Docker Hub |
| `mysql-pvc` stuck in `Pending` | Cluster has no default `StorageClass` | Run `kubectl get storageclass` and ensure a default provisioner exists (e.g., `hostpath` on Docker Desktop / `standard` on Minikube) |
| Frontend returns `502 Bad Gateway` on `/api/menu` | Backend Service `backend` not reachable on port `8080` | Run `kubectl get endpoints -n food-ordering backend` and check backend `/health` probe |
| Query 2 returns empty in Prometheus | Histogram buckets disabled in Spring Boot | Ensure `management.metrics.distribution.percentiles-histogram.http.server.requests=true` is in `application.properties` |
| Grafana Panel 4 shows No Data | `kube-state-metrics` not deployed | Verify `kubectl get pods -n monitoring` shows `kube-state-metrics` Running and `UP` in Prometheus `/targets` |
