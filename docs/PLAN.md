# PicMatch: product, architecture, and 10-day plan

Working title. A multi-tenant SaaS for photography studios and event businesses. Studios upload event photos;
guests scan a QR code, take a selfie, and see only the photos they appear in.

Positioning note for the README: this is an event photo delivery platform with face-based photo search.
Similar commercial products exist, so never claim novelty. Differentiators are listed in section 6.

## 1. Users

| Who | Goal |
|---|---|
| Studio (paying tenant) | Create events, upload photos, curate, share by QR/link, brand the gallery, see analytics |
| Client (couple or host) | Review the full gallery, favorite, approve a shortlist, download |
| Guest | Find own photos with a selfie, favorite, download if allowed |
| Operator (platform admin) | Manage tenants, plans, abuse, usage |

Roles and permissions: `docs/RBAC.md`. Endpoints: `docs/API.md`. Schema: `docs/DATA_MODEL.md`.

## 2. Stack

- Frontend: React + Vite + Tailwind + React Query. Studio app plus a mobile-first guest PWA.
- API: Node.js + Express + TypeScript, Zod, Pino.
- Face service: Python FastAPI with an InsightFace-style detector and embedding model (CPU is fine; support batching).
- Data: MongoDB (Atlas, replica set, vector search), Redis (cache, rate limits, BullMQ).
- Storage: S3-compatible (Cloudflare R2 or AWS S3), private bucket, presigned URLs.
- Testing: Jest, Supertest, Playwright, k6. CI: GitHub Actions. Containers: Docker.

## 3. Architecture

```
Studio / Client / Guest (React)
      |
   API (stateless, 2+ instances) <--> Redis (cache, limits, queues)
      |          |                         |
   MongoDB    Object storage         BullMQ workers
 (tenant-     (presigned URLs)   thumbnails | faces | clustering | curation | exports | webhooks
  scoped)                                   |
      \--- outbox relay ------------> Face service (circuit breaker)
                                            |
                              Vector index (embeddings filtered by tenantId + eventId)
```

### Photo processing pipeline
1. Studio calls `POST /events/:id/uploads`; browser uploads parts directly to storage with presigned URLs.
2. `POST /uploads/:id/complete` saves the photo and writes an **outbox row** in the same DB transaction.
3. Relay claims pending outbox rows atomically and publishes BullMQ jobs (at-least-once; consumers are idempotent).
4. Thumbnail worker: WebP `sm` and `md`, strip EXIF (location, device) from public derivatives.
5. Face worker: call face service (circuit breaker, timeout, retry); store `faces` with bbox, quality, embedding.
6. Cluster worker: group faces into `persons` per event.
7. Curation worker: blur score, closed-eye flag, perceptual hash, burst groups, best-of-burst.
8. Photo status: `uploaded`, `processing`, `ready`, or `failed` (with attempts and reason). Failed jobs go to a dead-letter queue.

### Guest search flow
1. Guest opens link or QR code, sees the **consent screen** (records `consentRecords`).
2. `POST /g/:token/session` issues a signed, expiring guest token bound to tenant, event, access mode.
3. Guest sends a selfie; API gets an embedding from the face service. Selfie and embedding are not stored unless the guest opts in to notifications.
4. Vector search pre-filtered by `tenantId` and `eventId`, similarity above `FACE_MATCH_THRESHOLD`.
5. Return matching photos as short-lived signed URLs. Cache the matched photo ID set on the guest session.

## 4. Security requirements (summary)

- Auth: short-lived access token plus rotating refresh token (httpOnly, Secure, SameSite cookie), argon2id or bcrypt, optional TOTP for owners and admins.
- RBAC and tenant isolation exactly as in `docs/RBAC.md`. These have automated tests that must stay green.
- `helmet`, CORS allowlist, request size limits, `express-mongo-sanitize`, Zod on every route.
- Uploads: verify file signature (not just extension), size and count limits, decode images only inside workers, random object keys.
- Private bucket, short-lived signed URLs (5 to 15 minutes). Public derivatives have EXIF stripped.
- Webhooks: verify payment signatures; sign outbound webhooks with HMAC; replay protection.
- Secrets in env vars or a secrets manager; `gitleaks` and `npm audit` in CI.
- Abuse controls for face search: event-scoped access only, strict rate limits per IP/session/event, optional studio approval, audit logs.
- Privacy: consent before selfie processing, embeddings expire after `retentionDays`, "delete my data" works end to end, studio can hide specific people or photos from guest search.

## 5. Scalability requirements (summary)

- Stateless API instances; no local state.
- Direct-to-storage multipart uploads; resumable.
- Separate queues per job type with concurrency limits; per-tenant concurrency cap so one tenant cannot starve others.
- Backpressure: processing stays queued; status shows "queued"; alert on queue lag.
- Redis caching for gallery pages, event metadata, membership lookups; invalidate on change.
- Compound indexes starting with `tenantId`; cursor pagination.
- Face service batching, timeouts, circuit breaker, retry queue.
- Plan quotas enforced at upload start and in usage metering.

## 6. Differentiating features

1. **Smart curation**: blur (variance of Laplacian), closed eyes (landmark eye-openness ratio), near-duplicates (perceptual hash within a time window), best-of-burst suggestion. Photographer reviews and can override; nothing is hard-deleted automatically.
2. **Group search** ("photos with me and the bride"): intersect photo ID sets across selected persons; "most photographed guests" report; cached per event.
3. **Privacy by design**: consent records, TTL deletion of biometric data, export and delete endpoints, studio controls.

