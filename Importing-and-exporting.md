## Sharing toolbars

Share toolbars with a link that you can send to other users.

Right-click on a toolbar in a note to see the Share toolbar option, or use the new "More" (...) menu in Settings when hovering over a toolbar in the toolbar list.

- When users click on the link, they're prompted for confirmation and a preview of the toolbar.
- Select either an https:// or an obsidian:// link.
  - https:// links can be pasted into more places, including chats and discussion forums.
  - obsidian:// links may have to be copied and pasted first. They can be pasted stright into a browser's address bar, or linked from an Obsidian note.

Notes:

- How items are exported:
  - The toolbar's name and styles are retained.
  - Tooltips become comments, if they aren't used as a fallback for the link's text (missing a label).
  - Command items are flagged if the recipient does not have the plugin installed _and_ enabled, with a link to the plugin's Community Plugins page.
  - Menu items are shared using their names (versus their IDs), to give the recipient more context as to what the menu was for.
  - Watch [this page](https://github.com/chrisgurney/obsidian-note-toolbar/wiki/Importing-and-exporting) for detailed docs.
- A warning message is displayed if the share link exceeds 2,048 characters (i.e., for larger toolbars), which some browsers apparently don't support; Chrome and Safari seem fine though.
- Note that when pasting long https:// links directly into Obsidian, the editor seems to divide the link into clickable parts (of 512 characters each). You'll have to put the URL in a markdown link, in order to make it clickable.

## Copy as markdown

Convert toolbars to [[Note Toolbar Callouts]] for use within the body of your own notes, or for sharing your toolbars with other users.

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

Create toolbars from Note Toolbar Callouts in one of two ways:

1. Import callout items directly into an existing toolbar, with the new import button (above the toolbar's item list).
    - The callout's heading is not required. If provided, styles, and the imported callout toolbar name, are ignored.
2. Select some Note Toolbar Callout markdown in a note, then right-click for two new menu items:
    - _About Note Toolbar Callouts_, which links to the help documentation/syntax in the User Guide.
    - _Create Note Toolbar from callout_, which attempts to import the callout as a new toolbar.
    - The callout must start with `> [!note-toolbar]` in order to be recognized.

Notes:

- Icons are imported if they're built-in to Obsidian (Lucide) and in [Iconize](https://github.com/FlorianWoelki/obsidian-iconize) format (e.g., `:LiHome:`).
- Note Toolbar Obsidian URIs can be imported for command/menu/folder items, and are translated into the appropriate item types.