
## Source packages

```text
src/main/java/edu/uwi/bluejtelemetry/
  bluej/   BlueJTelemetryExtension.java
  core/    TelemetryBus, TelemetryEvent, EventCreator, SourceTracker,
           BlueJEventMapper, SessionRecorder, MetricsAggregator, ...
  export/  ReportExporter, ExportService, JsonReportExporter,
           PdfReportExporter, JsonWriter, MinimalPdf
  demo/    DemoMain.java
```

## Main classes and responsibilities
| Class | Description | Main operations |
|---|---|---|
| `BlueJTelemetryExtension` | Loads inside BlueJ; registers listeners and Tools menu | `startup`, `terminate`, compilation callbacks, invocation callbacks |
| `BlueJEventMapper` | Converts compile/diagnostic/invocation data into domain events | `compilation`, `diagnostic`, `invocation` |
| `TelemetryEvent` / `EventType` | Represents a timestamped action and its classification | Domain model |
| `EventCreator` | Validates allowed event types by category | `create` and concrete creators |
| `TelemetryBus` | Publishes events to subscribers | `subscribe`, `unsubscribe`, `publish` |
| `SourceTracker` | Detects class changes, method definitions and edit batches | `sample`, `rename`, `remove` |
| `MethodScanner` | Infers method declarations from sampled source text | `scan` |
| `SessionRecorder` | Stores events and session metadata | `start`, `accept`, `snapshot`, `end` |
| `BlueJEventMapper` / `InvocationOutcome` | Determines execution completion and exception classification | `invocation`, `isRuntimeException` |
| `MetricsAggregator` | Calculates compilation rates, intervals and activity estimates | `aggregate` |
| `ConsoleSummaryParser` | Summarizes user-pasted console output | `summarize` |
| `ExportService` | Asynchronous local report writing | `export`, `shutdownAndFlush` |
| `JsonReportExporter` | Writes JSON telemetry and metrics | `export` |
| `PdfReportExporter` | Writes the two-page analytics report | `export` |

## Key technical decisions
**Timestamped event model:** Each observation has a type, source, timestamp and attributes. This avoids scattering unrelated counters through the BlueJ callback code.

**Sampling instead of keystroke capture:** `SourceTracker` compares current and previous editor text. A changed source produces a batch event with estimated changed characters. It is not a keystroke logger.

**Diagnostic handling:** Available error messages and line numbers are recorded. Unavailable standard diagnostic codes remain `null`; categories are derived from message content.

**Execution handling:** Method and constructor completions are recorded, with an additional runtime exception event when the callback status indicates one.

**Export handling:** One session snapshot is passed to exporters; output files are written using temporary files and a background executor.

## Code contributor attribution — REQUIRED
Complete the following table with real names and accurate contributions. Do **not** leave it blank in the submitted Wiki/PDF.

| Source file or group | Student(s) who produced code | Specific work performed |
|---|---|---|
| `bluej/BlueJTelemetryExtension.java` | **[Name(s)]** | **[Listener/menu/session integration work]** |
| `core/SourceTracker.java`, `MethodScanner.java` | **[Name(s)]** | **[Editing/class analysis work]** |
| `core/TelemetryBus.java`, `EventCreator.java`, `SessionRecorder.java` | **[Name(s)]** | **[Event model/recording work]** |
| `core/BlueJEventMapper.java`, `InvocationOutcome.java` | **[Name(s)]** | **[Mapping/exception handling work]** |
| `core/MetricsAggregator.java` | **[Name(s)]** | **[Metric calculations]** |
| `export/*.java` | **[Name(s)]** | **[JSON/PDF/export work]** |
| `src/test/java/**` | **[Name(s)]** | **[JUnit tests/QA work]** |

If a component was collaboratively produced, list all relevant people and explain each contribution. If a person only tested or documented a component, describe that accurately instead of crediting them with authorship of its code.
