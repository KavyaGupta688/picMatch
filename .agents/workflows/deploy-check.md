# deploy-check

Verify a deployment before promoting it to production. Follow `docs/DEPLOYMENT.md`.

1. Confirm CI is green on the commit being deployed (lint, type-check, tests, RBAC matrix test, audit, secret scan).
2. Confirm `.env.example` names match the variables set in staging; list any missing or extra.
3. Check `/ready` and `/version` on staging (the SHA must match the commit).
4. Run the smoke test from `docs/DEPLOYMENT.md` against staging and report each step's result.
5. Confirm the bucket is private, CORS lists only the frontend origin, and lifecycle rules exist.
6. Confirm spend alerts and uptime checks are configured for every paid service.
7. Confirm database indexes and the vector index exist (compare with `docs/DATA_MODEL.md`).
8. Note the previous image tag so rollback is one step.
9. Report pass or fail for each step and a go or no-go recommendation. Do not deploy to production yourself.
