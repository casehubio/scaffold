# io.casehub.flow.rest.DeploymentResource

**Package:** `io.casehub.flow.rest`

**Kind:** `class`

## Fields

### `deploymentService` (`io.casehub.flow.service.DeploymentService`)

## Constructors

### `public DeploymentResource()`

## Methods

### `public Response deploy(java.util.UUID applicationId)`

#### Parameters

- `applicationId` (`java.util.UUID`)

### `public Response getCurrentDeployment(java.util.UUID applicationId)`

#### Parameters

- `applicationId` (`java.util.UUID`)

### `public java.util.List<io.casehub.flow.service.DeploymentRecord> listDeployments(java.util.UUID applicationId)`

#### Parameters

- `applicationId` (`java.util.UUID`)

### `public Response rollback(java.util.UUID applicationId)`

#### Parameters

- `applicationId` (`java.util.UUID`)
