This page is for people who fork or study the Zforge code. It explains how the app is put together, from the SwiftUI views down to the 7-Zip engine compiled into the executable, and where the project's own documentation lives. To build the project, see [Building from Source](Building-from-Source).

## The big picture

Zforge is a single sandboxed macOS app written in Swift and SwiftUI, with AppKit where SwiftUI is not enough. There is no helper process and no bundled `7zz` binary: the official 7-Zip sources are compiled into a static library and linked into the main executable, behind a small Objective-C++ bridge.

```mermaid
flowchart TD
    V["SwiftUI and AppKit views<br/>Zforge/Views, ContentView.swift"] --> S["Window state (main actor)<br/>FileBrowserState, SidebarState,<br/>ArchiveWriteBackCoordinator, ArchiveExtractionCoordinator"]
    S --> SV["Services<br/>FileSystemService, FileOperationService, ..."]
    S --> C["ArchiveSessionClient<br/>(one per window)"]
    C --> P["ArchiveServing protocol"]
    P --> E["NativeSevenZipArchiveEngine<br/>(actor, one shared instance)"]
    E --> B["NativeSevenZipBackend<br/>(runs native calls on workers)"]
    B --> BR["Objective-C++ bridge<br/>Zforge/Native/SevenZipBridge.mm"]
    BR --> Z["Static 7-Zip library<br/>built from Vendor/7zip"]
```

