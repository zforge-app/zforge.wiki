Zforge is available in 21 languages. By default it follows the language you use for macOS, and you can pick a different one for Zforge alone in Settings.

## Supported languages

Each language appears in Settings under its own name (its autonym), and those names look the same whatever language Zforge is currently using, so you can always find your way back from an unfamiliar choice.

| Language | Name in Settings | Code |
| --- | --- | --- |
| English | English | `en` |
| Brazilian Portuguese | Português (Brasil) | `pt-BR` |
| Simplified Chinese | 简体中文 | `zh-Hans` |
| Traditional Chinese | 繁體中文 | `zh-Hant` |
| Japanese | 日本語 | `ja` |
| German | Deutsch | `de` |
| French | Français | `fr` |
| Spanish | Español | `es` |
| Korean | 한국어 | `ko` |
| Italian | Italiano | `it` |
| Russian | Русский | `ru` |
| Polish | Polski | `pl` |
| Ukrainian | Українська | `uk` |
| Turkish | Türkçe | `tr` |
| Thai | ไทย | `th` |
| Danish | Dansk | `da` |
| Czech | Čeština | `cs` |
| Dutch | Nederlands | `nl` |
| Swedish | Svenska | `sv` |
| Hindi | हिन्दी | `hi` |
| Bengali | বাংলা | `bn` |

There is one Spanish translation for every Spanish-speaking region and one Portuguese translation (Brazilian Portuguese), which is also used when your Mac is set to Portuguese from Portugal or another region.

## Choosing a language

1. Choose **Zforge ▸ Settings…** (`⌘,`).
2. Select the **General** pane.
3. Open the **Language** menu and choose **System Default** or one of the 21 languages.

The change applies right away to the open windows and to Zforge's menus; you do not need to restart the app. Your choice is remembered the next time you open Zforge.

### How System Default picks a language

With **System Default**, Zforge looks at the list of preferred languages in **System Settings ▸ General ▸ Language & Region** and uses the first one it supports, in the order you set there. Languages Zforge does not have are skipped. If none of your preferred languages is supported, Zforge uses English.

- **Regional variants** count as their language: for example, English (UK) uses English and French (Canada) uses French.
- **Chinese** follows the script first. If your preference names a script, Zforge uses it: Traditional for "Chinese, Traditional" and Simplified for "Chinese, Simplified", whatever the region. If only a region is given, Mainland China and Singapore get Simplified Chinese, and Taiwan, Hong Kong and Macao get Traditional Chinese.

Dates and file sizes are formatted for the language Zforge is using.

## What is translated and what is not

Translated:

- Zforge's own menu items, buttons, settings, tooltips, progress and error messages, and the text VoiceOver reads.

Not translated, or not controlled by the Zforge setting:

- **Names of your files and folders**, and everything inside an archive, are always shown exactly as they are.
- **Format and codec names**, product names and keyboard symbols stay the same in every language (for example ZIP, 7z, LZMA2).
- **Parts of the interface that macOS draws itself**, such as the standard menu bar headings, open and save panels and other system controls, follow the language macOS uses for Zforge, not the Zforge setting. If you choose a language in Zforge that differs from your macOS language, you may see a mix of both.
- **The Zforge submenu in Finder** is shown by Finder, so it follows your macOS language too. See [Finder Integration](Finder-Integration).

## Translation quality

Most translations started as machine drafts. They were then compared against other translation services and checked against the wording macOS itself uses (for example, Finder's own terms for actions such as Open), but most languages have not yet been reviewed by a native speaker. You may find awkward wording or a term that does not match what you expect.

If you spot a mistake, please open an issue (see [Reporting Issues](Reporting-Issues)) and include:

- the language;
- the text exactly as Zforge shows it, and where you saw it (window, menu, dialog or Finder);
- what it should say instead, and why if it is not obvious (for example, the usual term on macOS);
- a screenshot, if it helps show the context.

Corrections from native speakers are especially welcome.

## Terminology notes

- **Brazilian Portuguese** uses "arquivo compactado" (plural "arquivos compactados") for "archive", never the English word, for example in **Adicionar ao arquivo compactado…**.
- Where macOS already translates an action or feature name, Zforge uses the same word, so the same command can look identical across languages. For example, the Dutch "Open" is the word Finder uses, not a missing translation.
- Words with a count (such as "3 items") use the correct plural forms in languages that need them, including Russian, Polish, Ukrainian, Czech and Danish.

## About this wiki

This wiki is in English only for now. The app itself is fully available in all the languages above.

To get started with the app, see [Getting Started](Getting-Started).
