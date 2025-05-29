The **Display rules** section tells the plugin which notes to display toolbars on, in one of two ways: 

- based on a property; or 
- based on the folder the note is in.

You can also choose a toolbar to show on the _New tab_ view.

>[!note]
> For positioning of a toolbar within a note, read about [[Positioning toolbars]].

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/settings_rules.png" title="Rules section of the settings, defining where to show the toolbar" width="800"/>

## Property

Set the `notetoolbar` property on any note with the name of the toolbar you want to display. Set that note's property to `none` to not display a toolbar at all for that note.

Change the name of the property to use by by changing the `Property` setting.

>[!tip]
> While a note is open, right-click on a toolbar (long-press on mobile) and select **Swap toolbar...*** to swap the current toolbar with another you can choose.

If you prefer not to use properties, try Folder Mappings. (This property always overrides folder mappings.)

## Folder mappings

Use the folder the note lives in to determine what toolbar should appear.

For example, if your daily notes are all in the same parent folder, just specify that folder and map it to your "Daily Notes" toolbar, and it will appear on all existing, and new daily notes.

### Special folder mappings

| Folder | What it does |
| --- | --- |
| `/` | Maps toolbars for notes that _just_ live in the root folder. |
| `*` | Applies toolbars for _all_ of your notes (note that you can still override this with more specific folder mappings or the property). |

> [!tip]
> Map a toolbar to `*` at the bottom of your Folder Mappings, to create a "fall-back" toolbar that shows when no other toolbars are set for your note.

### About precedence

The order in which mappings are listed here matters:

- Notes are matched to folders starting from the top of the list.
- If you have a property on a given note, it will override the folder mapping.

Drag a mapping up or down to change where it is in the list.

## Show toolbars in other files and views

Open the **Show toolbars in other views** heading to add mapped toolbars to audio, images, PDF, and video files, as well as canvases, the File menu, and the New tab view.

Notes:

- Any references to properties in variables or script expressions won't work, as these file types don't have properties.
- In all of these file types, toolbars in the `Below Properties` position are shown at the Top position instead.
- New tab view option: Supports the [Home Tab ↗](https://github.com/olrenso/obsidian-home-tab) and [Beautitab ↗](https://github.com/andrewmcgivery/obsidian-beautitab) plugins.

### Show toolbar in other files and views → File menu

When the **File menu** setting is enabled (under _Show toolbar in other files and views → File menu_), when right-clicking on an internal link, the toolbar for the linked note is accessible in Obsidian's File menu.

This allows you to execute actions on linked notes, such as updating their properties, without actually opening them.

<img src="https://github.com/user-attachments/assets/2066c677-128a-466f-bb99-d4a508f14630" width="600"/>

Notes:

- Commands are executed by temporarily opening the linked file in a sidebar, executing the command, then closing the sidebar, so you will see a flicker. _Note that I haven't tested this with longer commands/scripts, so I'm not sure how that might work._
- On desktop, the items are within a sub-menu that shows the toolbar's name (next to Note Toolbar's icon). On mobile, the items are added directly to the menu.
- Toolbars are _not_ shown in the File menu for the active file.

## Swap toolbars

While a note is open, right-click on a toolbar (long-press on mobile) to show an option to swap the toolbar with another you can then choose.

<img src="https://github.com/user-attachments/assets/7f76705c-1b07-454c-be55-aafe29c4dba6" width="700"/>

Notes:

- Selecting an option will override the default mapping for the toolbar by updating the Note Toolbar property/frontmatter in the current note (`notetoolbar` by default).
- Select the "Default" option to remove the property, which reverts to the default (folder) mapping.
- Note that Swap toolbars will not be available if:
  - the active file is not a note/markdown (as there's no properties to change); or
  - your Note Toolbar Property is set to `tags` (to prevent accidental deletion/overwriting of note tags).

---

### Read next: [[Note Toolbar Callouts]]