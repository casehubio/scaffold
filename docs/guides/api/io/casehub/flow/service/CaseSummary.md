# io.casehub.flow.service.CaseSummary

**Package:** `io.casehub.flow.service`

**Kind:** `record`

## Fields

### `applicationId` (`java.util.UUID`)

### `caseId` (`java.util.UUID`)

### `caseType` (`java.lang.String`)

### `createdAt` (`java.time.Instant`)

### `escalationState` (`java.lang.String`)

### `nodeId` (`java.lang.String`)

### `status` (`java.lang.String`)

### `subCaseCount` (`int`)

## Record Components

### `applicationId` (`java.util.UUID`)

### `caseId` (`java.util.UUID`)

### `caseType` (`java.lang.String`)

### `createdAt` (`java.time.Instant`)

### `escalationState` (`java.lang.String`)

### `nodeId` (`java.lang.String`)

### `status` (`java.lang.String`)

### `subCaseCount` (`int`)

## Constructors

### `public CaseSummary(java.util.UUID caseId, java.lang.String caseType, java.lang.String status, java.time.Instant createdAt, int subCaseCount, java.lang.String escalationState, java.util.UUID applicationId, java.lang.String nodeId)`

#### Parameters

- `caseId` (`java.util.UUID`)
- `caseType` (`java.lang.String`)
- `status` (`java.lang.String`)
- `createdAt` (`java.time.Instant`)
- `subCaseCount` (`int`)
- `escalationState` (`java.lang.String`)
- `applicationId` (`java.util.UUID`)
- `nodeId` (`java.lang.String`)

## Methods

### `public java.util.UUID applicationId()`

### `public java.util.UUID caseId()`

### `public java.lang.String caseType()`

### `public java.time.Instant createdAt()`

### `public final boolean equals(java.lang.Object o)`

#### Parameters

- `o` (`java.lang.Object`)

### `public java.lang.String escalationState()`

### `public final int hashCode()`

### `public java.lang.String nodeId()`

### `public java.lang.String status()`

### `public int subCaseCount()`

### `public final java.lang.String toString()`
