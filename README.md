# Multi-agent AI PR reviewer: LangGraph, GPT-4o-mini, FastAPI, Celery, Redis, PostgreSQL, Kubernetes, AWS, Terraform, GitHub Actions, Langfuse, Prometheus, Grafana. AI in the SDLC.
Event-driven multi-agent GitHub PR review system: LangGraph + GPT-4o-mini agents for static analysis, OWASP security, architecture and style. FastAPI microservices, Celery, Redis, PostgreSQL, Docker, Kubernetes, AWS, Terraform, GitHub Actions CI/CD. Langfuse LLM tracing, Prometheus and Grafana observability. Self-learning review patterns.

# AI Code Reviewer

A production-grade, multi-agent AI code review system. When a pull request is opened on any repository where the GitHub App is installed, four specialised LLM agents analyse the diff in parallel and post their findings back as inline review comments, directly on the PR, within about a minute. When the PR is merged, the system learns from it: recurring issues are stored per repository and fed into future review prompts.

Built with FastAPI microservices and LangGraph, deployed on AWS EKS with Terraform, and operated with full observability (Prometheus, Grafana, LangFuse) and a weekly automated quality evaluation.

## Architecture

![Architecture](docs/architecture.png)

**Flow in brief:**

1. GitHub sends a `pull_request` webhook to the public ALB endpoint.
2. The **gateway** service verifies the HMAC signature (`X-Hub-Signature-256`) and rejects anything not signed by GitHub.
3. The **webhook** service parses the event, deduplicates by head SHA, stores PR metadata in PostgreSQL and queues an analysis job on Celery (Redis broker).
4. The **orchestrator** fetches the code diff via the GitHub API, loads this repository's learned patterns, and runs a LangGraph graph that fans out to four agents in parallel: static analysis, security, style and architecture. A merge node deduplicates the combined findings.
5. The **reviewer** service authenticates as a GitHub App (JWT, then installation token) and posts the findings as inline comments plus a summary review. If GitHub rejects the inline positions, it falls back to a summary-only review.
6. On merge, the **learner** service extracts the findings and upserts them as per-repo patterns, incrementing a frequency counter on conflict. Frequent patterns are injected into the next review's prompts.

## Tech stack

| Layer | Technology |
|---|---|
| Services | Python 3.11, FastAPI, 5 independent microservices |
| AI | LangGraph multi-agent orchestration, OpenAI GPT-4o-mini |
| Async jobs | Celery with Redis (ElastiCache) |
| Data | PostgreSQL 15 (RDS), SQLAlchemy async, Alembic migrations |
| Infrastructure | Terraform: VPC, EKS, RDS, ElastiCache, ECR, S3 |
| CI/CD | GitHub Actions, one pipeline per service (test, build, deploy) |
| Deployment | Kubernetes manifests, HPA autoscaling, AWS Load Balancer Controller |
| Observability | Prometheus, Grafana dashboards, LangFuse LLM tracing |
| Quality | Weekly RAGAS evaluation with a CI gate |

## Engineering highlights

- **Keyless cloud deployments.** GitHub Actions assumes an AWS IAM role via OIDC federation. No long-lived AWS keys are stored in GitHub.
- **Per-service CI/CD.** Each service has its own pipeline, triggered only by changes under its own path. A fix to the orchestrator never rebuilds or redeploys the other four services.
- **Parallel agent fan-out.** The LangGraph graph runs all four review agents concurrently and merges their findings, so review latency is bounded by the slowest agent rather than the sum of all four.
- **Self-improving reviews.** The learner pipeline turns merged-PR findings into per-repository patterns (with frequency counts) that are injected into future prompts, so the reviewer adapts to each team's recurring issues.
- **Automated quality gate.** Every Monday a scheduled workflow samples the latest 50 findings and scores them with RAGAS for faithfulness and answer relevancy. If mean faithfulness drops below 0.7, the job fails and raises an alert, catching prompt drift before users do.
- **Full LLM observability.** Every agent call is traced in LangFuse: exact prompt, response, token usage, cost and latency per span.

## Repository structure

```
services/
  gateway/        HMAC verification, entry point behind the ALB
  webhook/        Event parsing, dedup, persistence, Celery producer
  orchestrator/   Diff fetching, LangGraph multi-agent review
  reviewer/       GitHub App auth, posts inline + summary comments
  learner/        Pattern extraction on merge
infra/
  terraform/      VPC, EKS, RDS, ElastiCache, ECR, S3
  k8s/            Deployments, workers, HPA, ingress, config, secrets
.github/workflows/  Per-service CI/CD + weekly evaluation
monitoring/       Prometheus scrape config, Grafana dashboard JSON
scripts/          RAGAS evaluation job
db/               Alembic migrations
docs/             Architecture diagram and full setup guide
```

## Deployment

The system runs entirely on AWS. In outline:

1. `terraform apply` provisions the VPC, EKS cluster (2x t3.medium), RDS PostgreSQL, ElastiCache Redis, five ECR repositories and an S3 bucket.
2. GitHub Actions builds and pushes each service image to ECR, then rolls it out to EKS with `kubectl set image`, authenticating via OIDC.
3. Kubernetes manifests supply config, secrets, the database migration job, the five services, two Celery workers, an HPA for the orchestrator and an ALB ingress.
4. The GitHub App's webhook URL points at the ALB; installing the app on a repository switches reviews on for it.

A full step-by-step walkthrough, including monitoring setup, troubleshooting and teardown, is in [docs/SETUP.md](docs/SETUP.md).

Running cost is roughly $180/month at AWS list prices (EKS control plane, two nodes, RDS, ElastiCache, ALB). LLM cost is around $0.15 per 100 PRs with GPT-4o-mini. `terraform destroy` tears everything down.

## Example

Open a PR containing:

```python
def calculate(a, b):
    password = "admin123"
    result = eval(a + b)
    return result
```

Within about a minute the bot comments inline, flagging the hardcoded credential and the unsafe `eval`, and posts a summary review of all findings.

## Credits

Built as the capstone project of Krish Naik's [Live From Novice to Mastery](https://www.krishnaik.in/project/lfnm) programme.
