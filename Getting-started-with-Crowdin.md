Note Toolbar is translated on [Crowdin ↗](https://crowdin.com/project/obsidian-note-toolbar), a website where translators work in a browser. You do not need a GitHub account to translate, and you do not need to touch code. If you can read English and write fluently in another language, you can help.

The source language is English. See the [project page ↗](https://crowdin.com/project/obsidian-note-toolbar) for the languages with translations. The strings cover three files: the plugin interface (settings, menus, notices, dialogs, and error messages), the [[Gallery]] (descriptions and tooltips for the example toolbars), and the [[command-line tool|Note Toolbar CLI]] (help text and messages).

<!-- Screenshot: the plugin Settings tab, where most of the translated strings appear. -->
<!-- Screenshot: the Gallery browser, showing item descriptions and tooltips. -->

Note: this Crowdin setup is new, and the full translator flow has not been walked through end to end yet. Help testing it is welcome. If anything on this page does not match what you see in Crowdin, or if any step is confusing, please say so in the [translation discussion ↗](https://github.com/chrisgurney/obsidian-note-toolbar/discussions/118).

## Join the project

1. Create a free account at [Crowdin ↗](https://crowdin.com/project/obsidian-note-toolbar). You can sign up with an email address or with a Google, GitHub, or GitLab account.
2. Open the [Note Toolbar project ↗](https://crowdin.com/project/obsidian-note-toolbar).
3. Click **Join**, then pick the language you want to translate into.
4. Click a language on the project page to see its files, then open a file to start translating in the Editor.

If your language is not listed, you can request it from the project Dashboard: click **Request new language** in the Details section. New languages are added when there is someone ready to translate them, so please only request one you plan to work on.

## Translate in the Editor

The Editor shows the English source string on one side and a field for your translation on the other. Pick a string from the list, type your translation, and save it. Strings you have translated turn blue; untranslated strings stay red.

<!-- Screenshot: the Crowdin Editor, showing the string list, the translation field, and the suggestions panel. -->

Three things help you translate consistently:

- **Translation Memory.** When a string is the same as, or similar to, one translated before, Crowdin suggests the earlier translation. Use it when it fits, and adjust it when it does not.
- **Glossary.** Project terms appear underlined in the Editor. Hover over one to see its approved translation for your language, and use the **Insert** button to add it. The glossary covers the plugin's own vocabulary (toolbar, item, callout, Gallery, and the like) and Obsidian's feature names.
- **Context.** Many strings carry a short description explaining where the text appears and what it means. Each file also has a description at the top of the Editor, under the File Context tab. Read the context before translating a short or ambiguous string.

Machine translation and AI suggestions appear in the Editor as a starting point only. Always review them for accuracy and context before saving. Do not approve a suggestion you have not read.

Your translations are suggestions until they are approved. The maintainer reviews and approves translations, then downloads them and includes them in a plugin release. Nothing you translate appears in the plugin immediately, and a translation is not final until it is approved.

## Rules for Note Toolbar strings

These rules are specific to this plugin. They come from the glossary and the context notes in the project.

- **[[Placeholders|Variables]]:** never translate the text inside `{{...}}`, and keep the braces. For example, in `{{note_title}}`, translate nothing inside the braces. `{{count}}` is a number; use your language's plural forms instead of copying the English "(s)".
- **Word order:** placeholders are named, so you can move them to fit your language. If a sentence reads better with the placeholder first, put it first.
- **Product and plugin names stay in English.** Note Toolbar, Obsidian, Dataview, Templater, JsEngine, and the other plugin names are never translated.
- **Obsidian feature names follow Obsidian.** Where the glossary says to follow Obsidian's naming, use Obsidian's own term for your language, from [Obsidian's term dictionary ↗](https://github.com/obsidianmd/obsidian-translations/blob/master/terms.txt). That covers Properties, Bases, Daily Notes, and the Copy, Cut, Paste, Undo, and Redo commands.
- **Register:** German uses the formal "Sie", matching the existing translations. Japanese uses polite forms. Other languages follow their existing translations.
- **Keep labels short.** Buttons and menu items have little room. If a translation is much longer than the English, prefer a shorter wording over a literal one.

<!-- Screenshot: a toolbar in a note, showing buttons and menu items with little room. -->
- **Non-breaking spaces:** some strings contain `\u00A0`, a non-breaking space that holds two words together (product names, button labels, and the [[callout-syntax|Note Toolbar Callouts]] example). Keep it in the same place in the translation.

<!-- Screenshot: a callout in a note, showing the callout-syntax example. -->
- **Do not translate command IDs, flag names, code examples, file paths, or URLs.**
- **Leave untranslated strings blank.** If you do not know a string yet, leave it empty rather than copying the English into the translation. The plugin falls back to English for strings with no translation, so a blank string is correct and a copied English string is not.

## What happens after you translate

When you have finished a language, or a batch of strings, let the maintainer know:

- **If you have a GitHub account:** open a [GitHub issue ↗](https://github.com/chrisgurney/obsidian-note-toolbar/issues) and choose the `Translations ready for review` template. It asks for the language, what you did, and any strings you were unsure about.
- **If you do not:** use the [feedback form ↗](https://forms.gle/sa75KNAQiWTtAY4P8) instead, with the same details: the language, what you did, and any strings you were unsure about.

Then the maintainer reviews your translations in Crowdin and approves them. If a translation is changed or not used, it is usually because it did not fit one of the rules above, or because the English string changed. Approved translations are downloaded and included in the next plugin release that includes translation updates. If you opened an issue, it is closed once they have shipped.

Translations contributed here may also be shared with Crowdin's Global Translation Memory, where they can help other open-source projects translate the same words. That is part of using Crowdin's free plan for open-source projects.

## Questions

If you are unsure about a string, a term, or a rule, ask in the [Help translate Note Toolbar discussion ↗](https://github.com/chrisgurney/obsidian-note-toolbar/discussions/118) on GitHub, or leave a comment on the string in the Editor. You can also contact the project manager from the project page on Crowdin.

## Learn more about Crowdin

- [For Translators ↗](https://support.crowdin.com/for-translators/): joining a project, the translator workspace, requesting a language, and contacting the project manager.
- [Editor Overview ↗](https://support.crowdin.com/online-editor/): how the Editor works, string statuses, suggestions, and approval.
- [Glossary ↗](https://support.crowdin.com/glossary/): how glossary terms appear in the Editor and how to use them.
- [Complete Guide to Translation Memory ↗](https://crowdin.com/blog/translation-memory): what Translation Memory is and how its matches work.
