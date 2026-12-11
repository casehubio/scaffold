# io.casehub.flow.rest.ApprovalResource

**Package:** `io.casehub.flow.rest`

**Kind:** `class`

## Fields

### `approvalService` (`io.casehub.flow.service.ApprovalService`)

### `currentPrincipal` (`CurrentPrincipal`)

## Constructors

### `public ApprovalResource()`

## Methods

### `public void approve(java.util.UUID approvalId)`

#### Parameters

- `approvalId` (`java.util.UUID`)

### `public io.casehub.flow.service.ApprovalDetail getApproval(java.util.UUID approvalId)`

#### Parameters

- `approvalId` (`java.util.UUID`)

### `public java.util.List<io.casehub.flow.service.ApprovalSummary> listPendingApprovals()`

### `public void reject(java.util.UUID approvalId, java.lang.String reason)`

#### Parameters

- `approvalId` (`java.util.UUID`)
- `reason` (`java.lang.String`)
