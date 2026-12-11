# io.casehub.flow.rest.ModuleRegistryResource

**Package:** `io.casehub.flow.rest`

**Kind:** `class`

## Fields

### `modules` (`java.util.List<java.lang.String>`)

## Constructors

### `public ModuleRegistryResource(io.casehub.flow.app.AppProducer appProducer)`

#### Parameters

- `appProducer` (`io.casehub.flow.app.AppProducer`)

## Methods

### `public java.util.Map<java.lang.String,java.util.List<java.lang.String>> getModules()`

### `private static boolean probeClass(java.lang.String className)`

#### Parameters

- `className` (`java.lang.String`)

### `private static void probeModule(java.lang.String className, java.lang.String moduleName, java.util.List<java.lang.String> target)`

#### Parameters

- `className` (`java.lang.String`)
- `moduleName` (`java.lang.String`)
- `target` (`java.util.List<java.lang.String>`)

### `private static java.lang.String resolveProbeClass(java.lang.String moduleName)`

#### Parameters

- `moduleName` (`java.lang.String`)
