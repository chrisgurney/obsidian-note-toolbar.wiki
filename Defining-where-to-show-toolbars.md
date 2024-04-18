Tell the plugin which notes to display toolbars on, in one of two ways: based on a property, or based on the folder the note is in.

_For positioning of a toolbar within a note, read about the [[Position|Creating toolbars#Position]] setting._

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/settings_rules.png" title="Rules section of the settings, defining where to show the toolbar" width="800"/>

## Property

Set the `notetoolbar` property on any note with the name of the toolbar you want to display.

Change what property to use by looking at by changing the `Property` setting.

If you prefer not to use properties, try Folder Mappings.

## Folder mappings

Use the folder the note lives in to determine what toolbar should appear.

For example, if your daily notes are all in the same parent folder, just specify that folder and map it to your "Daily Notes" toolbar, and it will appear on all existing, and new daily notes.

For notes in the root of your vault, you have to use the name of the note (for now).

_Notes on precedence_:
- Notes are matched to folders starting from the top of the list.
- If you have a property on a given note, it will override the folder mapping.

### Next: [[Note Toolbar Callouts]]