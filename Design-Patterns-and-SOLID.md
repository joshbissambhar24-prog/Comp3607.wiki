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
