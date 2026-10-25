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
| 1. Icon | (Optional) Choose an icon to use, from Obsidian's icon library. If a label is also set, the icon will be displayed to the left of the label. |
| 2. Label | (Optional) Set text to use for this item. 💡 Tip: If you'd rather use emojis, enter them in place of, or in addition to, a label. |
| 3. Tooltip | (Optional) Displayed on hovering over the item on the toolbar. Nothing is displayed if this is not set. 💡 Tip: If you choose not to use labels it's recommended that you set tooltips, as this text is used in menus. |
| 4.&nbsp;[Item&nbsp;type](#Item-types) (dropdown) | Select the type of this item. Once selected, fields appear relevant to each type. |
| 5.&nbsp;[Item&nbsp;actions](#Item-actions) | Delete, duplicate, set a hotkey, and more. |
| 6. [Item visibility](#Item-visibility) | Control how an item appears on desktop, mobile, and in Reading/Editing mode. |
| 7. [Toolbar layout options](#Toolbar-layout) | Add separators, gaps, and line breaks to your toolbar. |

> [!tip]
> Tooltips and labels support use of [[variables]], [[Dataview]] expressions, [[JavaScript]] expressions, [[JS Engine]] expressions, and [[Templater]] commands.

## Item types

[[Item types]] specify what the item does when it's clicked/tapped.

Item types include: [commands](Command-items), [file and folder links](File-items), [websites/URIs](Uri-items), [menus](Item-menus), [groups](Item-groups), and scripts ([[Dataview]], [[Templater]], [[JS Engine]], and built-in support for [[JavaScript]]).

**Learn more:** [[Item types]]

## Item actions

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
| Share item | Gives you a link to share this item with another Note Toolbar user. Learn more: [[Sharing toolbars]] |
| Copy as callout item | Copies this item as a line you can add to [[Note Toolbar Callouts]]. |
| Copy developer ID | Copies the unique identifier (UUID) for the toolbar item to the clipboard. See the [[Note Toolbar API]] for more info. |

## Item visibility

Control how and whether items appear on desktop and mobile:

| Field / Button | What it does |
| --- | --- |
| Change desktop visibility (desktop icon) | Toggle icon and label visibility on desktop, or to completely hide this item on desktop. |
| Change mobile visibility (mobile icon)  | Toggle icon and label visibility on mobile (phone and tablet), or to completely hide this item on mobile. 💡 Tip: Use this to hide items that just don't work on mobile (e.g., [[Shell Commands]]). |
| Reading/Editing mode visibility | Toggle whether the item is visible in Reading mode, Editing mode, or both (default). |

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/demo_visibility.gif" width="700"/>

> [!tip]
> Visibility settings work well when accessing toolbars from the [[floating button and nav bar|Positioning toolbars]], where you will probably want to display text labels (or tooltips if label is not set) next to icons in the menu.

## Toolbar layout

Add the following via the icons in the lower left of the item list, or search for any of the below when adding a new item:

### Separator `|`

Adds a small vertical line between toolbar items. This allows you to visually group items in the toolbar depending on their function, for example.

- Visibility can be set to desktop/mobile/both.
- Separators can be styled via [Style Settings](https://github.com/chrisgurney/obsidian-note-toolbar/wiki/Style-Settings-plugin-support).

### Spreader `↔`

Push apart groups of items, to the edges of the editor. This allows you to place groups of items on the left side, and on the right side of the editor, for example.

- For toolbars in the `Bottom` position, you may also need to add the `editor width` style.
- Spreaders are displayed as separators within menus.
- Add it to a [Note Toolbar Callout](https://github.com/chrisgurney/obsidian-note-toolbar/wiki/Note-Toolbar-Callouts) using a data element on its own line: `> - <data data-spread/>`

### Break `⮐`

Adds a line break, which forces the toolbar to be displayed over multiple lines.

- Visibility can be set to desktop/mobile/both.
- Breaks are displayed as separators within menus.
- If you use the `nowrap` style (on mobile) you will not see line breaks.

---

### Read next: [[Item types]]