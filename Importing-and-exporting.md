## Exporting to markdown

Convert toolbars to [[Note Toolbar Callouts]] for use within the body of your own notes, or for sharing your toolbars with other users.

Right-click on a toolbar to see the export option, or use the export icon in the toolbar’s settings, just above the item list, and markdown will be copied to the clipboard.

Here's how items are converted to markdown:

| Item Type or Component | Supported in Callouts? | Notes |
| --- | --- | --- |
| Breaks | ✅ | Output as `<br/>` |
| Commands | ✅ | |
| Files/Folders | ✅ | Links to folders are preserved if the item links to a existing folder in your vault; otherwise an internal link is output. |
| Icons | ✅* | Output if [Iconize](https://github.com/FlorianWoelki/obsidian-iconize) is enabled. Requires the Iconize setting `lucide-icons (Li) = Native` to ensure it's using the same version of the icon library that Obsidian uses. |
| Item Groups | ✅ | |
| Labels | ✅ | |
| Menus | ✅ | |
| Separators | ✅ | Output as `<hr/>` |
| Styles | ✅ | |
| Tooltips | ❌ | Links can't have tooltips, but they're output as comments, for reference. |
| URIs | ✅ | |
| Variables | ❌ | Output as-is. Variables are not replaced, in order to allow the export to be used by other users. _I’m open to adding a setting to replace variables if enabled._ |
| Visibility | ❌ | _Not supported._ |

Notes:
- Items without a label or tooltip are replaced with a placeholder (e.g., “Item5”), unless you’re using the [Iconize](https://github.com/FlorianWoelki/obsidian-iconize) plugin, in which case just the icon is output.
- Certain characters are automatically escaped or encoded, if there’s a potential for them to break markdown links. For example, `]` will become `\]`.
- [[Data elements|Note-Toolbar-Callouts#data-elements]] are used to support menus, commands, and folders. This is due to URIs not working in notes that are opened in a new window.