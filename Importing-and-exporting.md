<a href="https://chrisgurney.ca/redirect.html&uri=obsidian://note-toolbar?import=%3E%20%5B!note-toolbar%7Cright-sticky%5D%20Global%20Nav%0A%3E%20-%20%5B%3ALiArrowUpLeft%3A%20%7B%7Bprop_up%7D%7D%5D(%3C%7B%7Bprop_up%7D%7D%3E)%0A%3E%20-%20%5B%5BHome.md%7C%3ALiHome%3A%5D%5D%20%3C!--%20Home%20--%3E%0A%3E%20-%20%5B%3ALiCalendar%3A%20Today%5D()%3Cdata%20data-ntb-command%3D%22daily-notes%22%2F%3E%0A%3E%20-%20%5B%3ALiTableProperties%3A%5D()%3Cdata%20data-ntb-command%3D%22note-toolbar%3Atoggle-properties%22%2F%3E%20%3C!--%20Toggle%20properties%20--%3E%0A%3E%20-%20%5B%3ALiPin%3A%5D()%3Cdata%20data-ntb-command%3D%22workspace%3Atoggle-pin%22%2F%3E%20%3C!--%20Toggle%20pin%20--%3E%0A">test link</a>

Convert toolbars to [[Note Toolbar Callouts]] for use within the body of your own notes, or for sharing your toolbars with other users.

## Exporting/Copying to markdown

Right-click on a toolbar to see the export option, or use the export icon in the toolbar’s settings, just above the item list, and markdown will be copied to the clipboard.

<img src="https://github.com/user-attachments/assets/91bfa3d8-d8d3-41ff-baa9-e70cf192b0be" width="700"/>

### What's supported

Features that are supported in callouts are shown below. Read more about [[Note Toolbar Callouts]] for the markdown used, or give it a try and paste one into your note.

| Item Type or Component | Supported in Callouts? | Notes |
| --- | --- | --- |
| Breaks | ✅ | |
| Commands | ✅ | |
| Files/Folders | ✅ | Links to folders are preserved if the item links to an existing folder in your vault; otherwise an internal link is output. |
| Icons | ✅* | *Output if the [Iconize ↗](https://github.com/FlorianWoelki/obsidian-iconize) plugin is installed _and enabled_ in your vault. Note that this requires that the Iconize setting _lucide-icons (Li)_ is set to `Native`, to ensure it's using the same version of the icon library that Obsidian (and Note Toolbar) uses. |
| Item Groups | ✅ | |
| Labels | ✅ | Tooltips are output as a fallback, if: (1) labels aren't set and (2) there are no icons, or if there are, but the [Iconize ↗](https://github.com/FlorianWoelki/obsidian-iconize) plugin is not enabled. |
| Menus | ✅ | |
| Separators | ✅ | |
| Styles | ✅ | |
| Tooltips | ❌ | Links can't have tooltips, but they're output as comments, for reference. |
| URIs | ✅ | |
| Variables | * | *If the toolbar uses variables, you'll be prompted if you want to replace them or not. Keep them as-is to allow the markdown to be used by other users.<br/>_I did experiment with replacing vars with Dataview expressions, but didn't find anything that worked well; I'm open to ideas here._ |
| Visibility | ❌ | _Not supported._ |

Notes:
- Items without anything to output (i.e., no label or tooltip, and icons are not available) are replaced with a placeholder (e.g., “Item5”).
- Certain characters are automatically escaped or encoded, if there’s a potential for them to break markdown links. For example, `]` will become `\]`.
- [[Data elements|Note-Toolbar-Callouts#data-elements]] are used to support menus, commands, and folders. This is due to URIs not working in notes that are opened in a new window, allowing these callouts to be used in more contexts.

## Importing from markdown

_TBD_