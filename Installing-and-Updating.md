This page explains how to install a Zforge pre-release, get it past macOS's first-launch check, update it, and remove it completely. Zforge is in active development (version 0.1.0), and test builds are published as pre-releases.

## Requirements

- A Mac with Apple Silicon
- macOS 26 or later

## Download and install

Pre-releases are on the [Releases](https://github.com/zforge-app/zforge/releases) page. Each release offers the app as a `.zip` file, for example `Zforge-0.1.0-beta.1.zip` for `v0.1.0-beta.1`, and its release notes list the file's SHA-256 checksum.

1. Download the `.zip` from the release's **Assets** list.
2. Check that the download is intact. In Terminal, compute its checksum:

   ```bash
   shasum -a 256 ~/Downloads/Zforge-0.1.0-beta.1.zip
   ```

   Use the name of the file you downloaded. The long string printed before the file name must match the SHA-256 in the release notes exactly. If it does not, delete the file and download it again.
3. Unzip it by double-clicking it in Finder.
4. Move **Zforge** to your **Applications** folder.

## First launch

Pre-releases are not notarized yet, so macOS blocks their first launch:

1. Open Zforge. When macOS says it cannot verify the app, click **Done**.
2. Open **System Settings ▸ Privacy & Security**. Next to the message about Zforge, click **Open Anyway**.
3. Confirm. macOS may ask for your administrator password. Zforge then opens.

Repeat this for each new pre-release, because macOS checks every downloaded version again.

On first launch, Zforge asks for access to a folder so it can show your files. [Getting Started](Getting-Started) walks you through it, and [Privacy and Permissions](Privacy-and-Permissions) explains what that access means. If macOS keeps blocking the app, see [Troubleshooting and FAQ](Troubleshooting-and-FAQ).

## Updating to a newer pre-release

Zforge does not update itself. To move to a newer pre-release:

1. Download and verify the new `.zip` as described above.
2. Quit Zforge (**Zforge ▸ Quit Zforge**, `⌘Q`).
3. Unzip the new version and move it to **Applications**, replacing the old copy when Finder asks.
4. Open Zforge and approve it once more in **System Settings ▸ Privacy & Security ▸ Open Anyway**, as on the first launch.

Your settings are kept in Zforge's container, so replacing the app does not remove them. When a notarized build replaces the pre-releases, you may have to grant folder access again.

If you use the Finder submenu, you can check that its extension is still on in **Settings ▸ General ▸ Finder**, which shows "Finder extension enabled" or "Finder extension not enabled", with a **Finder Extensions…** button that opens the system setting. See [Finder Integration](Finder-Integration).

If you connected an MCP client to Zforge, copy the configuration again from **Settings ▸ Automation ▸ Copy MCP Configuration** whenever you move the app, since it points to the copy you were running. See [Automation: Shortcuts, Siri and MCP](Automation).

## Uninstalling completely

Zforge runs in the App Sandbox, so nearly everything it stores lives in its own containers in your Library folder. The table lists them for the published pre-releases.

| What | Location |
| --- | --- |
| The app | `/Applications/Zforge.app` |
| App data and preferences (settings and folder access) | `~/Library/Containers/io.libor.Zforge` |
| Finder extension data | `~/Library/Containers/io.libor.Zforge.FinderExtension` |
| Shared container used to pass Finder requests to the app | `~/Library/Group Containers/FL2Y9U53SS.io.libor.Zforge` |
| Empty script folders macOS creates for sandboxed apps | `~/Library/Application Scripts/io.libor.Zforge`, `~/Library/Application Scripts/io.libor.Zforge.FinderExtension`, `~/Library/Application Scripts/FL2Y9U53SS.io.libor.Zforge` |

To remove everything:

1. Quit Zforge.
2. If you turned on the Finder extension, turn it off first in **Settings ▸ General ▸ Finder ▸ Finder Extensions…**.
3. Drag **Zforge** from **Applications** to the Trash.
4. In Finder, choose **Go ▸ Go to Folder…** (`⇧⌘G`), paste each Library location from the table, and move that folder to the Trash. macOS may ask you to confirm because these folders belong to another app.
5. If the file `~/Library/Preferences/io.libor.Zforge.plist` exists, move it to the Trash as well.
6. Empty the Trash.

To check that nothing is left, run this in Terminal. It should print nothing:

```bash
ls -d ~/Library/Containers/io.libor.Zforge* \
      ~/Library/Group\ Containers/*io.libor.Zforge* \
      ~/Library/Application\ Scripts/*io.libor.Zforge* \
      ~/Library/Preferences/io.libor.Zforge* 2>/dev/null
```

Removing Zforge does not touch your archives or any other files you worked with.

> **Note:** these identifiers belong to the published builds. If you built Zforge yourself, it uses the bundle identifier prefix and team you chose in Xcode, so replace `io.libor` and `FL2Y9U53SS` in the paths above with your own.

## Building it yourself

If you prefer to compile Zforge instead of downloading it, see [Building from Source](Building-from-Source).
