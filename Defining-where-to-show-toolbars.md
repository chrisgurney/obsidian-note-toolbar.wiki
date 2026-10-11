**Toolbar display rules** tell the plugin which files to display toolbars on, in this order: 

1. based on a property;
2. based on a rule (such as the folder the file is in); or
3. by default, if no other rules apply.

Toolbars can also be used in Obsidian's menus, the new tab view, and when text is selected. See: [[Toolbars within the app]].

> [!note]
> For positioning of a toolbar within a note, read about [[Positioning toolbars]].

## Property

Set the `notetoolbar` property on any note with the name of the toolbar you want to display. Set that note's property to `none` to not display a toolbar at all for that note.

Change the name of the property to use by by changing the `Property` setting. This property always overrides any other rules, such as for folders.

> [!tip]
> While a note is open, right-click on a toolbar (long-press on mobile) and select **Swap toolbar...** to swap the current toolbar with another you can choose, or use the `Use toolbar` command.

If you don't use properties, or prefer not to use them, read on to learn about Rules (available in `v1.35+`) or Folder Mappings (`1.34 and earlier`).

## Default toolbar

A **Default toolbar** is displayed on all notes, unless a property or other rule is satisfied (i.e., they take precedence over the default toolbar).

- You will be asked after creating your first toolbar if you wish to set it as the Default.
- Using a folder mapping or `folder path` rule of `*` will do the same thing.
- To show toolbars in other file types, see: [Show toolbars in other files](#Show-toolbars-in-other-files).

> [!tip]
> In `v1.35` or later: To create an even more specific set of conditions as to when a default toolbar appears, create a rule at the bottom of your list with `folder path is *`.

## Rules

> Available in `v1.35` and later

Open the _Toolbar display rules_ window from settings, or with a command: `Note Toolbar: Open display rules`:

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/rules.png" width="800"/>

### Conditions

A rule consists of one or more conditions for each toolbar, including checking parts of file, folder, or tag names:

| Compare...   | using...          | with these options / notes... |
|--------------|-------------------|-------------------------------|
| editor mode | is • is not | ...`editing` or `reading` |
| file name | contains • does not contain • starts with • ends with • is • is not | |
| file type | is • is not | ...any of the [[file types]] supported by Note Toolbar, including manually entered types (e.g., `excalidraw`) |
| folder path | contains • does not contain • starts with • ends with • is • is not | Use a _folder path_ of `/` for files in the root folder, and `*` for _all_ files. |
| platform | is • is not | ...`desktop`, `mobile`, `phone`, or `tablet` |
| tags | contains • does not contain • is empty • is not empty | |
| _any property_ | exists • does not exist • is empty • is not empty • contains • does not contain | For checkbox properties, use _contains_ `true` or `false` |

### About precedence

The order in which rules are listed here matters:

- Files are matched to rules starting from the top of the list.
- If you have a property on a given note, it will override the rule.

Drag a rule up or down to change where it is in the list.

### Notes

- The Rules format replaces _Folder Mappings_ (folder mappings will be converted into Rules on plugin update).
- Create a rule for _No toolbar_ if you don't want to show a toolbar under a provided set of conditions.
- If you open the Rules window while you have a file open, the actively applied rule is highlighted.
- If any [File types](https://github.com/chrisgurney/obsidian-note-toolbar/wiki/File-types) you want to display toolbars for are not enabled, the Rules window will show an error.

## Folder mappings

> Available in `v1.34` and earlier. Replaced with Rules in `v1.35` or later.

Open the **Note Toolbar → Display rules** section to use folders your vault files live in to determine what toolbar should appear:

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/settings_rules.png" title="Rules section of the settings, defining where to show the toolbar" width="800"/>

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

## Related settings

### Show toolbars in other files

Open the **Note Toolbar → [[File types]]** settings section to add enable toolbars in audio, bases, canvases, images, PDF, videos, and more.

Notes:

- Any references to properties in variables or script expressions won't work, as these file types don't have properties.
- In all of these file types, toolbars in the `Below Properties` position are shown at the Top position instead.

### Toolbars within the app

Open the **Note Toolbar → [[Toolbars within the app]]** settings section to enable toolbars in other areas of Obsidian such as the File menu, the New tab view, the Ribbon (on phones), and when text is selected.

### Swap toolbars

While a note is open, right-click on a toolbar (long-press on mobile) to show an option to swap the toolbar with another you can then choose. Selecting an option will update the Note Toolbar property in the current note (`notetoolbar` by default).

<img src="https://github.com/user-attachments/assets/7f76705c-1b07-454c-be55-aafe29c4dba6" width="700"/>

Notes:

- Select the "Default" option to remove the property, which reverts to the default (folder) mapping.
- Note that Swap toolbars will not be available if:
  - the active file is not a note/markdown (as there's no properties to change); or
  - your Note Toolbar Property is set to `tags` (to prevent accidental deletion/overwriting of note tags).

---

### Read next: [[Ribbon]], [[Navigation bars]], or [[Toolbars within the app]]