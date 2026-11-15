# Testing and Evaluation

## Testing strategy
Evaluation combines **JUnit 5 tests** for components independent of BlueJ with **manual integration testing** in BlueJ 6.0.1. Maven runs the tests and JaCoCo measures the core/export packages.

## Automated test areas
| Test class | Area evaluated |
|---|---|
| `MetricsAggregatorTest` | Compilation totals, success rates and time metrics |
| `RecorderAndBusTest` | Event publishing, recording and session lifecycle |
| `SourceTrackerTest` | Source changes and class/edit event detection |
| `AdditionalCoverageTest` | Additional error/exception and lifecycle cases |
| `BlueJEventMapperTest` | Compile/diagnostic/invocation event mapping independently of GUI |
| `JsonReportExporterTest` | JSON schema and serialized data |
| `PdfReportExporterTest` | PDF creation |
| `ExportServiceTest` | Export orchestration and file handling |

## Commands

```powershell
.\build.ps1
Start-Process ".\target\site\jacoco\index.html"
```

## Verified results
**On November 9, 2026, the earlier fixed revision** completed a Maven build with **20 JUnit tests passing, 0 failures, 0 errors**. The JaCoCo report showed **95% instruction coverage** and **80% branch coverage** across the measured `core` and `export` packages. The BlueJ adapter and demo packages are excluded from these percentages; do not label them as whole-project coverage.

The later revision adds `BlueJEventMapperTest`. **Replace this paragraph with the newest passing test count and JaCoCo screenshot after rebuilding that exact revision.** Do not claim the new tests passed until verified on the current commit.

## Manual BlueJ verification scenarios
| Scenario | Steps | Expected evidence |
|---|---|---|
| Valid program | Create class, compile, instantiate, call method | Compilation success + execution events in JSON/PDF |
| Partially correct program | Introduce one error, compile, fix, compile | Error message/line and a failed then successful compile |
| Completely incorrect program | Enter multiple invalid declarations/statements, compile | Failed compilation; available diagnostics classified in JSON |
| Runtime exception | Invoke method that throws | `RUNTIME_EXCEPTION`, if BlueJ reports exception status |
| Class deletion | Create then delete a class | `CLASS_DELETED` when observed |
| Console summary | Manually paste terminal text via Tools | `CONSOLE_OUTPUT_SUMMARY` |

**Testing evidence to embed:** [Maven success screenshot], [JaCoCo screenshot], [BlueJ Tools menu screenshot], [three JSON/PDF pairs or excerpts], and [runtime/class deletion tests if completed]. Label each image with its date and actual observed result. The three demos must be recorded and reported as real tests, not presumed passes.

## Quality risks
Source polling estimates changes rather than keys, API coverage for project creation/deletion is limited, and console input requires an explicit paste. These restrictions should be considered when interpreting metrics.

**Testing contributor attribution:** [Student names, specific test files and testing contributions].

## Evidence matrix — rubric's Excellent target
| Criterion | Evidence to publish | Current verification |
|---|---|---|
| Code runs | Current `mvn clean verify` terminal output | **Requires run for latest revision** |
| Robust test suite | JUnit class-by-class results, failure/edge-case tests | Previous fixed version: 20/20 passed; new mapper tests added later |
| 75%+ coverage | JaCoCo screenshot with packages included/excluded | Previous fixed version: 95% instruction, 80% branch for core/export |
| Three distinct cases | Three exports with named scenario + actual metrics | **Not yet furnished as three distinct complete cases** |
| Demo link | YouTube URL that plays without permission error | **Add after upload** |

### Three-scenario results table — complete after actual runs
| Case | Correctness | Activity level | Compile attempts (success/fail) | Execution count | Error breakdown | Export filenames |
|---|---|---|---|---|---|---|
| A | Fully correct | High | **[Actual]** | **[Actual]** | **[Actual]** | **[Actual]** |
| B | Partially correct | Medium | **[Actual]** | **[Actual]** | **[Actual]** | **[Actual]** |
| C | Completely incorrect | Low | **[Actual]** | **[Actual]** | **[Actual]** | **[Actual]** |

Ensure the scenarios demonstrate **both** the earlier handout's correct/partially-correct/incorrect interactions and the rubric's high/medium/low activity characteristics. High activity should have many supported interactions; low activity should have few—even if its code is invalid.

**Demo video:** [8–10 minute YouTube video — paste actual link here]. Contributors who produced code must speak in the demo, per the Activity 3 submission instructions.
