# RBAC specification

Two levels: **platform** (operator) and **tenant** (each studio). A user can belong to several
tenants through a `membership` carrying one role per tenant. Clients and guests are scoped to a
single **event**, not to the whole tenant.

## 1. Roles

| Role | Level | Description |
|---|---|---|
| `platform_admin` | Platform | Operator staff. Manages tenants, plans, abuse. Cannot read photo content. |
| `studio_owner` | Tenant | Business owner. Full control including billing and deleting the studio. |
| `studio_admin` | Tenant | Manages team, events, branding, integrations. No billing, cannot touch Owners. |
| `photographer` | Tenant | Creates and runs events they own or are assigned to. |
| `assistant` | Tenant | Uploads and culls photos on assigned events only. |
| `client` | Event | Couple or host. Views full gallery, favorites, approves selection. |
| `guest_full` | Event | Guest with whole-gallery access (studio grants per event). |
| `guest_partial` | Event | Default guest. Only own face-search matches plus the Highlights album. |
| `api_key` | Tenant | Machine credential. Scopes never exceed the creator's permissions. |

## 2. Scope suffixes

- no suffix: whole tenant (or whole platform for platform permissions)
- `:own`: only events where `event.ownerId === user.id`
- `:assigned`: only events listed in `membership.assignedEventIds` (or `eventAccess` for event-scoped roles)
- `:event`: only the single event the guest session or client access is bound to

## 3. Permission catalog

### Platform
- `platform:tenant:read`, `platform:tenant:suspend`, `platform:plan:manage`, `platform:audit:read`

### Tenant administration
- `billing:manage`, `tenant:delete`
- `team:invite`, `team:remove`, `team:role:update`
- `branding:manage`, `domain:manage`
- `apikey:manage`, `webhook:manage`
- `audit:read`

### Events and photos
- `event:create`, `event:read`, `event:update`, `event:delete`
- `photo:upload`, `photo:delete` (soft delete), `photo:restore`
- `curation:run`
- `share:manage` (create/revoke links and QR codes)
- `guestaccess:configure`
- `analytics:read`

### Viewing and guest actions
- `gallery:view_full`, `highlights:view`
- `favorite:create`
- `selection:approve`
- `download:original` (also requires event `downloadPolicy` to allow it)
- `facesearch:self`, `facesearch:group`
- `privacy:delete_own`

## 4. Role to permission map

| Permission | owner | admin | photographer | assistant | client | guest_full | guest_partial |
|---|---|---|---|---|---|---|---|
| `billing:manage` | yes | no | no | no | no | no | no |
| `tenant:delete` | yes | no | no | no | no | no | no |
| `team:invite` | yes | yes | no | no | no | no | no |
| `team:remove` | yes | yes (not owners) | no | no | no | no | no |
| `team:role:update` | yes | yes (not owners, not above own role) | no | no | no | no | no |
| `branding:manage` | yes | yes | no | no | no | no | no |
| `domain:manage` | yes | yes | no | no | no | no | no |
| `apikey:manage` | yes | yes | no | no | no | no | no |
| `webhook:manage` | yes | yes | no | no | no | no | no |
| `audit:read` | yes | yes | no | no | no | no | no |
| `event:create` | yes | yes | yes | no | no | no | no |
| `event:read` | yes | yes | `:own` | `:assigned` | `:event` | `:event` | `:event` (limited) |
| `event:update` | yes | yes | `:own` | no | no | no | no |
| `event:delete` | yes | yes | `:own` | no | no | no | no |
| `photo:upload` | yes | yes | `:own` | `:assigned` | no | no | no |
| `photo:delete` (soft) | yes | yes | `:own` | `:assigned` | no | no | no |
| `photo:restore` | yes | yes | `:own` | no | no | no | no |
| `curation:run` | yes | yes | `:own` | `:assigned` | no | no | no |
| `share:manage` | yes | yes | `:own` | no | no | no | no |
| `guestaccess:configure` | yes | yes | `:own` | no | no | no | no |
| `analytics:read` | yes | yes | `:own` | no | no | no | no |
| `gallery:view_full` | yes | yes | `:own` | `:assigned` | `:event` | `:event` | no |
| `highlights:view` | yes | yes | `:own` | `:assigned` | `:event` | `:event` | `:event` |
| `favorite:create` | yes | yes | yes | no | `:event` | `:event` | own matches only |
| `selection:approve` | no | no | no | no | `:event` | no | no |
| `download:original` | yes | yes | `:own` | `:assigned` | policy | policy | policy, own matches only |
| `facesearch:self` | yes | yes | yes | yes | `:event` | `:event` | `:event` |
| `facesearch:group` | yes | yes | yes | no | `:event` | `:event` | no |
| `privacy:delete_own` | n/a | n/a | n/a | n/a | yes | yes | yes |

