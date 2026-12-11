# io.casehub.flow.service.client.ClientCaseService

**Package:** `io.casehub.flow.service.client`

**Kind:** `class`

## Fields

### `restClient` (`io.casehub.flow.service.client.api.EngineCaseRestClient`)

## Constructors

### `public ClientCaseService(io.casehub.flow.service.client.api.EngineCaseRestClient restClient)`

#### Parameters

- `restClient` (`io.casehub.flow.service.client.api.EngineCaseRestClient`)

## Methods

### `public io.casehub.flow.service.CaseDetail getCaseDetail(java.util.UUID caseId, java.lang.String tenancyId)`

#### Parameters

- `caseId` (`java.util.UUID`)
- `tenancyId` (`java.lang.String`)

### `public java.util.List<io.casehub.flow.service.CaseSummary> listActiveCases(java.lang.String tenancyId)`

#### Parameters

- `tenancyId` (`java.lang.String`)
