# API reference (`/api/v1`)

Conventions: JSON envelope `{ success, data, error: { code, message } }`, cursor pagination
(`?cursor=&limit=`), `Idempotency-Key` header on uploads and billing, typed errors, OpenAPI generated from Zod schemas.

Rate-limit classes: **G** global per IP, **A** auth (strict), **S** studio authenticated, **U** upload, **GS** guest search (strictest), **P** public/link resolution, **K** API-key (plan based).

Permission column uses names from `docs/RBAC.md`. "public" means no auth but still rate limited.

## Auth
| Method and path | Permission | Limit | Notes |
|---|---|---|---|
| `POST /auth/register` | public | A | Creates user, optionally a tenant |
| `POST /auth/login` | public | A | Per IP and per account limits |
| `POST /auth/refresh` | cookie | A | Rotation, reuse detection |
| `POST /auth/logout` | authenticated | S | Revokes session family |
| `POST /auth/2fa/enable` | authenticated | A | TOTP, recommended for owners and admins |
| `GET /auth/me` | authenticated | S | |

## Tenants and team
| Method and path | Permission | Limit |
|---|---|---|
| `POST /tenants` | authenticated | S |
| `GET /tenants/me` | any tenant member | S |
| `PATCH /tenants/me/branding` | `branding:manage` | S |
| `POST /team/invites` | `team:invite` | S |
| `PATCH /team/:userId/role` | `team:role:update` | S |
| `DELETE /team/:userId` | `team:remove` | S |
| `DELETE /tenants/me` | `tenant:delete` | S |

## Events
| Method and path | Permission | Limit |
|---|---|---|
| `POST /events` | `event:create` | S |
| `GET /events` | `event:read` (filtered by scope) | S |
| `GET /events/:id` | `event:read` | S |
| `PATCH /events/:id` | `event:update` | S |
| `DELETE /events/:id` | `event:delete` | S |
| `POST /events/:id/access` (invite client) | `guestaccess:configure` | S |

## Uploads and photos
| Method and path | Permission | Limit | Notes |
|---|---|---|---|
| `POST /events/:id/uploads` | `photo:upload` | U | Starts presigned multipart upload; checks plan quota (`402`/`403` when exceeded) |
| `POST /uploads/:id/complete` | `photo:upload` | U | Writes photo + outbox row in one transaction |
| `GET /events/:id/photos` | `gallery:view_full` | S | Cursor pagination; returns signed thumbnail URLs |
| `GET /photos/:id` | `gallery:view_full` or guest match | S | Signed URL, short TTL |
| `PATCH /photos/:id` | `photo:upload` (scope) | S | Metadata, highlights flag |
| `DELETE /photos/:id` | `photo:delete` | S | Soft delete |
| `POST /photos/:id/restore` | `photo:restore` | S | |
| `GET /photos/:id/download` | `download:original` | S | Checks event `downloadPolicy`; audit logged |

## Curation
| Method and path | Permission | Limit |
|---|---|---|
| `POST /events/:id/curation/run` | `curation:run` | S |
| `GET /events/:id/curation` | `curation:run` | S |
| `POST /events/:id/curation/apply` | `curation:run` | S |

## Sharing
| Method and path | Permission | Limit |
|---|---|---|
| `POST /events/:id/share` | `share:manage` | S |
| `DELETE /share/:id` | `share:manage` | S |
| `GET /events/:id/qr` | `share:manage` | S |
| `GET /g/:token` (resolve link, return consent screen data) | public | P |

## Guest
| Method and path | Permission | Limit | Notes |
|---|---|---|---|
| `POST /g/:token/session` | public (after consent) | P | Records consent; issues guest session token |
| `POST /g/session/search` | `facesearch:self` | GS | Selfie multipart; embedding discarded after use |
| `POST /g/session/search-group` | `facesearch:group` | GS | Intersection of selected people |
| `GET /g/session/photos` | guest session | S | Only matched photos (partial) or gallery (full) |
| `POST /g/session/favorites` | `favorite:create` | S | |
| `DELETE /g/session/data` | `privacy:delete_own` | S | Deletes embeddings, session, favorites |

## Client
| Method and path | Permission | Limit |
|---|---|---|
| `POST /photos/:id/favorite` | `favorite:create` | S |
| `POST /events/:id/shortlist/approve` | `selection:approve` | S |
| `GET /events/:id/people` | `gallery:view_full` + people selection enabled | S |

## Analytics
| Method and path | Permission | Limit |
|---|---|---|
| `GET /events/:id/analytics` | `analytics:read` | S |

## Billing
| Method and path | Permission | Limit |
|---|---|---|
| `POST /billing/subscribe` | `billing:manage` | S |
| `GET /billing/usage` | `billing:manage` | S |
| `POST /webhooks/payments` | signature verified | P | Idempotent, replay protected |

## Integrations
| Method and path | Permission | Limit |
|---|---|---|
| `POST /api-keys` | `apikey:manage` | S |
| `DELETE /api-keys/:id` | `apikey:manage` | S |
| `POST /webhooks` | `webhook:manage` | S |
| `GET /webhook-deliveries` | `webhook:manage` | S |

## Privacy and compliance
| Method and path | Permission | Limit |
|---|---|---|
| `POST /privacy/delete-request` | authenticated or guest session | S |
| `GET /privacy/export` | authenticated | S |

## Platform (operator only)
| Method and path | Permission | Limit |
|---|---|---|
| `GET /platform/tenants` | `platform:tenant:read` | S |
| `PATCH /platform/tenants/:id/status` | `platform:tenant:suspend` | S |
| `GET /platform/audit` | `platform:audit:read` | S |

## Ops
| Method and path | Auth | Notes |
|---|---|---|
| `GET /health` | none | Liveness |
| `GET /ready` | none | Checks Mongo, Redis, storage; optionally face service |
| `GET /metrics` | internal only (token or network restriction) | Prometheus format |
| `GET /version` | none | Returns git SHA |

## Outbound webhook events (signed with HMAC, retried with backoff)
`event.created`, `photo.processed`, `event.ready`, `guest.search.completed`, `subscription.updated`
Payload carries IDs and counts only, never embeddings or signed URLs.
