Zforge is a full file manager for the files and folders on your Mac, not only a tool for archives. This page covers everyday work with ordinary files and folders on disk. For items inside archives, see [Browsing Archives](Browsing-Archives) and [Creating and Editing Archives](Creating-and-Editing-Archives). For a complete list of shortcuts, see [Keyboard Shortcuts](Keyboard-Shortcuts).

## Create, rename and organize

| Action | How | Shortcut |
| --- | --- | --- |
| New folder | `File ▸ New Folder`, or **New Folder** at the top of the `•••` menu and the menu you get by secondary-clicking an empty area | `⇧⌘N` |
| New folder with the selected items | Hold Option in the `File` menu and choose **New Folder with Selection** | `⌃⌥⌘N` |
| Rename | `File ▸ Rename`, **Rename** in the item's shortcut menu, or press Return | Return |
| Duplicate | `File ▸ Duplicate` or **Duplicate** in the shortcut menu | `⌘D` |
| Make an alias | `File ▸ Make Alias` or **Make Alias** in the shortcut menu | `⌃⌘A` |
| Show the original of an alias | Select one alias and choose `File ▸ Show Original` | `⌘R` |
| Move to Trash | `File ▸ Move to Trash` or **Move to Trash** in the shortcut menu | `⌘⌫` |
| Delete immediately | `File ▸ Delete Immediately…`, or hold Option in the shortcut menu | `⌥⌘⌫` |

A new folder, including one made with **New Folder with Selection**, is selected and its name is ready to edit, so you can type a name and press Return. Press Escape to keep the suggested name. **New Folder with Selection** moves the selected items into the new folder; it needs items that are all in the same folder.

**Delete Immediately…** asks for confirmation first, because the items skip the Trash and cannot be recovered. No button is preselected in that dialog, so pressing Return by accident does not delete anything.

Most of these operations can be undone with `Edit ▸ Undo` (`⌘Z`). Volumes such as external drives cannot be renamed from Zforge.

### Where new items go

New folders, pasted items and dropped items go to the folder you are looking at, with two refinements:

- **List:** when you have expanded folders in place, Zforge uses the parent folder of the active row. A row at the top level uses the folder shown in the window.
- **Columns:** Zforge uses the active column, not the column that previews the selected folder.

New Folder is not available in Recents, search results, the computer and Network levels, or inside archives.

## Copy, paste and move

- **Copy** (`⌘C`) puts the selected files and folders on the clipboard, ready to paste in Zforge, Finder or other apps.
- **Paste** (`⌘V`) copies the items on the clipboard into the current folder.
- **Move Items Here** (`⌥⌘V`) moves them instead. In the `Edit` menu, hold Option to see it in place of **Paste**.
- **Copy Pathname**: hold Option in an item's shortcut menu and **Copy** becomes **Copy Pathname**. It copies the full path as text, one path per line when several items are selected.

There is no Cut (`⌘X`) for files: copy, then use **Move Items Here**. When an item with the same name already exists in the destination, Zforge gives the new item a unique name instead of replacing the existing one.

## Drag and drop

Drag files and folders onto a folder in the window, onto a folder in the sidebar, or onto an empty area to drop them into the folder you are looking at. In Columns you can also drop onto a column itself. The target is highlighted while you hover over it. All selected items travel together.

| Hold while you release | Result |
| --- | --- |
| Nothing | Move on the same volume, copy to a different volume |
| Option (`⌥`) | Copy |
| Command (`⌘`) | Move |
| Option and Command (`⌥⌘`) | Make aliases in the destination |

You can drag between Zforge windows and tabs, and between Zforge and Finder or other apps in both directions. Dropping items onto an archive adds them to it after a confirmation; see [Creating and Editing Archives](Creating-and-Editing-Archives).

## Open, Share and Quick Look

- **Open** (`File ▸ Open`, double-click or `⌘↓`) enters folders and archives inside Zforge and opens other files in their default app.
- **Open With** (in the `File` menu and the shortcut menu) lists the apps that can open the selection, plus **Other…** to pick any app. With several files selected, it lists only apps that can open all of them.
- **Always Open With** appears when you hold Option. It opens the file and remembers that app for that file only, not for every file of its type.
- **Share** (toolbar or shortcut menu) opens the standard macOS share menu for the selected files.
- **Quick Look** (Space or `⌘Y`) previews the selection in the Quick Look panel. Hold Option to get **Slideshow** (`⌥⌘Y`), which plays the selected files full screen.

