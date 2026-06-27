Quickly access tools and toolbars wherever you are with the [[Quick Tools commands|Commands#quick-tools-and-toolbar-access]]: `Note Toolbar: Quick tools` and `Note Toolbar: Quick toolbars`.

> [!tip]
> Map a hotkey to these commands, or add to your existing toolbars, to access all of your tools.

<img src="https://github.com/chrisgurney/obsidian-note-toolbar/blob/master/docs/images/demo_quick_tools.gif?raw=1" width="800" alt="Demo of the Quick Toolbars and Quick Tools commands"/>

## How it works

Use a [[Quick Tools command|Commands#quick-tools-and-toolbar-access]] to open one of:

### Quick Toolbars window

Use `Note Toolbar: Quick toolbars` command to open a window that lists all of your toolbars.

Select any _toolbar_ from the list and it will open a _Quick Tools_ window showing only the items in that toolbar.

- When clicking a toolbar, hold down `⌘ + shift` (on MacOS) / `ctrl + shift` (on Windows) to open the toolbar for editing, versus selecting the toolbar.

### Quick Tools window

Use the `Note Toolbar: Quick tools` command to open this window (for the current toolbar), select an _item_ and it will use it as if you triggered it from the toolbar.

- Duplicates (same label, or tooltip if there's no label, and link or command ID) are not shown in the Quick Tools list.
- Pressing `Left arrow (←)` or `Backspace` when the search field is empty will navigate back to the _Quick Toolbars_ window (if it was opened from there).
- Open File items in various views:
  - use a mouse and [modifier keys ↗](https://help.obsidian.md/User+interface/Tabs#Open+a+link) to open in a new tab, split view, or window.
  - use the keyboard to open in a new tab (`cmd` / `ctrl` + `enter`) or in a split view (`cmd+option` / `ctrl+alt` + `enter`).
- When clicking, hold down `⌘ + shift` (on MacOS) / `ctrl + shift` (on Windows) to open the item for editing, versus executing the item.
  - Note: If you edit an item that's a duplicate and change the label (or tooltip if not shown), you will create a new unique entry in the Quick Tools list.

### Notes

- Items are followed by icons to help identify File, URI, and JavaScript item types. Commands do not have icons.
- Menus are not shown in the list.
- Only items set to be visible on the current platform are shown.
- Both windows can be styled in [Style Settings](https://github.com/chrisgurney/obsidian-note-toolbar/wiki/Style-Settings-plugin-support) under _Quick Tools_.

> [!tip]
> Eliminate duplicates in the list by making sure they have the same label or tooltip.

## Mobile access

<img width="400" src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/mobile_nav_ribbon_menu.png" />

Set the ribbon icon (on phones) to open the Quick Tools window, or the Quick Toolbars window. See: [Ribbon button](Navigation-bars#ribbon-button)

---

### Read next: [[Note Toolbar Callouts]]