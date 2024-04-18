Once the plugin is [installed](https://github.com/chrisgurney/obsidian-note-toolbar?tab=readme-ov-file#installation), in Obsidian go to: _Settings... > Note Toolbar_ and click _+ New toolbar_.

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

## Link Types

### Commands

After selecting `Commmand`, search for the command to execute when the toolbar item is clicked.

### Files

After selecting `File`, specify a path to any file within your vault, with the folder and the file extension (e.g., `.md`). You can link to any file, including PDFs and images.

### URIs

URIs, which include URLs, can link to a website or any internal location.

Help on generating URIs for commands: [[How to get a URI with Advanced URI]]

#### Variables

The following variables are supported within URIs/URLs, which are substituted on click:

| Variable | What it is |
| --- | --- |
| `{{note_title}}` | The name of the current note, without the file extension. |
| `{{prop_NAME}}` | Property in the current note with the given name. e.g., if you have a property called "date" use `{{prop_date}}` Notes:  If the property does not exist, the variable will be blank. List properties become comma-separated lists. |

Variable values are [encoded](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/encodeURIComponent) for safety, if your link is determined to be a URL (e.g., `protocol://...`, `localhost:8080`).

[Let me know](https://github.com/chrisgurney/obsidian-note-toolbar/discussions) if you have ideas for variables you would like to see added.

## Positioning

Choose the position of the toolbar:

- `Below Properties` = Places the toolbar below the note's Properties.
  - If there are no Properties, the toolbar is placed where the properties would be (below your note's title, if they're configured to show).
  - Use this position, in combination with the "sticky" style (in Editing/Source mode), to stick the toolbar to the top of the editor view on scroll.
- `Top (fixed)` = Fixes the toolbar to the top of the tab, regardless of scroll position.

### Next: [[Styling toolbars]]