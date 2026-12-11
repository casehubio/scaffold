# io.casehub.flow.service.ApprovalService

**Package:** `io.casehub.flow.service`

**Kind:** `interface`

## Methods

### `public abstract void approve(java.util.UUID approvalId, java.lang.String actorId)`

#### Parameters

- `approvalId` (`java.util.UUID`)
- `actorId` (`java.lang.String`)

### `public abstract io.casehub.flow.service.ApprovalDetail getApproval(java.util.UUID approvalId)`

#### Parameters

- `approvalId` (`java.util.UUID`)

### `public abstract java.util.List<io.casehub.flow.service.ApprovalSummary> listPendingApprovals(java.lang.String tenancyId)`

#### Parameters

- `tenancyId` (`java.lang.String`)

### `public abstract void reject(java.util.UUID approvalId, java.lang.String actorId, java.lang.String reason)`

#### Parameters

- `approvalId` (`java.util.UUID`)
- `actorId` (`java.lang.String`)
- `reason` (`java.lang.String`)
