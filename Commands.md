Note Toolbar includes a few helpful commands, accessible via Obsidian's command palette.

> 💡 Tip: Remember that you can assign a keyboard shortcut to any of these commands in Obsidian, via _Settings > Hotkeys_, and add them to any toolbar directly. Use [[Note Toolbar URIs]] to execute them from [[Note Toolbar Callouts]].

## Keyboard accessibility

### `Note Toolbar: Focus`

Puts keyboard focus within the toolbar. You can then navigate between items using the arrow keys, and click using `enter` or `spacebar`.

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/focus_command.gif" alt="Demo of the focus command, which allows keyboard navigation within the toolbar" width="800"/>

> 💡 Tip: Open File items via keyboard in various views, but only if these hotkeys are not already mapped in Obsidian's settings: in a new tab via `cmd` (macOS) / `ctrl` (Windows/Linux) and `enter`; or in a split view via `cmd+option` (macOS) / `ctrl+alt` (Windows/Linux) and `enter`

## Settings access

### `Note Toolbar: Open Plugin Settings`

Opens the main plugin configuration.

### `Note Toolbar: Open Toolbar Settings`

Opens the settings for the toolbar on the present note, if there is one.

> 💡 Tip: Right-click anywhere on a (non-callout) toolbar to edit the toolbar, or for access to settings.

## Tools access

### `Note Toolbar: Open quick tools`

Opens a window with all of your tools across all of your toolbars. Select an item and it will use it as if you triggered it from the toolbar.

### `Note Toolbar: Open quick toolbars`

Opens a window with all of your toolbars. Select a toolbar and it will open a window with the tools in just that toolbar.

<img src="https://github.com/chrisgurney/obsidian-note-toolbar/blob/master/docs/demo_quick_tools.gif?raw=1" width="800" alt="Demo of the Quick Toolbars and Quick Tools commands"/>

Read more about how it works in [[Quick Tools]].

## Properties helpers

### `Note Toolbar: Toggle Properties`

Completely expands/collapses the Properties section. _Works great when added to a toolbar!_

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/demo_properties_buttons.gif" title="Demo of the Toggle Properties command, and the new button style" width="800"/>

Notes:
- When expanding Properties, the command also completely unfolds the Properties heading (by emulating a click on it).
- Closed properties seem to stay maintained if operating within the same tab. Opening a new tab requires the close to be run again.
  - Note that vanilla Obsidian remembers your fold preference on save (which includes Properties), though this only seems to work in Reading/Preview mode (as of Obsidian v1.5.12).
- _Disclaimer:_ I'm considering feature as a bit experimental, as your mileage may vary. Getting it to work within Obsidian's boundaries took some experimentation. That said, I do believe it's an improvement over the built-in `Toggle fold properties` command.

### `Note Toolbar: Fold Properties`

Folds the Properties section closed.

> 💡 Tip: Use the `Note Toolbar: Show Properties` command to unfold the Properties heading.

### `Note Toolbar: Hide Properties`

Completely hides the Properties section from view.

### `Note Toolbar: Show Properties`

Shows (if hidden) and expands/unfolds the Properties heading, if it's closed.

### Read Next: [[Accessibility]]