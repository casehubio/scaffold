# io.casehub.flow.service.client.api.OpsApprovalRestClient

**Package:** `io.casehub.flow.service.client.api`

**Kind:** `interface`

## Methods

### `public abstract void approve(java.util.UUID id, java.lang.String actorId)`

#### Parameters

- `id` (`java.util.UUID`)
- `actorId` (`java.lang.String`)

### `public abstract ApprovalView getApproval(java.util.UUID id)`

#### Parameters

- `id` (`java.util.UUID`)

### `public abstract java.util.List<ApprovalView> listApprovals()`

### `public abstract void reject(java.util.UUID id, java.lang.String actorId, java.lang.String reason)`

#### Parameters

- `id` (`java.util.UUID`)
- `actorId` (`java.lang.String`)
- `reason` (`java.lang.String`)
