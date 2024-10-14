Share toolbars with a link that you can send to other users.

Right-click on a toolbar and select the _Share_ option, or use the new "More" (...) menu in Settings when hovering over a toolbar in the toolbar list.

> [!tip]
> If you prefer, you can also [[copy a toolbar as a callout|Creating callouts from toolbars]] and share those with other users. Just review the _Copy as callout_ settings prior to sharing.

<img src="https://github.com/user-attachments/assets/a1d59acb-729c-4017-83d9-99985a920cf9" width="700"/>

## Share options

### Use Obsidian URI

Toggle this option to change the link to either an `https://` or an `obsidian://` link.
- `https://` links can be pasted into more places, including chats and discussion forums.
- `obsidian://` links may have to be copied and pasted first. They can be pasted straight into a browser's address bar, or linked from an Obsidian note.

## How sharing works

Toolbars are shared as Note Toolbar Callouts, encoded in the link.

See how Note Toolbar [[copies to callouts|creating callouts from toolbars]], but there are minor differences when sharing as a link:

- Menu items are shared using their names (versus their IDs), to give the recipient more context as to what the menu was for.
- A warning message is displayed if the share link exceeds 2,048 characters (i.e., for larger toolbars), which some browsers apparently don't support; Chrome and Safari seem fine though.
- Note: When pasting long `https://` links directly into Obsidian, the editor seems to divide the link into clickable parts (of 512 characters each). You'll have to put the URL in a markdown link, in order to make it clickable.

## What the recipient sees when clicking on a link

When users click on the link, they're prompted for confirmation and a preview of the toolbar.

Once confirmed:

- The toolbar's settings window will appear.
- Command items are highlighted if the recipient does not already have the plugin installed _and_ enabled.
  - If the command looks valid, a link will be shown link to the plugin's Community Plugins page, so the recipient can review and install/enable it if they so choose.
- Other items may be highlighted if they're invalid.

_The toolbar will still need to be mapped, or its name added to a Note Toolbar property, in order to display the toolbar in their notes._

## Settings

Several settings, under the `Save as callout` section, let you customize the output, and optimize callouts for sharing with other users:

- **Include icons**: Add icon placeholders to callouts. (Example: :LiHome:) The Iconize plugin must be installed and enabled to see icons. If disabled, tooltips will be used if labels are not set. Icons can be imported by other users.
- **Replace variables**: Any variables used in the toolbar will be replaced with values from the note you're currently viewing. Example: `{{note_title}}` → My Note
- **Use IDs in menu items**: This ensures menu items still work for you if the menu toolbar's renamed. If you want to share callouts, turn this off, and the toolbar's name will be used instead.
- **Use data elements**: Data elements allow toolbars opened in new windows to still work. If disabled, Note Toolbar URIs will be used instead of data elements, and also provide cleaner-looking markdown.

### Read Next: [[Note Toolbar URIs]]