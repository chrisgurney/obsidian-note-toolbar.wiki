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
| Desktop icon | Click this icon to toggle icon and label visibility on desktop, or to completely hide this item on desktop. |
| Mobile icon | Click this icon to toggle icon and label visibility on mobile (phone and tablet), or to completely hide this item on mobile. Consider hiding items that just don't work on mobile (e.g., [[Shell Commands]]). |

## Link Types

### Commands

After selecting `Commmand`, search for the command to execute when the toolbar item is clicked.

### Files

After selecting `File`, specify a path to any file within your vault, with the folder and the file extension (e.g., `.md`). You can link to any file, including PDFs and images.

### URIs

URIs, which include URLs, can link to a website or any internal location.

Help on generating URIs for commands: [[How to get a URI with Advanced URI]]

#### Variables

[[Variables]] let you substitute values like properties into URIs, which can include internal link to files within your vault.

<img src="https://github.com/chrisgurney/obsidian-note-toolbar/assets/17337703/4175144b-558b-4c9c-b306-fdb8ea70c80e" title="Example of using a variable in a URI" width="400"/>

## Position

Choose the position of the toolbar, on desktop and mobile:

- `Below Properties` = Places the toolbar below the note's Properties.
  - If there are no Properties, the toolbar is placed where the properties would be (below your note's title, if they're configured to show).
  - Use this position, in combination with the "sticky" style (in Editing/Source mode), to stick the toolbar to the top of the editor view on scroll.
- `Top (fixed)` = Fixes the toolbar to the top of the tab, regardless of scroll position.
- `Floating button: left` or `right` = Adds a button that floats over your content in the lower left or right corner of the editor. This option only appears on mobile. Make adjustments to the button with the [[Style Settings plugin|Style Settings plugin support]], including the precise position of the button. Change the icon in settings.
- `Hidden` = completely hide the toolbar on that platform. ⚠️ Tip: Use this with the nav bar for a more minimal access to your toolbars.

### Next: [[Styling toolbars]]