This page is for developers who want to build Zforge themselves, run its tests, or maintain a fork. For how the code is organized, see [Architecture Overview](Architecture-Overview).

## Requirements

- A Mac with Apple Silicon. The project builds for `arm64` only, and the 7-Zip build script refuses any other architecture.
- Xcode. The project is currently maintained with Xcode 27.2.
- The app's deployment target is macOS 26.0, so the build runs on macOS 26 or later.

Nothing else needs to be installed: the 7-Zip sources are in the repository, and Xcode fetches the Swift packages on its own.

## Clone and open the project

```bash
git clone https://github.com/zforge-app/zforge.git
cd zforge
open Zforge.xcodeproj
```

The project has four targets: `Zforge` (the app), `ZforgeFinderExtension` (the Finder Sync extension embedded in the app), `ZforgeTests` (unit tests) and `ZforgeUITests` (UI tests). One shared scheme, `Zforge`, builds and tests them all.

## Signing

The project is set up for the maintainer's team and the `io.libor` bundle identifier prefix, which are registered to another team. Before your first build:

1. In Xcode, open **Signing & Capabilities** for the `Zforge` and `ZforgeFinderExtension` targets and choose your own team. Do the same for `ZforgeTests` and `ZforgeUITests` if you will run tests.
2. Replace the `io.libor` prefix of the bundle identifiers with one of your own. The extension's identifier must stay inside the app's:

| Target | Current bundle identifier |
| --- | --- |
| `Zforge` | `io.libor.Zforge` |
| `ZforgeFinderExtension` | `io.libor.Zforge.FinderExtension` |
| `ZforgeTests` | `io.libor.ZforgeTests` |
| `ZforgeUITests` | `io.libor.ZforgeUITests` |

Then run the `Zforge` scheme.

### App group and URL scheme

The app and the Finder extension talk through a shared app group container and a wake URL. Here is what each one needs:

- **App group: no change required.** Its identifier is `$(DEVELOPMENT_TEAM).io.libor.Zforge`, so it already starts with whichever team you chose. It appears in four places that must stay identical: the `com.apple.security.application-groups` entry of `Zforge/Zforge.entitlements` and `ZforgeFinderExtension/ZforgeFinderExtension.entitlements`, and the `ZforgeAppGroupIdentifier` key of `Zforge/Info.plist` and `ZforgeFinderExtension/Info.plist`. The code reads the identifier from that Info.plist key (`Shared/FinderMenuRequest.swift`), so there is no Swift constant to edit. If you want your own prefix there too, change all four together.
- **URL scheme: change it if your build will share a Mac with the official Zforge.** The extension wakes the app by opening `zforge-finder://requests`. The scheme is declared in `CFBundleURLSchemes` of `Zforge/Info.plist` (next to `CFBundleURLName`, `io.libor.Zforge.finder-requests`) and in `Shared/FinderMenuRequest.swift` (`urlScheme` and `wakeURL`). With two apps claiming the same scheme, macOS may wake the wrong one, so give your fork its own scheme and edit both files together.

A few other strings contain `io.libor.Zforge` but do not affect signing: `Logger` subsystems, dispatch queue labels and the window tabbing identifier in `Zforge/`. The UI tests look up the app by `io.libor.Zforge` (`ZforgeUITests/ZforgeUITests.swift`), so update those checks if you change the app's identifier and want the tests that use them to pass.

## The first build

The `Zforge` target has a build phase that compiles the 7-Zip engine from `Vendor/7zip` into a static library (`BuildSupport/SevenZip/build.sh`), so the first build takes longer than later ones. Later builds rebuild the engine only when its sources, the build script or the build settings change. Zforge does not bundle or run the `7zz` command-line tool.

Xcode resolves two Swift packages, pinned to exact versions:

