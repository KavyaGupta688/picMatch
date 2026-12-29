# new-endpoint

Add a new API endpoint following PicMatch conventions.

1. Read `AGENTS.md`, `docs/API.md`, and `docs/RBAC.md`. Decide the permission this endpoint needs
   (existing one from the catalog; ask before inventing a new one).
2. Plan first: list the route, permission, Zod schemas, data access path, rate-limit class, and tests. Wait for approval.
3. Implement under `/server/src/modules/<name>`: route, service, Zod schema.
   - Use `requirePermission('<permission>')`.
   - Take `tenantId` from the verified session, never from the request.
   - Use the scoped repository for every query.
   - Add the correct rate limiter.
4. Add tests: success case, validation failure, unauthorized, forbidden role, cross-tenant access (must be denied),
   and scope cases (`:own`, `:assigned`, `:event`) where relevant.
5. Add the route to the role-by-route matrix test.
6. Update `docs/API.md` and `docs/PROGRESS.md`.
7. Run lint, type-check, and tests. Report the results.
