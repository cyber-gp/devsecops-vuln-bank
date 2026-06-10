# Deployment contract for `aws-vuln-bank-devsecops`

This repository contains only the intentionally vulnerable application. The AWS infrastructure/deployment repository should build this repo into a container image, publish the image, and run it with the runtime settings below.

## Container

- Build context: repository root
- Dockerfile: `Dockerfile`
- Runtime command: included in the image (`gunicorn` serving `app:app`)
- Container port: `5000` by default, or the value of `PORT`
- Liveness endpoint: `GET /health`
- Readiness endpoint: `GET /ready` (checks PostgreSQL connectivity)

## Required environment variables

| Name | Example | Purpose |
| --- | --- | --- |
| `DB_NAME` | `vulnerable_bank` | PostgreSQL database name |
| `DB_USER` | `postgres` | PostgreSQL username |
| `DB_PASSWORD` | `postgres` | PostgreSQL password |
| `DB_HOST` | `vuln-bank.cluster-...rds.amazonaws.com` | PostgreSQL host from the infra repo |
| `DB_PORT` | `5432` | PostgreSQL port |

## Optional environment variables

| Name | Default | Purpose |
| --- | --- | --- |
| `PORT` | `5000` | Flask/Gunicorn listen port |
| `APP_PORT` | `5000` | Local `python app.py` listen port when `PORT` is not set |
| `FLASK_DEBUG` | `true` | Keeps the lab intentionally noisy by default; set `false` for non-debug container logs |
| `APP_SECRET_KEY` | `secret123` | Flask secret; default remains intentionally weak for the training app |
| `DB_SSLMODE` | unset | Set to `require` if the RDS configuration requires SSL |
| `DB_POOL_MIN_CONNECTIONS` | `1` | Minimum PostgreSQL pool size |
| `DB_POOL_MAX_CONNECTIONS` | `10` | Maximum PostgreSQL pool size |
| `DB_CONNECT_MAX_RETRIES` | `15` | Startup retries while waiting for the database |
| `DB_CONNECT_RETRY_DELAY` | `2` | Seconds between database startup retries |
| `DEEPSEEK_API_KEY` | `demo-key` | Enables real DeepSeek calls for the AI support lab |

## Infra repo integration checklist

1. Build and push the app image from this repo's `Dockerfile`.
2. Inject the PostgreSQL/RDS values as task/container environment variables or secrets.
3. Expose the container on `PORT`/`5000` behind the ALB target group.
4. Configure ALB/ECS health checks to use `/health`; use `/ready` when the deployment gate should also require database connectivity.
5. Mount persistent storage for `/app/static/uploads` only if uploaded profile images need to survive task replacement. Otherwise the container can use ephemeral task storage.

> Security note: this app intentionally retains vulnerable defaults and insecure behaviors for DevSecOps training. Do not deploy it to a shared or production AWS account without strict network isolation.
