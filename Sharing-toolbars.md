Share toolbars with a link that you can send to other users.

Right-click on a toolbar in a note to see the Share toolbar option, or use the new "More" (...) menu in Settings when hovering over a toolbar in the toolbar list.

- When users click on the link, they're prompted for confirmation and a preview of the toolbar.
- Select either an `https://` or an `obsidian://` link.
  - `https://` links can be pasted into more places, including chats and discussion forums.
  - `obsidian://` links may have to be copied and pasted first. They can be pasted straight into a browser's address bar, or linked from an Obsidian note.

Notes:

- How items are exported:
  - The toolbar's name and styles are retained.
  - Tooltips become comments, if they aren't used as a fallback for the link's text (missing a label).
  - Command items are flagged if the recipient does not have the plugin installed _and_ enabled, with a link to the plugin's Community Plugins page.
  - Menu items are shared using their names (versus their IDs), to give the recipient more context as to what the menu was for.
  - Watch [this page](https://github.com/chrisgurney/obsidian-note-toolbar/wiki/Importing-and-exporting) for detailed docs.
- A warning message is displayed if the share link exceeds 2,048 characters (i.e., for larger toolbars), which some browsers apparently don't support; Chrome and Safari seem fine though.
- Note that when pasting long https:// links directly into Obsidian, the editor seems to divide the link into clickable parts (of 512 characters each). You'll have to put the URL in a markdown link, in order to make it clickable.