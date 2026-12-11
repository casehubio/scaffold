# io.casehub.flow.service.embedded.EmbeddedDeploymentService

**Package:** `io.casehub.flow.service.embedded`

**Kind:** `class`

## Fields

### `deploymentApi` (`OpsDeploymentApi`)

## Constructors

### `public EmbeddedDeploymentService()`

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

### `static io.casehub.flow.service.DeploymentRecord toRecord(DeploymentRecordEntity entity)`

#### Parameters

- `entity` (`DeploymentRecordEntity`)
