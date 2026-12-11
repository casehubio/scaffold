# io.casehub.flow.service.client.api.OpsLoopTopologyDto

**Package:** `io.casehub.flow.service.client.api`

**Kind:** `record`

## Fields

### `actualStatuses` (`java.util.List<io.casehub.flow.service.client.api.OpsNodeStatusDto>`)

### `desiredNodes` (`java.util.List<io.casehub.flow.service.client.api.OpsTopologyNodeDto>`)

### `loopKey` (`java.lang.String`)

## Record Components

### `actualStatuses` (`java.util.List<io.casehub.flow.service.client.api.OpsNodeStatusDto>`)

### `desiredNodes` (`java.util.List<io.casehub.flow.service.client.api.OpsTopologyNodeDto>`)

### `loopKey` (`java.lang.String`)

## Constructors

### `public OpsLoopTopologyDto(java.lang.String loopKey, java.util.List<io.casehub.flow.service.client.api.OpsTopologyNodeDto> desiredNodes, java.util.List<io.casehub.flow.service.client.api.OpsNodeStatusDto> actualStatuses)`

#### Parameters

- `loopKey` (`java.lang.String`)
- `desiredNodes` (`java.util.List<io.casehub.flow.service.client.api.OpsTopologyNodeDto>`)
- `actualStatuses` (`java.util.List<io.casehub.flow.service.client.api.OpsNodeStatusDto>`)

## Methods

### `public java.util.List<io.casehub.flow.service.client.api.OpsNodeStatusDto> actualStatuses()`

### `public java.util.List<io.casehub.flow.service.client.api.OpsTopologyNodeDto> desiredNodes()`

### `public final boolean equals(java.lang.Object o)`

#### Parameters

- `o` (`java.lang.Object`)

### `public final int hashCode()`

### `public java.lang.String loopKey()`

### `public final java.lang.String toString()`
