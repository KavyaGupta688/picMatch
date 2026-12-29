# PicMatch: project rules

## What this is
Multi-tenant SaaS for photography studios. Studios upload event photos; guests find
their own photos with a selfie (face search). Sold to other businesses, so it must be
secure, tenant-isolated, and scalable.

Specs live in `docs/`. Read the relevant file before implementing anything:
- `docs/PLAN.md`        product, architecture, 10-day plan with acceptance criteria
- `docs/RBAC.md`        roles, permissions, enforcement rules, required tests
- `docs/DATA_MODEL.md`  collections, fields, indexes, TTLs
- `docs/API.md`         every endpoint with its required permission
- `docs/DEPLOYMENT.md`  Path A deployment (Vercel + Render/Railway + Atlas + Redis + R2/S3)
- `docs/PROGRESS.md`    checklist; update it when a task is done

## Stack
- Monorepo: `/client` (React + Vite + Tailwind + React Query), `/server` (Node + Express + TypeScript),
  `/face-service` (Python FastAPI, InsightFace-style embeddings), `/infra` (Docker, CI)
- MongoDB (Atlas, replica set, vector search), Redis, BullMQ, S3-compatible storage
- Tests: Jest + Supertest (server), Playwright (E2E), k6 (load)

## Non-negotiable rules
1. Every DB query goes through the scoped repository that injects `tenantId`. No raw queries.
2. Every route declares a permission via `requirePermission()`. Deny by default.
   Use permissions, never role names, inside handlers.
3. Validate all input with Zod. Never trust client-supplied `tenantId`, `role`, or `userId`;
   take them from the verified token and membership.
4. Never log tokens, embeddings, signed URLs, passwords, or secrets.
   Secrets come from env vars only. Keep `.env.example` updated (names only, no values).
5. Storage bucket is private. Serve media only through short-lived signed URLs.
6. Face embeddings are biometric data: scoped by tenant and event, encrypted at rest,
   TTL-deleted, created only after recorded consent.
7. Background jobs must be idempotent. The upload-to-processing handoff uses the
   transactional outbox (outbox row written in the same DB transaction).
8. Calls to the face service go through a circuit breaker with a timeout and a retry path.
9. Vector search must always be pre-filtered by `tenantId` and `eventId`.
10. Rate limit every public endpoint; guest selfie search has the strictest limits.
    Return `429` with `Retry-After`.

## Code conventions
- TypeScript strict mode, no `any`. ESLint + Prettier clean.
- API prefix `/api/v1`. Response envelope: `{ success, data, error: { code, message } }`.
- Typed errors (400, 401, 402, 403, 404, 409, 429). No stack traces in responses.
- Pino structured logs with a request ID. Cursor pagination for lists.
- One module per domain under `/server/src/modules/<name>` (routes, service, schema, tests).

## Working style
- Do one task at a time. Write a plan first and wait for my approval before coding.
- Add tests with every feature. Run lint, type-check, and tests before saying a task is done,
  and report the results.
- Do not add dependencies or change architecture without asking.
- Do not touch files outside the task's scope. Small, focused commits.
- If the spec is ambiguous or two docs disagree, stop and ask.
- Never invent library APIs. If unsure, check the library's docs or ask.

## Definition of done (every task)
- Acceptance criteria in `docs/PLAN.md` for that day are met.
- New routes appear in `docs/API.md` with their permission and are covered by the RBAC matrix test.
- Tenant isolation is tested for any new data access path.
- `docs/PROGRESS.md` is updated.
