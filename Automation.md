Zforge's core archive jobs also run outside its windows. You can compress, extract and test archives from the Shortcuts app, find and open archives with Spotlight and Siri, and give AI agents and other MCP clients a small, safe set of archive tools. All of these use the same 7-Zip engine as the app. They can only reach folders you have allowed for automation.

## What you can automate

| Task | Shortcuts | Siri and Spotlight | MCP clients |
| --- | --- | --- | --- |
| Create a ZIP or 7z archive | **Compress Files** | Through a saved shortcut | `compress` |
| Extract an archive to a new folder | **Extract Archive** | Through a saved shortcut | `extract` |
| Test an archive's integrity | **Test Archive Integrity** | Through a saved shortcut | `test_archive` |
| Open an archive in a Zforge window | **Open Archive in Zforge** | Open an archive by name (macOS 27) | — |
| Search allowed folders for archives | — | **Search Archives** (macOS 27) | — |
| List a folder or an archive's contents | — | — | `list_directory`, `list_archive` |

Automation never replaces existing files, edits or deletes items inside archives, or deletes files. New archives and extracted folders always go to a new name. To edit archives, use the app (see [Creating and Editing Archives](Creating-and-Editing-Archives)).

## Shortcuts

Open the Shortcuts app and search for **Zforge** in the action library. These actions are available:

| Action | Parameters | Result |
| --- | --- | --- |
| **Compress Files** | **Files** (1 to 256 items), **Destination Folder**, **Archive Name**, **Archive Format** (ZIP or 7z; ZIP by default) | The new archive file |
| **Extract Archive** | **Archive**, **Destination Folder**, **New Folder Name**, **Password** (optional) | The new folder with the extracted items |
| **Test Archive Integrity** | **Archive**, **Password** (optional) | Nothing; the action succeeds only if the test passes and fails otherwise |
| **Open Archive in Zforge** | **Archive** | Brings Zforge forward and opens the archive in a window |

Things to know:

- Compression, extraction and testing run in the background. The shortcut waits for the job to finish, so a later step only runs when the archive or folder really exists.
- Archives created by Shortcuts are not encrypted. Use the app if you need a password-protected archive.
- If the archive name or folder name already exists in the destination, the action fails. Choose a new name.
- Files and folders must be real files on your Mac. Shortcut items that exist only as data, such as text produced by an earlier step, are refused. Save them to an allowed folder first.

### Example: compress whatever you pick

