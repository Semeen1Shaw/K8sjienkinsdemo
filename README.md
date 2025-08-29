# Python FastAPI + Jenkins CI/CD + Kubernetes (Kustomize)

A production-grade reference project you can put on your resume:

- **Python (FastAPI)** microservice
- **Jenkins** multibranch pipeline with CI (lint, tests, SAST) and CD (Kubernetes deploy)
- **Docker** image build and push
- **Kubernetes** manifests with **Kustomize** (dev/prod overlays)
- Health probes, resource limits, HPA, PDB, Ingress

## Quick Start

```bash
# 1) Build and run locally
docker build -t local/pyfastapi:dev .
docker run -p 8000:8000 local/pyfastapi:dev

# 2) Run tests locally
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt -r requirements-dev.txt
pytest -q

# 3) Deploy to K8s (example dev)
kubectl create namespace demo-dev || true
cd k8s/overlays/dev
kustomize edit set image demo/pyfastapi=docker.io/YOUR_USER/pyfastapi-demo:dev
kustomize build . | kubectl apply -f -
```

See `Jenkinsfile` for full CI/CD pipeline steps.
