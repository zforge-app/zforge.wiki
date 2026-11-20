Zforge runs in the macOS App Sandbox: it can reach only the files and folders you open or give it access to. This page explains what it asks for, what it remembers, where it keeps temporary copies and what touches the network.

## The App Sandbox

Both parts of Zforge are sandboxed: the app, which has the 7-Zip engine built in, and the Finder extension. Their entitlements, in plain words:

| Part | What it is allowed to do |
| --- | --- |
| Zforge (the app) | Run in the App Sandbox. Read and write files and folders **you choose** in an Open panel or by dragging. Remember those choices across launches (security-scoped bookmarks). Share a small container with the Finder extension (an app group). Make outgoing network connections (see [Network](#network)). |
| Finder extension | Run in the App Sandbox. Share the app group container with the app. Nothing else: it has no file access of its own. |

You can read the files themselves in the repository: [Zforge.entitlements](https://github.com/zforge-app/zforge/blob/main/Zforge/Zforge.entitlements) and [ZforgeFinderExtension.entitlements](https://github.com/zforge-app/zforge/blob/main/ZforgeFinderExtension/ZforgeFinderExtension.entitlements).

## When Zforge asks for access

Zforge never asks for Full Disk Access. Instead, the first time it needs a location you have not granted yet, the window shows **Folder Access Required** with a **Choose Folder…** button, and a lock appears next to that location in the sidebar. Choose the folder (or a folder that contains it) in the panel to continue.

You will see this:

- **On first launch**, for your Home folder, so Zforge can show Recents and browse your files. Granting Home covers everything inside it.
- **When you open a location outside the folders you granted**, such as another volume or a sidebar entry outside Home.
- **When you extract from Finder**, if Zforge has no access yet to the folder that holds the archive. Each folder holding a selected item needs access, one folder at a time; the action runs after the last one. See [Finder Integration](Finder-Integration).
- **When you choose a destination** in a save or extract panel. Picking a folder there is itself the permission for that operation.

Folders you add to the sidebar with the Open panel or by dragging them in are granted at the same moment.

### How access is remembered

When you grant a folder, Zforge stores a **security-scoped bookmark** for it in its own preferences. The bookmark lets it reopen that folder in later windows and after a restart without asking again; access to a granted folder also covers everything inside it. Bookmarks are stored only on your Mac, inside Zforge's container.

## Reviewing and revoking access

- **Automation folders** are listed in **Settings ▸ Automation**. Each has a **Remove** button; removing a folder blocks new requests from agents and shortcuts. Operations already running are not stopped by this; cancel them from the client that started them.
- **Browser folders** (Home and the other folders you granted while browsing) have no list in Settings yet. Removing a folder from the sidebar does not revoke its access. If the stored grant for Home stops working, Zforge forgets it and asks for Home again.

To revoke every grant at once, quit Zforge and delete its container, `~/Library/Containers/io.libor.Zforge`. This also resets all your settings. The exact steps and every other location Zforge uses are in [Installing and Updating](Installing-and-Updating#uninstalling-completely). The next launch asks for Home again.

You can also turn the Finder extension off at any time in **Settings ▸ General ▸ Finder ▸ Finder Extensions…**, and Local Network access in **System Settings ▸ Privacy & Security ▸ Local Network**.

## Working copies

Zforge reads archives **in place**: opening, browsing, previewing, dragging out, extracting and validating all read the original file, and no copy of the archive is made. Some actions need a real file on disk, though, so Zforge writes a **working copy** of just the items involved:

| What | Why |
| --- | --- |
| An item you open from an archive in another app | The other app needs a file. This copy is read-only and keeps the archive's download quarantine, so Gatekeeper still checks it. |
| Previews and thumbnails of items inside an archive | Quick Look needs a file. |
| An archive stored inside another archive, when you enter it | Zforge works on a writable copy so it can browse it and save changes back into the outer archive. |
| Files staged while creating an archive | Removed as soon as the operation ends, whether it succeeds or not. |

All working copies live in a `Zforge` folder inside the app's temporary directory, which is inside its sandbox container, not in your own folders. Recents and search never show them.

They are cleaned up automatically:

- When an archive's session closes (its last window closes), every copy made from it is removed, including copies of the archives inside it.
- A failed or cancelled read removes what it had started.
- At the next start, Zforge removes leftovers older than 24 hours, for example after a crash.

Passwords you type for an archive are kept only in memory while the archive is open, and are forgotten when it closes.

## Archive safety

When you change an archive (add, remove or move items), Zforge writes the new archive into a hidden temporary file **beside** the original, checks it, and only then swaps it in place of the original. If anything fails, or if the original changed on disk since Zforge read it, the original stays as it was. Details are in [Creating and Editing Archives](Creating-and-Editing-Archives).

While an archive is open, Zforge also checks before each read that the file has not changed underneath it. If it has, you see "The archive changed since it was opened. Reopen it to continue." and nothing is extracted from the changed file.

## Network

Zforge has no analytics, crash reporting, account or update check in its code: it does not send information about you or your files anywhere. It does hold the outgoing network permission, and uses the network only for these things:

- **Servers you connect to.** Connecting to an SMB, AFP or NFS address with **Go ▸ Remote** (`⌘K`) or **Add Remote…**, and browsing the shares you mount, goes to the server you chose.
- **Finding servers on your local network.** The **Network** location (**Go ▸ Network**, `⇧⌘K`) lists file servers advertised over Bonjour. macOS asks for Local Network permission the first time; if you decline, Network shows **Local Network Access Is Off** with an **Open Privacy Settings** button, and you can still connect by address.
- **HTML previews.** The permission lets the system's web view run inside the sandbox to preview `.html` files. Scripts in the previewed page are turned off, but an image or style sheet the page links from the internet can be fetched, as in Finder's own Quick Look.

## The Finder extension

The Zforge item in Finder's shortcut menu works with the items you right-click (up to 256). The extension cannot open, read or change files on its own. When you choose an action, it writes a short request (the action, the paths and the time) into the container it shares with the app, and wakes Zforge. Zforge then:

- reads and deletes every waiting request,
- accepts only a request for an action it offers, with 1 to 256 absolute paths, created in the last 2 minutes,
- runs it through the same window, permission checks and confirmations as in the browser.

Any app or web page can wake Zforge, but none can submit a request, because only the extension can write into the shared container. See [Finder Integration](Finder-Integration).

## Automation and agents

Shortcuts, Siri and AI agents connected through MCP reach **only the folders you allow** for automation; these grants are separate from the folders you granted while browsing. You can allow folders in advance with **Settings ▸ Automation ▸ Allow Folder…**. When an agent or shortcut asks for a path outside them, Zforge shows a folder picker and waits for you: choosing the folder grants it, and cancelling stops the request without creating anything.

The MCP server runs on your Mac and talks to the client only through standard input and output; it opens no network port. Agents can create new archives and extract into new folders, but never replace existing items, and destructive archive editing is not available to them. Names of archives directly inside allowed folders are shared with Spotlight and Siri on your Mac. See [Automation: Shortcuts, Siri and MCP](Automation).
