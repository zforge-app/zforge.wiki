In Zforge, an archive works like a folder. You open it, look inside, preview files and drag them out, and Zforge never unpacks the whole archive first. This page covers reading archives. To change them, see [Creating and Editing Archives](Creating-and-Editing-Archives). To unpack them, see [Extracting and Testing](Extracting-and-Testing).

## Opening an archive

From inside Zforge, select an archive and do one of these:

- Double-click it.
- Choose `File ▸ Open` or press `⌘↓`.
- In List, click its disclosure triangle to expand it in place (see below).
- In Columns, select it and press the Right Arrow key.

The archive opens in the same window, and `⌘[` (Back) takes you back to the folder you came from.

From outside Zforge, double-click an archive in Finder, use **Open With ▸ Zforge**, or drop it on the Zforge icon in the Dock. The archive opens in its own window, with the archive as the root of that window: the path bar starts at the archive, and Back has nowhere to go. If Zforge is your default app for that archive type, it may first ask whether to open or extract the archive. See [Finder Integration](Finder-Integration) for that choice.

Large archives, compressed tarballs and other archives that take a moment to read show **Opening "name"…** with a **Cancel** button. If you cancel, nothing opens and no error appears.

## Archives as folders in every view mode

Archives behave the same way in all four view modes ([Getting Started](Getting-Started) explains the modes):

| View mode | What you see |
| --- | --- |
| List | ZIP and 7z archives have a disclosure triangle and expand inline like folders. RAR and other formats open when you double-click them. |
| Columns | An archive shows a chevron, and its contents appear in the next column. |
| Icons | Double-click to enter. Thumbnails of the files inside appear when they are small enough (see "Previews and Quick Look"). |
| Gallery | Double-click to enter. The thumbnail band shows file icons for items inside archives. |

The path bar shows each level inside the archive as its own step, for example `Downloads › project.zip › src`. You can click any step to go back to it, and Back and Forward work as they do with folders. Folders inside an archive sort, select and navigate like folders on your disk.

## Archives inside archives

An archive stored inside another archive opens the same way, at any depth: double-click it, expand it in List, or select it in Columns. The path bar shows every archive along the way, for example `Downloads › outer.zip › docs › inner.7z`.

When you enter an inner archive, Zforge copies it to a temporary session folder first. Opening it shows the same progress and **Cancel** as any archive, and asks for a password if it needs one. In Columns, simply selecting a small inner archive shows its contents. A larger one shows its icon until you press the Right Arrow key or double-click it. An inner archive over 1 GB asks for confirmation before Zforge copies it.

## Previews and Quick Look

Select a file inside an archive to see it in the preview, just like a file on disk. Press `Space` or `⌘Y` to open Quick Look.

Automatic previews and thumbnails of items inside archives have size limits so that browsing stays fast. You can change them in `Settings ▸ Previews in Archives`:

- **Preview size limit** (512 MB by default) and **Thumbnail size limit** (8 MB by default).
- **Preview solid archives**. In a solid archive (common with 7z, RAR and compressed tarballs), files are compressed together in blocks. A file in a solid block is measured by the compressed size of its whole block, because Zforge has to read the whole block to show it.
- **Preview on removable drives** and **Preview on network volumes**. Both are off by default. When one is on, it has its own size limit.

An item over a limit keeps its icon and shows a **Load Preview** button, with the reason underneath: for example "This item is larger than the 512 MB preview limit set in Settings.", or that previews on removable drives are off. Quick Look, **Load Preview** and Open always work, whatever the limits.

## Get Info

Select an item inside an archive and choose `File ▸ Get Info` (`⌘I`). The info window shows:

- the kind and the size (the original, uncompressed size; for a folder inside an archive, Zforge adds up its contents),
- **Created**, **Modified** and **Last opened**,
- **Tags**.

Many archive formats don't store every date. A date the archive doesn't record shows "—" in the preview, in Get Info and in List's date columns, instead of a made-up date. For a split archive, Get Info and the preview show the total size of all its volumes.

## Opening a file with its default app

Double-click a file inside an archive, or choose `File ▸ Open` (`⌘↓`), to open it in its default app. `File ▸ Open With` lets you pick another app. Zforge extracts only that file to a temporary session folder and opens it from there. The copy is read-only, and if the archive came from the internet, the copy is marked as downloaded too. Edits you make in the other app are not saved back into the archive. To change an archive's contents, see [Creating and Editing Archives](Creating-and-Editing-Archives).

Opening an item over 1 GB asks for confirmation first (**Large Archive Item**). Temporary copies are removed when you close the last window showing the archive. Copies left over after a crash are removed the next time you start Zforge, once they are older than 24 hours; see [Privacy and Permissions](Privacy-and-Permissions#working-copies).

## Dragging items out

Drag files or folders from an archive to Finder, to the Desktop, or to a folder in another Zforge window to copy them there. Zforge extracts them straight to the destination, and the archive stays unchanged. Hold `⌥` (Option) while dragging to move the items instead. Moving removes them from the archive, so Zforge asks you to confirm before it changes the archive.

## Password-protected archives

If an archive encrypts its file names, Zforge asks for the password when you open it. The **Encrypted Archive** sheet asks for the password, then you click **Unlock**. If the password is wrong, the sheet stays open and says "Incorrect password. Try again." Click **Cancel** to give up without opening the archive. Zforge keeps the password in memory only while the archive is open and never saves it to disk.

Some archives encrypt only the file contents. These open and list their items without a password. Zforge asks for the password in the same sheet the first time you open, preview, Quick Look, share, extract or test an item; the sheet says which of these it is for. Selecting an encrypted item does not ask on its own: its preview says "The contents of this item are encrypted. Load Preview asks for the password." Once a password works, Zforge keeps it in memory for that archive, so the other items open without asking again. See [Extracting and Testing](Extracting-and-Testing).

## Split archives and compressed tarballs

A split (multi-volume) archive opens as one archive from any of its volumes. For example, you can open `Backup.7z.002`, `Backup.part2.rar` or `Backup.z01` and you get the whole set. Every volume stays visible in its folder, labeled as a "Split archive". In List, only the first volume of a 7z or ZIP set (`.001`, or the `.zip` of a set with `.z01` volumes) has a disclosure triangle. If a volume is missing, Zforge names the missing volume instead of showing a partial listing.

Compressed tarballs such as `.tar.gz`, `.tgz`, `.tar.bz2`, `.tar.xz` and `.tar.zst` open directly as one archive, with no intermediate `.tar` file. See [Supported Formats](Supported-Formats) for the full list.

## Reading in place

Zforge reads archives where they are. Opening and browsing an archive copies nothing. Only what you open, preview or drag out is extracted, plus an archive inside an archive when you enter it. If another app changes the archive while it is open, Zforge stops reading from it and asks you to reopen it, so it never shows or extracts stale content.

## Searching inside an archive

While you browse an archive, press `⌘F` (or `File ▸ Find`) and type part of a name. The search scope named after the current location searches the whole archive you have open, including its subfolders. Opening a folder in the results takes you to it inside the archive. Searching is covered in more detail in [Managing Files](Managing-Files).
