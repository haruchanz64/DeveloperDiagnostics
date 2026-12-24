# DeveloperDiagnostics Architecture

`DeveloperDiagnostics` (`com.haruchanz64.developer-diagnostics`) combines an in-game bug reporter (with log, input breadcrumb, performance, and scene snapshots) and a typed developer command console with release-build command stripping and `.zip` report bundles.

## Assembly & Dependency Graph

```mermaid
flowchart TD
    Runtime["Diagnostics.Runtime"]
    InputBridge["Diagnostics.InputSystem (optional)"]
    Editor["Diagnostics.Editor (Editor-only)"]
    Tests["Diagnostics.Editor.Tests (Editor-only)"]

    InputBridge --> Runtime
    InputBridge --> UnityInput["Unity.InputSystem"]
    Editor --> Runtime
    Tests --> Runtime
    Tests --> Editor
```

| Assembly | Root Namespace | Platforms | References |
| --- | --- | --- | --- |
| `Diagnostics.Runtime` | `Diagnostics` | All | None |
| `Diagnostics.InputSystem` | `Diagnostics.InputSystemBridge` | All | `Diagnostics.Runtime`, `Unity.InputSystem` |
| `Diagnostics.Editor` | `Diagnostics.Editor` | `Editor` | `Diagnostics.Runtime` |
| `Diagnostics.Editor.Tests` | `Diagnostics.Tests` | `Editor` | `UnityEngine.TestRunner`, `UnityEditor.TestRunner`, `Diagnostics.Runtime`, `Diagnostics.Editor` |

## Folder & Namespace Map

| Path | Responsibility |
| --- | --- |
| `Runtime/BugReporting/Core/` | `BugReporter`, `IBugContextProvider`, `RingBuffer<T>`, and serializable models (`BugReportData`, `LogEntry`, `InputBreadcrumb`, `PerformanceSnapshot`, `SceneSnapshot`). |
| `Runtime/BugReporting/Capture/` | Collectors: `LogCaptureService`, `InputBreadcrumbRecorder`, `PerformanceSampler`, `SceneSnapshotCollector`. |
| `Runtime/BugReporting/Config/` | `BugReporterConfig` ScriptableObject. |
| `Runtime/BugReporting/Export/` | `BugReportBundle` plus transports (`IBugReportTransport`, `LocalZipTransport`, `WebhookTransport`, `GitHubIssuesTransport`, `TrelloCardTransport`). |
| `Runtime/BugReporting/UI/` | Runtime overlay (`BugReporterOverlay`). |
| `Runtime/Commands/` | Command primitives (`DebugCommandBase`, `DebugCommand`, `TypedDebugCommand`, `DynamicDebugCommand`, `DebugCommandAttribute`, `IDebugCommandProvider`, `CommandArgumentParser`) and built-ins (`HelpCommand`, `ClearCommand`, `BugReportCommand`). |
| `Runtime/Console/` | `DevConsoleController`, `DebugCommandRegistry`, `CommandTokenizer`, `CommandHistory`, `DevQAInputHooks`. |
| `Runtime/InputSystem/` | Optional New Input System bridge (`NewInputSystemBridge`). |
| `Editor/` | `DevQAWorkbenchWindow`, `BugReporterConfigEditor`, `DevConsoleSceneUtility`, `QuickStartGuideWindow`. |
| `Samples~/Sample/` | `DeveloperDiagnosticsSample.unity`, `DiagnosticsSampleSceneController`, `DevQABasicIntegrationSample`. |
| `Tests/Editor/` | `BugReportBundleTests`, `BugReportCommandTests`, `CommandTokenizerAndHistoryTests`, `DebugCommandRegistryTests`, `DevConsoleEditorTests`, `RingBufferTests`. |

## Core Execution Flow

1. **Bug Reporting:** Capture services record logs, input breadcrumbs, frame metrics, and scene state into bounded `RingBuffer<T>` buffers. When triggered (`BugReporter.Toggle()` or `BugReportCommand`), `BugReporter` gathers all collectors and registered `IBugContextProvider` sections into a `BugReportData` object, packages it via `BugReportBundle`, and sends it through the configured `IBugReportTransport`.
2. **Command Console:** `DevConsoleController` tokenizes user input with `CommandTokenizer`, resolves commands in `DebugCommandRegistry`, parses typed arguments with `CommandArgumentParser`, records the line in `CommandHistory`, and returns a `CommandExecutionResult`.

## Extension Points

- Implement `IBugContextProvider` to attach game-specific state (health, quest ID, inventory count) to every bug report.
- Implement `IBugReportTransport` to upload reports to your own backend or issue tracker.
- Implement `IDebugCommandProvider`, subclass `DebugCommandBase`, or register `DebugCommand<T>` / `[DebugCommand]` methods to expose custom console commands.

## Editor Tooling & Tests

- **Menu items:** `Tools/Developer Diagnostics/Developer Diagnostics Workbench`, `Tools/Developer Diagnostics/Open Local Bug Reports Folder`, `Tools/Developer Diagnostics/Add DevConsoleController to Scene`, `GameObject/Developer Diagnostics/DevConsoleController`.
- **Tests:** `BugReportBundleTests`, `BugReportCommandTests`, `CommandTokenizerAndHistoryTests`, `DebugCommandRegistryTests`, `DevConsoleEditorTests`, `RingBufferTests`.