## 7. SaaS layer

Plans (illustrative; adjust limits): free trial (1 event, 500 photos/month, 2 GB, watermark), pro (20 events, 20,000 photos/month, 100 GB, branding, curation, analytics), studio (unlimited events, 100,000 photos/month, 500 GB, group search, API, webhooks, priority queue).
Subscriptions in test mode (Razorpay or Stripe), payment webhooks with signature verification, usage metering per tenant per month, grace period on failed payment, quota errors with clear messages.
Also: team invites, branding, API keys with scopes, signed outbound webhooks, audit log, data export.

## 8. Ten-day plan with acceptance criteria

### Day 1: Foundations, tenants, auth, RBAC core
- Monorepo, TypeScript, ESLint, Prettier, docker-compose (Mongo replica set, Redis, MinIO), CI (lint, type-check, test).
- Tenants, users, memberships; register, login, refresh rotation, logout; optional TOTP.
- Permission table, `requirePermission()` (deny by default), scoped repository injecting `tenantId`.
- **Done when:** unit tests cover the permission table and scoped repository; a route without a permission declaration fails a test; `/health` deployed to staging.

### Day 2: Events, team, audit, RBAC matrix test
- Event CRUD, team invites, role changes with escalation rules, audit log, Zod validation, rate limits (global, auth).
- **Done when:** the role-by-route matrix test and escalation tests from `docs/RBAC.md` pass; last-owner protection works.

### Day 3: Uploads, storage, outbox, queues
- Presigned multipart uploads, completion endpoint, file type and size checks, thumbnail worker (WebP, strip EXIF), private bucket.
- Transactional outbox and relay, BullMQ with retries, backoff, dead-letter queue, idempotent jobs.
- **Done when:** killing the worker after upload completion and restarting still processes every photo exactly once; an interrupted upload can resume.

### Day 4: Face pipeline
- FastAPI face service (detect, embed, landmarks, batching); Node worker integration with circuit breaker and timeout.
- Store faces; create vector index filtered by `tenantId` and `eventId`; photo status tracking and per-event progress.
- **Done when:** a sample event of a few hundred photos reaches `ready`; stopping the face service does not break uploads or gallery and jobs resume after it returns.

### Day 5: Guest search and consent
- Link and QR generation, consent screen and records, guest session tokens, selfie search, threshold, signed result URLs, partial vs full access.
- Strict guest rate limits; embedding discarded after use.
- **Done when:** a partial guest cannot list the full gallery or fetch an unmatched photo ID; tenant isolation test passes for vector search with duplicate embeddings seeded in two tenants.

### Day 6: Gallery, client features, caching
- Studio gallery, client favorites and shortlist approval, download policy and audit.
- Redis caching with invalidation for gallery pages, event metadata, membership lookups; cache headers on thumbnails.
- **Done when:** baseline vs cached latency recorded with k6 and saved in `docs/METRICS.md`.

### Day 7: Clustering and group search
- Face clustering per event, people strip, group search by intersection, top-guests report (cached).
- **Done when:** group search returns correct results on a labeled sample; p95 recorded.

### Day 8: Curation and analytics
- Blur, closed-eye, duplicate and burst detection; best-of-burst; review UI with override.
- Event analytics (searches, matches, downloads, top guests).
- **Done when:** curation agreement with manual picks measured on a sample gallery and saved to metrics.

### Day 9: SaaS layer and privacy
- Plans, quotas, usage metering, subscription flow (test mode), payment webhooks with signature and replay protection.
- API keys with scopes, signed outbound webhooks with retries, branding settings.
- Retention job (purge expired embeddings and sessions), delete-my-data, export.
- **Done when:** quota exceeded returns a clear error; deleting guest data removes embeddings and sessions (tested); retention job verified.

### Day 10: Testing, load, security, polish
- Accuracy evaluation on the labeled test set; throughput test with 1, 2, 4 workers; search latency at 10k, 50k, 100k faces; fair scheduling test across two tenants.
- Full tenant isolation suite, security checklist, README with architecture diagram, metrics table, demo video.
- **Done when:** all numbers recorded in `docs/METRICS.md`; production deployment passes the smoke test in `docs/DEPLOYMENT.md`.

If time runs short, cut in this order: closed-eye detection, top-guests report, custom domains, API keys and webhooks, 2FA.
Never cut: RBAC matrix test, tenant isolation, upload-to-search pipeline, consent and deletion, accuracy evaluation.

## 9. Metrics to record (only what you measure)

Face search precision and recall (state the threshold); photos processed per minute with 1, 2, 4 workers; p95 search latency at 10k, 50k, 100k faces; resumable upload success after simulated drops; thumbnail size savings and cache hit ratio; small-tenant time-to-ready while a large tenant bulk uploads; outbox crash test (no lost photos); circuit breaker test (face service down); RBAC matrix size; cross-tenant attempts denied (count); curation agreement with manual picks; estimated cost per 1,000 photos.
Label simulated tests honestly (for example "load-tested with 100,000 synthetic embeddings").

## 10. Test data rules

Use a public labeled face dataset, or photos from friends who gave written consent. Never use strangers' wedding photos or scraped images. State in the README how volume for load tests was generated.

## 11. Non-goals (do not build)

Kafka, Kubernetes, native mobile apps, video processing, real payment processing, face data used for anything outside the event.
