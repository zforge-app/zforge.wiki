Zforge works alongside Finder in two ways: a **Zforge** submenu in Finder's shortcut menu for the files you select, and archives that open in Zforge when you double-click them, choose Open With or drop them on the Dock icon. This page explains how to turn both on and what happens when you use them.

## Turn on the Finder extension

The Zforge submenu comes from a Finder extension that is built into the app. macOS keeps it switched off until you turn it on yourself.

1. Open Zforge and choose **Zforge ▸ Settings…**, then select **General**.
2. In the **Finder** section, check the status line. It reads **Finder extension enabled** or **Finder extension not enabled**.
3. If it is not enabled, click **Finder Extensions…**. This opens the place in System Settings where macOS lists Finder extensions.
4. Turn on the switch for **Zforge**, then return to Zforge.

The status updates as soon as you switch back to Zforge. You don't need to restart Finder or your Mac.

> **Tip:** If the submenu still does not appear after you turn the extension on, see [Troubleshooting and FAQ](Troubleshooting-and-FAQ).

## The Zforge submenu

Select one or more items in Finder, then Control-click or right-click them. Finder's shortcut menu shows one **Zforge** item, with the app icon, that opens a submenu.

### Why a submenu?

Finder already has its own archive items, such as Compress, and an extension cannot change what they do. Adding Zforge actions next to them at the top level would mean two similar items doing different things. Keeping everything inside one **Zforge** submenu makes it clear which actions belong to Zforge. Zforge adds nothing to the shortcut menu of a window's background, the sidebar or the toolbar.

### Actions for each selection

The submenu offers the same actions, with the same names, order and icons, as Zforge's own shortcut menu for the same selection. The one difference: **Open** appears only when every selected item is an archive, because Finder already opens ordinary files and folders.

| Selection | Actions in the Zforge submenu |
| --- | --- |
| One archive | Open, Extract Here, Extract to "Name", Extract…, Validate, Add to Archive… |
| Several archives | Open, Extract Here, Extract to "Name", Extract…, Validate, Compress, Compress Custom…, Add to Archive… |
| Ordinary files and folders | Compress, Compress Custom…, Add to Archive… |
| Archives mixed with other items | Compress, Compress Custom…, Add to Archive… |

A few details:

- **Extract to "Name"** shows the folder name it will use, which is the archive name without its extension (for example, `Photos.zip` becomes `Extract to "Photos"`). With several archives, the names are listed separated by commas.
- A folder whose name ends in an archive extension is treated as a folder, not an archive.
- Any volume of a split archive counts as an archive; the action applies to the whole set.
- If you select more than 256 items, the Zforge submenu does not appear.
- The submenu titles follow your Mac's system language, like the rest of Finder. Zforge's own language setting does not change them.

For what each action does, see [Extracting and Testing](Extracting-and-Testing) and [Creating and Editing Archives](Creating-and-Editing-Archives).

## What happens after you choose an action

When you pick an action in the submenu, Zforge comes to the front and opens a window showing the folder of the first selected item, with your items selected. It then runs the action exactly as if you had chosen it from Zforge's own shortcut menu: password prompts, conflict questions, the progress display, the compression panel, the folder picker for **Extract…** and the result notices all work the same way.

- **Folder access.** Zforge needs permission to use each folder that holds a selected item. If it doesn't have it yet, the window asks you to allow access, one folder at a time, and the action runs after the last one is granted. See [Privacy and Permissions](Privacy-and-Permissions).
- **Changed items.** If an item was moved or deleted, or the action no longer fits the selection, the window shows an error and nothing is changed.
- **Delayed launches.** If Zforge could not pick up the request within about two minutes, the request is dropped instead of acting on your files unexpectedly later. Choose the action again.
- **Restoring windows.** When macOS restores Zforge's windows, it never repeats an action you started from Finder.

## Opening archives from Finder

You can open an archive in Zforge from Finder in three ways:

- Double-click it, when Zforge is the default app for its type.
- Control-click it and choose **Open With ▸ Zforge**.
- Drag it onto Zforge's icon in the Dock.

Each archive opens in its own window with the archive as the **root** of that window: the path bar shows only the archive, Back has nowhere to go, and you browse the archive's contents as if it were a folder. See [Browsing Archives](Browsing-Archives) for what you can do there.

## Make Zforge the default app for an archive type

To have double-clicks open an archive type in Zforge, use Finder's standard setting:

1. Select an archive of that type in Finder (for example, a `.7z` file) and choose **File ▸ Get Info**.
2. Under **Open with**, choose **Zforge**.
3. Click **Change All…** and confirm.

From then on, every archive of that type opens with Zforge when you double-click it. Repeat for each type you want, such as `.zip`, `.rar` or `.tar.gz`. See [Supported Formats](Supported-Formats) for the types Zforge can open.

### The "Open or extract" question

The first time you double-click an archive whose type opens with Zforge by default, Zforge asks:

> Open or extract "Name"?
>
> Extract creates a folder named after the archive, next to it. You can change this choice in Settings ▸ General.

The buttons are **Open** (Return), **Extract** and **Cancel** (Escape). If you opened several archives at once, the question reads "Open or extract these archives?" and lists their names.

Select **Don’t ask again** before you click Open or Extract to make that answer the default; Zforge then stops asking. Without the checkbox, the question appears every time. Cancel does nothing and saves nothing.

### Change the choice in Settings

Go to **Settings ▸ General ▸ Archives Opened from Finder**. The **When Zforge Is the Default App** menu has three choices:

| Choice | What a double-click does |
| --- | --- |
| **Ask Each Time** (default) | Shows the "Open or extract" question. |
| **Open in Zforge** | Opens the archive in a Zforge window. |
| **Extract** | Extracts the archive into a folder next to it, showing only the progress. |

This setting only applies to archive types that Zforge opens by default. An archive whose type opens with another app always opens in Zforge when you send it with **Open With ▸ Zforge** or drop it on the Dock icon. Archives you open from inside Zforge, from Shortcuts or Siri, or from the Zforge submenu in Finder are never affected.

> **Note:** macOS sends Zforge the same request for a double-click, Open With and a Dock drop. So for a type that already opens with Zforge by default, Open With and a Dock drop follow this setting too, as the footer under the setting says.

## How Extract from Finder works

When you choose **Extract**, either in the question or as your default, Zforge extracts the archive without opening a browser window:

1. The contents go into a new folder next to the archive, named after it, the same as **Extract to "Name"**. For example, `Report.zip` extracts into `Report`.
2. A small **Extracting Archive** panel shows "Extracting "Name"…" with a progress bar and a **Cancel** button (Escape also cancels).
3. If Zforge doesn't yet have access to the archive's folder, it shows the **Allow Zforge to Access This Folder** panel at that folder. If you decline, nothing is extracted.
4. For an encrypted archive, Zforge asks for the password ("Enter the password of "Name" to extract it."), and asks again if it is wrong.
5. If items with the same names already exist, Zforge asks whether to replace or keep them, with an option to apply your answer to all conflicts.

Several archives are extracted one after another. Cancelling (in the panel, the password prompt or the conflict question) stops that archive without an error message, and an empty folder the extraction created is removed. If extraction fails, Zforge shows an alert with the reason. If the archive launched Zforge, Zforge stays open afterwards without a window.

For more about extraction, passwords and conflicts, see [Extracting and Testing](Extracting-and-Testing).
