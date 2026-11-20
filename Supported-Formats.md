Zforge reads archives through the 7-Zip engine. This page lists which formats you can open, extract, create and edit, the file extensions Zforge recognizes, and how split archives and passwords work with each format. For step-by-step instructions, see [Browsing Archives](Browsing-Archives), [Creating and Editing Archives](Creating-and-Editing-Archives) and [Extracting and Testing](Extracting-and-Testing).

## Format overview

"Open/browse" means you can enter the archive like a folder, preview items and drag them out. "Edit" means adding items, moving or copying items inside the archive, and removing items.

| Format | Open/browse | Extract | Create | Edit | Notes |
| --- | --- | --- | --- | --- | --- |
| 7z | Yes | Yes | Yes | Yes | Password protection, optional encrypted file names, split into volumes. Expands inline in List view. |
| ZIP | Yes | Yes | Yes | Yes | Password protection (AES-256 or ZipCrypto), split into volumes. Expands inline in List view. |
| RAR | Yes | Yes | No | No | Opening and extracting only. Zforge never creates or changes RAR archives. |
| TAR | Yes | Yes | Yes | No | Created without compression. |
| Compressed tarballs | Yes | Yes | Yes (gzip, bzip2, xz) | No | Open directly as one archive; see below. |
| gzip | Yes | Yes | Yes | No | Creates `.gz`; several items or a folder become `.tar.gz`. |
| bzip2 | Yes | Yes | Yes | No | Creates `.bz2`; several items or a folder become `.tar.bz2`. |
| xz | Yes | Yes | Yes | No | Creates `.xz`; several items or a folder become `.tar.xz`. |
| Zstandard | Yes | Yes | No | No | `.zst` and `.tar.zst`/`.tzst` can be opened, not created. |
| LZMA | Yes | Yes | No | No | Single compressed file (`.lzma`). |
| WIM | Yes | Yes | Yes | No | Created without a compression level. |
| ISO | Yes | Yes | No | No | Disk images. |
| CAB | Yes | Yes | No | No | |
| ARJ | Yes | Yes | No | No | |
| LZH / LHA | Yes | Yes | No | No | |
| CPIO | Yes | Yes | No | No | |
| XAR | Yes | Yes | No | No | |

A gzip, bzip2, xz, Zstandard or LZMA file that holds a single compressed file opens as an archive with that one file inside.

