# io.casehub.flow.service.client.ClientApprovalService

**Package:** `io.casehub.flow.service.client`

**Kind:** `class`

## Fields

### `restClient` (`io.casehub.flow.service.client.api.OpsApprovalRestClient`)

## Constructors

### `public ClientApprovalService(io.casehub.flow.service.client.api.OpsApprovalRestClient restClient)`

#### Parameters

- `restClient` (`io.casehub.flow.service.client.api.OpsApprovalRestClient`)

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
