Zforge can extract whole archives, or only the items you pick inside one, and it can check that an archive is intact without writing anything. This page explains where each extract action puts the files, what happens when a name already exists, and how passwords, progress and Validate work.

## The extract actions

Select one or more archives in the browser. The extract actions appear when you secondary-click (Control-click) the selection, in the toolbar's `•••` actions menu, and in the Zforge submenu in Finder. The toolbar's archive button also extracts.

| Action | Where you find it | Where the files go |
| --- | --- | --- |
| **Extract All** | The toolbar's archive button, when every selected item is an archive | A new folder named after each archive, next to that archive |
| **Extract Here** | Context menu and `•••` menu | Directly into the folder that contains each archive, with no extra folder |
| **Extract to "Name"** | Context menu and `•••` menu | A folder named after each archive, next to that archive. The menu item shows the folder name, for example `Extract to "Photos"` |
| **Extract…** | Context menu and `•••` menu | A folder you choose in a panel. You can create a new folder in the panel; click **Extract** to start |

The folder name is the archive's name without its format suffix: `Photos.zip` extracts to `Photos`, `Backup.tar.gz` to `Backup`. If that folder already exists, Zforge extracts into it and asks about any file that is already there (see [Name conflicts](#name-conflicts)).

> **Tip:** The toolbar's archive button changes with the selection. With archives selected it reads **Extract All**; with items inside an archive selected it reads **Extract Selected**; with ordinary files selected it reads **Compress Selected**. Hover over it to see its current title.

### Several archives at once

All extract actions work on a multiple selection. Each archive is extracted in turn, into its own place:

- **Extract to "Name"** and **Extract All** create one folder per archive. The menu item lists every folder name, separated by commas, for example `Extract to "Photos, Invoices"`, so you can see the result before you click. A compressed tarball loses both suffixes: `Backup.tar.zst` and `Backup.tgz` both extract into `Backup`.
- **Extract Here** puts the contents of every archive into the folder that holds it.
- **Extract…** puts the contents of every archive into the one folder you choose.

### Split archives

Any volume of a split archive (such as `Backup.7z.001`, `Backup.part2.rar` or `Backup.z01`) stands for the whole set. Extracting any volume extracts the whole set once, even if you selected several of its volumes, and **Extract to "Name"** names the folder after the set (`Backup`). All volumes must be in the same folder; if one is missing, Zforge tells you which. See [Browsing Archives](Browsing-Archives) for more about split archives.

### Archives in Recents

In **Recents**, the same actions apply, and each archive is extracted next to its original location, not into Recents: **Extract All** and **Extract to "Name"** create the folder beside each archive, and **Extract Here** uses each archive's own folder. The **Extract…** panel opens in the folder of the selected archive.

## Extracting items from inside an archive

While you browse an archive, you can extract just part of it:

1. Open the archive and select the files or folders you want. Folders include everything inside them.
2. Click the toolbar's archive button, which now reads **Extract Selected**.

The items are written to a folder named after the archive, next to the archive on disk. For an archive inside another archive, Zforge nests one folder per archive: for example, items from `Inner.zip` inside `Outer.zip` go to `Outer/Inner/`, next to `Outer.zip`.

To put items somewhere else, drag them out of the archive to a folder in Zforge or in Finder. [Browsing Archives](Browsing-Archives) explains dragging out in detail.

## Name conflicts

Before extracting, Zforge checks the destination. For each file that already exists there, it asks **Replace existing item?** and shows the file's path:

| Choice | Result |
| --- | --- |
| **Replace** | The existing file is replaced by the one from the archive. |
| **Keep** | The existing file stays as it is; that file is not extracted. |
| **Cancel** | Nothing is extracted from this archive. |

Select **Apply this decision to all conflicts** to use the same answer for the remaining conflicts of that extraction.

## Passwords

When an archive is encrypted, Zforge asks for its password in an **Encrypted Archive** sheet that names what it is for, such as "Enter the password to extract "Photos.zip"." or "Enter the password to validate "Photos.zip"." Type the password and click **Unlock**, or click **Cancel** to stop. If the password is wrong, the sheet asks again with **Incorrect password. Try again.** Cancelling the sheet, or a wrong password, leaves nothing on disk: no empty files or folders from the attempt, so the next try does not ask about conflicts. Passwords are kept only in memory and are never saved.

When you extract several archives, the password you enter is tried on the next ones as well; Zforge asks again only when an archive needs a different one.

Some archives (for example, 7z archives with encrypted file names) need the password before Zforge can even list their contents. In that case Zforge asks for it when you open the archive; see [Browsing Archives](Browsing-Archives).

## Progress, cancellation and errors

While an extraction runs, the window shows a progress indicator with a description (such as **Extracting archives…** or **Extracting selected items…**) and a **Cancel** button. When it finishes, a short message such as **Archives extracted successfully.** appears at the top of the window, and the view refreshes to show the new files.

If you click **Cancel**:

- Extraction stops as soon as possible, and any archives still waiting in the same batch are not extracted. No error message appears, and the view refreshes to show what was already written.
- Files that were already written stay in the destination. Zforge does not remove a partly extracted folder, so delete it yourself if you don't want to keep it.
- The archive itself is never changed by extracting.

If something goes wrong, for example a damaged archive, a missing volume, or not enough disk space, Zforge shows an alert explaining the problem and stops. Archives later in the batch are not extracted. If the archive changed on disk after you opened it, Zforge stops with **The archive changed since it was opened. Reopen it to continue.** For more help, see [Troubleshooting and FAQ](Troubleshooting-and-FAQ).

## Validate: testing an archive

**Validate** checks that an archive is intact. Zforge decompresses every item in memory and checks it, the same way 7-Zip's test command does, but **writes nothing**: no files, no folders and no temporary copy of the archive.

1. Select one or more archives on disk.
2. Secondary-click and choose **Validate**, or choose it in the `•••` menu or in Finder's Zforge submenu.

What to expect:

- **One or several archives.** With a multiple selection, Zforge checks every archive, one after another, while showing **Validating archives…**. An encrypted one asks for its password; the password you type is tried on the next archives too.
- **Split archives.** Validating any volume checks the whole set, once per selection.
- **Encrypted archives.** Zforge asks for the password as described above, because encrypted data can only be checked after it is decrypted.
- **Results.** When every archive passes, **Archives validated successfully.** appears at the top of the window. When you validate one archive and it fails, an alert describes the problem. When you validate several and any fail, a sheet lists each invalid archive by name with the reason (hover over a row to see its full path), and, when some passed, says "Every other archive is valid." Click **OK** to close it. If you click **Cancel** during the check, the remaining archives are not tested; any invalid archive found before that is still listed.

Validate is offered for archives in folders, not for archives you are browsing inside another archive.

## Extracting from Finder

You can also extract archives without opening a Zforge window first, from the Zforge submenu in Finder or by opening an archive from Finder; see [Finder Integration](Finder-Integration).

For the formats Zforge can extract, see [Supported Formats](Supported-Formats).
