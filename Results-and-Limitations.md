# Results and Limitations

## Outputs
**JSON:** Schema version, session identifier, student ID placeholder, project name, start/end timestamps, duration, aggregate metrics and per-event timestamps with attributes. Important fields include `total_compilations`, `successful_compilations`, `failed_compilations`, `compile_intervals_seconds`, `execution_count` and `error_frequency_by_category`.

**PDF:** Two-page summary containing compilation totals and rates, active/idle estimates, compile outcome comparison, compilation timeline, error frequencies and class/method progression.

## Previously observed integration result
A BlueJ `TelemetryTest` session exported on **November 9, 2026** produced a two-page PDF reporting **3 compilation attempts**, **2 successful compilations**, **1 failed compilation**, **2 executions**, **1 classified compiler error**, **27 seconds estimated active** and **13 seconds estimated idle**. It listed method definitions for `Student` and `sayHello`. This is an observed example, **not** evidence that all three required Activity 3 scenarios were executed.

## Required video demonstration results
Create and export three **separate real test sessions** so the differences are evident:

| Use case | BlueJ actions | Metrics/evidence to compare | Actual result |
|---|---|---|---|
| **1. Fully correct** | Valid class, successful compile and method invocation | Compile success and execution; no intentional errors | **[Fill after recording]** |
| **2. Partially correct** | One compiler error, correct it, compile successfully | Both failed and successful attempts, diagnostic message/line | **[Fill after recording]** |
| **3. Completely incorrect** | Multiple syntax/type errors and failed compilation | Failure and available diagnostics | **[Fill after recording]** |

For each use case, add a screenshot of BlueJ, a JSON excerpt containing events and the generated PDF. Compare the actual outcomes, not expected counts. Some compilers report only the first blocking diagnostic.

## Known limitations
1. **Editing cadence:** Source sampled approximately every three seconds; not literal keystroke timestamps. Changed-character counts are approximate.
2. **Active/idle time:** Estimated from a fixed activity window, not exact focus or keyboard activity.
3. **Console capture:** No automatic interception; the user must paste BlueJ terminal text.
4. **Project lifecycle:** Opening/closing are tracked; creation/deletion classification may not be available through standard callbacks.
5. **Error codes:** BlueJ supplies message and line information, but a standardized code may be absent; JSON uses `null` when unavailable.
6. **Method detection:** Basic source analysis may miss advanced Java syntax.
7. **Execution exceptions:** Status can be tracked where exposed; detailed stack traces may not be available.

## Future improvements
Investigate officially supported editor event APIs, improve method parsing, provide a user-facing ID setting and improve integration-test isolation. Changes should prioritize accuracy and stability over collecting invasive student data.

## Conclusion
The plugin demonstrates a modular way to collect supported BlueJ telemetry and transform it into JSON and PDF analytics. Its reports are useful for observing compilation and development patterns, while their estimates and missing API data must remain clearly labeled.

**Results and documentation contributors:** [Stephen Seeraj & Jerell Balroop].

## Screenshots and video link to insert
- **[Screenshot A]** Fully correct/high activity — class, compile, execution, exported reports.
- **[Screenshot B]** Partially correct/medium activity — error, correction, before/after report metrics.
- **[Screenshot C]** Completely incorrect/low activity — failed compile and diagnostics.
- **[Screenshot D]** JaCoCo and successful Maven tests for the **same code revision used in the video**.
- **YouTube demo:** **[Paste uploaded, accessible link]**.
