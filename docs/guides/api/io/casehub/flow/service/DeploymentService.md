# io.casehub.flow.service.DeploymentService

**Package:** `io.casehub.flow.service`

**Kind:** `interface`

## Methods

### `public abstract void deploy(java.util.UUID applicationId)`

#### Parameters

- `applicationId` (`java.util.UUID`)

### `public abstract io.casehub.flow.service.DeploymentRecord getCurrentDeployment(java.util.UUID applicationId)`

#### Parameters

- `applicationId` (`java.util.UUID`)

### `public abstract java.util.List<io.casehub.flow.service.DeploymentRecord> listDeployments(java.util.UUID applicationId)`

#### Parameters

- `applicationId` (`java.util.UUID`)

### `public abstract void rollback(java.util.UUID applicationId)`

#### Parameters

- `applicationId` (`java.util.UUID`)
