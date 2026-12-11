# io.casehub.flow.service.client.api.EngineCaseRestClient

**Package:** `io.casehub.flow.service.client.api`

**Kind:** `interface`

## Methods

### `public abstract CaseInstanceView getCaseById(java.util.UUID caseId, java.lang.String tenancyId)`

#### Parameters

- `caseId` (`java.util.UUID`)
- `tenancyId` (`java.lang.String`)

### `public abstract java.util.List<PlanItemView> getPlanItems(java.util.UUID caseId, java.lang.String tenancyId)`

#### Parameters

- `caseId` (`java.util.UUID`)
- `tenancyId` (`java.lang.String`)

### `public abstract CasePage listCases(CaseStatus status, java.lang.String namespace, java.lang.String name, java.lang.String tenancyId, java.lang.Integer offset, java.lang.Integer limit)`

#### Parameters

- `status` (`CaseStatus`)
- `namespace` (`java.lang.String`)
- `name` (`java.lang.String`)
- `tenancyId` (`java.lang.String`)
- `offset` (`java.lang.Integer`)
- `limit` (`java.lang.Integer`)
