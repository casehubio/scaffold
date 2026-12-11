# io.casehub.flow.app.AppLoader

**Package:** `io.casehub.flow.app`

**Kind:** `class`

## Fields

### `YAML` (`ObjectMapper`)

## Constructors

### `public AppLoader()`

## Methods

### `public static java.util.Optional<io.casehub.flow.app.AppConfig> loadFromClasspath()`

### `public static java.util.Optional<io.casehub.flow.app.AppConfig> parse(java.lang.String yaml)`

#### Parameters

- `yaml` (`java.lang.String`)

### `private static java.util.List<java.lang.String> readStringList(JsonNode parent, java.lang.String field)`

#### Parameters

- `parent` (`JsonNode`)
- `field` (`java.lang.String`)
