# security-review

Review the files changed in the current branch for security and tenant-isolation problems. Do not change code; produce a report.

Check each item and cite file and line for every finding:

1. Every route has `requirePermission()` with the correct permission. List any route that does not.
2. No query bypasses the scoped repository. Search for direct collection access.
3. `tenantId`, `role`, and `userId` never come from request bodies, params, or query strings.
4. Input validated with Zod; unknown fields stripped; no raw objects passed to Mongo queries (NoSQL injection).
5. Vector search always filters by `tenantId` and `eventId`.
6. Signed URLs: short TTL, generated only after an authorization check, scoped to one object.
7. Logs and error messages contain no tokens, embeddings, signed URLs, passwords, or secrets.
8. Uploads: file signature verified, size limits enforced, decoding only inside workers, random object keys.
9. Rate limits present on public and guest endpoints.
10. Jobs are idempotent and verify the stored `tenantId` matches the resource.
11. Webhooks: signatures verified, replay protection present.
12. Privacy: consent recorded before processing a selfie; embeddings have an expiry; delete paths remove all copies.
13. Dependencies: new packages are justified and from reputable maintainers.

Output: a table with severity (high, medium, low), location, problem, and suggested fix. End with a list of tests that should be added.
