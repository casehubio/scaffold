# io.casehub.flow.service.embedded.EmbeddedCaseService

**Package:** `io.casehub.flow.service.embedded`

**Kind:** `class`

## Fields

### `engineCaseApi` (`EngineCaseApi`)

## Constructors

### `public EmbeddedCaseService(EngineCaseApi engineCaseApi)`

#### Parameters

- `engineCaseApi` (`EngineCaseApi`)

## Methods

### `public io.casehub.flow.service.CaseDetail getCaseDetail(java.util.UUID caseId, java.lang.String tenancyId)`

#### Parameters

- `caseId` (`java.util.UUID`)
- `tenancyId` (`java.lang.String`)

### `public java.util.List<io.casehub.flow.service.CaseSummary> listActiveCases(java.lang.String tenancyId)`

#### Parameters

- `tenancyId` (`java.lang.String`)

### `private io.casehub.flow.service.CaseSummary toSummary(CaseInstanceView view)`

#### Parameters

- `view` (`CaseInstanceView`)
