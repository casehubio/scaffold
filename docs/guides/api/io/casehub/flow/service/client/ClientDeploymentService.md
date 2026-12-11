# io.casehub.flow.service.client.ClientDeploymentService

**Package:** `io.casehub.flow.service.client`

**Kind:** `class`

## Fields

### `restClient` (`io.casehub.flow.service.client.api.OpsDeploymentRestClient`)

## Constructors

### `public ClientDeploymentService()`

## Methods

### `public void deploy(java.util.UUID applicationId)`

#### Parameters

- `applicationId` (`java.util.UUID`)

### `public io.casehub.flow.service.DeploymentRecord getCurrentDeployment(java.util.UUID applicationId)`

#### Parameters

- `applicationId` (`java.util.UUID`)

### `public java.util.List<io.casehub.flow.service.DeploymentRecord> listDeployments(java.util.UUID applicationId)`

#### Parameters

- `applicationId` (`java.util.UUID`)

### `public void rollback(java.util.UUID applicationId)`

#### Parameters

- `applicationId` (`java.util.UUID`)

### `static io.casehub.flow.service.DeploymentRecord toRecord(io.casehub.flow.service.client.api.OpsDeploymentRecordDto dto)`

#### Parameters

- `dto` (`io.casehub.flow.service.client.api.OpsDeploymentRecordDto`)
