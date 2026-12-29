# Deployment (Path A: simple and low-cost)

Confirm current pricing and free-tier limits for each service before committing; they change.

## Services

| Component | Service | Notes |
|---|---|---|
| Frontend (studio app + guest PWA) | Vercel or Netlify | Preview deploys per pull request |
| API (2 instances) | Render, Railway, or Fly.io | 2 instances to show horizontal scaling |
| Workers | Same platform, separate service | Scale independently |
| Face service | Container with at least 2 GB RAM | Heaviest component; free tiers are usually too small |
| Database + vector search | MongoDB Atlas | Verify your tier supports Vector Search |
| Redis | Redis Cloud or platform-managed Redis | `noeviction` for BullMQ; avoid per-request billing for queue workers |
| Object storage | Cloudflare R2 or AWS S3 | Private bucket, presigned URLs, lifecycle rules |
| Email | Resend, Brevo, or AWS SES | Invites, verification |
| Payments | Razorpay or Stripe (test mode) | |
| DNS / TLS | Cloudflare | HTTPS everywhere |
| Errors / uptime / metrics | Sentry, UptimeRobot (or Better Stack), Grafana Cloud | |
| CI/CD, images | GitHub Actions, GitHub Container Registry | |

Not used: Kafka (BullMQ is enough; the outbox makes a later move easy) and Kubernetes.

## Environments
`staging` and `production`, each with its own Atlas database, Redis, bucket, secrets, payment keys, and domain.
Never point staging at production data. Run load tests on staging only.

## Setup order
1. Domain, Cloudflare DNS, HTTPS.
2. GitHub repo with CI (lint, type-check, tests, image build).
3. Atlas: cluster, database user, network access rules, vector index (filter fields `tenantId`, `eventId`), backups.
4. Redis: instance, `noeviction`, password and TLS, private where possible.
5. Bucket: block all public access, encryption on, CORS for browser uploads (frontend origin only), lifecycle rules (abort incomplete multipart uploads, expire old event photos per retention).
6. API: deploy with env vars, health check `/health`, readiness `/ready`, 2 instances, graceful shutdown.
7. Workers: separate service with its own concurrency setting.
8. Face service: enough memory; accept calls only from API and workers (shared secret header or private networking); load model at startup; `/health` endpoint.
9. Frontend: deploy with the API URL per environment.
10. Email: verify the sending domain (SPF, DKIM).
11. Payments: register webhook URLs; confirm signature verification.
12. Monitoring: Sentry, uptime checks (API and face service), queue-lag alert, spend alert on every paid service.
13. Backups: restore an Atlas backup into a scratch cluster once; document the steps.
14. Run the smoke test below.

## CI/CD
1. Every push and PR: install, lint, type-check, unit and integration tests (Mongo and Redis service containers), RBAC matrix test, `npm audit`, `gitleaks`.
2. Merge to main: build Docker images (api, worker, face-service), tag with commit SHA, push to registry.
3. Deploy to staging; run index creation and migrations as a separate idempotent step.
4. Run the smoke test against staging; fail the pipeline on failure.
5. Promote to production after manual approval; keep the previous image tag for rollback.
6. Post-deploy: `/ready` is healthy and `/version` shows the new SHA.

## Smoke test (after every deploy)
- Register a test studio, create an event, upload 3 sample photos.
- Wait until photos are `ready`; run a selfie search; confirm the expected match.
- Confirm a partial-access guest cannot list the full gallery.
- Confirm an unauthenticated request is rejected and a rate-limited endpoint returns `429`.

## Serving photos
Use short-lived presigned URLs for thumbnails and originals. Add a CDN for thumbnails later if needed. Use versioned thumbnail keys so cached images never go stale.

## Cost and safety guardrails
Spend alerts on day one; caps on upload size, files per event, photos per plan; retention policy deletes old photos and embeddings; per-tenant face-processing concurrency cap; test with a few thousand photos, not millions.

## Deployment timing in the 10-day plan
Day 1 staging skeleton; Day 3 bucket and worker; Day 4 face service; Day 5 test guest flow on a real phone; Day 9 webhooks and production environment; Day 10 load test, smoke test, production deploy.

## Optional later: move to AWS
Storage to S3, then API and face service to ECS Fargate behind a load balancer, then Redis to ElastiCache. Keep MongoDB on Atlas. Define infrastructure with Terraform. Re-run load tests before and after each move and record the difference.
