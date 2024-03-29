As the maintainer I'm committed to ensuring that Note Toolbar is implemented in an accessible way.

- Note Toolbar's settings UI is fully keyboard navigable.
- Use the command: `Note Toolbar: Focus` to put keyboard focus within the toolbar. You can then navigate between items using the arrow keys, and click using `enter` or `spacebar`.
  - Assign a keyboard shortcut to this command in Obsidian: `Settings > Hotkeys`.
<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/focus_command.gif" title="Demo of the focus command, which allows keyboard navigation within the toolbar" width="800"/>

- Toolbar items use Obsidian's color variables. If you require higher contrast, use a theme or a snippet that sets these CSS variables with higher-contrasting colors:
  - item text: `--metadata-label-text-color`
  - background: `--callout-content-background` 
- Setting tooltips for your toolbar items will set the `aria-label` attribute for each item in the list.

If you spot any issues or identify any improvements that would make this plugin (including its settings windows) more accessible, please [log an issue](https://github.com/chrisgurney/obsidian-note-toolbar/issues/new?template=bug_report.md).

### Next: [[Toolbar Examples|Examples]]