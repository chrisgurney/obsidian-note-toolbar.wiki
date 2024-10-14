Here are some ideas on how to use Note Toolbar. All use built-in commands, unless otherwise mentioned.

> [!tip]
> Copy the markdown below, then add it as a new toolbar, or to an existing toolbar, using the import button <img src="https://github.com/user-attachments/assets/05de8c9f-04ff-4ef3-b91d-5aa0e88213ce" width="24"/> in Note Toolbar's Settings.

[Share your own examples!](https://github.com/chrisgurney/obsidian-note-toolbar/discussions/categories/show-and-tell)

## Get help for Obsidian

![CleanShot 2024-10-14 at 08 41 52@2x](https://github.com/user-attachments/assets/55488682-d8a6-4969-9f77-09822704f875)

```markdown
> [!note-toolbar] Obsidian Help
> - [:LiBook:](https://help.obsidian.md/) <!-- Obsidian help site -->
> - [:LiBookDown:](https://help.obsidian.md/Editing+and+formatting/Basic+formatting+syntax) <!-- Markdown reference -->
> - [:LiMessageCircle:](https://forum.obsidian.md/) <!-- Obsidian forum -->
> - [:LiMessagesSquare:](https://www.reddit.com/r/ObsidianMD/) <!-- Obsidian subreddit -->
> - [:LiDiscord:](https://discord.gg/obsidianmd) <!-- Obsidian Discord -->
> - [:LiSettings:]()<data data-ntb-command="app:open-settings"/> <!-- Open settings -->
```

## Daily Notes

🧩 Requires the core Daily Notes plugin. You could also use the [Periodic Notes](https://obsidian.md/plugins?id=periodic-notes) plugin to link to weekly and monthly notes.

```markdown
> [!note-toolbar] Daily Notes
> - [:LiArrowLeft:]()<data data-ntb-command="daily-notes:goto-prev"/> <!-- Previous daily note -->
> - [:LiCalendarCheck:]()<data data-ntb-command="daily-notes"/> <!-- Today's daily note -->
> - [:LiArrowRight:]()<data data-ntb-command="daily-notes:goto-next"/> <!-- Next daily note -->
```

## Insert items

```markdown
> [!note-toolbar] Insert...
> - [:LiPaperclip:]()<data data-ntb-command="editor:attach-file"/> <!-- Insert attachment -->
> - [:LiAlertTriangle:]()<data data-ntb-command="editor:insert-callout"/> <!-- Insert callout -->
> - [:LiSquareCode:]()<data data-ntb-command="editor:insert-codeblock"/> <!-- Insert code block -->
> - [:LiLineHorizontal:]()<data data-ntb-command="editor:insert-horizontal-rule"/> <!-- Insert horizontal rule -->
> - [:LiFunctionSquare:]()<data data-ntb-command="editor:insert-mathblock"/> <!-- Insert math block -->
> - [:LiTable2:]()<data data-ntb-command="editor:insert-table"/> <!-- Insert table -->
```

## Note Toolbar shortcuts

```markdown
> [!note-toolbar] Note Toolbar
> - [:LiPackageSearch:]()<data data-ntb-command="note-toolbar:open-toolbar-suggester"/> <!-- Open quick toolbars -->
> - [:LiRocket:]()<data data-ntb-command="note-toolbar:open-item-suggester"/> <!-- Open quick tools -->
> - [:LiSettings2:]()<data data-ntb-command="note-toolbar:open-toolbar-settings"/> <!-- Open toolbar settings -->
> - [:LiBook:](https://github.com/chrisgurney/obsidian-note-toolbar/wiki) <!-- Note Toolbar User Guide -->
```

## Note tools

```markdown
> [!note-toolbar] Note Tools
> - [:LiShare:]()<data data-ntb-command="workspace:copy-url"/> <!-- Copy Obsidian URL -->
> - [:LiTableProperties:]()<data data-ntb-command="note-toolbar:toggle-properties"/> <!-- Toggle Properties -->
> - [:LiPin:]()<data data-ntb-command="workspace:toggle-pin"/> <!-- Toggle pin -->
```

## Obsidian Sync

🧩 Requires the [Obsidian Sync](https://obsidian.md/sync) service.

```markdown
> [!note-toolbar] Obsidian Sync
> - [:LiFileClock:]()<data data-ntb-command="sync:view-version-history"/> <!-- Version history for current file -->
```

## Search

```markdown
> [!note-toolbar] Search
> - [:LiFileSearch:]()<data data-ntb-command="editor:open-search-replace"/> <!-- Search & replace in current file -->
> - [:LiSearch:]()<data data-ntb-command="global-search:open"/> <!-- Search in all files -->
> - [:LiBookmark:]()<data data-ntb-command="bookmarks:open"/> <!-- Show bookmarks -->
```

## Switch themes and views

```markdown
> [!note-toolbar] Theme Tools
> - [:LiSun:]()<data data-ntb-command="theme:use-light"/> <!-- Use light mode -->
> - [:LiMoon:]()<data data-ntb-command="theme:use-dark"/> <!-- Use dark mode -->
> - [:LiVenetianMask:]()<data data-ntb-command="theme:switch"/> <!-- Change theme -->
> - [:LiBookOpen:]()<data data-ntb-command="markdown:toggle-preview"/> <!-- Toggle reading view -->
> - [:LiCode2:]()<data data-ntb-command="editor:toggle-source"/> <!-- Toggle Live Preview/Source mode -->
```

## Vault Navigation

Shortcuts to get around your vault: Use [[variables]] to use a property (`Up` in this case) to move to a related note. This toolbar also links to a _Home_ note. You might also consider adding the `Navigate back` and `Navigate forward` commands for convenient access.

```markdown
> [!note-toolbar] Vault Navigation
> - [:LiArrowUpLeft: {{prop_up}}]({{prop_up}}) <!-- Go up -->
> - [[Home|:LiHome:]] <!-- Home -->
> - [:LiBookmark:]()<data data-ntb-command="bookmarks:open"/> <!-- Show bookmarks -->
```

More about [[Navigation]].

## More ideas

- Show [[Bookmarks]] in a toolbar with Dataview
- Execute [[Shell Commands]] with the Shell Commands plugin
- Insert [[Templates]] with Templater
- Launch Apple Shortcuts (via [Shortcut Launcher](https://github.com/macstories/obsidian-shortcut-launcher)) • [Related reading ↗](https://heydingus.net/blog/2022/2/shortcuts-tips-contextualize-your-tasks-with-shortcuts-run-from-urls/)
- Start Pomodoro timer (via `Status Bar Pomodoro Timer: Start pomodoro` command from [Status Bar Pomo Timer](https://github.com/kzhovn/statusbar-pomo-obsidian))

See the [Show and Tell](https://github.com/chrisgurney/obsidian-note-toolbar/discussions/categories/show-and-tell) discussion for examples of toolbars in practice... and help add to it!

## Need help? 🛟

If you're having an issue with a particular plugin, please refer to their help documentation.

Otherwise, [ask a question](https://github.com/chrisgurney/obsidian-note-toolbar/discussions) or [request a feature](https://github.com/chrisgurney/obsidian-note-toolbar/discussions/categories/ideas)! If you run into something that looks like a bug, please [log an issue](https://github.com/chrisgurney/obsidian-note-toolbar/issues).