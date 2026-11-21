This page collects the problems people run into most often with Zforge, and short answers to common questions. If your problem is not listed here, see [Reporting Issues](Reporting-Issues).

## Troubleshooting

### macOS says it cannot verify Zforge on first launch

**Cause:** Zforge pre-releases are not notarized yet, so Gatekeeper blocks their first launch.

**Fix:**

1. Open Zforge. When macOS says it cannot verify the app, click **Done**.
2. Open System Settings ▸ Privacy & Security, click **Open Anyway** next to Zforge and confirm.

You have to do this again for each new pre-release. [Installing and Updating](Installing-and-Updating) has the full steps, including how to check the download's checksum.

### A folder shows "Folder Access Required", or Zforge asks for access again

**Cause:** Zforge runs in the App Sandbox, so it can only open folders you have allowed. The first window asks for access to your Home folder, and any other location you have not allowed shows **Folder Access Required**. When a notarized build replaces the pre-releases, you may have to allow your folders again.

**Fix:** Click **Choose Folder…**. In the panel titled **Allow Zforge to Access This Folder**, choose the requested folder or one of its parents. Zforge remembers the access for future windows. If you cancel, nothing is lost: the message stays, and you can choose the folder later. See [Privacy and Permissions](Privacy-and-Permissions) for how access works and how to remove it.

### The Zforge submenu does not appear in Finder

**Cause:** The Finder extension is turned off. macOS shows Zforge's submenu only after you enable the extension.

**Fix:**

1. Open Zforge and choose Settings ▸ General. The **Finder** section says whether the extension is enabled.
2. Click **Finder Extensions…** and turn on the Zforge extension in System Settings.
3. Switch back to Zforge. The status updates to **Finder extension enabled**.

[Finder Integration](Finder-Integration) explains what the submenu offers.

### An archive does not open

Zforge tells you why. The most common messages:

| Message | What it means | What to do |
| --- | --- | --- |
| "The password is incorrect." / "Incorrect password. Try again." | The password you typed does not match. | Type it again; passwords are case-sensitive. |
| "The volume "name" of this split archive is missing. Put all of its volumes in the same folder and try again." | One part of a split archive (for example `.002` or `.part2.rar`) is not next to the others. | Put every volume in the same folder, then open any of them. |
| "The archive is damaged: "name" cannot be decompressed." / "…does not match its checksum." | The data of that item is corrupt. The message names the first damaged item, with its path inside the archive. | Download or copy the archive again. Other items may still extract; select them and extract only those. |
| "The archive is incomplete: its end is missing." | The file was cut short, for example by an interrupted download or copy. A missing *last* volume of a `.001`, `.002`… set can also read this way, because Zforge cannot tell how many volumes there should be. | Download or copy the archive again, and check that every volume is present. |
| "The archive is damaged: its headers cannot be read." | The archive's table of contents is corrupt. | Get a fresh copy of the archive. |
| "Part of the archive is missing." | Data the archive refers to is not there, for example a volume that was never downloaded. | Put every volume in the same folder, or get a fresh copy. |
| ""name" uses a compression method Zforge does not support." / "The archive uses a feature Zforge does not support." | The archive was made with a method or feature the built-in 7-Zip cannot read. | See [Supported Formats](Supported-Formats); ask the sender for a ZIP or 7z archive. |
| "The file is not an archive, or its format is not supported." | No supported format recognizes the file. It may have the wrong extension, or not be an archive at all. | Check [Supported Formats](Supported-Formats). |
| "The archive could not be read." | Zforge could not read the file and 7-Zip gave no more specific cause. | Check that the disk is connected and the file is readable, then try again. |
| "The archive changed since it was opened. Reopen it to continue." | Another app changed or replaced the archive while you were browsing it. | Close the archive and open it again. |

> **Note:** An archive whose file list is encrypted can report a wrong password even when the real problem is damage. If you are sure the password is right, run **Validate** (below) or get a fresh copy.

### Dates show "—" for items inside an archive

