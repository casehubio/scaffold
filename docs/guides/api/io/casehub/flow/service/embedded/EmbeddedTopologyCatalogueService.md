# io.casehub.flow.service.embedded.EmbeddedTopologyCatalogueService

**Package:** `io.casehub.flow.service.embedded`

**Kind:** `class`

## Fields

### `compilerService` (`TopologyCompilerService`)

### `engineCaseApi` (`EngineCaseApi`)

### `planner` (`TransitionPlanner`)

### `topologyBasePath` (`java.lang.String`)

## Constructors

### `public EmbeddedTopologyCatalogueService(TopologyCompilerService compilerService, EngineCaseApi engineCaseApi, java.util.Optional<java.lang.String> topologyBasePath)`

#### Parameters

- `compilerService` (`TopologyCompilerService`)
- `engineCaseApi` (`EngineCaseApi`)
- `topologyBasePath` (`java.util.Optional<java.lang.String>`)

## Methods

### `public io.casehub.flow.service.DeployResult deploy(java.lang.String name, java.lang.String tenancyId)`

#### Parameters

- `name` (`java.lang.String`)
- `tenancyId` (`java.lang.String`)

### `public io.casehub.flow.service.TopologyPlan getTopologyPlan(java.lang.String name)`

#### Parameters

- `name` (`java.lang.String`)

### `public java.util.List<io.casehub.flow.service.TopologyEntry> listTopologies()`

### `private java.lang.String readFileFromTopology(java.lang.String topologyName, java.lang.String fileName)`

#### Parameters

- `topologyName` (`java.lang.String`)
- `fileName` (`java.lang.String`)

### `private java.util.Map<java.lang.String,java.lang.String> readMetadata(java.lang.String name)`

#### Parameters

- `name` (`java.lang.String`)

### `private io.casehub.flow.service.GraphView toGraphView(DesiredStateGraph graph)`

#### Parameters

- `graph` (`DesiredStateGraph`)

### `private java.util.List<java.util.List<io.casehub.flow.service.PlanStep>> toLayers(java.util.List<java.util.List<OrderedStep>> layers)`

#### Parameters

- `layers` (`java.util.List<java.util.List<OrderedStep>>`)

### `private io.casehub.flow.service.PlanView toPlanView(TransitionPlan plan)`

#### Parameters

- `plan` (`TransitionPlan`)

### `private void validateTopologyName(java.lang.String topologyName)`

#### Parameters

- `topologyName` (`java.lang.String`)
