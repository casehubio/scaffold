# io.casehub.flow.loader.YamlCaseDefinitionLoader

**Package:** `io.casehub.flow.loader`

**Kind:** `class`

Scans classpath for YAML case definitions and registers them with the engine.

<p>Looks for *.yaml and *.yml files in:

<ul>
  <li>src/main/resources/casehub/
  <li>src/main/resources/cases/
</ul>

<p>YAML definitions are converted to `CaseDefinition` via `CaseDefinitionYamlMapper`
and registered via `CaseDefinitionRegistry`.

## Fields

### `LOG` (`Logger`)

### `SCAN_PATHS` (`java.lang.String[]`)

### `caseDefinitionRegistry` (`CaseDefinitionRegistry`)

## Constructors

### `public YamlCaseDefinitionLoader()`

## Methods

### `private void loadAndRegister(java.lang.String resourcePath)`

#### Parameters

- `resourcePath` (`java.lang.String`)

### `void onStart(StartupEvent event)`

#### Parameters

- `event` (`StartupEvent`)

### `private int scanAndRegister(java.lang.String resourcePath)`

#### Parameters

- `resourcePath` (`java.lang.String`)
