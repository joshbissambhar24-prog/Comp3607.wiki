# Requirements and Scope

## Problem and objective
A student's BlueJ workflow contains useful information about how Java programs are created, edited, compiled and run. This project provides a single-project telemetry session that records these actions where the BlueJ Extensions API supports them, calculates understandable metrics, and produces portable reports.

## Functional requirements
| ID | Requirement | Implementation |
|---|---|---|
| FR-01 | Observe project activity | `PROJECT_OPENED` and `PROJECT_CLOSED` events |
| FR-02 | Observe class lifecycle | Detects initial class presence, subsequent creation/modification/deletion and rename events where observable |
| FR-03 | Observe editor activity | Samples source changes approximately every three seconds; records edit batches and estimated changed characters |
| FR-04 | Record compilations | User-generated compile start, success, failure, diagnostics and intervals |
| FR-05 | Record execution | Records supported invocation completion and runtime exception status |
| FR-06 | Summarize console text | Explicit user paste from BlueJ terminal, not automatic capture |
| FR-07 | Export structured telemetry | Timestamped JSON with session metadata, events and aggregates |
| FR-08 | Produce a summary report | Two-page PDF with statistics, visualizations and class/method timeline |
| FR-09 | Evaluate software | JUnit 5 automated tests and JaCoCo coverage reports |

## Non-functional requirements
- **Responsiveness:** Sampling is scheduled and exports run through a background executor. Large source reads are bounded; normal editor interactions are not intended to be blocked by report generation.
- **Modularity:** GUI/API adapter, domain events, session recording, metrics and reporting have separate responsibilities.
- **Portability:** Maven build; reports written locally rather than sent to a server.
- **Testability:** Core calculations and exporters can be exercised without the BlueJ GUI.
- **Privacy:** Student ID defaults to `STUDENT_ID_PLACEHOLDER`; users should avoid publicly sharing identifying telemetry.

## Scope boundaries
The extension monitors one active BlueJ project per session. It captures supported IDE events, not unrelated mouse movements or applications outside BlueJ. It does not claim to log individual keystrokes or capture terminal output automatically. Direct project creation/deletion classification is not reliably available through the public events; opening/closing is tracked. Compiler error codes are recorded only when exposed or extractable from diagnostic messages.

## Revision from Activity 1
The Activity 1 scope emphasized project open/close events, compilation intervals, error details and JSON/PDF export. During Activity 2 it expanded to include class/method progression, sampled editing/idle estimates, invocation outcomes, manual console summaries and automated coverage checks. These are documented with explicit API limitations rather than claimed as perfect measurements.

## Rubric traceability
Page 2 of the rubric grades project/class lifecycle, editor cadence/idle/edit frequency, compilation diagnostics, execution/exception/console summaries, timestamped JSON and comprehensive PDF reporting. The implementation records supported BlueJ callbacks, **estimates** typing and idle activity using sampled source content, and requires manual terminal-paste summaries. Treat these as explicit limits rather than claiming full automatic keystroke or console interception.

**Report location and naming:** JSON/PDF files are saved to the BlueJ project-local `telemetry-reports` directory with a timestamp and abbreviated session ID. Repeated sessions produce separate filenames rather than overwriting a fixed report name.
