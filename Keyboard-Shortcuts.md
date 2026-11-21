Zforge follows the keyboard conventions of the Finder, so most shortcuts work the way you already expect. This page lists every shortcut in the app, grouped the same way as the reference window inside Zforge.

## The shortcut reference window

Choose `Help ▸ Keyboard Shortcuts…` or press `⌘/` to open the reference window.

- The sidebar lists **All Shortcuts** and one category per group: Files and Items, Go, Navigation, View, Preview, Help, and Mouse and Drag. Each category shows how many shortcuts it holds.
- Type in the **Search** field at the top of the sidebar to filter the list. Search matches the action name, the category name and the keys, including spelled-out modifier names such as "command", "option", "shift" or "control".
- When two combinations do the same thing, they appear on one row with "or" between them (for example `Space` or `⌘Y`).

The window uses the language you chose for Zforge. See [Languages](Languages).

## Files and Items

| Shortcut | Action | Notes |
| --- | --- | --- |
| `⌘Z` | Undo | Undoes the last covered file operation (for example a move, rename or new folder). `⇧⌘Z` redoes it. |
| `⌘N` | New Zforge Window | |
| `⌘T` | New Tab | Opens a tab in the current window. |
| `⇧⌘N` | New Folder | Creates an untitled folder and starts renaming it. Not available inside archives, in Recents or in search results. |
| `⌃⌥⌘N` | New Folder with Selection | Moves the selected local items into a new folder. They must share the same parent folder. |
| `⌘D` | Duplicate | Local items only. |
| `⌘I` | Get Info | |
| `⌘R` | Show Original | For aliases and symbolic links. |
| `⌃⌘A` | Make Alias | Local items only. |
| `Return` | Rename | One selected item. Press `Return` again to confirm or `Esc` to cancel. Volumes cannot be renamed. |
| `⌘C` | Copy | Copies local items to the clipboard. |
| `⌘V` | Paste | Pastes copies of the copied items into the current folder. |
| `⌥⌘V` | Move Items Here | Moves the copied items into the current folder instead of copying them. |
| `⌘⌫` | Move to Trash / Remove from Archive | Local items go to the Trash. Items inside an archive are removed from it after you confirm (the menu then reads **Remove from Archive…**). |
| `⌥⌘⌫` | Delete Immediately… | Local items only. Asks for confirmation; this cannot be undone. |
| `⌘E` | Eject | Ejects the selected volume or share. |
| `⌘F` | Find | Opens the search field in the toolbar. |

There is no `⌘X` (cut) for files. To move items through the clipboard, copy them with `⌘C` and paste with `⌥⌘V`. See [Managing Files](Managing-Files) for details.

## Go

| Shortcut | Action | Notes |
| --- | --- | --- |
| `⇧⌘C` | Computer | |
| `⇧⌘D` | Desktop | |
| `⇧⌘F` | Recents | |
| `⇧⌘G` | Go to Folder… | |
| `⇧⌘H` | Home | |
| `⇧⌘K` | Network | |
| `⌥⌘L` | Downloads | |
| `⇧⌘O` | Documents | |
| `⌘K` | Remote | Opens the dialog to connect to a server. |
| `⌃⌘↑` | Open Enclosing Folder in New Window | |

## Navigation

| Shortcut | Action | Notes |
| --- | --- | --- |
| `⌘[` | Back | |
| `⌘]` | Forward | |
| `⌘↑` | Enclosing Folder | Goes up one level. Inside an archive, goes up inside the archive. |
| `⌘↓` | Open | Opens the selected folder or archive in Zforge, or a file in its default app. |

## View

| Shortcut | Action | Notes |
| --- | --- | --- |
| `⌘1` | Icons | |
| `⌘2` | List | |
| `⌘3` | Columns | |
| `⌘4` | Gallery | |
| `⌘+` or `⌘=` | Zoom In | |
| `⌘−` | Zoom Out | |
| `⌘0` | Actual Size | Back to 100%. |
| `⇧⌘T` | Show or Hide Tab Bar | The standard macOS tab bar command. |
| `⇧⌘.` | Show Hidden Files | Toggles hidden files. |
| `⇧⌘P` | Show or Hide Preview | |

## Preview

| Shortcut | Action | Notes |
| --- | --- | --- |
| `Space` or `⌘Y` | Quick Look | Works for files on disk and for files inside archives. Folders and archives themselves are not previewed. |
| `⌥⌘Y` | Slideshow | Quick Look in full screen, one item after another. |

See [Browsing Archives](Browsing-Archives) for how previews of archive items work.

## Help

| Shortcut | Action | Notes |
| --- | --- | --- |
| `⌘/` | Keyboard Shortcuts… | Opens the reference window. |

## Mouse and Drag

| Shortcut | Action | Notes |
| --- | --- | --- |
| `⌘` + double-click | Open a folder in a separate window | Local folders. |
| `⌘` + drag | Move to another volume | Without a modifier, dragging moves on the same volume and copies to another one, as in the Finder. |
| `⌥` + drag | Copy an item | |
| `⌥⌘` + drag | Make an alias | When the destination is a folder. |
| `⌥` + click disclosure | Expand or collapse the entire hierarchy | List view. |
| `⌘` + click window title | Show the folders that contain the current folder | |

> **Note:** These modifiers apply to files on disk. Dropping files onto an archive always adds copies, after you confirm. Dragging items out of an archive copies them; hold `⌥` to move them out, after you confirm. When you drag items inside an archive to reorganize it, they move by default; hold `⌥` to copy them. See [Creating and Editing Archives](Creating-and-Editing-Archives).

## Option-key alternates in menus

Hold `⌥` (Option) while a menu is open to swap some commands for a related one.

| Menu | Command | With `⌥` | Notes |
| --- | --- | --- | --- |
| File | New Folder | New Folder with Selection | Also available directly with `⌃⌥⌘N`. |
| File, item shortcut menu | Open With | Always Open With | Also sets the chosen app as the default for that file. Local files only. |
| File, item shortcut menu | Quick Look | Slideshow | `⌥⌘Y` in the File menu. |
| Edit | Paste | Move Items Here | `⌥⌘V`. |
| Item shortcut menu | Copy | Copy Pathname | Copies the paths as text, one per line. Local items only. |
| Item shortcut menu | Move to Trash | Delete Immediately… | Local items only. |

## Moving through items

The arrow keys move the selection in every view mode. Hold `⇧` (Shift) with an arrow key to extend the selection.

| Key | Icons | List | Columns | Gallery |
| --- | --- | --- | --- | --- |
| `←` `→` | Previous or next item | `→` expands the selected folder or archive; `←` collapses it, or selects its parent row | Moves to the column on the left or right; `→` enters the selected folder or archive | Previous or next item |
| `↑` `↓` | Item above or below in the grid | Previous or next row | Previous or next item in the active column | Previous or next item |
| `Return` | Rename | Rename | Rename | Rename |
| `⌘↓` | Open | Open | Open | Open |
| `⌘↑` | Enclosing Folder | Enclosing Folder | Enclosing Folder | Enclosing Folder |

## In dialogs and fields

| Key | Where | Action |
| --- | --- | --- |
| `Return` | Search field | Runs the search. |
| `Esc` | Search field | Closes the search field. |
| `Esc` | Renaming an item | Cancels the rename. |
| Arrow keys, `Return`, `Esc` | Delete Immediately confirmation | No button is selected at first; the first arrow key selects **Cancel**. `Return` activates the selected button, `Esc` cancels. |
| `Return`, `Esc` | Other dialogs and sheets | `Return` activates the default button, `Esc` cancels. |
