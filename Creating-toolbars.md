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

### Next: [[Styling toolbars]]