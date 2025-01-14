Note Toolbar supports items that execute [[Dataview]], JavaScript (via [[JS Engine]]), and [[Templater]] queries, commands, expressions, and scripts.

>[!tip]
> Need help with scripting? Start a [Scripting discussion ↗](https://github.com/chrisgurney/obsidian-note-toolbar/discussions/categories/scripting), take a look at the [examples folder ↗](https://github.com/chrisgurney/obsidian-note-toolbar/tree/master/examples) or look at the resources linked from each of the script pages below. 

## Enable scripting

To get started, in Note Toolbar’s settings, toggle the _Other → Scripting_ setting to _ON_. Any plugins (Dataview, JS Engine, and/or Templater) you have installed _and enabled_ will show in the _Item Type_ list, when creating new items.

## Script item types

Assuming the corresponding plugins are installed and enabled, you should now have these item types available:

- [[Dataview]]
- [[JS Engine]]
- [[Templater]]

Each type has a number of functions to choose from, each of which behaves differently. Read further on for how output can be handled.

(Under the covers, the API functions noted are wrapped in order to make sure it has the correct parameters and the results are properly returned, and errors are handled consistently. See each of the above pages, for more detail.)

<img src="https://github.com/user-attachments/assets/56225123-145d-4500-aaf1-7b438d299a52" width="600"/>

## Where does output go?

Unless otherwise mentioned, if output is returned or rendered in the script (e.g., via Dataview’s `dv.paragraph()`, JS Engine’s `engine.markdown.create()`) it is:

- inserted where the cursor is located; or
- (optionally, depending on function selected) put in the provided Output callout.

### Output callout

For those functions that accept a _Output callout ID_ parameter:

1. **Create a `note-toolbar-output` callout** somewhere in your note, and put the ID you want to use in the meta field, like so:
```markdown
> [!note-toolbar-output|idgoeshere]
```

This is what an empty `note-toolbar-output` callout looks like in your note:

<img src="https://github.com/user-attachments/assets/8ed36bea-0b75-41dd-9c3d-264182361e75" width="700"/>

2. **Provide the ID (i.e., `idgoeshere`) in the _Output callout ID_ field.**

Then, on script execution:

- The Output callout’s previous content is replaced with the script's output.
- If the provided ID does not match a callout in the note, a message will be displayed.
- ⚠️ In longer notes I believe the callout needs to be within view when using your button, in order for Note Toolbar to be able to find the callout, due to how Obsidian [displays longer notes ↗](https://docs.obsidian.md/Plugins/Editor/Viewport).

Note that the content in these callouts is temporary, and may disappear after a time.

_I may replace this feature with inserting content directly into the callout. I’d love feedback on this._

## How are errors handled?

Errors with scripts are returned as results where possible (e.g., as a summary at the cursor, or in Output callouts), and/or reported to the development console.

### Learn More: [[Dataview]] • [[JS Engine]] • [[Templater]]
### Read Next: [[Note Toolbar URIs]]