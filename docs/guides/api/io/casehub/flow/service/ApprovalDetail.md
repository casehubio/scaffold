# io.casehub.flow.service.ApprovalDetail

**Package:** `io.casehub.flow.service`

**Kind:** `record`

## Fields

### `action` (`java.lang.String`)

### `approvalId` (`java.util.UUID`)

### `assigneeId` (`java.lang.String`)

### `cluster` (`java.lang.String`)

### `createdAt` (`java.time.Instant`)

### `namespace` (`java.lang.String`)

### `nodeId` (`java.lang.String`)

### `precedents` (`java.util.List<io.casehub.flow.service.CbrMatch>`)

### `risk` (`java.lang.String`)

### `status` (`java.lang.String`)

### `summary` (`java.lang.String`)

## Record Components

### `action` (`java.lang.String`)

### `approvalId` (`java.util.UUID`)

### `assigneeId` (`java.lang.String`)

### `cluster` (`java.lang.String`)

### `createdAt` (`java.time.Instant`)

### `namespace` (`java.lang.String`)

### `nodeId` (`java.lang.String`)

### `precedents` (`java.util.List<io.casehub.flow.service.CbrMatch>`)

### `risk` (`java.lang.String`)

### `status` (`java.lang.String`)

### `summary` (`java.lang.String`)

## Constructors

### `public ApprovalDetail(java.util.UUID approvalId, java.lang.String nodeId, java.lang.String action, java.lang.String risk, java.lang.String summary, java.lang.String cluster, java.lang.String namespace, java.lang.String status, java.lang.String assigneeId, java.time.Instant createdAt, java.util.List<io.casehub.flow.service.CbrMatch> precedents)`

#### Parameters

- `approvalId` (`java.util.UUID`)
- `nodeId` (`java.lang.String`)
- `action` (`java.lang.String`)
- `risk` (`java.lang.String`)
- `summary` (`java.lang.String`)
- `cluster` (`java.lang.String`)
- `namespace` (`java.lang.String`)
- `status` (`java.lang.String`)
- `assigneeId` (`java.lang.String`)
- `createdAt` (`java.time.Instant`)
- `precedents` (`java.util.List<io.casehub.flow.service.CbrMatch>`)

## Methods

### `public java.lang.String action()`

### `public java.util.UUID approvalId()`

### `public java.lang.String assigneeId()`

### `public java.lang.String cluster()`

### `public java.time.Instant createdAt()`

### `public final boolean equals(java.lang.Object o)`

#### Parameters

- `o` (`java.lang.Object`)

### `public final int hashCode()`

### `public java.lang.String namespace()`

### `public java.lang.String nodeId()`

### `public java.util.List<io.casehub.flow.service.CbrMatch> precedents()`

### `public java.lang.String risk()`

### `public java.lang.String status()`

### `public java.lang.String summary()`

### `public final java.lang.String toString()`
