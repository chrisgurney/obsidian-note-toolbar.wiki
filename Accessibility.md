Note Toolbar is committed to ensuring that it's implemented in an accessible way.

- Use the command: `Note Toolbar: Focus` to put keyboard focus within the toolbar. You can then navigate between items using the arrow keys, and click using `enter` or `spacebar`.
- Toolbar items use Obsidian's color variables as used in the Properties panel (defined by `var(--metadata-label-text-color)`) on top of `var(--callout-content-background)`. If you require higher contrast, use a theme or a snippet that adjust that uses higher contrasting colors.
- If you set tooltips on your toolbar items, they're set in the `aria-label` attribute for each item in the list.

If you spot any issues or identify any improvements that would make this plugin (including its settings) more accessible, please [log an issue](https://github.com/chrisgurney/obsidian-note-toolbar/issues/new).