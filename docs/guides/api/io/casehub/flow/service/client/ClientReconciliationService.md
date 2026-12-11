# io.casehub.flow.service.client.ClientReconciliationService

**Package:** `io.casehub.flow.service.client`

**Kind:** `class`

## Fields

### `restClient` (`io.casehub.flow.service.client.api.OpsReconciliationRestClient`)

## Constructors

### `public ClientReconciliationService()`

## Methods

### `public io.casehub.flow.service.ReconciliationStatus getStatus(java.util.UUID applicationId)`

#### Parameters

- `applicationId` (`java.util.UUID`)

### `static io.casehub.flow.service.ReconciliationStatus toStatus(io.casehub.flow.service.client.api.OpsReconciliationStatusDto dto)`

#### Parameters

- `dto` (`io.casehub.flow.service.client.api.OpsReconciliationStatusDto`)

### `public void triggerReconciliation(java.util.UUID applicationId)`

#### Parameters

- `applicationId` (`java.util.UUID`)
