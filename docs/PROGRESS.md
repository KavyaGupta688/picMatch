# Progress

Update this file when a task is finished. Mark an item done only when its acceptance criteria in `docs/PLAN.md` pass.

## Day 1: Foundations, tenants, auth, RBAC core
- [ ] Monorepo, TypeScript, lint, formatting
- [ ] docker-compose (Mongo replica set, Redis, MinIO)
- [ ] CI: lint, type-check, test
- [ ] Tenants, users, memberships
- [ ] Register, login, refresh rotation, logout
- [ ] Permission table and `requirePermission()` (deny by default)
- [ ] Scoped repository injecting `tenantId`
- [ ] Test: route without permission declaration fails
- [ ] Staging skeleton deployed (`/health`)

## Day 2: Events, team, audit, RBAC matrix
- [ ] Event CRUD with scope checks
- [ ] Team invites, role changes, escalation rules, last-owner protection
- [ ] Audit log
- [ ] Role-by-route matrix test
- [ ] Escalation tests
- [ ] Global and auth rate limits

## Day 3: Uploads, storage, outbox, queues
- [ ] Presigned multipart uploads, resumable
- [ ] File signature, size, and count checks
- [ ] Thumbnail worker (WebP, EXIF stripped)
- [ ] Transactional outbox and relay
- [ ] BullMQ retries, backoff, dead-letter queue, idempotent jobs
- [ ] Crash test: worker killed after upload completion, no photo lost

## Day 4: Face pipeline
- [ ] FastAPI face service (detect, embed, landmarks, batching)
- [ ] Circuit breaker, timeout, retry path
- [ ] Faces stored; vector index filtered by tenant and event
- [ ] Photo status and per-event progress
- [ ] Face service outage test

## Day 5: Guest search and consent
- [ ] Link and QR generation
- [ ] Consent screen and records
- [ ] Guest session tokens
- [ ] Selfie search with threshold and signed URLs
- [ ] Partial vs full access enforcement
- [ ] Guest rate limits
- [ ] Cross-tenant vector isolation test

## Day 6: Gallery, client features, caching
- [ ] Studio gallery
- [ ] Client favorites and shortlist approval
- [ ] Download policy and audit
- [ ] Redis caching and invalidation
- [ ] Baseline vs cached metrics recorded

## Day 7: Clustering and group search
- [ ] Face clustering per event
- [ ] People strip
- [ ] Group search by intersection
- [ ] Top-guests report (cached)

## Day 8: Curation and analytics
- [ ] Blur detection
- [ ] Closed-eye detection
- [ ] Duplicate and burst detection, best-of-burst
- [ ] Review UI with override
- [ ] Event analytics
- [ ] Curation agreement measured

## Day 9: SaaS layer and privacy
- [ ] Plans, quotas, usage metering
- [ ] Subscription flow (test mode), payment webhooks verified
- [ ] API keys with scopes
- [ ] Signed outbound webhooks with retries
- [ ] Branding settings
- [ ] Retention job
- [ ] Delete-my-data and export

## Day 10: Testing, load, security, polish
- [ ] Accuracy evaluation (precision, recall)
- [ ] Throughput test (1, 2, 4 workers)
- [ ] Search latency (10k, 50k, 100k faces)
- [ ] Fair scheduling test across tenants
- [ ] Full tenant isolation suite
- [ ] Security checklist complete
- [ ] README with architecture diagram and metrics
- [ ] Production deploy and smoke test
- [ ] Demo video
