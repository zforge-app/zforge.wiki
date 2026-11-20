This page walks you through your first minutes with Zforge: the access request at first launch, the parts of the window, the four view modes, windows and tabs, opening your first archive and making Zforge the app that opens archives from Finder.

## First launch

Zforge runs in the macOS App Sandbox, so it can only browse folders you allow it to. The first time a window opens, Zforge asks for access to your Home folder:

1. An open panel titled **Allow Zforge to Access This Folder** appears, already pointing at your Home folder, with the message "Choose the requested folder or one of its parents."
2. Click **Open** to allow it. Zforge remembers the access securely, so future windows and launches do not ask again.

If you click **Cancel**, nothing breaks: the window shows **Folder Access Required** with a **Choose Folder…** button. Click it whenever you are ready to try again. The same request appears later if you go to a location outside the folders you have allowed. To learn what access Zforge keeps and how to revoke it, see [Privacy and Permissions](Privacy-and-Permissions).

A new window opens in **Recents**, which lists the files you used in the last 30 days. Zforge does not reopen the last folder you were in.

## The window

### Sidebar

- **Recents** is always the first item.
- **Favorites** starts with Desktop, Documents, Downloads and Applications. To add a folder, select it and choose **Add to Sidebar** from its shortcut menu, or drag it into the Favorites section. To remove one, Control-click it and choose **Remove from Sidebar**; the folder itself is not touched. Favorites are shared by all windows and kept between launches.
- **Locations** shows your Mac (by its name), your Home folder and your local and removable volumes. Ejectable volumes have an eject button. Mounted network shares appear under **Shared**. You can choose which kinds of locations appear in **Settings ▸ Sidebar**.
- **Tags** lists your Finder tags; click one to see every file with that tag.

### Toolbar

| Item | What it does |
| --- | --- |
| Back and Forward | Move through the places you visited in this window. |
| View mode selector | Switches between Icons, List, Columns and Gallery. In narrower windows it becomes a single menu button. |
| Archive action | A context-sensitive button: it compresses the selected files, or extracts the selected archive or the selected items inside an archive. It is dimmed when nothing applicable is selected. |
| Share | Shares the selected files. |
| Tags | Edits the Finder tags of the selected files. |
| More (`•••`) | Further actions for the current selection. |
| Search | Opens a search field (`⌘F`). |

When the window gets narrow, items that do not fit move into a menu at the end of the toolbar.

### Path bar and preview

The path bar at the bottom of the window shows where you are, including the folders inside an open archive. Click any part of it to go there.

The preview panel on the right shows a preview and information about the selection. Show or hide it with **View ▸ Show Preview** / **Hide Preview** (`⇧⌘P`), and drag its edge to resize it.

## The four view modes

Choose a mode with the toolbar selector or with `⌘1` to `⌘4`. Each window keeps its own mode.

- **Icons** (`⌘1`) shows a grid of thumbnails and icons. It is good for photos and for spotting files by how they look.
- **List** (`⌘2`) shows sortable columns such as name, date, size and type. You can expand folders, and ZIP and 7z archives, in place to see their contents without leaving the current folder. It is the best mode for comparing many items.
- **Columns** (`⌘3`) shows each level of the hierarchy side by side, like Finder's column view. It is the quickest way to move through deep folders and archive trees.
- **Gallery** (`⌘4`) shows a large preview of the selection with a strip of thumbnails below. It is good for going through images and documents one by one.

New windows use the mode of the last browser window you closed. You can also set it in **Settings ▸ View Options ▸ Default View**; closing a window later records that window's mode instead.

## Windows and tabs

- **File ▸ New Zforge Window** (`⌘N`) opens another window.
- **File ▸ New tab** (`⌘T`) opens a tab in the current window.

Every window and tab has its own location, selection, view mode and Back/Forward history (`⌘[` and `⌘]`). For the complete list of shortcuts, see [Keyboard Shortcuts](Keyboard-Shortcuts).

## Opening your first archive

Double-click an archive in Zforge and it opens like a folder: you can browse its contents in any view mode, preview files, and go back out with Back or the path bar. Archives inside archives open the same way. [Browsing Archives](Browsing-Archives) explains passwords, split archives, previews and dragging items out. For copying, moving and organizing ordinary files, see [Managing Files](Managing-Files).

## Making Zforge the default app for archives

To have Finder open a type of archive (for example, every `.zip` file) in Zforge:

1. In Finder, select an archive of that type and choose **File ▸ Get Info** (`⌘I`).
2. In the **Open with** section, choose Zforge from the pop-up menu.
3. Click **Change All…** and confirm.

From then on, double-clicking such an archive in Finder asks whether to **Open** it in Zforge or **Extract** it into a folder next to it. You can make your answer the default with **Don’t ask again**, or change it later in **Settings ▸ General ▸ Archives Opened from Finder**. [Finder Integration](Finder-Integration) explains the question, the setting and the Zforge submenu in Finder.

## A quick tour of Settings

Open **Zforge ▸ Settings…** (`⌘,`). The window has six panes:

| Pane | What you set there |
| --- | --- |
| **General** | Language and how Zforge works with Finder. |
| **View Options** | How folders and archives appear in browser windows: the default view, hidden files, icon previews and the default List columns. |
| **Sidebar** | The items shown in the sidebar Locations and Shared sections. |
| **Compression** | Profiles used to create archives. |
| **Previews in Archives** | Limits for previews and thumbnails of items inside archives. |
| **Automation** | Folders that agents and Zforge shortcuts may read and write. |
