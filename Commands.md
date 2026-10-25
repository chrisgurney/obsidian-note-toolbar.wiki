Note Toolbar includes a few helpful commands, accessible via Obsidian's command palette.

> [!tip]
> Assign a keyboard shortcut to any of these commands in Obsidian, via **Settings → Hotkeys**, or add them to any toolbar directly. To execute them from [[Note Toolbar Callouts]], use [[Note Toolbar URIs]].

> [!tip]
> From the [Obsidian CLI ↗](https://help.obsidian.md/cli) (available in Obsidian 1.12 or later):
> - get a list of Note Toolbar's commands: `obsidian commands filter=note-toolbar`
> - then use an ID to execute: `obsidian command id=note-toolbar:open-gallery`

## Available commands

- Create a toolbar
  - [Create toolbar](#create-a-toolbar)
  - [Use toolbar](#use-toolbar)
- Commands for items and toolbars
  - [Use specific items, or open specific toolbars](#Commands-for-items-and-toolbars)
= Keyboard accessibility
  - [Set keyboard focus in the toolbar](#Focus)
  - [Set keyboard focus in the text toolbars](#Focus-in-text-toolbar)
- Quick tools and toolbar access
  - [Search and use all of your items](#Quick-tools)
  - [Search and use items in the current toolbar](#Quick-tools-for-current-toolbar)
  - [Search your toolbars](#Quick-toolbars)
- Note Toolbar Callout helpers
  - [Copy callout item for command](#Copy-callout-item-for-command)
  - [Copy URI for command](#Copy-URI-for-command)
  - [Lock/Unlock Note Toolbar Callouts (to prevent editing)](#Lockunlock-Note-Toolbar-Callouts)
- Properties helpers
  - [Show/Hide note Properties](#Toggle-properties)
- Other helpers
  - [Show/Hide Base toolbars](#Toggle-Base-toolbars)
- Help + Settings
  - [Open Help](#open-help)
  - [Open Gallery](#open-gallery)
  - [Open plugin settings](#Plugin-settings)
  - [Open toolbar settings](#Toolbar-settings)
  - [Open display rules](#Open-display-rules)

## Create a toolbar

### `Create toolbar`

> Available in `v1.34.11+`

Opens settings to create a new toolbar, and provides an option to display it on the current note (via the property).

### `Use toolbar`

> Available in `v1.34.20+`

Select a toolbar to use in the current note (via the property).

## Commands for items and toolbars

Add a command for any toolbar you would like to open (in a [[Quick Tools]] window) or for any item you would like to execute.

### Open a toolbar

For toolbars, toggle the **Add toolbar command** setting in the toolbar's settings to enable the command:

<img width="600" alt="Toolbar command settings" src="https://github.com/user-attachments/assets/238057e1-c46c-4308-bb18-483f306b813e" />

Once enabled, quickly get to the hotkeys window, and choose how to open the toolbar (as a menu, toolbar, or in a Quick Tools window). _Available in `v1.27+`_

### Use an item

For items, use the item action menu to add the command:

<img src="https://github.com/user-attachments/assets/ddcf0e37-c5ec-4f66-bdc9-71979e8ae92f" width="600"/>

### Notes

- Hotkeys assigned to toolbar or item commands will show in the toolbar and item lists in settings respectively, in item tooltips, and in menus. (Only the first mapped hotkey is shown.)
- For items:
  - If the label and tooltip are empty, you won't be able to add the item, or it will be removed.
  - If the label uses variables or expressions, the tooltip will be used instead; if the tooltip's empty, or also has variables, the command won't be able to be added.
- Commands for items with the same name will be created, so be aware that you may end up with two commands that look like duplicates, but actually execute two different items.

## Keyboard accessibility

### `Focus`

Puts keyboard focus within the toolbar. You can then navigate between items using the arrow keys, and click using `enter` or `spacebar`.

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/demo_focus_command.gif?raw=1" alt="Demo of the focus command, which allows keyboard navigation within the toolbar" width="700"/>

> [!tip]
> Open File items via keyboard in various views, but only if these hotkeys are not already mapped in Obsidian's settings:
> - in a new tab via `cmd` (macOS) / `ctrl` (Windows/Linux) and `enter`; or
> - in a split view via `cmd+option` (macOS) / `ctrl+alt` (Windows/Linux) and `enter`

### `Focus in text toolbar`

Puts keyboard focus in the toolbar that appears when text is selected, if configured under **Toolbars within the app → Selected text**.

> [!TIP]
> If the toolbar is not already displayed, this command will show the text toolbar at the current cursor position, and place focus in it. This provides a convenient way to access frequently-used tools.

## Quick tools and toolbar access

### `Open: YOURTOOLBARNAME`

For fast access to a specific toolbar, open any toolbar's settings, and enable **Add toolbar command**.

A new command will be added (`Note Toolbar: Open: YOURTOOLBARNAME`) that will let you open that toolbar in a [[Quick Tools]] window.

> [!tip
> Next, assign a hot key to that command for convenient access to that toolbar.

### `Quick tools`

Opens a [[Quick Tools]] window with **all** of your tools across all of your toolbars. Select an item and it will use it as if you triggered it from the toolbar.

### `Quick tools (for current toolbar)`

Opens a [[Quick Tools]] window that shows the items in the toolbar associated with the current note.

> [!tip]
> On mobile, consider adding this command to the editor toolbar: _Settings → Toolbar → scroll to the bottom of Manage toolbar options → Add global command_

<img src="https://github.com/user-attachments/assets/6a801ce2-62a8-4930-a880-e1f36f5ee3b7" width="600"/>

### `Quick toolbars`

Opens a [[Quick Tools]] window with all of your toolbars. Select a toolbar and it will open a window with the tools in just that toolbar.

<img src="https://github.com/chrisgurney/obsidian-note-toolbar/blob/master/docs/images/demo_quick_tools.gif?raw=1" width="700" alt="Demo of the Quick Toolbars and Quick Tools commands"/>

Read more about how it works in [[Quick Tools]].

## Note Toolbar Callout helpers

### `Copy callout item for command`

Lets you select a command, and then copies a Note Toolbar Callout line to the clipboard. Example output:

```markdown
[]()<data data-ntb-command="workspace:toggle-pin"/> <!-- Toggle pin -->
```

...then all you need to do is choose what the item should look like in the link's text ([]).

### `Copy URI for command`

Lets you select a command and then copies its URI to the clipboard. Example output:

```markdown
obsidian://note-toolbar?command=workspace:toggle-pin
```

### `Lock/Unlock Note Toolbar Callouts`

> Available in `v1.25+`

Toggles the **Other → Lock Note Toolbar Callouts** setting on and off, which prevents edits to [Note Toolbar Callouts](https://github.com/chrisgurney/obsidian-note-toolbar/wiki/Note-Toolbar-Callouts) when you click/tap on anything other than a toolbar item.

## Properties helpers

### `Toggle Properties`

Completely expands/collapses the Properties section. _Works great when added to a toolbar!_

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/demo_properties_buttons.gif" title="Demo of the Toggle Properties command, and the new button style" width="700"/>

Notes:
- When expanding Properties, the command also completely unfolds the Properties heading (by emulating a click on it).
- Closed properties seem to stay maintained if operating within the same tab. Opening a new tab requires the close to be run again.
  - Note that vanilla Obsidian remembers your fold preference on save (which includes Properties), though this only seems to work in Reading/Preview mode (as of Obsidian v1.5.12).

### `Fold Properties`

Folds the Properties section closed.

> [!tip]
> Use the `Note Toolbar: Show Properties` command to _unfold_ the Properties heading.

### `Hide Properties`

Completely hides the Properties section from view.

### `Show Properties`

Shows (if hidden) and expands/unfolds the Properties heading, if it's closed.

## Other helpers

### `Toggle Base toolbars`

> Available in `v1.26+`

Show/Hide the toolbar above Bases, including embedded Bases.

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/demo_toggle_base_tbar.gif" width="600"/>

## Help + Settings

### `Open Help`

Opens Note Toolbar's help view.

### `Open Gallery`

Opens Note Toolbar's [[Gallery]].

### `Plugin settings`

Opens the main plugin configuration.

### `Toolbar settings`

Opens the settings for the toolbar on the present note, if there is one.

> [!tip]
> You can also right-click anywhere on a (non-callout) toolbar to edit the toolbar, or for access to settings.

### `Open display rules`

> Available in `v1.35+`

Opens the _Toolbar display rules_ window. See: [[Defining where to show toolbars]]

---

### Read next: [[Accessibility]]