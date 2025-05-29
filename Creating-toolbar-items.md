After setting a Name for the toolbar, in the **Items** section, click the **+ Add** button to start to add items to it, or **Search** to find an item in an existing toolbar, or to search the [[Gallery]].

Alternately import items by [[importing callout markdown|Creating-toolbars-from-callouts]] using the import button <img src="https://github.com/user-attachments/assets/05de8c9f-04ff-4ef3-b91d-5aa0e88213ce" width="24"/>.

To add separators and line breaks, use the buttons/icons in the lower left.

> [!tip]
> Directly on the toolbar you can also right-click (long press on mobile) to:
> - _Add item_, to add a new or existing item where you clicked/tapped; or
> - _Edit item_, to make changes to an existing item.

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/settings_edit_toolbar_item.png" title="Edit Toolbar item form, showing icon, label, tooltip, type, and visibility controls" width="800"/>

| Field / Button | What it does |
| --- | --- |
| Icon | (Optional) Choose an icon to use, from Obsidian's icon library. If a label is also set, the icon will be displayed to the left of the label. |
| Label | (Optional) Set text to use for this item. 💡 Tip: If you'd rather use emojis, enter them in place of, or in addition to, a label. |
| Tooltip | (Optional) Displayed on hovering over the item on the toolbar. Nothing is displayed if this is not set. 💡 Tip: If you choose not to use labels it's recommended that you set tooltips, as this text is used in menus. |
| Item Type (dropdown) | Select the type of this item. See _Item Types_ below for more details. Fields will appear relevant to each type. |
| Change desktop visibility (desktop icon) | Click this icon to toggle icon and label visibility on desktop, or to completely hide this item on desktop. |
| Change mobile visibility (mobile icon)  | Click this icon to toggle icon and label visibility on mobile (phone and tablet), or to completely hide this item on mobile. 💡 Tip: Use this to hide items that just don't work on mobile (e.g., [[Shell Commands]]). |
| Duplicate this item | Makes a copy of the item. |

> [!tip]
> Tooltips and labels support use of [[variables]], [[Dataview]] expressions, [[JavaScript]] expressions, [[JS Engine]] expressions, and [[Templater]] commands.

> [!tip]
> Visibility settings work well when accessing toolbars from the [[floating button and nav bar|Positioning toolbars]], where you will probably want to display text labels (or tooltips if label is not set) next to icons in the menu.

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/demo_visibility.gif" width="700"/>

## Item Types

### Command

After selecting `Commmand`, search for the command to execute when the toolbar item is clicked.

You can also choose where to run the command: in a `New tab` or a `Split pane`. Some commands may override this setting and do their own thing. By default, commands run in the existing tab.

Clicking on the gear (⚙️) icon opens advanced options:

#### Focus in editor

Sets the focus in the editor after running the command. On mobile, this keeps the keyboard visible.

- This can be useful for formatting commands, such as _Toggle bold_, _Toggle italics_, etc.

#### Where to run command

Specify where the command should be executed: Default (current tab), in a _New tab_, or in a _Split pane_.

- This can be useful for commands such as creating a _Kanban: Create new board_, so that the board is created in a new tab instead of the current one.
- Some commands may override this setting as they do their own thing.

### Dataview

If the Dataview plugin is installed _and enabled_, after selecting `Dataview` you can configure an item to execute [[Dataview]] queries, expressions, and scripts.

### File

After selecting `File`, search for any file within your vault, including PDFs and images. You can also link to folders, which when selected in the toolbar, will reveal the folder in the file explorer (just like bookmarking the folder).

