# Data model (MongoDB)

Rules:
- Every collection except `plans` carries `tenantId` and uses it as the first key of its main indexes.
- All access goes through the scoped repository (see `AGENTS.md`).
- IDs are ObjectIds; timestamps are UTC dates (`createdAt`, `updatedAt`).

## tenants
`name`, `slug` (unique), `planId`, `status` (`active` | `suspended`), `branding { logoKey, primaryColor, theme }`,
`customDomain` (optional), `createdAt`

## plans
`code` (`free` | `pro` | `studio`), `limits { events, photosPerMonth, storageBytes }`, `features[]`

## users
`email` (unique), `passwordHash`, `twoFactorSecret` (optional, encrypted), `emailVerifiedAt`, `createdAt`

## memberships
`tenantId`, `userId`, `role` (`studio_owner` | `studio_admin` | `photographer` | `assistant`),
`assignedEventIds[]`, `createdAt`
Index: unique `(tenantId, userId)`

## eventAccess (clients and invited event-scoped users)
`tenantId`, `eventId`, `userId` or `email`, `role` (`client`), `inviteTokenHash`, `acceptedAt`
Index: `(tenantId, eventId)`

## events
`tenantId`, `name`, `date`, `ownerId`, `status` (`draft` | `processing` | `live` | `archived`),
`guestAccessMode` (`partial` | `full`), `downloadPolicy` (`none` | `own_matches` | `all`),
`faceSearchEnabled`, `requireApprovalForSearch`, `peopleSelectionEnabled`,
`retentionDays`, `consentText`, `consentVersion`, `createdAt`
Indexes: `(tenantId, status, date)`, `(tenantId, ownerId)`

## albums
`tenantId`, `eventId`, `name`, `type` (`all` | `highlights` | `shortlist`)
Index: `(tenantId, eventId, type)`

## photos
`tenantId`, `eventId`, `storageKey`, `thumbKeys { sm, md }`, `width`, `height`, `bytes`, `contentType`,
`status` (`uploaded` | `processing` | `ready` | `failed`), `failureReason`, `attempts`,
`phash`, `blurScore`, `eyesClosedFlag`, `burstGroupId`, `isBestOfBurst`, `hiddenByCuration`,
`takenAt`, `uploadedBy`, `deletedAt` (soft delete)
Indexes: `(tenantId, eventId, status)`, `(tenantId, eventId, takenAt)`, `(tenantId, eventId, burstGroupId)`,
`(tenantId, eventId, phash)`

## faces
`tenantId`, `eventId`, `photoId`, `bbox [x,y,w,h]`, `embedding` (float vector, e.g. 512 dimensions),
`quality`, `clusterId`, `landmarks` (optional), `createdAt`, `expiresAt`
Indexes: `(tenantId, eventId, clusterId)`, `(tenantId, eventId, photoId)`, TTL on `expiresAt`
Vector index on `embedding` with filter fields `tenantId` and `eventId`.

## persons (face clusters)
`tenantId`, `eventId`, `clusterId`, `label` (optional, e.g. "Bride"), `faceCount`, `representativeFaceId`
Index: unique `(tenantId, eventId, clusterId)`

## guestSessions
`tenantId`, `eventId`, `accessMode`, `consentAt`, `consentVersion`, `ipHash`, `userAgentHash`,
`matchedPhotoIds[]` (cache of this guest's matches), `expiresAt`
Indexes: TTL on `expiresAt`, `(tenantId, eventId)`

## guestEmbeddings (only if the guest opts in to be notified of new photos)
`sessionId`, `tenantId`, `eventId`, `embedding`, `contact` (encrypted), `expiresAt`
Index: TTL on `expiresAt`

## favorites
`tenantId`, `eventId`, `photoId`, `actorType` (`user` | `guest`), `actorId`, `createdAt`
Index: unique `(tenantId, eventId, photoId, actorType, actorId)`

## shareLinks
`tenantId`, `eventId`, `tokenHash` (unique), `mode` (`guest_partial` | `guest_full`), `expiresAt`, `revokedAt`,
`createdBy`, `scanCount`
Index: unique `tokenHash`, `(tenantId, eventId)`

## subscriptions
`tenantId`, `planId`, `providerCustomerId`, `providerSubscriptionId`, `status`, `currentPeriodEnd`, `gracePeriodEnd`
Index: unique `tenantId`

## usage
`tenantId`, `month` (YYYY-MM), `photosProcessed`, `storageBytes`, `searches`, `apiCalls`
Index: unique `(tenantId, month)`

## apiKeys
`tenantId`, `name`, `keyPrefix`, `hashedKey`, `scopes[]`, `createdBy`, `lastUsedAt`, `revokedAt`
Index: unique `keyPrefix`

## webhooks and webhookDeliveries
webhooks: `tenantId`, `url`, `secretHash`, `events[]`, `active`, `failureCount`
deliveries: `tenantId`, `webhookId`, `event`, `payload`, `status`, `attempts`, `nextAttemptAt`, `lastResponseCode`
Index: `(status, nextAttemptAt)`

## outbox
`type`, `payload`, `tenantId`, `status` (`pending` | `processing` | `published` | `failed`),
`attempts`, `lockedAt`, `createdAt`, `publishedAt`
Indexes: `(status, createdAt)`, TTL on `publishedAt` (cleanup of old published rows)

## consentRecords
`tenantId`, `eventId`, `subjectRef` (guest session or user), `consentVersion`, `grantedAt`, `withdrawnAt`
Index: `(tenantId, eventId, subjectRef)`

## auditLogs
`tenantId`, `actorType`, `actorId`, `action`, `entityType`, `entityId`, `ipHash`, `meta`, `ts`
Index: `(tenantId, ts)`, `(tenantId, action, ts)`

## refreshTokens (session families)
`userId`, `familyId`, `tokenHash`, `usedAt`, `revokedAt`, `expiresAt`, `ipHash`, `userAgentHash`
Indexes: unique `tokenHash`, `(familyId)`, TTL on `expiresAt`

## Notes
- Vector dimension depends on the chosen model; store the model name and version on each face for future re-embedding.
- Retention job deletes `faces`, `guestEmbeddings`, `guestSessions` after `event.retentionDays`, and honors
  `privacy:delete_own` requests immediately.
- Soft-deleted photos are hidden from every read path; a purge job removes objects after a grace period.
