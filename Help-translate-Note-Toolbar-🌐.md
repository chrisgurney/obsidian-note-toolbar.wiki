### _**Update: I'm currently NOT accepting new translations while I update the process to plug into [Crowdin](https://crowdin.com/). This should (hopefully) make translations even easier to review and contribute in the future.**_

Thanks to the help of generous contributors, Note Toolbar is [available in a few languages](https://github.com/chrisgurney/obsidian-note-toolbar?tab=readme-ov-file#translations-).

I'd love your help translating Note Toolbar into other languages, or at least reviewing them! Please [let me know here](https://github.com/chrisgurney/obsidian-note-toolbar/discussions/118) if you're interested.

## Instructions

The basic process is to:

1. Fork the repo, and make sure you have the latest code (`git pull` if you have an older fork).
2. Update per the below.
3. Submit a pull request.

### For UI string (i.e., settings, notifications) translations:

1. Copy [`en.json`](https://github.com/chrisgurney/obsidian-note-toolbar/blob/master/src/I18n/en.json) to `LANGUAGECODE.json` using the [language codes per Obsidian](https://github.com/obsidianmd/obsidian-translations?tab=readme-ov-file#existing-languages).
2. Start translating strings. Under the covers the plugin uses [i18next](https://www.i18next.com/translation-function/formatting), so you can refer to their docs for help with formatting strings (in particular refer to [Formatting](https://www.i18next.com/translation-function/formatting), [Plurals](https://www.i18next.com/translation-function/plurals), and [Context](https://www.i18next.com/translation-function/context)).
3. In [`NoteToolbarSettings.ts`](https://github.com/chrisgurney/obsidian-note-toolbar/blob/master/src/Settings/NoteToolbarSettings.ts):
  a. Import the new language; and
  b. add an `addResourceBundle` line, using the [language codes per Obsidian](https://github.com/obsidianmd/obsidian-translations?tab=readme-ov-file#existing-languages).

### For Style Settings plugin (styles.css) translations:

1. Open [`style-settings.yaml`](https://github.com/chrisgurney/obsidian-note-toolbar/blob/master/src/style-settings.yaml) and update per [Style Settings documentation](https://github.com/mgmeyers/obsidian-style-settings?tab=readme-ov-file#localization-support)

Example for Ukrainian:
```
title: 'Floating Button'
title.uk: 'Плаваюча кнопка'
description: 'Styles for floating buttons (set toolbar position to "floating button")'
description.uk: 'Стилі для плаваючих кнопок (встановіть позицію панелі інструментів на «плаваючу кнопку»)'
```
### For _What's New_ notes:

1. Open [`en-whats-new.md`](https://github.com/chrisgurney/obsidian-note-toolbar/blob/master/src/I18n/en-whats-new.md),  translate, and save as `LANGUAGECODE-whats-new.md`.
2. In [`NoteToolbarSettings.ts`](https://github.com/chrisgurney/obsidian-note-toolbar/blob/master/src/Settings/NoteToolbarSettings.ts):
  a. Import the new markdown file; and
  b. add an `addResourceBundle` line, using the [language codes per Obsidian](https://github.com/obsidianmd/obsidian-translations?tab=readme-ov-file#existing-languages).

### For README and/or User Guide

[Drop me a comment](https://github.com/chrisgurney/obsidian-note-toolbar/discussions/118) if you're interested!