Editing works only on ZIP and 7z archives, whether whole or split into `.001` volumes (see [Split archives](#split-archives)). An archive stored inside another archive can be edited only when it is ZIP or 7z itself and every archive around it is also editable. In every other case, the edit actions are unavailable, but you can still browse, preview, drag out and extract.

## Recognized file extensions

Zforge treats a file as an archive when its name ends with one of these extensions (upper or lower case), or when it is a volume of a split archive.

| Format | Extensions |
| --- | --- |
| 7z | `.7z` |
| ZIP | `.zip` |
| RAR | `.rar` |
| TAR | `.tar` |
| gzip | `.gz`, `.gzip`, `.tgz` |
| bzip2 | `.bz2`, `.bzip2`, `.tbz`, `.tbz2` |
| xz | `.xz`, `.txz` |
| Zstandard | `.zst`, `.tzst` |
| LZMA | `.lzma` |
| WIM | `.wim`, `.swm` |
| ISO | `.iso` |
| CAB | `.cab` |
| ARJ | `.arj` |
| LZH / LHA | `.lzh`, `.lha` |
| CPIO | `.cpio` |
| XAR | `.xar` |
| Split volumes | `.001`, `.002`…, `.z01`, `.z02`…, `.r00`, `.r01`…, `.partN.rar` |

Zforge also registers with macOS as a viewer for these extensions (and for `.001` files), so it appears under **Open With** in Finder. It does not make itself the default app; see [Getting Started](Getting-Started) and [Finder Integration](Finder-Integration).

## Compressed tarballs

A compressed tarball opens directly as one archive, so you see the folders and files of the tar inside it, not a single `.tar` file you have to open again. These names are supported:

| Compression | Names |
| --- | --- |
| gzip | `.tar.gz`, `.tgz` |
| bzip2 | `.tar.bz2`, `.tbz`, `.tbz2` |
| xz | `.tar.xz`, `.txz` |
| Zstandard | `.tar.zst`, `.tzst` |

Zforge reads the tarball in one pass without writing a temporary `.tar` to disk, and checks the compressed stream while opening, so a damaged or truncated tarball fails to open. Tarballs are read-only: you can browse, preview and extract them, but not add or remove items.

> **Note:** tar entries of the sparse type cannot be read from a compressed tarball and are reported as unsupported.

## Split archives

A split archive is one archive divided into several volume files. Zforge supports these naming schemes:

| Scheme | Example names | Opened from | Editable |
| --- | --- | --- | --- |
| Numbered 7z | `Backup.7z.001`, `Backup.7z.002`… | `.001` | Yes |
| Numbered ZIP | `Backup.zip.001`, `Backup.zip.002`… | `.001` | Yes |
| WinZip-style spanned ZIP | `Backup.z01`, `Backup.z02`… with `Backup.zip` last | `.zip` | No |
| RAR parts | `Backup.part1.rar`, `Backup.part2.rar`… | `part1` | No |
| Legacy RAR | `Backup.rar`, then `Backup.r00`, `Backup.r01`… | `.rar` | No |

Numbered volumes use three or more digits. A plain `.zip` or `.rar` counts as a volume only when a `.z01` or `.r00` file with the same name sits next to it.

How split archives behave:

- **Open from any volume.** Opening, extracting or testing any volume acts on the whole set. If you select several volumes of the same set, the set is processed once, and Extract to names the folder after the set (for example, `Backup.part2.rar` extracts into `Backup`).
- **Every volume stays visible** in its folder with the icon of its format, and Get Info and the preview show the total size of the set.
- **Missing volumes.** If a volume the set needs is missing, Zforge stops and names it: "The volume "name" of this split archive is missing…". A missing last volume of a numbered set cannot be named, so the archive is reported as unreadable.
- **Editing.** Numbered 7z and ZIP sets can be edited like whole archives. Zforge rewrites them as volumes of the same sizes and names. Spanned ZIP and RAR sets are read-only; trying to add to one shows "Multi-volume archives cannot be updated."
- **In List view**, only the opening volume of a 7z or ZIP set shows a disclosure triangle. RAR sets do not expand inline, just like whole RAR archives.

## Creating archives

**Compress Custom…** and compression profiles offer seven formats: **7z**, **ZIP**, **TAR**, **XZ**, **BZIP2**, **GZIP** and **WIM**. What each format offers:

| Format | Compression level | Methods | Password | Split into volumes |
| --- | --- | --- | --- | --- |
| 7z | Yes | Automatic, LZMA2, LZMA, BZip2, Store | Yes, with **Encrypt file names** | Yes |
| ZIP | Yes | Automatic, Deflate, Deflate64, BZip2, Store | Yes, with **ZIP encryption** AES-256 or ZipCrypto | Yes |
| TAR | No | Automatic | No | No |
| XZ | Yes | Automatic | No | No |
| BZIP2 | Yes | Automatic | No | No |
| GZIP | Yes | Automatic | No | No |
| WIM | No | Automatic | No | No |

- **Split into volumes** is available for 7z and ZIP only. Choose 10 MB, 100 MB, 700 MB (CD), 4 GB (FAT32), 4.7 GB (DVD), or a custom size in whole megabytes (at least 1 MB). The result is named `Name.7z.001`, `Name.7z.002`… (or `Name.zip.001`… for ZIP).
- **XZ, BZIP2 and GZIP** compress a single file. When you compress several items or a folder in one of these formats, Zforge packs them into a tarball first, so the result is `Name.tar.xz`, `Name.tar.bz2` or `Name.tar.gz`.
- **Passwords** are never saved in profiles; they stay in memory only.
- RAR, Zstandard, ISO, CAB and the other read-only formats cannot be created.

## Encrypted archives

When an archive needs a password, Zforge asks for it before browsing, extracting, testing or updating it. The password stays in memory only. Password-protected 7z, ZIP and RAR archives are supported. When a 7z or RAR archive also encrypts its file names, Zforge asks for the password as soon as you open it, because the contents cannot be listed without it.

You can create password-protected archives in 7z and ZIP only. See [Browsing Archives](Browsing-Archives) and [Extracting and Testing](Extracting-and-Testing) for how the password prompt works.
