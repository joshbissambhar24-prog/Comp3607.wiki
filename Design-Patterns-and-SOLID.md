# Design Patterns and SOLID Principles

## Observer — telemetry event distribution
**Source:** `core/TelemetryBus.java`, `core/SessionRecorder.java`

`TelemetryBus` stores subscribed event listeners and calls them when an event is published. The extension subscribes `recorder::accept`, so event producers do not need to know how the session is stored. This allows collection and recording to change independently.

```java
bus.subscribe(recorder::accept);
bus.publish(event);
```

## Factory Method — creation of typed telemetry events
**Source:** `core/EventCreator.java`

The abstract `EventCreator` defines the event-creation operation and requires subclasses to provide their permitted `EventType` values. Concrete creator types (`Lifecycle`, `Editor`, `Compiler`, `Execution`) restrict which events can be created in each family. This centralizes event construction and validation.

## Strategy — interchangeable export formats
**Source:** `export/ReportExporter.java`, `JsonReportExporter.java`, `PdfReportExporter.java`, `ExportService.java`

`ReportExporter` is a common interface with `fileExtension()` and `export(...)`. The export service receives a list of exporter implementations and invokes each without needing format-specific code. JSON and PDF generation can therefore evolve separately.

```java
public interface ReportExporter {
    String fileExtension();
    void export(SessionSnapshot snapshot, Path destination) throws IOException;
}
```

**No Singleton pattern is used as a required project pattern.**

## SOLID discussion
| Principle | Application and evidence |
|---|---|
| **S**ingle Responsibility | `SourceTracker`, `MetricsAggregator` and individual exporters have distinct responsibilities |
| **O**pen/Closed | New `ReportExporter` implementations can be added without rewriting `ExportService` |
| **L**iskov Substitution | Either JSON or PDF exporter can be used through the `ReportExporter` contract |
| **I**nterface Segregation | `ReportExporter` exposes only the methods needed by the export service |
| **D**ependency Inversion | `ExportService` depends on the `ReportExporter` abstraction rather than a concrete PDF or JSON class |

These are design choices rather than a claim that every class is perfectly decoupled. The BlueJ integration class has several API responsibilities and is kept distinct from the independently tested domain modules.

## Contributor annotations
- Observer implementation: **[Actual student name(s)]** — `[files]`
- Factory Method implementation: **[Actual student name(s)]** — `[files]`
- Strategy/export implementation: **[Actual student name(s)]** — `[files]`
- SOLID/code review: **[Actual student name(s)]** — `[specific contributions]`

## Pattern-specific UML diagrams and annotated code

### Observer: producer–subscriber relationship

```mermaid
classDiagram
    class TelemetryBus {
        -listeners : CopyOnWriteArrayList
        +subscribe(listener)
        +unsubscribe(listener)
        +publish(event)
    }
    class SessionRecorder {
        +accept(event)
    }
    class SourceTracker {
        +sample(sources)
    }
    SourceTracker ..> TelemetryBus : publishes
    TelemetryBus ..> SessionRecorder : notifies via Consumer
```

**Real code:** [TelemetryBus.java](https://github.com/joshbissambhar24-prog/Comp3607/blob/main/src/main/java/edu/uwi/bluejtelemetry/core/TelemetryBus.java)

```java
public void subscribe(Consumer<TelemetryEvent> listener) {
    listeners.add(Objects.requireNonNull(listener));
}
public void publish(TelemetryEvent event) {
    Objects.requireNonNull(event);
    for (Consumer<TelemetryEvent> listener : listeners) listener.accept(event);
}
```

The `Consumer<TelemetryEvent>` callback is the observer. When a source tracker publishes an event, the bus notifies subscribers without hard-coding a direct call to `SessionRecorder`. Benefit: event producers can be tested separately from the recording mechanism.

### Factory Method: permitted event families

```mermaid
classDiagram
    class EventCreator {
        <<abstract>>
        #allowedTypes() EnumSet
        +create(type,source,at,details) TelemetryEvent
    }
    class Lifecycle
    class Editor
    class Compiler
    class Execution
    EventCreator <|-- Lifecycle
    EventCreator <|-- Editor
    EventCreator <|-- Compiler
    EventCreator <|-- Execution
```

**Real code:** [EventCreator.java](https://github.com/joshbissambhar24-prog/Comp3607/blob/main/src/main/java/edu/uwi/bluejtelemetry/core/EventCreator.java)

```java
protected abstract EnumSet<EventType> allowedTypes();
public final TelemetryEvent create(EventType type, String source,
        Instant at, Map<String, Object> details) {
    if (!allowedTypes().contains(type))
        throw new IllegalArgumentException("Unsupported event for creator: " + type);
    return new TelemetryEvent(at, type, source, details);
}
```

Each creator subclass supplies `allowedTypes()`. The inherited `create` method validates the selected event family before constructing the event. This is a template/factory-method-style implementation; benefit: invalid category/type combinations fail immediately.

### Strategy: export formats

```mermaid
classDiagram
    class ReportExporter {
        <<interface>>
        +fileExtension() String
        +export(snapshot,destination) void
    }
    class JsonReportExporter
    class PdfReportExporter
    class ExportService {
        -exporters : List~ReportExporter~
        +export(snapshot,directory) CompletableFuture
    }
    ReportExporter <|.. JsonReportExporter
    ReportExporter <|.. PdfReportExporter
    ExportService o-- ReportExporter
```

**Real code:** [ReportExporter.java](https://github.com/joshbissambhar24-prog/Comp3607/blob/main/src/main/java/edu/uwi/bluejtelemetry/export/ReportExporter.java), [ExportService.java](https://github.com/joshbissambhar24-prog/Comp3607/blob/main/src/main/java/edu/uwi/bluejtelemetry/export/ExportService.java)

```java
public interface ReportExporter {
    String fileExtension();
    void export(SessionSnapshot snapshot, Path destination) throws IOException;
}
```

`ExportService` loops over the injected list of `ReportExporter` implementations and writes each report in the background. The interchangeable export strategies keep file orchestration separate from JSON/PDF details.

### Concrete SOLID references
| Principle | Specific class/member | How to justify it |
|---|---|---|
| SRP | `MetricsAggregator.calculate` versus `JsonReportExporter.export` | Metric calculation and JSON serialization are separated |
| OCP | `ExportService(List<ReportExporter>)` | A new reporter can implement the interface without changing the export loop |
| LSP | `JsonReportExporter` and `PdfReportExporter` | Both satisfy the exporter interface contract |
| ISP | `ReportExporter` | Small interface defines only file extension and export |
| DIP | `ExportService` depends on `ReportExporter` | Orchestration refers to an abstraction, not a fixed PDF implementation |

**Code-quality qualification:** The BlueJ adapter coordinates listeners, menus and lifecycle; this is an integration layer with multiple responsibilities. Describe the design as an application of SOLID rather than claiming mathematically perfect compliance. Add each pattern's **actual student code author(s)** to the contributor section above.