| Package | Version | Used for |
| --- | --- | --- |
| [swift-sdk](https://github.com/modelcontextprotocol/swift-sdk) (Model Context Protocol) | 0.12.0 | The MCP server built into the app |
| [swift-snapshot-testing](https://github.com/pointfreeco/swift-snapshot-testing) | 1.19.7 | Snapshot tests |

The MCP package brings a few packages of its own (such as swift-log and swift-system), which Xcode fetches as well.

## Running the app and the Finder extension

Run the `Zforge` scheme. The first launch asks for folder access as described in [Getting Started](Getting-Started).

The Finder extension is embedded in the app, but macOS does not enable it on its own. To turn it on for your development build, open Zforge's **Settings ▸ General**, find the **Finder** section and click **Finder Extensions…**, which opens the system's extension settings. You can also enable it from Terminal with your extension's bundle identifier:

```bash
pluginkit -e use -i <your-prefix>.Zforge.FinderExtension
```

The **Finder** section shows whether the extension is enabled and refreshes when Zforge becomes active again. What the extension does is described in [Finder Integration](Finder-Integration).

## Running tests

Run the unit tests from Terminal:

```bash
xcodebuild test -project Zforge.xcodeproj -scheme Zforge -testPlan Unit
```

The `Unit` test plan runs offscreen. The scheme also has two UI test plans, `UI-Smoke` and `UI-Full`.

To run the tests your changes can affect, use:

```bash
Scripts/affected-tests.py --run
```

It always runs the full `Unit` plan, then only the UI tests that `TestPlans/ui-impact.json` maps to the changed files. A changed source file the map does not cover selects the `UI-Smoke` plan, and the script reports it so you can update the map. Without `--run`, the script only lists the selection. Other useful options: `--base main` (include changes since a branch), `--no-ui` (unit tests only) and `--check` (validate the map).

### UI tests without taking over the screen

UI tests normally take over your screen. The optional [zforge-xcuitest-sim](https://github.com/zforge-app/zforge-xcuitest-sim) tool runs them offscreen and in parallel instead. Clone it next to your checkout (or point `ZFORGE_XCUISIM` at it) and build it with the signing identity of the team you chose for the app:

```bash
git clone https://github.com/zforge-app/zforge-xcuitest-sim.git ../zforge-xcuitest-sim
cd ../zforge-xcuitest-sim
XCUISIM_SIGN_IDENTITY="Apple Development" Scripts/build-tools.sh
```

Build it again after you update it. Without the tool, the script says so and runs every UI test on screen. Tests that leave the app, such as those that use Finder or drag and drop through the window server, are listed under `offscreen.realOnly` in `TestPlans/ui-impact.json` and always run on screen. `--ui-mode real` forces every selected UI test to run on screen.

## Warning-free commits

The project does not accept commits whose content builds with a warning. Enable the hooks once per clone:

```bash
git config core.hooksPath .githooks
```

The `pre-commit` and `pre-merge-commit` hooks run `Scripts/check-warnings.py`, which builds exactly what you staged (the index, not your working tree) with `xcodebuild build-for-testing` in Debug: the app, the Finder extension and both test targets. Any warning or error in Zforge's code blocks the commit. Warnings inside third-party Swift packages are listed but do not block. Commits that change only Markdown files or `Documentation/` skip the build.

The script keeps its own incremental build in your Git directory, so the first check takes a few minutes and later ones rebuild only what changed. You can also run it directly to check the index before committing, and `--clean` discards its cached build.

## Updating the bundled 7-Zip

`Vendor/7zip` is a snapshot of the official 7-Zip sources, and `Vendor/7zip-provenance.json` records where it came from (currently version 26.06 from `https://github.com/ip7z/7zip`). `Scripts/update-7zip.py` is the only way the snapshot changes:

```bash
Scripts/update-7zip.py --status    # compare the vendored version with upstream
Scripts/update-7zip.py 26.06       # import a specific release tag
Scripts/update-7zip.py --latest    # import the newest release tag
Scripts/update-7zip.py --verify    # check the snapshot against its provenance
```

An import:

1. Fetches the release tag from the repository in the provenance file (or from a local clone given with `--source`) and refuses a version older than the vendored one.
2. Exports the recorded source folders (`C`, `CPP`, `DOC`, `Asm`) byte for byte with `git archive`, and applies any patches listed in the provenance file.
3. Replaces `Vendor/7zip` and regenerates the build phase's input list, `BuildSupport/SevenZip/inputs.xcfilelist`.
4. Refreshes the license notices the app ships (`Scripts/update-notices.py`).
5. Records the version, revision, archive checksum and the matching macOS `7zz` release asset in the provenance file.
6. Reports the files added and removed, any license files that changed, and the upstream history since the previous version.

Afterwards, build, run the `Unit` plan and the engine benchmarks, and commit the update on its own, without other changes.

## Licensing when you distribute a fork

This is a summary of what the repository contains, not legal advice. Read the license files themselves before you distribute anything.

- **Zforge's own code** is under the MIT license: [`LICENSE`](https://github.com/zforge-app/zforge/blob/main/LICENSE).
- **7-Zip** in `Vendor/7zip` keeps its own licenses, which [`Vendor/7zip/DOC/License.txt`](https://github.com/zforge-app/zforge/blob/main/Vendor/7zip/DOC/License.txt) describes: mostly the GNU LGPL, some parts under BSD licenses, and the RAR code under the GNU LGPL with the unRAR license restriction. Zforge links 7-Zip statically and keeps the engine source in the repository so each revision carries the exact source it builds.
- **Swift packages** linked into the app keep their own licenses.

The app shows all of these notices in **Zforge ▸ Acknowledgments…**. The texts and the list the window reads live in `Zforge/Resources/ThirdPartyLicenses/` and are written by `Scripts/update-notices.py`; `Scripts/update-notices.py --check` fails if they are out of date. If you add a dependency, keep its notice there.

## Contributions

Zforge does not accept pull requests; only the project's maintainers change the main repository. Forks are welcome: the MIT license lets you take the code in your own direction. To report a bug or ask for a feature, see [Reporting Issues](Reporting-Issues).
