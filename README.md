# DevOps_TaskDevOps Take-Home Task for Senior DevOps Engineer
Objective
Deploy a small containerized web API to the cloud with Infrastructure as Code, secure CI/CD, basic SRE guardrails, and observability. Optimize for clarity, security, and operability.
1. Application (hello-api)
- Simple HTTP API with `/healthz` and `/hello?name=Sara` returning JSON.
- Add `/metrics` endpoint (Prometheus format): request_count, request_latency_seconds.
- Any language (Python/Node/Go, etc.).
2. Containerization
- Multi-stage Dockerfile (small final image, non-root user).
- Healthcheck included in Dockerfile.
- `docker-compose.yaml` for local dev (API + Redis).
3. Infrastructure as Code (Terraform)
Choose one track:

Track A – Kubernetes (EKS or local kind/minikube):
- Deployment with liveness/readiness probes
- Service (ClusterIP)
- Ingress behind reverse proxy (Nginx/Traefik)
- ConfigMap + Secret
- HPA (CPU/custom metrics)

Track B – Serverless/VM (ECS Fargate or EC2):
- API behind ALB or API Gateway
- Config/Secret handling
- Autoscaling based on CPU/RPS
4. CI/CD
- On PR: lint + unit tests, build container, Trivy scan.
- On main branch tag: build & push image, Terraform plan/apply (with approval), deploy app.
- Store secrets securely (CI vault, SSM).
5. Observability & Operations
- Logging: structured JSON logs.
- Metrics: expose `/metrics`, scrape via Prometheus/CloudWatch.
- Dashboard: latency, RPS, errors, pod/task health.
- Alerts: 5xx error rate >2%, latency >500ms.
- Define one SLO (e.g., 99.5% availability monthly).
6. Security & Cost Hygiene
- Least-privilege IAM.
- No plaintext secrets in repo.
- Pin image digests.
- Cost estimate under $50/month for demo.
7. Deliverables
Repository structure:
- app/: API source
- docker/: Dockerfile, compose
- infra/terraform/: IaC modules
- deploy/: Helm/manifests
- .github/workflows/: CI/CD pipeline
- docs/: RUNBOOK.md, ARCHITECTURE.md, SECURITY.md, COST.md
- Makefile: local run/test/build/deploy
8. Evaluation Rubric (100 pts)
- Architecture & IaC (25)
- CI/CD (20)
- Security (15)
- Observability (15)
- Kubernetes/Compute (15)
- Docs & Ops (10)
- Bonus polish (5)
9. Submission
Submit a GitHub repository link and a short walkthrough (README or 3–5 min video). Include `terraform destroy` instructions to clean up resources.
