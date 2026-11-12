I'm committed to ensuring that Note Toolbar is implemented in an accessible way. For the full accessibility statement, including what the plugin does today, how to report a barrier, and known limitations, see [ACCESSIBILITY.md](https://github.com/chrisgurney/obsidian-note-toolbar/blob/master/ACCESSIBILITY.md).

## Keyboard navigation

Note Toolbar's settings UI is designed to be fully keyboard navigable.

For toolbars, use the `Note Toolbar: Focus` command ([[Commands]]) to put keyboard focus within the toolbar itself. You can then navigate between items using the arrow keys, and click using `enter` or `spacebar`.

For the text toolbar (the toolbar that appears when text is selected), use the [`Note Toolbar: Focus in text toolbar`](https://github.com/chrisgurney/obsidian-note-toolbar/wiki/Commands#Focus-in-text-toolbar) command. If the toolbar is not already displayed, the command shows it at the current cursor position and places focus in it.

>[!tip]
> You can assign a keyboard shortcut to this command in Obsidian: **Settings → Hotkeys**.

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/demo_focus_command.gif" title="Demo of the focus command, which allows keyboard navigation within the toolbar" width="700"/>

## Colors

Toolbar items use Obsidian's color variables. If you require higher contrast, use a theme, the [[Style Settings plugin|Style Settings Plugin Support]], or a snippet that sets these CSS variables with higher-contrasting colors:

- item background color (on hover): `--cg-nt-item-bg-color-hover`
- item text color: `--cg-nt-item-text-color`
- item text color (on hover): `--cg-nt-item-text-color-hover`
- toolbar background color: `--cg-nt-tbar-bg-color` 

## For screen readers

Setting tooltips for your toolbar items will set the `aria-label` attribute for each item in the list. Tooltips are set when you [[Creating toolbar items|create a toolbar item]].

Items with no tooltip and no visible label still get a name: the fallbacks are the item's label, the command or destination name, and finally the icon name, so icon-only items are announced even when they have no tooltip. Items that are currently unavailable are announced as disabled.

## Known limitations

- Tab stays within a toolbar: pressing Tab moves between toolbar items rather than leaving the toolbar. In reading mode, press `escape` to exit the toolbar; in editing mode, use the mouse or touch to move focus elsewhere.

## How can I improve?

If you spot any issues or identify any improvements that would make this plugin (including its settings windows) more accessible, please [log an issue](https://github.com/chrisgurney/obsidian-note-toolbar/issues/new?template=bug_report.md). If you don't have a GitHub account, use the [Feedback form](https://forms.gle/sa75KNAQiWTtAY4P8) instead.

---

### Read next: [[Gallery]]
