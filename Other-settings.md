This page covers features and settings that aren't categorized elsewhere. 

## Show toolbar in other files and views → File menu

When the **Show toolbar for the linked note in the File menu** setting is enabled (under _Note Toolbar settings → Other_), when right-clicking on an internal link, the toolbar for the linked note is accessible in Obsidian's File menu.

This allows you to execute actions on linked notes, such as updating their properties, without actually opening them.

<img src="https://github.com/user-attachments/assets/2066c677-128a-466f-bb99-d4a508f14630" width="600"/>

Notes:

- Commands are executed by temporarily opening the linked file in a sidebar, executing the command, then closing the sidebar, so you will see a flicker. _Note that I haven't tested this with longer commands/scripts, so I'm not sure how that might work._
- On desktop, the items are within a sub-menu that shows the toolbar's name (next to Note Toolbar's icon). On mobile, the items are added directly to the menu.
- Toolbars are _not_ shown in the File menu for the active file.

### Read Next: [[Note Toolbar URIs]]