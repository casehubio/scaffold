# io.casehub.flow.service.embedded.EmbeddedReconciliationService

**Package:** `io.casehub.flow.service.embedded`

**Kind:** `class`

## Fields

### `reconciliationApi` (`OpsReconciliationApi`)

## Constructors

### `public EmbeddedReconciliationService()`

## Methods

### `public io.casehub.flow.service.ReconciliationStatus getStatus(java.util.UUID applicationId)`

#### Parameters

- `applicationId` (`java.util.UUID`)

### `static io.casehub.flow.service.ReconciliationStatus toStatus(OpsReconciliationApi.ReconciliationStatus ops)`

#### Parameters

- `ops` (`OpsReconciliationApi.ReconciliationStatus`)

### `public void triggerReconciliation(java.util.UUID applicationId)`

#### Parameters

- `applicationId` (`java.util.UUID`)
