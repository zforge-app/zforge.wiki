Zforge is a native macOS file manager for archives, built on 7-Zip. You browse an archive the way you browse a folder: look inside, preview a file, drag a copy out, all without unpacking the archive first. An archive inside another archive is just one more level to open. All in a native SwiftUI application.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/zforge-app/zforge/main/.github/readme/hero-dark.png" />
  <img src="https://raw.githubusercontent.com/zforge-app/zforge/main/.github/readme/hero-light.png" width="100%" alt="Zforge in Columns view: a folder on disk with a 7z archive, the contents of that 7z with a ZIP archive, the contents of that ZIP, and a preview of an image stored in it" />
</picture>

## Status and requirements

Zforge is in active development (version 0.1.0). Test builds are published as pre-releases on the [Releases](https://github.com/zforge-app/zforge/releases) page. They are not notarized yet, so macOS blocks their first launch; [Installing and Updating](Installing-and-Updating) explains how to open them.

You need:

- A Mac with Apple Silicon
- macOS 26 or later

## Highlights

- **Many archive formats.** Open 7z, ZIP, RAR, TAR, ISO and more, plus compressed files and split archives. See [Supported Formats](Supported-Formats).
- **Archives inside archives.** Open a ZIP stored in a 7z the same way you opened the 7z, at any depth. See [Browsing Archives](Browsing-Archives).
- **Four view modes.** Browse in Icons, List, Columns or Gallery view, with tabs, favorites, tags and Quick Look. See [Getting Started](Getting-Started).
- **Editing ZIP and 7z.** Add, move and remove items with drag and drop, and confirm each change. See [Creating and Editing Archives](Creating-and-Editing-Archives).
- **Compression profiles.** Save the format, level, method and other options you use most. See [Creating and Editing Archives](Creating-and-Editing-Archives).
- **Finder integration.** Open, extract, validate and compress from a Zforge submenu in Finder. See [Finder Integration](Finder-Integration).
- **Automation.** Create, extract and test archives from Shortcuts or an MCP client, such as an AI agent. See [Automation: Shortcuts, Siri and MCP](Automation).
- **21 languages.** See [Languages](Languages).

## Wiki map

### Using Zforge

- [Getting Started](Getting-Started): first launch, the window, view modes and tabs
- [Browsing Archives](Browsing-Archives): archives as folders, nested archives, preview and passwords
- [Extracting and Testing](Extracting-and-Testing): extract actions, destinations and validation
- [Creating and Editing Archives](Creating-and-Editing-Archives): compress, profiles, volumes and edits
- [Managing Files](Managing-Files): file operations, drag and drop, search and servers
- [Finder Integration](Finder-Integration): the Zforge submenu in Finder
- [Keyboard Shortcuts](Keyboard-Shortcuts): every shortcut in one place
- [Automation: Shortcuts, Siri and MCP](Automation): Shortcuts, Siri, Spotlight and agents
- [Languages](Languages): choosing a language and translation quality
- [Supported Formats](Supported-Formats): what you can open, extract, create and edit

### Help

- [Installing and Updating](Installing-and-Updating)
- [Troubleshooting and FAQ](Troubleshooting-and-FAQ)
- [Privacy and Permissions](Privacy-and-Permissions)
- [Known Limitations and Roadmap](Known-Limitations-and-Roadmap)
- [Reporting Issues](Reporting-Issues)

### For developers

- [Building from Source](Building-from-Source)
- [Architecture Overview](Architecture-Overview)

## Links

- [Releases](https://github.com/zforge-app/zforge/releases): download pre-releases
- [Issues](https://github.com/zforge-app/zforge/issues): report bugs and request features

Zforge's own code is under the [MIT license](https://github.com/zforge-app/zforge/blob/main/LICENSE); the 7-Zip sources it is built on keep [their own licenses](https://github.com/zforge-app/zforge/blob/main/Vendor/7zip/DOC/License.txt).
