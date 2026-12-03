# flask-eks-cicd

![CI/CD Pipeline](https://github.com/Danielshd/flask-eks-cicd/actions/workflows/cicd.yaml/badge.svg)

End-to-end CI/CD for a containerized Flask service on AWS EKS with GitHub Actions: unit tests, Helm lint, Docker build, Trivy vulnerability gate, then deployment to EKS with Helm. An Argo CD Application is included as a GitOps alternative.

## Pipeline

```mermaid
flowchart LR
  A[Push / PR] --> B[Unit tests<br/>Helm lint]
  B --> C[Docker build]
  C --> D{Trivy scan<br/>CRITICAL?}
  D -- fail --> X[Block]
  D -- pass --> E[Manual deploy<br/>production environment]
  E --> F[Push the scanned image<br/>tag = commit SHA]
  F --> G[AWS role via OIDC<br/>no static keys]
  G --> H[Helm upgrade on EKS<br/>image pinned by digest]
  H --> I[Rollout check<br/>+ URL]
```

| Trigger | Jobs | Needs cloud credentials? |
| --- | --- | --- |
| Push / pull request | `test` → `build-and-scan` | No |
| Manual (`workflow_dispatch`) | `test` → `build-and-scan` → `deploy` | Yes (Docker Hub token, AWS role via OIDC) |

## Security and reliability choices

- **Vulnerability gate:** Trivy fails the build on fixable CRITICAL CVEs before anything is pushed
- **Scan once, ship that image:** the scanned image is saved as a build artifact and the deploy job pushes that same image. Nothing is rebuilt after the scan
- **Immutable deploys:** images are tagged with the commit SHA (no `latest`), and Helm deploys by digest (`repo@sha256:...`)
- **No long-lived cloud keys:** the deploy job gets short-lived AWS credentials through GitHub OIDC, and the role only trusts this repo's `production` environment
- **Pinned supply chain:** every GitHub Action is pinned to a commit SHA; Dependabot keeps actions, pip packages and the base image current
- **Non-root container:** slim base image, dedicated UID, gunicorn instead of the Flask dev server
- **Pod hardening:** `runAsNonRoot`, read-only root filesystem, all Linux capabilities dropped, no privilege escalation
- **Health checks:** readiness and liveness probes on `/health`, resource requests and limits
- **No secrets in code:** DB settings come from environment variables; the Docker Hub token is a GitHub encrypted secret

## AWS setup (one time)

The deploy job assumes an IAM role through GitHub's OIDC provider instead of using access keys.

1. Add the identity provider `token.actions.githubusercontent.com` (audience `sts.amazonaws.com`) in IAM
2. Create a role with this trust policy (replace `ACCOUNT_ID`):

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [{
       "Effect": "Allow",
       "Principal": { "Federated": "arn:aws:iam::ACCOUNT_ID:oidc-provider/token.actions.githubusercontent.com" },
       "Action": "sts:AssumeRoleWithWebIdentity",
       "Condition": {
         "StringEquals": {
           "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
           "token.actions.githubusercontent.com:sub": "repo:Danielshd/flask-eks-cicd:environment:production"
         }
       }
     }]
   }
   ```

3. Give the role `eks:DescribeCluster` on the cluster, and an EKS access entry scoped to the `default` namespace (`AmazonEKSEditPolicy`), so it can deploy but not administer the cluster
4. Repository secrets: `AWS_DEPLOY_ROLE_ARN`, `AWS_REGION`, `EKS_CLUSTER_NAME`, `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`

## GitOps option (Argo CD)

`argocd/flask-app.yaml` points Argo CD at `helm/flask-app` in this repo with auto-sync and self-heal. Use it **instead of** the pipeline's Helm step (not both, or they fight over the same Deployment): set `image.repository` and `image.digest` (or `image.tag`) in `values.yaml`, then `kubectl apply -f argocd/flask-app.yaml`.

## Endpoints

| Path | Response |
| --- | --- |
| `/` | Plain-text hello |
| `/health` | `{"status": "ok"}` |
| `/users` | Users from MySQL, or `503` if no database is configured |

## Run locally

```bash
pip install -r requirements.txt pytest
pytest -q
docker build -t flask-hello-world .
docker run -p 5000:5000 flask-hello-world
curl localhost:5000/health
```

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `Not authorized to perform sts:AssumeRoleWithWebIdentity` | Trust policy `sub` does not match the run | The job must run in the `production` environment of this repo; check the `sub` string |
| `error: You must be logged in to the server (Unauthorized)` | Role has no EKS access entry | Add an access entry for the role on the cluster |
| Trivy step fails | A fixable CRITICAL CVE in the base image or a dependency | Bump the base image or package (Dependabot usually has a PR open) |
| Rollout times out | Pod not ready: failing `/health`, or image pull error | `kubectl describe pod -l app=flask-app` and `kubectl logs -l app=flask-app` |
| `/users` returns 503 | No database configured | Expected without `DB_HOST`; set the DB environment variables to enable it |

## Repository layout

```
.
├── app.py                     # Flask app
├── test_app.py                # pytest tests
├── Dockerfile                 # non-root, gunicorn
├── helm/flask-app/            # Helm chart (deployment, service, values)
├── argocd/flask-app.yaml      # Argo CD Application (GitOps alternative)
└── .github/workflows/cicd.yaml
```

## Stack

Python · Flask · Docker · GitHub Actions · Trivy · Helm · Kubernetes (AWS EKS) · Argo CD

## Next steps

- Push images to Amazon ECR and sign them (cosign)
- Provision the EKS cluster itself with Terraform
- Ingress + TLS instead of NodePort
