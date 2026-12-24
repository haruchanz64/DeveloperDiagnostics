# DeveloperDiagnostics

In-game bug reporter, reproduction capture, and typed developer command console for Unity 6 with release-build command stripping, `.zip` bundles, pluggable transports, and a UI Toolkit workbench.

## Features

- **Bug reporting (`BugReporter`, `BugReporterConfig`, `BugReporterOverlay`):** Captures `LogEntry`, `InputBreadcrumb`, `PerformanceSnapshot`, `SceneSnapshot`, and custom `IBugContextProvider` sections using bounded `RingBuffer<T>` collectors.
- **Export & transports (`BugReportBundle`, `IBugReportTransport`):** Packages reports into `.zip` archives with built-in transports: `LocalZipTransport`, `WebhookTransport`, `GitHubIssuesTransport`, and `TrelloCardTransport`.
- **Typed command console (`DevConsoleController`, `DebugCommandRegistry`):** Tokenizes lines with `CommandTokenizer`, parses typed arguments via `CommandArgumentParser`, stores `CommandHistory`, and supports `DebugCommand`, `DebugCommand<T>`, `DynamicDebugCommand`, `[DebugCommand]`, and `IDebugCommandProvider`.
- **Optional Input System bridge (`Diagnostics.InputSystem`):** `NewInputSystemBridge` activates automatically when `com.unity.inputsystem` (`1.0.0+`) is installed.
- **Editor workbench (`DevQAWorkbenchWindow`):** Opened via `Tools/Developer Diagnostics/Developer Diagnostics Workbench`.

## Requirements

- Unity `6000.0` or newer
- Zero required external dependencies
- Optional: `com.unity.inputsystem` (`1.0.0+`) for `Diagnostics.InputSystem`

## Installation

### Unity Package Manager (Git URL)

```text
https://github.com/haruchanz64/DeveloperDiagnostics.git
```

### Local package (`Packages/manifest.json`)

```json
{
  "dependencies": {
    "com.haruchanz64.developer-diagnostics": "file:../Plugins/DeveloperDiagnostics"
  },
  "testables": [
    "com.haruchanz64.developer-diagnostics"
  ]
}
```

## Quick start

1. Import the **Sample** from Package Manager and open `DeveloperDiagnosticsSample.unity`, or add a `DevConsoleController` via **Tools > Developer Diagnostics > Add DevConsoleController to Scene**.
2. Press Play and toggle the console or bug reporter from the sample HUD.
3. Run `sample_hp 50` in the console, or trigger a bug report and open **Tools > Developer Diagnostics > Open Local Bug Reports Folder**.

## Architecture & Codebase Guide

See [Documentation~/ARCHITECTURE.md](Documentation~/ARCHITECTURE.md) for the assembly dependency graph, folder map, capture/console flow, extension points, and test suite.

## License

MIT — see [LICENSE.md](LICENSE.md).
