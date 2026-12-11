# io.casehub.flow.service.client.ClientTopologyCatalogueService

**Package:** `io.casehub.flow.service.client`

**Kind:** `class`

## Fields

### `restClient` (`io.casehub.flow.service.client.api.ScaffoldCatalogueRestClient`)

## Constructors

### `public ClientTopologyCatalogueService(io.casehub.flow.service.client.api.ScaffoldCatalogueRestClient restClient)`

#### Parameters

- `restClient` (`io.casehub.flow.service.client.api.ScaffoldCatalogueRestClient`)

## Methods

### `public io.casehub.flow.service.DeployResult deploy(java.lang.String name, java.lang.String tenancyId)`

#### Parameters

- `name` (`java.lang.String`)
- `tenancyId` (`java.lang.String`)

### `public io.casehub.flow.service.TopologyPlan getTopologyPlan(java.lang.String name)`

#### Parameters

- `name` (`java.lang.String`)

### `public java.util.List<io.casehub.flow.service.TopologyEntry> listTopologies()`
