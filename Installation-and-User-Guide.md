# Installation and User Guide

## Requirements
- Java JDK 21
- Apache Maven
- BlueJ 5.4+; this project was manually exercised with BlueJ 6.0.1 on Windows
- PowerShell for `build.ps1`

## Download and build
Clone the repository and open the project root:

```powershell
git clone https://github.com/joshbissambhar24-prog/Comp3607.git
cd Comp3607
java -version
mvn -version
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\build.ps1
```

The script searches for BlueJ's `lib/bluej.jar`. If necessary, provide the path:

```powershell
.\build.ps1 -BlueJJar "C:\path	o\bluej\lib\bluej.jar"
```

Successful builds produce `target/bluej-telemetry-1.0.0.jar`, `target/surefire-reports/`, and `target/site/jacoco/index.html`.

## Install in a BlueJ project
1. In BlueJ, create or open a Java project.
2. In that project directory create `extensions2`.
3. Copy `target/bluej-telemetry-1.0.0.jar` into `extensions2`.
4. Close and reopen the BlueJ project.
5. Look for **Tools → Telemetry Analytics**.

```text
TelemetryTest/
  package.bluej
  extensions2/
    bluej-telemetry-1.0.0.jar
```

## Collect and export telemetry
1. Create or edit a Java class.
2. Compile successfully; deliberately introduce an error if testing diagnostics.
3. Correct the error and compile again.
4. Construct an object and invoke supported methods.
5. Optionally use **Tools → Telemetry Analytics → Import console output (paste summary)** after copying BlueJ terminal text.
6. Select **Tools → Telemetry Analytics → Export JSON + PDF now**.
7. Open `telemetry-reports/` in the BlueJ project directory to view the files.

## Student ID
The default value `STUDENT_ID_PLACEHOLDER` is intentional. It demonstrates the schema field without hardcoding a team member's personal identifier. A custom value may be supplied through the `bluej.telemetry.studentId` Java system property of the BlueJ runtime. Do not publish genuine student data without permission.

## Troubleshooting
- **No menu:** Check that the JAR is in the active project's `extensions2` directory and reopen the project.
- **BlueJ JAR not found:** Run `build.ps1` with `-BlueJJar` and the actual installation path.
- **PowerShell script blocked:** Use process-scoped execution policy as shown above.
- **No export files:** Ensure a telemetry session is active and check the process output for export errors.
- **Unexpected activity totals:** Editing/idle statistics are sampling-based estimates, not exact measurements.

## Rubric execution-evidence checklist
Add labelled screenshots **from your own machine** showing: (1) `java -version` and `mvn -version`; (2) `BUILD SUCCESS`; (3) plugin menu at **Tools → Telemetry Analytics**; (4) successful and failed BlueJ compilations; (5) `telemetry-reports` output folder with distinct filenames for sessions; (6) PDF and JSON opened. Captions should say what is actually visible; do not substitute the sample PDF for a new integration session.

The build script creates the local `lib/bluej.jar` dependency from your installed or extracted BlueJ distribution. This file is not distributed in the source ZIP and must not be committed to GitHub.
