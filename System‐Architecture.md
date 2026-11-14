# System Architecture

## Architectural overview
The system separates BlueJ-specific callbacks from domain processing and report creation.

```mermaid
flowchart TD
    A[BlueJ IDE and Extensions API] --> B[BlueJTelemetryExtension]
    B --> C[BlueJEventMapper and SourceTracker]
    C --> D[TelemetryBus]
    D --> E[SessionRecorder]
    E --> F[SessionSnapshot]
    F --> G[MetricsAggregator]
    F --> H[ExportService]
    G --> I[JSON and PDF Exporters]
    H --> I
    I --> J[Local telemetry-reports folder]
```

## Main modules
| Package/component | Responsibility |
|---|---|
| `bluej.BlueJTelemetryExtension` | Registers package, class, compilation and invocation listeners; provides Tools menu; starts and closes sessions |
| `core.BlueJEventMapper` | Converts raw callback values into testable domain events and diagnostics |
| `core.SourceTracker` | Compares source snapshots to detect class changes, edit batches and method definitions |
| `core.TelemetryBus` | Delivers events to subscribed consumers |
| `core.SessionRecorder` | Maintains active session metadata and event history |
| `core.MetricsAggregator` | Calculates compile metrics, rates, edit estimates and active/idle time |
| `export.ExportService` | Coordinates output files using an executor and temporary files |
| `export.JsonReportExporter` | Serializes the schema and event list into JSON |
| `export.PdfReportExporter` | Builds a two-page summary report |

## Event and session lifecycle
1. A BlueJ project opens, and the extension creates a session with a unique identifier and start time.
2. BlueJ callbacks and scheduled source samples are mapped into timestamped `TelemetryEvent` objects.
3. `TelemetryBus` publishes events, and `SessionRecorder` stores them.
4. A manual export creates a `SessionSnapshot` without terminating the session; project closure ends the session and attempts an export.
5. `ExportService` saves a JSON and PDF file in `<BlueJ project>/telemetry-reports/`.

## Concurrency and performance
Editor contents are sampled about every three seconds; a pending flag prevents overlapping scheduling tasks. The extension uses the JavaFX thread when reading editor content and performs file export asynchronously using an executor. Source files larger than the configured bound are not read wholesale. These choices reduce UI impact, although responsiveness must still be checked on the target machine.

## Data flow example
A failed compilation yields `COMPILE_STARTED`, a `COMPILATION_ERROR` containing available message/line data and `COMPILE_FAILED`. The metrics layer counts one failed attempt and aggregates the diagnostic category; both outputs use the same stored session events.

**Architecture ownership:** [Add actual names and the files each person implemented or documented.]
