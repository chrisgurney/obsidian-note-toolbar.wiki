Toolbars are actually callouts! You can use a toolbar callout directly, to add a toolbar in the middle of your notes, for example. 

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/callout_demo.gif" title="Demo of a callout turning into a toolbar" width="800"/>

Note Toolbar Callouts allow for more flexibility, and using other plugins (e.g., Templater, Dataview) to generate the contents of the toolbar.

## How to use Note Toolbar Callouts

Create a toolbar anywhere in a note by creating a callout containing any list, like this:
```markdown
> [!note-toolbar]
> - [Link Menu Item](obsidian://...)
> - [[Page Menu Item]]
> - Menu Item That Won't Do Anything
```

To generate links to commands for your markdown links, see: [[How to get a URI with Advanced URI]]

### Styling

To control its appearance, optionally add metadata by adding a | and listing styles, for example:
```markdown
> [!note-toolbar|border-right-sticky]
```

Refer directly to the [styles.css](https://github.com/chrisgurney/obsidian-note-toolbar/blob/master/styles.css) for the literal style names.

## Examples

Use Note Toolbar Callouts anywhere in your notes, including in other callouts:

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/callout_examples.png" title="Examples of toolbars placed in notes" width="800"/>

[[Here's another example|Bookmarks]] that shows your bookmarks, thanks to Dataview.

### Next: [[Accessibility]]