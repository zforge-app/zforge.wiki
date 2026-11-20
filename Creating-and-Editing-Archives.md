Zforge creates archives in seven formats and lets you change ZIP and 7z archives in place: add files, move and copy items inside them, and remove items. Every change is written to a new file beside the archive and checked before it replaces the original.

## Creating an archive

Select one or more files or folders, then use one of the two compression actions. You find them in the item's shortcut menu (secondary click), in the `•••` actions menu in the toolbar, and in the Zforge submenu in Finder (see [Finder Integration](Finder-Integration)). The contextual action button in the toolbar also compresses when the selection is not made up of archives only.

| Action | What it does |
| --- | --- |
| **Compress** | Creates the archive right away with your default compression profile. No dialog appears. |
| **Compress Custom…** | Opens a dialog where you choose the name, tags, location, profile and options for this one archive. |

### Where the archive goes and how it is named

- The archive is created in the folder that holds the selected items. If they come from different folders, it goes in the folder you are browsing.
- One selected item gives its name to the archive (`Report.pdf` becomes `Report.zip`). Several items produce `Archive.zip` (or the extension of the chosen format).
- If the name is taken, Zforge adds a number: `Archive 2.zip`, `Archive 3.zip`, and so on.
- With **Compress Custom…** you can type any name in **Save As** and pick another folder with **Where**. If an archive with that name already exists, Zforge stops with "An archive with that name already exists." instead of overwriting it.
- **Tags** in Compress Custom… accepts Finder tag names separated by commas; they are applied to the new archive.

### The Compress Custom… dialog

The top of the dialog has **Save As**, **Tags** and **Where**. Below them, **Compression profile** loads the options of a saved profile; any change you make in the dialog applies to this archive only and is not saved back to the profile. Click **Save** to create the archive.

The options shown depend on the format you choose:

| Option | Choices | Available for |
| --- | --- | --- |
| **Archive format** | 7z, ZIP, TAR, XZ, BZIP2, GZIP, WIM | Always |
| **Compression level** | Store, Fastest, Fast, Normal, Maximum, Ultra | Every format except TAR and WIM |
| **Compression method** | 7z: Automatic, LZMA2, LZMA, BZip2, Store. ZIP: Automatic, Deflate, Deflate64, BZip2, Store | 7z and ZIP |
| **Dictionary size** | Automatic, or 1 MB to 256 MB | 7z (with Automatic, LZMA or LZMA2) and XZ |
| **Fast bytes** | Automatic, 32, 64, 128, 273 | 7z (Automatic, LZMA, LZMA2) and ZIP (Automatic, Deflate, Deflate64) |
| **Solid archive** | On or off | 7z |
| **CPU threads** | Automatic, 1, 2, 4, 8, 16, 32 | 7z, ZIP and XZ |
| **Split into volumes** | Don’t split, preset sizes, Custom Size | 7z and ZIP (see below) |
| **Protect with password** | On or off, then **Password** and **Confirm password** | 7z and ZIP |
| **Encrypt file names** | On or off | 7z with a password |
| **ZIP encryption** | AES-256 or ZipCrypto | ZIP with a password |

XZ, BZIP2 and GZIP compress a single file. When you compress a folder or several items with one of them, Zforge first puts them in a TAR archive, so the result is named `.tar.xz`, `.tar.bz2` or `.tar.gz`.

> **Note:** ZipCrypto is offered for compatibility with old software, and the dialog warns that it offers weaker protection than AES-256.

Passwords are kept in memory for the current session only and are never saved in a profile. If a profile asks for a password and none is known yet, Zforge asks for one when you compress.

## Compression profiles

A profile is a named set of the options above. Zforge starts with one profile called **Auto** (ZIP, Normal level). You manage profiles in **Settings ▸ Compression**:

- **Default compression profile** chooses the profile that **Compress** uses and that Compress Custom… starts from. The default profile shows a **Default** badge in the list.
- **Profiles** lists every profile with a summary of its options, for example "7z · Normal · LZMA2 · Solid · Password".
- **Add Profile** creates a profile named "New Profile" with the standard options and opens it.
- Click a profile to edit it. Changes are saved as you make them. You can rename it with **Profile name**.
- **Duplicate Profile** makes a copy named after the original ("Name 2").
- **Delete Profile** asks for confirmation. Archives already created with the profile are not affected. You cannot delete the last remaining profile.

In Compress Custom…, choose a profile from **Compression profile** to load its options for that archive.

## Splitting archives into volumes

7z and ZIP archives can be split into volumes of a fixed size, for example to fit on a disk or a file-size limit. Use **Split into volumes** in Compress Custom… or in a profile:

