# io.casehub.flow.loader.CaseHubClassPathLoader

**Package:** `io.casehub.flow.loader`

**Kind:** `class`

Discovers concrete `CaseHub` subclasses available on the application classpath and
registers their definitions with the engine.

<p>The engine's default registry already registers CDI `CaseHub` beans. This loader covers
the flow use case where a case definition class is present on the classpath but is not annotated
as a CDI bean.

## Fields

### `CASE_HUB` (`DotName`)

### `JANDEX_INDEX` (`java.lang.String`)

### `LOG` (`Logger`)

### `caseDefinitionRegistry` (`CaseDefinitionRegistry`)

## Constructors

### `public CaseHubClassPathLoader()`

## Methods

### `private void indexClass(java.nio.file.Path path, Indexer indexer)`

#### Parameters

- `path` (`java.nio.file.Path`)
- `indexer` (`Indexer`)

### `private Index indexClasspathDirectories()`

### `private void indexDirectory(java.nio.file.Path root, Indexer indexer)`

#### Parameters

- `root` (`java.nio.file.Path`)
- `indexer` (`Indexer`)

### `private CaseHub instantiate(java.lang.Class<? extends CaseHub> caseHubClass)`

#### Parameters

- `caseHubClass` (`java.lang.Class<? extends CaseHub>`)

### `private boolean isConcreteClass(ClassInfo classInfo)`

#### Parameters

- `classInfo` (`ClassInfo`)

### `private IndexView loadIndex(java.lang.ClassLoader classLoader)`

#### Parameters

- `classLoader` (`java.lang.ClassLoader`)

### `private java.util.List<IndexView> loadJandexIndexes(java.lang.ClassLoader classLoader)`

#### Parameters

- `classLoader` (`java.lang.ClassLoader`)

### `void onStart(StartupEvent event)`

#### Parameters

- `event` (`StartupEvent`)

### `private boolean registerClass(ClassInfo classInfo, java.lang.ClassLoader classLoader)`

#### Parameters

- `classInfo` (`ClassInfo`)
- `classLoader` (`java.lang.ClassLoader`)