| Layer | Main types and files | Responsibility |
| --- | --- | --- |
| Views | [`Zforge/Views`](https://github.com/zforge-app/zforge/blob/main/Zforge/Views), [`ContentView.swift`](https://github.com/zforge-app/zforge/blob/main/Zforge/ContentView.swift) | The four view modes, sidebar, toolbar, menus, preview, settings and dialogs |
| State | [`FileBrowserState`](https://github.com/zforge-app/zforge/blob/main/Zforge/State/FileBrowserState.swift), `SidebarState`, `ArchiveWindowRegistry`, `ArchiveWriteBackCoordinator`, `ArchiveExtractionCoordinator` | Per-window navigation, selection, history and archive sessions; app-level write-back and extraction without a window |
| Services | [`Zforge/Services`](https://github.com/zforge-app/zforge/blob/main/Zforge/Services) | File system access, file operations, access grants, tags, search, volumes, network discovery, temporary storage |
| Archive abstraction | `ArchiveServing`, `ArchiveSessionClient` | The only archive API the UI and state use |
| Engine | [`NativeSevenZipArchiveEngine`](https://github.com/zforge-app/zforge/blob/main/Zforge/Services/ArchiveEngine.swift) | Sessions, in-place reading, path and conflict policies, safe writes |
| Backend | [`NativeSevenZipBackend`](https://github.com/zforge-app/zforge/blob/main/Zforge/Services/NativeSevenZipBackend.swift) | Runs bridge calls off the main thread, owns cancellation handles, maps native errors to `ArchiveEngineError` |
| Bridge | [`SevenZipBridge.h`](https://github.com/zforge-app/zforge/blob/main/Zforge/Native/SevenZipBridge.h) / [`.mm`](https://github.com/zforge-app/zforge/blob/main/Zforge/Native/SevenZipBridge.mm) (`ZFSevenZipBridge`, `ZFSevenZipOperation`) | Streams, callbacks and calls into 7-Zip's `IInArchive` and update interfaces |
| 7-Zip | [`Vendor/7zip`](https://github.com/zforge-app/zforge/blob/main/Vendor/7zip), [`BuildSupport/SevenZip`](https://github.com/zforge-app/zforge/blob/main/BuildSupport/SevenZip/README.md) | Unpatched official sources (26.06), built as a static arm64 library and force-loaded into the executable |

Each browser window creates its own `FileBrowserState` with its own view mode, sidebar, selection, history and archive sessions.

## Concurrency

- All targets build in **Swift 6 language mode**. The app target uses `MainActor` as its default actor isolation, so views and state run on the main actor; pure calculations and services that must run elsewhere are declared `nonisolated`.
- `NativeSevenZipArchiveEngine` is an `actor`. It keeps the session table and never calls 7-Zip itself.
- `NativeSevenZipBackend` dispatches every native call to a global worker queue and bridges it back with a checked continuation, so 7-Zip never runs on, or blocks, the main actor.
- Cancellation is cooperative: cancelling the Swift task sets a flag on the `ZFSevenZipOperation`, which the bridge's callbacks check and turn into an abort. Each call opens its own `IInArchive`; no 7-Zip instance is shared between threads.

## Archive sessions

- **One engine.** Every window and tab uses `NativeSevenZipArchiveEngine.shared`.
- **One session per archive.** A root archive is identified by its file identity (volume and file identifier); an archive inside an archive by its outer session and internal path. Opening an archive that is already open joins its session.
- **Reference counting per window.** Each window talks to the engine through its own `ArchiveSessionClient`, which counts the references the window holds and releases exactly those when the window closes. A root session closes when its last reference goes away.
- **Cancellation per window.** The client runs engine work as child tasks of its window, so closing a window cancels only the operations that window started. Closing a session also cancels its native reads, which are registered under the session's folder.
- **Change propagation.** When one window changes an archive, the engine replaces the session's listing in place with a new revision and posts a notification; other windows showing that archive reload and keep their location and selection where possible.
- **Fingerprints.** Each session records a fingerprint of the archive and its volumes and checks it before and after reads and before writes. An archive changed by something else is never read or overwritten silently.

Passwords stay only in memory for the lifetime of the session.

## Reading

- **In place.** Archives are read directly from the original file through seekable 7-Zip input streams; the archive is never copied. A session folder in the temporary directory is created only when an item is materialized, for example for preview.
- **Split volumes.** Numbered `.7z.001` / `.zip.001` sets are presented to 7-Zip as one virtual seekable stream (`VolumeStream` in the bridge) built from the individual volumes. Other schemes (RAR `partN.rar`, `.r00`, spanned ZIP `.z01`) go through 7-Zip's volume callback. Opening any volume opens the whole set from its first volume.
- **Compressed tarballs.** `.tar.gz`, `.tar.bz2`, `.tar.xz`, `.tar.zst` and their short forms are read sequentially, without a temporary `.tar`: the outer decompressor runs on a worker and feeds the tar handler through a bounded 1 MiB in-memory pipe. Item reads stop after the last selected entry.
- **Archives inside archives.** Entering one extracts a writable copy into its own session; that copy is kept until the outermost archive's session closes, so returning to it is instant.

For the user-facing side of this, see [Browsing Archives](Browsing-Archives).

## Writing

- **Write beside, validate, swap.** Adding, removing or reorganizing items writes the updated archive once into a hidden temporary file beside the original, validates it, and then replaces the original atomically. The original is not copied and is untouched if anything fails.
- **Split sets.** A `.7z.NNN` / `.zip.NNN` set is rewritten in volumes. [`ArchiveVolumeReplacement`](https://github.com/zforge-app/zforge/blob/main/Zforge/Services/ArchiveVolumeReplacement.swift) writes and validates the new volumes in a hidden staging folder, records a journal, then swaps the volumes into place one by one. A failure undoes the swaps already made, and after a crash the journal lets the next open restore the old set.
- **Inner archives.** A modified archive inside an archive is written back into its container when no window shows it any more. The container is then modified and written back when it closes, cascading up to the archive on disk, innermost first. `ArchiveWriteBackCoordinator` runs this in the background with progress, and quitting waits for pending write-backs.

Only ZIP and 7z can be updated. See [Creating and Editing Archives](Creating-and-Editing-Archives) for the user-facing rules.

## Other entry points

| Entry point | Where | How it works |
| --- | --- | --- |
| Finder Sync extension | [`ZforgeFinderExtension`](https://github.com/zforge-app/zforge/blob/main/ZforgeFinderExtension/FinderSync.swift) | Adds the Zforge submenu in Finder. The chosen action is written as a JSON `FinderMenuRequest` into an inbox in the shared app group container ([`Shared/FinderMenuRequest.swift`](https://github.com/zforge-app/zforge/blob/main/Shared/FinderMenuRequest.swift)); a `zforge-finder://` URL only wakes the app, which drains and validates the inbox. Old or malformed requests are discarded. |
| MCP server | [`ZforgeLauncher.swift`](https://github.com/zforge-app/zforge/blob/main/Zforge/Automation/ZforgeLauncher.swift), [`ZforgeMCPServer.swift`](https://github.com/zforge-app/zforge/blob/main/Zforge/Automation/ZforgeMCPServer.swift) | The main executable started with `--mcp` runs an MCP server over standard input and output, with no window or Dock icon. Its tools go through `AutomationOperations`, which drives its own `NativeSevenZipArchiveEngine` instance, the same layer the App Intents use. |
| App Intents | [`ZforgeIntents.swift`](https://github.com/zforge-app/zforge/blob/main/Zforge/Automation/ZforgeIntents.swift) and the rest of `Zforge/Automation` | Compress, extract, test and open archives from Shortcuts and Siri, plus archive entities indexed for Spotlight. |

Shared code used by both the app and the extension lives in [`Shared/`](https://github.com/zforge-app/zforge/blob/main/Shared). User-facing details are on [Finder Integration](Finder-Integration) and [Automation: Shortcuts, Siri and MCP](Automation).

## Localization

Every visible string lives in String Catalogs: [`Zforge/Localizable.xcstrings`](https://github.com/zforge-app/zforge/blob/main/Zforge/Localizable.xcstrings), `Zforge/InfoPlist.xcstrings` and [`ZforgeFinderExtension/Localizable.xcstrings`](https://github.com/zforge-app/zforge/blob/main/ZforgeFinderExtension/Localizable.xcstrings). English is the source language, and the app ships in 21 languages in total. Code looks strings up through `AppLocalization`. Translation guidance is in [`LOCALIZATION.md`](https://github.com/zforge-app/zforge/blob/main/Documentation/Requirements/LOCALIZATION.md); see also [Languages](Languages).

## Tests

| Layer | Where | Use it for |
| --- | --- | --- |
| Unit and integration | [`ZforgeTests`](https://github.com/zforge-app/zforge/blob/main/ZforgeTests), test plan `Unit` | State, policies, services, the engine against real archives, menus built offscreen |
| Snapshot | `ZforgeSnapshot` in [`ZforgeTests/Support/SnapshotSupport.swift`](https://github.com/zforge-app/zforge/blob/main/ZforgeTests/Support/SnapshotSupport.swift), references in [`ZforgeSnapshots/`](https://github.com/zforge-app/zforge/blob/main/ZforgeSnapshots) | Views hosted offscreen, compared per mode, language, width and theme |
| UI (XCUITest) | [`ZforgeUITests`](https://github.com/zforge-app/zforge/blob/main/ZforgeUITests), test plans `UI-Smoke` and `UI-Full` | Only what needs real interaction: gestures, drag and drop, keyboard focus, sheets, window lifecycle, Finder |

[`Scripts/affected-tests.py --run`](https://github.com/zforge-app/zforge/blob/main/Scripts/affected-tests.py) always runs the full `Unit` plan and only the UI tests mapped to the changed paths in [`TestPlans/ui-impact.json`](https://github.com/zforge-app/zforge/blob/main/TestPlans/ui-impact.json). With the separate [zforge-xcuitest-sim](https://github.com/zforge-app/zforge-xcuitest-sim) tool cloned next to the checkout, UI tests run offscreen in parallel lanes; tests listed as `realOnly` in the map (Finder, drag and drop through the window server) still take over the screen. Preference suites in tests never touch the user's own defaults. Commit hooks in `.githooks/` block any commit that builds with a warning. Details are in [Building from Source](Building-from-Source).

## Source tree

| Path | Contents |
| --- | --- |
| `Zforge/` | The app target |
| `Zforge/Views/` | SwiftUI and AppKit views: browser modes, sidebar, toolbar, menus, preview, settings |
| `Zforge/State/` | Main-actor state: `FileBrowserState`, sidebar, write-back and extraction coordinators |
| `Zforge/Services/` | Engine, backend, session client, file system, tags, search, access grants |
| `Zforge/Models/` | Browser models, compression options, preferences, format policies |
| `Zforge/Native/` | Objective-C++ 7-Zip bridge and a C reader for Finder tags |
| `Zforge/Automation/` | App Intents, Spotlight entities, MCP server and the launcher |
| `Zforge/Resources/` | Third-party licenses shown in Acknowledgments |
| `ZforgeFinderExtension/` | Finder Sync extension |
| `Shared/` | Code compiled into both the app and the extension |
| `Vendor/` | 7-Zip sources and their provenance record |
| `BuildSupport/` | 7-Zip static build, automation probes, diagnostic and benchmark tools |
| `Scripts/` | Test selection, warning gate, snapshot export, 7-Zip import and notices |
| `TestPlans/` | `Unit`, `UI-Smoke`, `UI-Full` and the UI impact map |
| `ZforgeTests/`, `ZforgeUITests/`, `ZforgeSnapshots/` | Unit, UI and snapshot tests, and snapshot references |
| `Documentation/` | Requirements, benchmarks, design material and a local SwiftUI/macOS API reference |

## Project documentation

The repository keeps its own specification and records. When this wiki and the repository disagree, the repository wins.

| Document | Purpose |
| --- | --- |
| [`CURRENT-STATE.md`](https://github.com/zforge-app/zforge/blob/main/Documentation/Requirements/CURRENT-STATE.md) | Source of truth for implemented behavior, feature by feature |
| [`UI-UX-GUIDE.md`](https://github.com/zforge-app/zforge/blob/main/Documentation/Requirements/UI-UX-GUIDE.md) | Interface, interaction and wording rules |
| [`PRODUCT-REQUIREMENTS.md`](https://github.com/zforge-app/zforge/blob/main/Documentation/Requirements/PRODUCT-REQUIREMENTS.md) | Vision, platform, engine, licensing and distribution requirements |
| [`OPEN-REQUIREMENTS.md`](https://github.com/zforge-app/zforge/blob/main/Documentation/Requirements/OPEN-REQUIREMENTS.md) | Pending requirements and decisions (intentions, not features) |
| [`AGENT-USAGE.md`](https://github.com/zforge-app/zforge/blob/main/Documentation/Requirements/AGENT-USAGE.md), [`LOCALIZATION.md`](https://github.com/zforge-app/zforge/blob/main/Documentation/Requirements/LOCALIZATION.md) | Automation and translation contracts |
| [`Requirements/AGENTS.md`](https://github.com/zforge-app/zforge/blob/main/Documentation/Requirements/AGENTS.md) | Index of all requirement documents |
| [`TASKS.md`](https://github.com/zforge-app/zforge/blob/main/TASKS.md) | Tracked work |
| [`DIVERGENCES.md`](https://github.com/zforge-app/zforge/blob/main/DIVERGENCES.md) | Known conflicts, gaps and regressions |
| [`REGRESSION-COVERAGE.md`](https://github.com/zforge-app/zforge/blob/main/REGRESSION-COVERAGE.md) | Which contracts are covered by which tests, and run results |
| [`Documentation/Benchmarks`](https://github.com/zforge-app/zforge/blob/main/Documentation/Benchmarks) | Performance measurements with their workloads and raw results |
| [`AGENTS.md`](https://github.com/zforge-app/zforge/blob/main/AGENTS.md) | Contribution rules for coding agents: quality bar, tests, documentation upkeep |

For what is not built yet, see [Known Limitations and Roadmap](Known-Limitations-and-Roadmap).