| Choice | Volume size |
| --- | --- |
| Don’t split | One file (the default) |
| 10 MB | 10 MB |
| 100 MB | 100 MB |
| 700 MB – CD | 700 MB |
| 4 GB – FAT32 | 4 GB, under the FAT32 file-size limit |
| 4.7 GB – DVD | 4.7 GB |
| Custom Size | Any whole number of megabytes, at least 1 MB |

Sizes are decimal (1 MB = 1,000,000 bytes), as Finder shows them. The volumes are named `Name.7z.001`, `Name.7z.002`, and so on (`Name.zip.001`… for ZIP). Zforge refuses to start if any of those names already exists, and the suggested name skips names whose `.001` is taken. To open or extract a split archive, use any of its volumes; see [Browsing Archives](Browsing-Archives).

## Adding items to an existing archive

You can add files and folders to ZIP and 7z archives in three ways:

1. **Add to Archive…** — select the items, choose **Add to Archive…** from the shortcut menu or the `•••` menu, then pick the archive in the **Choose an Archive** panel and click **Choose**.
2. **Drop on the archive file** — drag items from Zforge or Finder onto a ZIP or 7z file in any view.
3. **Drop inside the archive** — drag items into an open archive, onto one of its folders, or into an archive expanded inline in List view. The items land in that folder.

Before anything is written, Zforge asks **Modify Archive?** ("Add 3 items to Photos.zip? The archive will be modified."). Click **Add to Archive** to continue or **Cancel** to leave the archive untouched. Your original files are always copied into the archive, never moved, whatever modifier key you hold. If the archive is encrypted, Zforge asks for its password.

After the update, the added items are selected and their folders are expanded so you can see them.

## Moving, copying and removing items inside an archive

- **Move or copy inside the archive:** drag items to another folder of the same archive. Dragging moves them; holding `⌥` copies them. Zforge asks **Modify the Original Archive?**, naming the items, the destination and the archive; press `Return` (**Move** or **Copy**) to confirm or `Escape` to cancel. If a name already exists in the destination, Zforge asks **Replace existing item?** and you choose **Replace**, **Keep** or **Cancel**; **Apply this decision to all conflicts** reuses your answer. Moving and copying between two different archives is not supported; drag items out to a folder instead.
- **Remove items:** select them and choose **Remove from Archive…** from the shortcut menu, the `•••` menu or the File menu, or press `⌘⌫`. Zforge always asks **Remove from Archive?**, because removed items are permanently deleted from the archive. There is no Trash and no Undo for this.
- **Drag out:** dragging items to a folder or to Finder copies them out; hold `⌥` to move them out instead, which removes them from the archive after you confirm. See [Browsing Archives](Browsing-Archives) and [Extracting and Testing](Extracting-and-Testing).

You cannot rename items inside an archive or create new folders inside an archive. To change a name, extract the item, rename it and add it back.

## Split archives and archives inside archives

- **Split `.001` sets** (`Name.7z.001`… and `Name.zip.001`…) can be edited like whole archives: add to them from any volume, move, copy and remove items. The updated archive is written in volumes of the original sizes and keeps the original volume names.
- **WinZip-style spanned ZIP sets** (`.z01`, `.z02`… with `.zip`) and **RAR split sets** are read-only. Adding to one is refused with "Multi-volume archives cannot be updated."
- **Archives inside archives:** when you open a ZIP or 7z archive stored inside another ZIP or 7z archive, you can change it the same way. Your changes are written back into the outer archive when you leave the inner one (go back, collapse it, select something else in Columns, or close the window). A small progress panel appears while this happens. If the outer archive was changed by something else in the meantime, Zforge lets you choose **Replace Anyway**, **Save Inner Archive As…** or **Discard Changes**; if writing fails, you can **Try Again** or **Save Inner Archive As…**. When you quit, Zforge finishes pending write-backs first.

## How Zforge keeps your archive safe

- The updated archive is written once to a hidden file beside the original, then validated, and only then does it replace the original. If something fails or you cancel, the original stays as it was.
- If the archive changed on disk since you opened it, Zforge stops instead of overwriting the other change.
- A split set is replaced one volume at a time. If anything fails, the old volumes are put back. If the app stops in the middle, the old volumes are restored the next time you open the set, unless the replacement had completed.
- Removal and in-archive moves always ask for confirmation first.

## What cannot be edited

Only ZIP and 7z archives (whole, or split as `.001` sets) can be changed. RAR, TAR and compressed TAR, ISO, CAB and the other readable formats are read-only: you can browse, extract and test them, but adding, moving and removing are disabled, and adding is refused with "Only ZIP and 7z archives can be updated." An archive stored inside a read-only archive is read-only too. Zforge never creates RAR archives. See [Supported Formats](Supported-Formats) for the full list.
