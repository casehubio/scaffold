# io.casehub.flow.service.client.api.OpsDeploymentRestClient

**Package:** `io.casehub.flow.service.client.api`

**Kind:** `interface`

## Methods

### `public abstract void deploy(java.util.UUID applicationId)`

#### Parameters

- `applicationId` (`java.util.UUID`)

### `public abstract io.casehub.flow.service.client.api.OpsDeploymentRecordDto getCurrentDeployment(java.util.UUID applicationId)`

#### Parameters

- `applicationId` (`java.util.UUID`)

### `public abstract java.util.List<io.casehub.flow.service.client.api.OpsDeploymentRecordDto> listDeployments(java.util.UUID applicationId)`

#### Parameters

- `applicationId` (`java.util.UUID`)

### `public abstract void rollback(java.util.UUID applicationId)`

#### Parameters

- `applicationId` (`java.util.UUID`)
