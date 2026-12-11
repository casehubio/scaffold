# io.casehub.flow.rest.ReconciliationEventResource

**Package:** `io.casehub.flow.rest`

**Kind:** `class`

## Fields

### `subscribers` (`java.util.concurrent.CopyOnWriteArrayList<java.util.function.Consumer<java.lang.String>>`)

## Constructors

### `public ReconciliationEventResource()`

## Methods

### `void onCloudEvent(CloudEvent event)`

#### Parameters

- `event` (`CloudEvent`)

### `private java.lang.String serializeEvent(CloudEvent event)`

#### Parameters

- `event` (`CloudEvent`)

### `public Multi<java.lang.String> streamEvents()`