**Cause:** The archive does not store that date. Many archives keep only the modification time, and some formats mark a date as unset. Zforge shows "—" instead of a made-up date such as 1601.

**Fix:** Nothing is wrong. Items without a date sort first when you sort by that date.

### You cannot add, move or remove items in an archive

**Cause:** Zforge can change only ZIP and 7z archives. Other formats, such as RAR, TAR or ISO, can be browsed and extracted but not edited. Split archives can be edited only when they use numbered volumes (`.7z.001`, `.zip.001`); spanned ZIP sets (`.z01`, `.z02`…) and split RAR archives cannot. An archive stored inside another one is read-only when the archive that contains it cannot be updated.

You will see "Only ZIP and 7z archives can be updated.", "Multi-volume archives cannot be updated." or "This archive is read-only because the archive that contains it cannot be updated."

**Fix:** Extract the archive and create a new ZIP or 7z archive from its contents. See [Creating and Editing Archives](Creating-and-Editing-Archives).

### An MCP client stopped reaching Zforge after you moved the app

**Cause:** The MCP configuration points to the exact copy of Zforge you were running when you copied it. Moving or replacing the app breaks that path.

**Fix:** Open Settings ▸ Automation, choose **Copy MCP Configuration** again, and paste the result into your MCP client. See [Automation: Shortcuts, Siri and MCP](Automation).

### Extraction or validation reports an error

When an archive might be damaged, use **Validate**. It reads every item in the archive, checks it, and writes nothing to disk.

1. Select one or more archives in Zforge (or in Finder, through the Zforge submenu).
2. Control-click the selection and choose **Validate**.
3. Enter the password if Zforge asks for it.

If everything is fine, Zforge shows "Archives validated successfully." Otherwise it shows the reason. [Extracting and Testing](Extracting-and-Testing#validate-testing-an-archive) explains how Validate handles several archives and split sets.

If an extraction fails with "There is not enough disk space.", free some space on the destination disk and try again. [Extracting and Testing](Extracting-and-Testing) covers destinations, conflicts and passwords in detail.

## FAQ

**Why does Zforge not run on Intel Macs or older versions of macOS?**
Zforge is built only for Apple Silicon and requires macOS 26 or later. There is no Intel build.

**Can Zforge create RAR archives?**
No. Zforge can open and extract RAR archives, but it cannot create or edit them. It creates 7z, ZIP, TAR, XZ, BZIP2, GZIP and WIM archives. See [Supported Formats](Supported-Formats).

**Does Zforge use the `7zz` command-line tool?**
No. The 7-Zip engine is compiled from the official sources and built into the app. Zforge neither bundles nor runs `7zz`.

**Does Zforge unpack the whole archive to let me browse it?**
No. Zforge reads the archive in place, without copying it. It extracts only what you need: the items you open, preview or drag out, and a working copy of an archive stored inside another one when you open it.

**Where are the temporary working copies kept?**
In a `Zforge` folder inside the app's own sandboxed temporary folder. For the published builds that is `~/Library/Containers/io.libor.Zforge/Data/tmp/Zforge`. Zforge deletes an archive's working copies when you close it, and removes leftovers older than 24 hours the next time it starts. See [Privacy and Permissions](Privacy-and-Permissions).

**Is Zforge free? What is the licence?**
Zforge's own code is under the [MIT license](https://github.com/zforge-app/zforge/blob/main/LICENSE). The 7-Zip sources it builds keep their own licences: mostly the GNU LGPL, with some BSD-licensed parts and the unRAR restriction. See [License.txt](https://github.com/zforge-app/zforge/blob/main/Vendor/7zip/DOC/License.txt), or choose Zforge ▸ Acknowledgments… in the app.

**How do I make Zforge my default archive app?**
Use Finder: select an archive of the type you want, choose File ▸ Get Info, pick Zforge under **Open with**, and click **Change All…**. After that, double-clicking an archive of that type asks whether to open or extract it. You can set the answer in advance under Settings ▸ General ▸ Archives Opened from Finder (**Ask Each Time**, **Open in Zforge** or **Extract**). See [Finder Integration](Finder-Integration).