The preview pane on the right of the window is covered in [Getting Started](Getting-Started).

## Finder tags

Zforge reads and writes the same tags as Finder, so changes appear in both apps. Tags show as colored dots on items, and a tagged folder takes the color of its tag. The **Tags** section at the bottom of the sidebar lists your tags; click one to see every file and folder with that tag, wherever it is.

To change tags:

- **Quickly:** in an item's shortcut menu or the `•••` menu, click one of the tag circles to add or remove that tag. A dash means only some of the selected items have it; clicking it applies the tag to all of them.
- **In detail:** choose **Edit Tags** from those menus, or click the tag button in the toolbar (between Share and `•••`). The sheet lets you turn tags on and off for the whole selection, and create a tag with **New Tag**, a name and a color. Click **Apply** to save, or **Cancel** to discard your changes.

Only the tags you change are touched; other tags on each item are kept.

## Get Info

Choose `File ▸ Get Info` (`⌘I`) or **Get Info** in the shortcut menu to open a window with the item's details: a summary of the item, when it was created, modified and last opened, and its tags. It also works with several items selected. For folders, Zforge calculates the total size of everything inside.

## Search

Click the magnifying glass at the end of the toolbar, or choose `File ▸ Find` (`⌘F`), and type. Zforge searches **file names** (not file contents) and shows results as you type, in a location called **Searching “…”** that works in all four view modes, with sorting, preview and the usual menus.

Use the scope bar above the results to choose where to search:

- **This Mac** searches the folders Zforge is allowed to open, normally your home folder.
- **The current folder** (shown by its name) searches that folder and its subfolders. Inside an archive, it searches the open archive. This is the default when available.

Matching ignores case and accents. Up to 1,000 results are listed. Opening a result takes you to its real location; Back returns you to the results. Press Escape to close the search and go back to where you started.

## Go to Folder

Choose `Go ▸ Go to Folder…` (`⇧⌘G`), type a path and click **Go**. Use an absolute path such as `/Users/Shared`, or start with `~` for your home folder, for example `~/Documents/Projects`. If Zforge does not yet have access to that location, it asks you to grant it; see [Privacy and Permissions](Privacy-and-Permissions).

## Servers and network shares

To connect to a file server:

1. Choose `Go ▸ Remote` (`⌘K`), or open `Go ▸ Network` (`⇧⌘K`) and click **Add Remote…** at the top.
2. Enter an address such as `smb://server/share`, `afp://server` or `nfs://server/path`. A plain server name or IP address connects over SMB.
3. Click **Connect** (or press Return). Sign in and choose a share in the macOS dialogs if asked.

When the share is mounted, the sheet closes and the share opens in the same Zforge window. If the address names a folder inside the share, that folder opens. Click **Cancel** (or press Escape) to stop a connection in progress. If the share is already mounted, Zforge simply opens it.

`Go ▸ Network` also lists file servers found on your local network. Double-click one to connect. If the list stays empty, Zforge may need permission under `System Settings ▸ Privacy & Security ▸ Local Network`; the Network level shows an **Open Privacy Settings** button in that case. Mounted shares appear in the sidebar under **Shared**.

## Ejecting volumes and shares

External drives, disk images and network shares show an eject button next to their name in the sidebar. You can also:

- secondary-click the volume in the sidebar and choose **Eject “Name”**, or
- select the volume (for example at the computer level, `Go ▸ Computer`, `⇧⌘C`) and choose `File ▸ Eject` (`⌘E`).

Ejecting a network share disconnects it. If a volume is in use, Zforge tells you so and leaves it mounted. Windows showing a volume that was ejected move to the computer level. Your startup disk and other internal volumes cannot be ejected.

## Display options

| Option | Where |
| --- | --- |
| Show hidden files | `View ▸ Show Hidden Files` (`⇧⌘.`) or **Show hidden files** in `Settings ▸ View Options`; both change the same setting. Hidden items appear dimmed. |
| List columns | `Settings ▸ View Options ▸ List Columns`: turn columns on or off and drag them to change their order. In a List window, secondary-click a column header to show more columns, drag a header to reorder, and click it to sort. A folder can keep its own column layout. |
| Content previews in Icons | **Show previews in icon view** in `Settings ▸ View Options` shows thumbnails of images, PDFs, videos and other documents instead of generic icons. |
| Sidebar locations | `Settings ▸ Sidebar` chooses which items appear under Locations and Shared. |
