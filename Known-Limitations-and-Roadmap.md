Zforge is in active development. This page lists what you may run into today that Zforge does not do yet, or does only in part, and what is being considered for later. It reflects version 0.1.0 (pre-release `v0.1.0-beta.1`) and may lag behind the repository documents, which are always the most up-to-date source.

## Platform and distribution

- **Apple Silicon only.** Zforge runs on Macs with Apple Silicon. There is no Intel build.
- **macOS 26 or later.** Earlier versions of macOS are not supported.
- **Pre-releases are not notarized.** macOS blocks the first launch of each pre-release until you approve it in `System Settings ▸ Privacy & Security`. You repeat this for every new pre-release. See [Installing and Updating](Installing-and-Updating).
- **Folder access may be asked again later.** When a notarized build replaces the pre-releases, Zforge may ask you to grant folder access again.

## Archive formats

Zforge opens many formats, but it can change only some of them. [Supported Formats](Supported-Formats) has the full table.

| What you want to do | Where it works today |
| --- | --- |
| Add, move or remove items inside an archive | ZIP and 7z, including split sets named `.zip.001` or `.7z.001` |
| Split a new archive into volumes | ZIP and 7z |
| Create a new archive | 7z, ZIP, TAR, XZ, BZIP2, GZIP and WIM |
| Open, browse and extract only | RAR and every other supported format |

Limits you may notice:

- **RAR is read-only.** You can open, browse, preview, extract and validate RAR archives, including split RAR sets, but Zforge cannot create or change them. The unRAR license does not allow creating RAR archives.
- **WinZip-style split ZIP sets are read-only.** A set made of `name.zip` with `name.z01`, `name.z02`… can be browsed and extracted, but not edited. Writing this kind of set is not planned.
- **Other read-only formats.** TAR, compressed tarballs (`.tar.gz` and similar), ISO, CAB and the other formats can be browsed and extracted, but not edited in place.
- **Archives inside read-only archives are read-only too.** You can enter a ZIP stored inside a RAR, for example, but you cannot change it, because Zforge cannot save it back into the RAR.
- **Split volumes must be in one folder.** Zforge does not find volumes of the same set that sit in different folders.
- **Sparse files in compressed tarballs.** Sparse entries inside a `.tar.gz`, `.tar.xz` or similar file are reported as unsupported.
- **No dragging between two archives.** Moving or copying items directly from one archive into a different archive is not supported. Extract them first, then add them.

## Search

- **This Mac covers only folders Zforge can access**, usually your Home folder. Other volumes and folders are not searched, and the search does not ask for more access.
- **File names only.** Search does not yet look inside file contents, and it has no search tokens (such as Kind or Date), saved searches or a search section in the sidebar.
- **Results are a snapshot.** Results do not update while files change, and at most 1,000 results are listed.
- **Searches are not restored** when you reopen a window.

See [Managing Files](Managing-Files) for how search works today.

## Network and servers

- **Shares are not listed before you connect.** Zforge cannot show a server's shares as folders before mounting one; the system's own dialog lets you pick the share.
- **Only SMB and AFP servers are discovered** on the Network level. NFS and WebDAV servers, and screen sharing, are not shown.
- **A share mounted under another address may not be found.** If a share is already mounted by its Bonjour name and you connect by IP address (or the other way round), Zforge reports “The server could not be opened.”
- **No progress indicator in the window** when you open a server from the Network level; the system's dialogs are the only feedback.

## Sidebar and volumes

Some Finder items are intentionally not offered, because the App Sandbox does not allow them or they were removed by design:

- **Add to Dock** is not available for sidebar folders.
- **Erase Disk…** is not available for volumes.
- **Volumes cannot be renamed** from Zforge.

## Finder integration

- The **Zforge** submenu appears only when you right-click selected items, not on the Finder window background, sidebar or toolbar.
- Selections of more than 256 items show no Zforge submenu.

See [Finder Integration](Finder-Integration).

## Translations and review

- **Translations are not reviewed by native speakers.** Most of the 21 languages started as machine-assisted drafts, so you may find awkward or wrong wording. Please report it; see [Languages](Languages).
- **Some flows have had only a partial review in a real window**, although they have automated tests: saving changes back into archives stored inside other archives, connecting to network servers (only SMB has been tried), and split archives. If something looks or behaves oddly there, please tell us.

## Under consideration

These ideas are being discussed or tracked. None of them is promised, and there are no dates.

- **Distribution:** a signed and notarized build that opens without the Open Anyway step.
- **Search:** searching file contents, search tokens such as Kind and Date, results that update live, and restoring a search with its window.
- **Network:** listing a server's shares before mounting, and better feedback while connecting.
- **Translations:** native-speaker review of every language.
- **Performance:** lower memory use after very large 7z operations, and faster window resizing at some widths.

Not planned for now: writing WinZip-style split ZIP sets, and creating or changing RAR archives.

## How to influence the roadmap

1. Search the [issues](https://github.com/zforge-app/zforge/issues) to see whether someone has already asked for what you need.
2. If they have, add a thumbs-up reaction to the issue, and a comment if you have a new use case.
3. If not, open a new issue describing what you want to do and why. [Reporting Issues](Reporting-Issues) explains what to include.

For the full, detailed lists, see these documents in the repository:

- [OPEN-REQUIREMENTS.md](https://github.com/zforge-app/zforge/blob/main/Documentation/Requirements/OPEN-REQUIREMENTS.md): pending requirements and decisions.
- [TASKS.md](https://github.com/zforge-app/zforge/blob/main/TASKS.md): tracked work and its status.
- [CURRENT-STATE.md](https://github.com/zforge-app/zforge/blob/main/Documentation/Requirements/CURRENT-STATE.md): what the app does today, feature by feature.

For how the pieces fit together, see [Architecture Overview](Architecture-Overview).
