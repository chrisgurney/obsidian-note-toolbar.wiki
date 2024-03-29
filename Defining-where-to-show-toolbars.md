Tell the plugin which notes to display toolbars on, in one of two ways: based on a property, or based on the folder the note is in.

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/settings_rules.png" title="Rules section of the settings, defining where to show the toolbar" width="800"/>

## Note property

Set the `notetoolbar` property on your note with the name of the toolbar you want to display.

Change what property to use by looking at by changing the `Property` setting.

If you prefer not to use properties, try Folder Mappings.

## Folder Mappings

Specify the folders you want your toolbars to appear on.

For example, if your daily notes are all in the same root folder, just specify that folder and map it to your "Daily Notes" toolbar, and it will appear on all existing, and new daily notes.

_Notes on precedence_:
- Notes are matched to folders starting from the top of the list.
- If you have a property on a given note, it will override the folder mapping.

### Next: [[Note Toolbar Callouts]]