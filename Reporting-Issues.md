Found a bug, missing a feature, or spotted a bad translation? This page explains where to report it and what to include so the problem can be reproduced and fixed quickly. If you are stuck on a common problem, check [Troubleshooting and FAQ](Troubleshooting-and-FAQ) first.

## Where to report

Report bugs, feature requests and translation errors in [GitHub Issues](https://github.com/zforge-app/zforge/issues). You need a free GitHub account.

Before you open a new issue, search the existing ones (open and closed). If someone already reported the same problem, add a comment with any new details, such as a different macOS version or archive format, instead of opening a duplicate.

Please open one issue per problem. Several unrelated problems in a single issue are hard to track.

## Writing a good bug report

The most useful bug reports let someone else reproduce the problem on their own Mac. Include:

- **Zforge version.** Choose Zforge ▸ About Zforge and copy the version and build number shown there.
- **macOS version.** Choose Apple menu ▸ About This Mac.
- **Mac model.** Also shown in About This Mac (for example, "MacBook Air, M2").
- **Archive format and how it was created.** For example, "a 7z archive created by 7-Zip on Windows" or "a split ZIP set created by Zforge". Mention whether the archive is encrypted, split into volumes, or stored inside another archive.
- **View mode.** Icons, List, Columns or Gallery, if the problem happens while browsing.
- **Exact steps.** Number them, starting from a known state such as "Open the archive from Finder".
- **What you expected and what actually happened.**
- **Error text.** Copy the exact wording of any alert or message. A screenshot of the window can help too, as long as it shows nothing private.

Say whether the problem happens every time or only sometimes, and whether it also happens with a different archive.

### Template

Copy this template into your issue and fill it in:

```markdown
**Zforge version:** (Zforge ▸ About Zforge)
**macOS version:**
**Mac model:**

**Archive format and origin:** (for example: 7z created by 7-Zip 24 on Windows; encrypted / split / nested?)
**View mode:** (Icons, List, Columns or Gallery)

**Steps to reproduce:**
1.
2.
3.

**Expected result:**

**Actual result:**

**Error message (exact text):**

**How often:** (every time / sometimes / once)

**Sample archive attached:** (yes / no; see "Sample archives" on the wiki)
```

## Sample archives

A sample archive that shows the problem is often the fastest way to a fix, but GitHub issues are public. **Attach an archive only if it contains nothing private**: no personal documents, photos, credentials, company files or file names that reveal private information.

If the archive where you found the problem is private, try to build a minimal reproduction instead:

1. Create a new folder with a few harmless files, such as a short text file and a small image you made yourself.
2. Recreate the archive the same way the original was made: the same app, format and options (encryption, volumes, compression level).
3. Check that the new archive still shows the problem in Zforge.
4. Attach it to the issue, and describe how you created it.

GitHub accepts only some file types as attachments. If yours is rejected, put it inside a `.zip` archive and attach that.

**Never share the password of a real archive.** If the problem involves encryption, create a test archive with a throwaway password and include that password in the issue.

## Crashes

When Zforge quits unexpectedly, macOS usually shows a dialog with a **Report…** button that displays the crash report. macOS also keeps a copy you can open later:

1. Open the **Console** app (in Applications ▸ Utilities).
2. In the sidebar, under **Reports**, select **Crash Reports**.
3. Find the most recent entry whose name starts with `Zforge`.

The same reports are files in `~/Library/Logs/DiagnosticReports`. In Finder, choose Go ▸ Go to Folder… and paste that path.

Attach the crash report file to your issue, or paste its contents inside a code block. Crash reports can include your user name and file paths, so look through the text and remove anything you prefer not to share. Also describe what you were doing just before the crash.

## Feature requests

A good feature request starts with the problem, not only the solution. Describe:

- what you are trying to do, and why;
- how you do it today, and where it gets slow or awkward;
- what result you would like.

A request like "I receive split RAR sets every week and have to …" is easier to evaluate than "add button X", and it leaves room for a solution that fits the rest of the app. Check [Known Limitations and Roadmap](Known-Limitations-and-Roadmap) to see whether the feature is already listed.

## Translation errors

Zforge is available in 21 languages, and most translations started as machine drafts, so mistakes are expected and reports are very welcome. In your issue, include:

- the language;
- the exact text as it appears in the app;
- where it appears (for example, a menu path such as Go ▸ Computer, a button in a dialog, or a setting in Settings);
- the wording you suggest, and why, if you know it.

See [Languages](Languages) for the list of languages and how to choose one.

## Contributing code

Zforge does not accept code contributions, so pull requests from outside the project are not accepted. Bug reports, feature requests and translation reports in Issues are the way to help.

Zforge's own code is under the [MIT license](https://github.com/zforge-app/zforge/blob/main/LICENSE), so you are free to fork it and take it in your own direction. The 7-Zip sources in `Vendor/7zip` keep their own licenses (mostly the GNU LGPL, with some BSD-licensed parts and the unRAR restriction); see [`Vendor/7zip/DOC/License.txt`](https://github.com/zforge-app/zforge/blob/main/Vendor/7zip/DOC/License.txt) or Zforge ▸ Acknowledgments… in the app. To build your own copy, see [Building from Source](Building-from-Source).

## Security problems

The repository does not have a security policy or a private reporting channel at the moment. If you find a problem that could put users at risk, such as a crafted archive that writes files outside the destination folder:

- **Do not post exploit details, proof-of-concept files or step-by-step instructions in a public issue.**
- Open an issue that says only that you have a security-sensitive report and asks the maintainers for a private way to send the details.
- Wait for a maintainer to reply before sharing anything more.
