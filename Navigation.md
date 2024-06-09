Create a global navigation toolbar by using the `*` folder mapping to get a default toolbar to appear across your vault, or make more specific toolbars for navigating across collections of notes.

> 💡 Tip: Put the mapping for `*` at the bottom of your [[Folder Mappings|Defining-where-to-show-toolbars#folder-mappings]] in order to make sure more specific folder mappings take precedence.

## Item examples

Note Toolbar lets you link to the names of existing notes, so as an idea you can use it to setup a navigation menu to link to:

| Where | How |
| --- | --- |
| _Home_ note | Simply type in the name of your home note in a `URI` link, or specify the file in a `File` link. |
| _Today_'s daily note (and Next/Previous daily notes) | See [[Daily Notes]]. | 
| _Bookmarks_ | See [[Bookmarks]] on how to open the Bookmarks panel. |
| Parent note | If you have a note property that links to a parent note, you can use a link variable to link to it. For example, if I have a property called _Up_ I can link to it in a `URI` link with `{{prop_up}}`. |
| New tab | `New tab` command |
| Create new note | `Create new note` command |
| Close current tab | `Close current tab` command |
| Go to next tab | `Go to next tab` command |
| Go to previous tab | `Go to previous tab` command |

...or use it for common tasks, such as:

| Task | How |
| --- | --- |
| Creating new notes | Create a `Command` link that just uses the `Create new note` command. |

## Need help? 🛟

If you're having an issue with a particular plugin, please refer to their help documentation.

Otherwise, [ask a question](https://github.com/chrisgurney/obsidian-note-toolbar/discussions) or [request a feature](https://github.com/chrisgurney/obsidian-note-toolbar/discussions/categories/ideas)! If you run into something that looks like a bug, please [log an issue](https://github.com/chrisgurney/obsidian-note-toolbar/issues).

### Back to: [[Examples]]