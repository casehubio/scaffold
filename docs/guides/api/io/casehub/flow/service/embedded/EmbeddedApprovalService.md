# io.casehub.flow.service.embedded.EmbeddedApprovalService

**Package:** `io.casehub.flow.service.embedded`

**Kind:** `class`

## Fields

### `opsApprovalApi` (`OpsApprovalApi`)

## Constructors

### `public EmbeddedApprovalService(OpsApprovalApi opsApprovalApi)`

#### Parameters

- `opsApprovalApi` (`OpsApprovalApi`)

## Methods

### `public void approve(java.util.UUID approvalId, java.lang.String actorId)`

#### Parameters

- `approvalId` (`java.util.UUID`)
- `actorId` (`java.lang.String`)

### `public io.casehub.flow.service.ApprovalDetail getApproval(java.util.UUID approvalId)`

#### Parameters

- `approvalId` (`java.util.UUID`)

### `public java.util.List<io.casehub.flow.service.ApprovalSummary> listPendingApprovals(java.lang.String tenancyId)`

#### Parameters

- `tenancyId` (`java.lang.String`)

### `public void reject(java.util.UUID approvalId, java.lang.String actorId, java.lang.String reason)`

#### Parameters

- `approvalId` (`java.util.UUID`)
- `actorId` (`java.lang.String`)
- `reason` (`java.lang.String`)

### `private io.casehub.flow.service.ApprovalSummary toSummary(ApprovalView view)`

#### Parameters

- `view` (`ApprovalView`)
