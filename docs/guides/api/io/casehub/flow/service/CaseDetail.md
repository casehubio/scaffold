# io.casehub.flow.service.CaseDetail

**Package:** `io.casehub.flow.service`

**Kind:** `record`

## Fields

### `caseId` (`java.util.UUID`)

### `caseType` (`java.lang.String`)

### `context` (`java.util.Map<java.lang.String,java.lang.Object>`)

### `createdAt` (`java.time.Instant`)

### `events` (`java.util.List<io.casehub.flow.service.CaseEvent>`)

### `milestones` (`java.util.List<io.casehub.flow.service.MilestoneStatus>`)

### `status` (`java.lang.String`)

### `subCases` (`java.util.List<io.casehub.flow.service.SubCaseSummary>`)

## Record Components

### `caseId` (`java.util.UUID`)

### `caseType` (`java.lang.String`)

### `context` (`java.util.Map<java.lang.String,java.lang.Object>`)

### `createdAt` (`java.time.Instant`)

### `events` (`java.util.List<io.casehub.flow.service.CaseEvent>`)

### `milestones` (`java.util.List<io.casehub.flow.service.MilestoneStatus>`)

### `status` (`java.lang.String`)

### `subCases` (`java.util.List<io.casehub.flow.service.SubCaseSummary>`)

## Constructors

### `public CaseDetail(java.util.UUID caseId, java.lang.String caseType, java.lang.String status, java.time.Instant createdAt, java.util.Map<java.lang.String,java.lang.Object> context, java.util.List<io.casehub.flow.service.SubCaseSummary> subCases, java.util.List<io.casehub.flow.service.CaseEvent> events, java.util.List<io.casehub.flow.service.MilestoneStatus> milestones)`

#### Parameters

- `caseId` (`java.util.UUID`)
- `caseType` (`java.lang.String`)
- `status` (`java.lang.String`)
- `createdAt` (`java.time.Instant`)
- `context` (`java.util.Map<java.lang.String,java.lang.Object>`)
- `subCases` (`java.util.List<io.casehub.flow.service.SubCaseSummary>`)
- `events` (`java.util.List<io.casehub.flow.service.CaseEvent>`)
- `milestones` (`java.util.List<io.casehub.flow.service.MilestoneStatus>`)

## Methods

### `public java.util.UUID caseId()`

### `public java.lang.String caseType()`

### `public java.util.Map<java.lang.String,java.lang.Object> context()`

### `public java.time.Instant createdAt()`

### `public final boolean equals(java.lang.Object o)`

#### Parameters

- `o` (`java.lang.Object`)

### `public java.util.List<io.casehub.flow.service.CaseEvent> events()`

### `public final int hashCode()`

### `public java.util.List<io.casehub.flow.service.MilestoneStatus> milestones()`

### `public java.lang.String status()`

### `public java.util.List<io.casehub.flow.service.SubCaseSummary> subCases()`

### `public final java.lang.String toString()`
