Once the plugin is installed, in Obsidian go to: _Settings... > Note Toolbar_ and click _+ New toolbar_.

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/settings_edit_toolbar.png" title="Edit Toolbar dialog, showing name, items, styles, and a delete button" width="800"/>

## Name

Give your toolbar a name. This name will be used from your note properties, or when mapping folders (see below).

## Items

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/settings_edit_toolbar_item.png" title="Edit Toolbar Item form, showing label, tooltip, link, and a visibility toggles for desktop and mobile" width="800"/>

Add each item to your toolbar:

| Setting | What it does |
| --- | --- |
| Icon | (Optional) Choose an icon to use. If a label is also set, the icon will be displayed to the left of the label. |
| Label | (Optional) Set text to use for this item; if left blank, the icon will be used. |
| Tooltip | (Optional) Displayed on hovering over the item on the toolbar. Nothing is displayed if this is not set. |
| Command, File, or URI | Select the type of item this is. **Command**: Search for a command to execute. **File**: Link to a file in your vault, specifying the folder and file extension. **URI**: A website URL, or plugin URI. Can also be the name of the note (without the `[[` and `]]` brackets). |
| Hide on mobile | Enable this to simplify your experience on mobile due to limited screen real-estate, or for items that just don't work on mobile (e.g., [[Shell Commands]]). |
| Hide on desktop | If you have items you prefer not to see on desktop. |

### URL or note

Toolbar items can link to notes, or URLs (linking to internal or external locations). See [[Examples]] for directions on how to generate URLs.

#### Variables

The following variables are supported, which are substituted on click:

| Variable | What it is |
| --- | --- |
| `{{note_title}}` | The name of the current note, without the file extension. |
| `{{prop_NAME}}` | Property in the current note with the given name. e.g., if you have a property called "date" use `{{prop_date}}` Notes:  If the property does not exist, the variable will be blank. List properties become comma-separated lists. |

Variable values are [encoded](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/encodeURIComponent) for safety, if your link is determined to be a URL (e.g., `protocol://...`, `localhost:8080`).

[Let me know](https://github.com/chrisgurney/obsidian-note-toolbar/discussions) if you have ideas for variables you would like to see added.

## Styles

Styles define how the toolbar will look (and behave).

Add them to the _Defaults_ section. In the _Mobile_ section, you can add equivalent styles that allow you to override these defaults, on mobile.

In the example below, on mobile the toolbar will _not_ have a border, and _not_ be sticky, but the items will stay as right aligned.  

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/styles_settings.png" title="Styles settings example showing how default styles can be overridden" width="800"/>

### How styles are applied

| Style | Example/Clarification |
| --- | --- |
| border | <img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/style_border_even.png" width="600"/> |
| no border | <img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/style_noborder.png" width="600"/><br/>Simply remove the `border` style if you don't want a border; use `no border` if you don't want a border on mobile. |
| center items | <img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/style_center.png" width="600"/> |
| evenly space items | <img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/style_border_even.png" width="600"/> |
| left align items | <img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/style_left.png" width="600"/><br/>This is the default alignment; use this if you want left alignment on mobile. |
| right align items | <img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/style_right.png" width="600"/> |
| float left | Floats the toolbar left of nearby content. Works best with [Note Toolbar Callouts](https://github.com/chrisgurney/obsidian-note-toolbar/wiki/Note-Toolbar-Callouts). |
| float right | Floats the toolbar right of nearby content. Works best with [Note Toolbar Callouts](https://github.com/chrisgurney/obsidian-note-toolbar/wiki/Note-Toolbar-Callouts). |
| no float | |
| sticky | Sticks toolbar to top on scroll. |
| not sticky | Simply remove the `sticky` style if you don't it to stick; use `not sticky` if you don't want it to stick on mobile. |

_Notes on precedence:_
- Styles are applied in the order you add them in settings. Per how CSS works, styles later in the lists take precedence.
- In case it helps, styles are defined alphabetically in [styles.css](https://github.com/chrisgurney/obsidian-note-toolbar/blob/master/styles.css) (with the exception of float being at the top).

### Next: [[Defining where to show toolbars]]