1. In Shortcuts, create a new shortcut and name it, for example, "Compress with Zforge".
2. Search for **Compress Files** and add it.
3. Set **Files**, **Archive Name** and **Destination Folder** to **Ask Each Time**.
4. Expand the action and set **Archive Format** to **7z** (or keep ZIP).
5. Run the shortcut. Choose the files, type a name and choose a destination.
6. If a folder is not allowed yet, Zforge asks you to choose it (see [Folder access](#folder-access-for-automation)). The shortcut then continues and returns the new archive, which you can pass to another action, such as revealing it in Finder.

## Siri and Spotlight

Zforge does not ship ready-made Siri phrases: macOS does not support automatic App Shortcuts phrases for Mac apps. To run Compress Files, Extract Archive or Test Archive Integrity by name, save a shortcut that contains the action, as in the example above. Whether Siri or Spotlight can then run that saved shortcut depends on your version of macOS and its Siri settings. **Settings ▸ Automation** has an **Open Shortcuts** button to get started.

Archive opening and search work like this:

- **Spotlight.** The names of archives stored directly inside your allowed automation folders are shared with Spotlight and Siri. Archives in subfolders and the files inside archives are not. A Spotlight result for one of these archives opens it in Zforge.
- **Open an archive with Siri (macOS 27).** Zforge offers an **Open Archive** action that Siri can use with an archive name or a full path, for example "In Zforge, open the archive named Project.zip".
- **Search Archives (macOS 27).** Ask, for example, "Search for Project in Zforge". Zforge opens a window titled **Search: "Project"** that lists the archives in your allowed folders whose names contain the text. If only one archive matches, it is selected. If none match, you see **No Archives Found**. You can then ask Siri to "open it", or open the archive yourself.

Siri's behavior varies with macOS version, language and Siri settings, and Siri sometimes cannot find an archive by name even when the search finds it. Searching first, then opening the result, is the most reliable route. Typed requests are the tested route; spoken requests have not been fully verified.

If **Settings ▸ Automation** shows **Archive search is unavailable. Try again.**, click **Try Again**.

## MCP server for agents

The Zforge app itself is also an MCP server. A local MCP client, such as an AI coding agent or desktop assistant that supports MCP over stdio, starts Zforge in a background mode that opens no browser windows. You do not need Node, Python, a separate service, a network port or any extra download.

### Connect a client

1. Open **Settings ▸ Automation**.
2. Click **Copy MCP Configuration**. The button changes to **Configuration copied**.
3. Paste the configuration into your MCP client's server settings, then restart or reconnect the client.

The copied configuration has this shape. The `command` path is the actual location of the Zforge copy you clicked the button in, for example when it is installed in Applications:

```json
{
  "mcpServers" : {
    "zforge" : {
      "args" : [
        "--mcp"
      ],
      "command" : "/Applications/Zforge.app/Contents/MacOS/Zforge"
    }
  }
}
```

Because the configuration points to that exact copy of the app, **copy it again after you move or rename Zforge.app**.

Each client starts its own Zforge process under your user account. Every client you connect shares the same allowed folders. Clients cannot grant themselves access, and there is no remote access.

### MCP tools

Agents should call `get_capabilities` first. It returns the allowed folders, supported formats, limits and usage instructions.

| Tool | What it does | Inputs | Limits |
| --- | --- | --- | --- |
| `get_capabilities` | Describes the tools, allowed folders, formats and limits | None | — |
| `list_directory` | Lists the items directly inside a folder | `path`; optional `show_hidden`, `offset`, `limit` | Pages of up to 200 items (100 by default); folders with more than 10,000 items are refused |
| `list_archive` | Lists the items at one level of an archive | `path`; optional `internal_path`, `password`, `offset`, `limit` | Same paging limits as `list_directory` |
| `compress` | Starts creating a new ZIP or 7z archive | `sources`, `destination`, `format` (`zip` or `7z`); optional `volume_size` in bytes | 1 to 256 sources; no encryption; split volumes must be at least 1,000,000 bytes; never replaces an existing item |
| `extract` | Starts extracting an archive into a new folder | `archive`, `destination`; optional `password` | Always creates a new folder and never merges into an existing one |
| `test_archive` | Starts an integrity test | `archive`; optional `password` | — |
| `operation_status` | Reports a job's state, progress, output path and error code | `operation_id` | Only jobs from the same connection |
| `cancel_operation` | Asks a running job to stop | `operation_id` | Only jobs from the same connection |

All paths are absolute and must be inside an allowed folder. Each connection runs one job and one listing at a time and remembers its last 64 jobs. Disconnecting the client cancels its running job. Passwords are never included in results. For the full contracts and error codes, see [AGENT-USAGE.md](https://github.com/zforge-app/zforge/blob/main/Documentation/Requirements/AGENT-USAGE.md).

## Folder access for automation

Shortcuts, Siri, Spotlight and MCP clients share one list of **allowed folders**. This list is separate from the folders you have opened in Zforge's windows, so browsing a folder does not let automation use it. The list starts empty. For how Zforge handles access in general, see [Privacy and Permissions](Privacy-and-Permissions).

- **When it is first needed.** If a shortcut or agent needs a folder that is not allowed, Zforge comes forward and shows a folder picker already pointing at that folder. Choose that exact folder to allow it; a different or broader folder is rejected. The job then continues. If you cancel, nothing runs and no files are created. Both the source and the destination must be allowed before a job starts. Once allowed, a folder stays allowed for later shortcuts and agents.
- **In advance.** In **Settings ▸ Automation**, click **Allow Folder…** and choose a folder. You can allow up to 128 folders. Allowing a folder also covers everything inside it, so Zforge removes entries for its subfolders.
- **Removing access.** Click **Remove** next to the folder. New requests for that folder are blocked until you allow it again. A job that is already running is not stopped. Cancel it from the shortcut or agent first if you need it to stop right away.

## Troubleshooting

| Problem | What to do |
| --- | --- |
| The agent reports `authorizationRequired` | The folder is not allowed and Zforge could not ask you. Allow the folder in **Settings ▸ Automation**, or run the request while you are at the Mac to answer the picker. |
| `destinationExists`, or a shortcut fails because the name is taken | Choose a new archive or folder name. Zforge never replaces existing items through automation. |
| The agent reports `busy` | Wait for the current job or listing to finish, or cancel it. |
| `passwordRequired` or `invalidPassword` | Provide the archive's correct password. |
| An extraction failed or was cancelled | It may have left a partly filled folder at the reported output path. Check it, then extract to a new folder name. |
| The MCP client cannot start Zforge | You probably moved Zforge.app. Copy the configuration again and replace the old one. |
| Zforge actions don't appear in Shortcuts | Reopen the Shortcuts app and search for "Zforge". If you have several copies of Zforge on your Mac, keep only the current one. |
| Siri says it cannot find an archive | Make sure the archive is directly inside an allowed folder. Ask Siri to search for it in Zforge first, then open the result. |

For general problems, see [Troubleshooting and FAQ](Troubleshooting-and-FAQ). To extract and test archives in the app, see [Extracting and Testing](Extracting-and-Testing).