> [!tip]
> When clicking on a file item in the toolbar, you can use [modifier keys](https://help.obsidian.md/User+interface/Tabs#Open+a+link) to open it in a new tab, tab group, or window.

Clicking on the gear (⚙️) icon opens advanced options:

#### Where to open file

Choose where to open files: _Default_ (current tab), in a _Modal_ (read only), _New tab_, _Split pane_, or in a _New window_.

- By default, files will open in the current tab.
- Use modifier keys to override this setting.
- Modal window width can be adjusted (on desktop) via [Style Settings](https://github.com/chrisgurney/obsidian-note-toolbar/wiki/Style-Settings-plugin-support/).

### Item Group

An `Item Group` type allows you to directly embed a toolbar within another toolbar.

Example:

- Say Toolbar 1 has these items: `A` `B` `C`, and Toolbar 2 has these items: `D` `E`
- Add an Item Group type item to the end of Toolbar 2 that's just a reference to Toolbar 1's items: Now Toolbar 2 has these items: `D` `E` `A` `B` `C`

Notes:

- Styling of the "parent" toolbar is maintained. e.g., Toolbar 2 will continue to be styled and positioned per Toolbar 2's settings.
- Only one level of toolbar is embedded, in an effort to prevent recursion and maintain performance.
- The icon, label, and tooltip fields are disabled as they don't do anything for item groups.
- [Variables](https://github.com/chrisgurney/obsidian-note-toolbar/wiki/Variables) used in toolbar items in the embedded toolbar resolve based on the props/values in the current note.

### Item Menu

After selecting `Item Menu`, select an existing toolbar to add as a drop-down menu to your toolbar.

<img src="https://github.com/chrisgurney/obsidian-note-toolbar/blob/master/docs/images/example_item_menu.png" title="Example of using a variable in a URI" width="800"/>

> [!note]
> For icons to appear in menus, Obsidian's native menus option must be _disabled_: **Obsidian Settings → Appearance → Native Menus**

### JS Engine

If the JS Engine plugin is installed _and enabled_, after selecting `JS Engine` you can configure an item to execute JavaScript via [[JS Engine]].

### Templater

If the Templater plugin is installed _and enabled_, after selecting `Templater` you can configure an item to insert templates, create new notes from templates, and execute [[Templater]] commands.

### URI

Link to a website or any internal location using this item type.

- Web links are opened in Obsidian's Web Viewer, if this core plugin is enabled; if it's not, the system's default browser will be used instead.
- Help on generating URIs for commands: [[How to get a URI with Advanced URI]]

Clicking on the gear (⚙️) icon opens advanced options:

#### Where to open

Choose where to open URIs that are external links (i.e., web page URLs): _Default_ (current tab), in a _Modal_, _New tab_, _Split pane_, or in a _New window_. Obsidian's [Web Viewer ↗](https://help.obsidian.md/plugins/web-viewer) must be enabled. 

- If Web Viewer is not enabled (or on mobile where it's not available), the link will open in the system's default browser (outside of Obsidian).
- If Web Viewer is enabled and _not_ set to _Open external links_, Note Toolbar will still use it for the non-default view types.
- Use modifier keys to override this setting.
- Modal window width can be adjusted (on desktop) via [Style Settings](https://github.com/chrisgurney/obsidian-note-toolbar/wiki/Style-Settings-plugin-support/).

#### Variables

[[Variables]] let you substitute values like properties into URIs, which can include internal link to files within your vault.

<img src="https://github.com/chrisgurney/obsidian-note-toolbar/assets/17337703/4175144b-558b-4c9c-b306-fdb8ea70c80e" title="Example of using a variable in a URI" width="400"/>

## Add toolbar decoration

Add via the icons in the lower left of the item list:

### Break

Adds a line break, which forces the toolbar to be displayed over multiple lines.

Notes:
- Visibility can be set to desktop/mobile/both.
- Breaks are displayed as separators within menus.
- If you use the `nowrap` style (on mobile) you will not see line breaks.

### Separator

Adds a small vertical line between toolbar items. This allows you to visually group items in the toolbar depending on their function, for example.

Notes:
- Visibility can be set to desktop/mobile/both.
- Separators can be styled via [Style Settings](https://github.com/chrisgurney/obsidian-note-toolbar/wiki/Style-Settings-plugin-support).

### Read Next: [[Positioning toolbars]]