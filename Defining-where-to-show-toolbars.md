The **Display rules** section of settings tells the plugin which notes to display toolbars on: 

- based on a property;
- based on a rule (such as the folder the file is in); or
- by default, if no other rules apply.

>[!note]
> For positioning of a toolbar within a note, read about [[Positioning toolbars]].

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/settings_rules.png" title="Rules section of the settings, defining where to show the toolbar" width="800"/>


## Property

Set the `notetoolbar` property on any note with the name of the toolbar you want to display. Set that note's property to `none` to not display a toolbar at all for that note.

Change the name of the property to use by by changing the `Property` setting.

>[!tip]
> While a note is open, right-click on a toolbar (long-press on mobile) and select **Swap toolbar...*** to swap the current toolbar with another you can choose.

If you don't use properties, or prefer not to use them, try Rules (available in `v1.35+`) or Folder Mappings (`1.34 and earlier`). (This property always overrides any rules such as for folders.)

## Default toolbar

A **Default toolbar** is displayed on all notes, unless a [Property](#Property) or [Folder mapping](#Folder-mappings) rule is satisfied (i.e., they take precedence over the default toolbar).

- You will be asked after creating your first toolbar if you wish to set it as the Default.
- Using a [Folder mapping](#Folder-mappings) of `*` will do the same thing.
- To show toolbars in other file types, see [Show toolbars in other files](#Show-toolbars-in-other-files).

## Folder mappings (`v1.34 and earlier`)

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

## Other settings

### Show toolbars in other files

Open the [[File types]] heading to add mapped toolbars to audio, bases, images, PDF, and video files, as well as canvases.

Notes:

- Any references to properties in variables or script expressions won't work, as these file types don't have properties.
- In all of these file types, toolbars in the `Below Properties` position are shown at the Top position instead.

### Toolbars within the app

See [[Toolbars within the app]] to access toolbars from other areas of Obsidian such as the File menu, the New tab view, the Ribbon (on phones), and when text is selected.

### Swap toolbars

While a note is open, right-click on a toolbar (long-press on mobile) to show an option to swap the toolbar with another you can then choose.

<img src="https://github.com/user-attachments/assets/7f76705c-1b07-454c-be55-aafe29c4dba6" width="700"/>

Notes:

- Selecting an option will override the default mapping for the toolbar by updating the Note Toolbar property/frontmatter in the current note (`notetoolbar` by default).
- Select the "Default" option to remove the property, which reverts to the default (folder) mapping.
- Note that Swap toolbars will not be available if:
  - the active file is not a note/markdown (as there's no properties to change); or
  - your Note Toolbar Property is set to `tags` (to prevent accidental deletion/overwriting of note tags).

---

### Read next: [[Ribbon]] or [[Toolbars within the app]]