Platform admin holds only the `platform:*` permissions plus read of audit logs. Platform admin has
**no** photo, gallery, face search, or billing-change permission. Support access to a tenant requires
the studio owner to grant a time-limited support membership, which is itself audit-logged.

API key scopes: a key lists explicit permissions chosen at creation. Allowed scope set is the intersection
of what the creating user holds and what API keys may ever hold (no `billing:manage`, `tenant:delete`,
`team:*`, or `apikey:manage`).

## 5. Guest access model

- Guests have no account by default. After the consent screen, the server issues a **guest session token**:
  signed, expiring (default 24 hours), bound to `tenantId`, `eventId`, `accessMode`, and `consentVersion`.
- `guest_partial` (default): can list only photos returned by their own face search plus the Highlights album.
  Cannot list the full gallery, cannot enumerate photo IDs, cannot run group search.
- `guest_full`: studio-granted per event; can browse the full gallery.
- A studio may disable face search for an event, or require studio approval before a guest search runs.
- Group search for `guest_partial` is not allowed. For `guest_full` and `client`, selecting another person
  requires that the studio has enabled people-selection for the event.

## 6. Enforcement rules

1. **Deny by default.** Each route declares `requirePermission('<permission>')`. A route with no declaration fails the
   startup check (write a test that walks the router and fails if any route lacks a declaration).
2. **Three checks per request**: (a) authenticated, (b) membership in this tenant carries the permission,
   (c) for `:own`, `:assigned`, `:event` scopes, the resource's event matches the scope.
3. **Tenant scope from the token, not the request.** Resolve `tenantId` from the verified session or API key.
   Reject any request whose path or body `tenantId` differs.
4. **Scoped repository** injects `tenantId` into every query. Raw collection access outside the repository is a lint error.
5. **Scope everywhere**: signed URL generation, vector queries, background jobs, exports, webhooks, and analytics
   re-check tenant and event.
6. **No privilege escalation**: nobody can grant a role above their own; only owners create or remove owners;
   the last owner cannot be removed or demoted; admins cannot modify owners.
7. **Resource existence**: return `404` (not `403`) when a resource exists in another tenant, to avoid leaking existence.
8. **Audit log** these actions: role changes, member removal, share-link create/revoke, original downloads,
   photo and event deletion, API key create/revoke/use, support access grants, privacy delete requests.
9. **Rate limits are permission-aware**: stricter limits for guest endpoints than for studio endpoints.

## 7. Required automated tests

### 7.1 Role-by-route matrix test
Table-driven test. For every registered route and for each of the 9 roles plus "unauthenticated", assert the expected
status (`2xx` allowed or `401/403/404` denied) against the map in section 4. Fixtures: two tenants (A and B), events
owned by different photographers, assistant assigned to one event only, a client and guests bound to one event.
The test fails if a route exists that is not in the matrix.

### 7.2 Tenant isolation tests
- User in tenant A requests tenant B's event, photo, share link, export, analytics, and webhook deliveries: all denied.
- Vector search from tenant A never returns tenant B faces even with identical embeddings (seed duplicates on purpose).
- Signed URLs generated for tenant A cannot be reused to fetch tenant B objects.
- Background jobs refuse payloads where the stored `tenantId` does not match the resource.

### 7.3 Scope tests
- Photographer cannot touch an event owned by another photographer.
- Assistant can upload to the assigned event, cannot upload to another, cannot hard delete, cannot create share links.
- Client cannot upload, delete, or manage sharing.
- `guest_partial` cannot call the gallery list endpoint or fetch a photo ID that was not in their match set.

### 7.4 Escalation tests
- Admin cannot promote anyone to owner, cannot demote or remove an owner.
- Photographer cannot change roles.
- Last owner cannot leave.
- API key cannot create other API keys or change billing.

### 7.5 Token tests
- Expired, tampered, and wrong-event guest tokens rejected.
- Refresh token reuse is detected and revokes the session family.
