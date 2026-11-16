# Code Documentation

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
| `MetricsAggregator` | Calculates compilation rates, intervals and activity estimates | `calculate` |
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
| `bluej/BlueJTelemetryExtension.java` | Josh Bissambhar | **[Listener/menu/session integration work]** |
| `core/SourceTracker.java`, `MethodScanner.java` | Josh Bissambhar | **[Editing/class analysis work]** |
| `core/TelemetryBus.java`, `EventCreator.java`, `SessionRecorder.java` | Josh Bissambhar | **[Event model/recording work]** |
| `core/BlueJEventMapper.java`, `InvocationOutcome.java` | Josh Bissambhar | **[Mapping/exception handling work]** |
| `core/MetricsAggregator.java` | Josh Bissambhar | **[Metric calculations]** |
| `export/*.java` | Josh Bissambhar | **[JSON/PDF/export work]** |
| `src/test/java/**` | Josh Bissambhar | **[JUnit tests/QA work]** |

If a component was collaboratively produced, list all relevant people and explain each contribution. If a person only tested or documented a component, describe that accurately instead of crediting them with authorship of its code.

## JavaDoc API documentation — required by rubric
The rubric's Excellent column requires **class-, method- and field-level JavaDoc**, not just this explanatory Wiki page. The current source has selected class-level JavaDoc comments; **comprehensive JavaDoc is not yet verified**. Before submitting, add accurate comments for the public API and important non-obvious fields and methods, then generate and review the HTML API.

| API element | Documentation to include | Source reference |
|---|---|---|
| `BlueJTelemetryExtension` | Extension lifecycle; BlueJ callback semantics; menu effects; project/session state | [Adapter](https://github.com/joshbissambhar24-prog/Comp3607/blob/main/src/main/java/edu/uwi/bluejtelemetry/bluej/BlueJTelemetryExtension.java) |
| `TelemetryBus` | Subscriber registration, event publication and thread-safety | [Bus](https://github.com/joshbissambhar24-prog/Comp3607/blob/main/src/main/java/edu/uwi/bluejtelemetry/core/TelemetryBus.java) |
| `TelemetryEvent` | Timestamp/type/source/attributes; immutable event contract | [Event](https://github.com/joshbissambhar24-prog/Comp3607/blob/main/src/main/java/edu/uwi/bluejtelemetry/core/TelemetryEvent.java) |
| `SessionRecorder` | Start/end semantics, snapshots, parameter descriptions, state invariants | [Recorder](https://github.com/joshbissambhar24-prog/Comp3607/blob/main/src/main/java/edu/uwi/bluejtelemetry/core/SessionRecorder.java) |
| `SourceTracker` | Sampling cadence, change detection, class rename/remove behavior | [Tracker](https://github.com/joshbissambhar24-prog/Comp3607/blob/main/src/main/java/edu/uwi/bluejtelemetry/core/SourceTracker.java) |
| `BlueJEventMapper` | Compilation diagnostics, error-code limits, exception event mapping | [Mapper](https://github.com/joshbissambhar24-prog/Comp3607/blob/main/src/main/java/edu/uwi/bluejtelemetry/core/BlueJEventMapper.java) |
| `MetricsAggregator` | `calculate(snapshot)`, active-time estimate, compile-rate calculation | [Metrics](https://github.com/joshbissambhar24-prog/Comp3607/blob/main/src/main/java/edu/uwi/bluejtelemetry/core/MetricsAggregator.java) |
| `ReportExporter` | `fileExtension()` and `export(snapshot,destination)` contract | [Interface](https://github.com/joshbissambhar24-prog/Comp3607/blob/main/src/main/java/edu/uwi/bluejtelemetry/export/ReportExporter.java) |
| `ExportService` | Background output, exception behavior, shutdown flushing | [Service](https://github.com/joshbissambhar24-prog/Comp3607/blob/main/src/main/java/edu/uwi/bluejtelemetry/export/ExportService.java) |

### Example of the expected JavaDoc standard
The example below is a **documentation template**, not a claim that these comments have already been added to the source.

```java
/**
 * Calculates telemetry metrics from a single immutable session snapshot.
 * The active/idle values are estimates based on observed event timing.
 *
 * @param snapshot non-null snapshot containing session metadata and events
 * @return calculated metrics for the supplied session
 * @throws NullPointerException if snapshot is null
 */
public SessionMetrics calculate(SessionSnapshot snapshot) {
    // Existing method implementation remains unchanged.
}
```

### Generating JavaDoc locally
From the Maven project root, after a successful `build.ps1` run, try:

```powershell
mvn javadoc:javadoc
Start-Process ".\target\site\apidocs\index.html"
```

If generation fails because of BlueJ/JavaFX classpath or source-level warnings, fix the build configuration and comments before publishing the API docs. **Do not state that generated JavaDoc exists unless the HTML files are produced and inspected.** Publish the API files or screenshots and add a working link here: **[Generated JavaDoc — add link after publishing]**.

### Field-level JavaDoc checklist
Document important state fields such as `SessionRecorder.clock`, `SessionRecorder.events`, `TelemetryBus.listeners`, `SourceTracker.previous`, `ExportService.exporters`, and `BlueJTelemetryExtension.projectDirectory`. Explain purpose, lifecycle, and concurrency where relevant. Avoid redundant comments on trivial fields.
