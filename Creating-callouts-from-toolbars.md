Use _**Copy as callout**_ to convert toolbars or items to [[Note Toolbar Callouts]] for use within the body of your own notes, or for sharing with other Note Toolbar users.

## How it works

For toolbars: Right-click (or long-press on mobile) on a toolbar to see the **Copy as callout** option, or use the export icon in the toolbar’s settings.

<img src="https://github.com/user-attachments/assets/87a0cfd7-1af6-4ce4-a93e-b3fa075b431b" width="700"/>

For items: Edit an item and use **More actions (...) → Copy / Share... → Copy as callout tab**. Copy the text and paste it into a Note Toolbar Callout (it won't work on its own).

## What's supported

Features that are supported in callouts are shown below. Read more about [[Note Toolbar Callouts]] for the markdown used, or give it a try and paste one into your note.

| Item Type or Component | Supported in Callouts? | Notes |
| --- | --- | --- |
| Breaks | ✅ | Becomes `<br/>`. |
| Commands | ✅ | |
| Files/Folders | ✅ | Links to folders are preserved if the item links to an existing folder in your vault; otherwise an internal link is output. |
| Icons | ✅* | Icons are added to callouts by default, but can only be seen in your notes if the [Iconize ↗](https://github.com/FlorianWoelki/obsidian-iconize) plugin is installed _and enabled_ in your vault. Note that this requires that the Iconize setting _lucide-icons (Li)_ is set to `Native`, to ensure it's using the same version of the icon library that Obsidian (and Note Toolbar).<br/>If you would prefer not to use icons, you can disable this in settings; tooltips will be used as a fallback, if the label is empty. Other users can import icons from callouts into toolbars, even if they don't have Iconize installed. |
| Item Groups | ✅ | |
| Labels | ✅ | Tooltips are output as a fallback, if: (1) labels aren't set and (2) there are no icons, or if there are, but the [Iconize ↗](https://github.com/FlorianWoelki/obsidian-iconize) plugin is not enabled. |
| Menus | ✅ | By default, callouts use the ID of the menu's toolbar, so that menus continue to work if the toolbar's renamed. In settings you can choose to use the menu's name instead, which would help other users if you choose to share your callout with them. |
| Name | ✅ | |
| Position | ❌ | |
| Separators | ✅ | Becomes `<hr/>`. |
| Scripts | ✅* | [Scripts](https://github.com/chrisgurney/obsidian-note-toolbar/wiki/Executing-scripts) are supported when sharing, copying as callout, and when importing callouts with script items. Callouts can execute scripts. Expressions used in labels, tooltips, and URIs are _not_ resolved and are left as-is, shown in a variable (e.g., `{{dv: ... }}`) notation. |
| Styles | ✅* | Custom styles are _not_ included. |
| Tooltips | ❌* | Callouts can't use tooltips. They're output as comments, which serves as a reference, but also allows tooltips to be imported as part of the callout. |
| URIs | ✅ | |
| Variables | ❌* | Callouts can't use variables, so they're replaced with values from the current note by default. For sharing, in settings you can choose to keep variables as-is. |
| Visibility | ❌ | _Not supported._ |

Notes:
- Items without anything to output (i.e., no label or tooltip, and icons are not available) are replaced with a placeholder (e.g., “Item5”).
- Certain characters are automatically escaped or encoded, if there’s a potential for them to break markdown links. For example, `]` will become `\]`.
- [[Data elements|Note-Toolbar-Callouts#data-elements]] are used by default to support menus, commands, and folders. This is due to URIs not working in notes that are opened in a new window, allowing these callouts to be used in more contexts.
  - In settings, you can turn data elements off and URIs will be used instead, resulting in cleaner-looking markdown.

## Settings

In **Copy / Share modal → Copy as callout → Settings...**, you can customize the output, and optimize callouts for sharing with other users:

| Setting | Description |
| --- | --- |
| Include icons | Adds icon placeholders to callouts. Example: `:LiHome:`. The [Iconize ↗](https://obsidian.md/plugins?id=obsidian-icon-folder) plugin must be installed and enabled to see icons. If disabled, tooltips will be used if labels are not set.<br/>_ON by default; leave ON for sharing, as icons can be imported by other users._ |
| Replace variables | Any variables used in the toolbar will be replaced with values from the note you're currently viewing. Example: `{{note_title}} → My Note`.<br/>_ON by default; turn OFF for sharing, if you think the recipient will use [[variables]] (to prevent conflicts)._ |
| Use IDs in menu items | Ensures menu items still work for you if the menu toolbar's renamed. If disabled, the toolbar's name will be used instead. <br/>_ON by default; turn OFF for sharing._ |
| Use data elements | [Data elements](Note-Toolbar-Callouts#data-elements) allow toolbars opened in new windows to still work. If disabled, [[Note Toolbar URIs]] will be used instead of data elements, and also provide cleaner-looking markdown.<br/>_ON by default; leave ON for sharing._ |

---

### Read next: [[Creating toolbars from callouts]]