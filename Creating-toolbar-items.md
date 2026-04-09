After setting a Name for the toolbar, in the **Items** section, click the **+ Add** button to start to add items to it, or **Search** to find an item in an existing toolbar, or to search the [[Gallery]].

To add separators, gaps (spreaders), and line breaks, use the buttons/icons in the lower left.

Import items by [[importing callout markdown|Creating-toolbars-from-callouts]] using the import button <img src="https://github.com/user-attachments/assets/05de8c9f-04ff-4ef3-b91d-5aa0e88213ce" width="24"/>.

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/settings_edit_toolbar_item.png" title="Edit Toolbar item form, showing icon, label, tooltip, type, and visibility controls" width="800"/>

> [!tip]
> In any note with a toolbar you can right-click (long press on mobile) on the toolbar to:
> - _Add item_, to add a new or existing item where you clicked/tapped;
> - _Edit item_, to make changes to an existing item;
> - Adjust position, styles, and more.

## Item settings

All item types have these options:

| Field / Button | What it does |
| --- | --- |
| Icon | (Optional) Choose an icon to use, from Obsidian's icon library. If a label is also set, the icon will be displayed to the left of the label. |
| Label | (Optional) Set text to use for this item. 💡 Tip: If you'd rather use emojis, enter them in place of, or in addition to, a label. |
| Tooltip | (Optional) Displayed on hovering over the item on the toolbar. Nothing is displayed if this is not set. 💡 Tip: If you choose not to use labels it's recommended that you set tooltips, as this text is used in menus. |
| Item Type (dropdown) | Select the [type of this item](#Item-Types). Once selected, fields appear relevant to each type. |

> [!tip]
> Tooltips and labels support use of [[variables]], [[Dataview]] expressions, [[JavaScript]] expressions, [[JS Engine]] expressions, and [[Templater]] commands.

## Item visibility

Control how and whether items appear on desktop and mobile:

| Field / Button | What it does |
| --- | --- |
| Change desktop visibility (desktop icon) | Toggle icon and label visibility on desktop, or to completely hide this item on desktop. |
| Change mobile visibility (mobile icon)  | Toggle icon and label visibility on mobile (phone and tablet), or to completely hide this item on mobile. 💡 Tip: Use this to hide items that just don't work on mobile (e.g., [[Shell Commands]]). |
| Reading mode visibility | Toggle whether the item is visible in Reading mode, Editing mode, or both (default). |

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/demo_visibility.gif" width="700"/>

> [!tip]
> Visibility settings work well when accessing toolbars from the [[floating button and nav bar|Positioning toolbars]], where you will probably want to display text labels (or tooltips if label is not set) next to icons in the menu.

## More actions

Additional options for each item are shown near or under the _More actions..._ (⋯) menu.

| Option | What it does |
| --- | --- |
| Delete (⛔️) | Deletes the item from this toolbar. | 
| Duplicate this item | Makes a copy of the item in the same toolbar. |
| Set hotkey | Sets a hotkey for the item. Creates a command if one doesn't already exist. If a hotkey has already been set, the hotkey is shown instead. _Not available on phones._ |
| Copy item to toolbar... | Makes a copy of the item to a toolbar that you select. 💡 Tip: Create your own item library toolbar with common items and use this option to copy items to your toolbars. |
| Move item to toolbar... | Moves the item to a toolbar that you select. |
| Add command for item | Adds a command to Obsidian to allow you to execute this item. You can then assign a hotkey to it. See [[Commands]] for more about how this works. |
| Copy command URI | After adding a command for an item via **Add command for item**, this option will become available that copies a corresponding Note Toolbar URI to run that command to the clipboard. 💡 Tip: Once you have the URI (e.g., `obsidian://note-toolbar?command=note-toolbar:...`) you can use it from [[Note Toolbar Callouts]], for example. |
| Remove command for item | Removes the item's command, if one's been created. |
| Copy developer ID | Copies the unique identifier (UUID) for the toolbar item to the clipboard. See the [[Note Toolbar API]] for more info. |

## Advanced settings (⚙️)

Each item type may have advanced settings, accessible by clicking/tapping on the gear icon. See each item type's documentation for details on the options available.

## Item Types

| Type | What it is |
| --- | --- |
| [[Command items]] | Execute commands built in to Obsidian, or provided by a plugin. |
| [[Dataview]] | Execute Dataview queries, expressions, and scripts. Requires the Dataview plugin to be installed _and enabled_. |
| [[File items]] | Open a specific file, or highlight a specific folder in the file explorer. |
| [[Item Groups]] | Embed a toolbar within another toolbar. |
| [[Item Menus]] | Select an existing toolbar to add as a drop-down menu to your toolbar. |
| [[JS Engine]] | Execute JavaScript via JS Engine. Requires the JS Engine plugin to be installed _and enabled_. |
| [[Templater]] | Insert templates, create new notes from templates, and execute Templater commands. Requires the Templater plugin to be installed _and enabled_. |
| [[URI items]] | Open a website or any internal location using this item type. |

## Add toolbar decoration

Add via the icons in the lower left of the item list, or search for any of these when adding a new item:

### Separator `⎹` `⎹` `⏐` `|`

Adds a small vertical line between toolbar items. This allows you to visually group items in the toolbar depending on their function, for example.

Notes:
- Visibility can be set to desktop/mobile/both.
- Separators can be styled via [Style Settings](https://github.com/chrisgurney/obsidian-note-toolbar/wiki/Style-Settings-plugin-support).

### Spreader `↔`

Push apart groups of items, to the edges of the editor. This allows you to place groups of items on the left side, and on the right side of the editor, for example.

- For toolbars in the `Bottom` position, you may also need to add the `editor width` style.
- Add it to a [Note Toolbar Callout](https://github.com/chrisgurney/obsidian-note-toolbar/wiki/Note-Toolbar-Callouts) using a data element on its own line: `> - <data data-spread/>`

### Break `⮐`

Adds a line break, which forces the toolbar to be displayed over multiple lines.

Notes:
- Visibility can be set to desktop/mobile/both.
- Breaks are displayed as separators within menus.
- If you use the `nowrap` style (on mobile) you will not see line breaks.

---

### Read next: [[Styling toolbars]]