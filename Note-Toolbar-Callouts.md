Toolbars can be added to your notes as callouts!

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/callout_demo.gif" title="Demo of a callout turning into a toolbar" width="800"/>

Unfortunately you can't add an existing toolbar you've created as a callout, **but** Note Toolbar Callouts allow for more flexibility, and using other plugins (e.g., Templater, Dataview) to generate the contents of the toolbar.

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

To control its appearance, optionally add metadata by adding a `|` and listing styles (separated with space or some character).

For example, here's the above callout with three styles applied:

```markdown
> [!note-toolbar|border-right-sticky]
> - [Link Menu Item](obsidian://...)
> - [[Page Menu Item]]
> - Menu Item That Won't Do Anything
```

**Style metadata**

Here's a complete list of style callout metadata you can use in Note Toolbar callouts:

| Default Style | Mobile Style | Description |
| --- | --- | --- |
| `border` | `mbrder` | adds a top and bottom border |
| `noborder` | `mnbrder` | turns off border (default) |
| `button` | `mbtn` | applies a button-like appearance |
| `center` | `mctr` | aligns items center |
| `even` | `mevn` | distributes items evenly |
| `floatl` | `mfltl` | floats the toolbar left of nearby content within a callout |
| `floatr` | `mfltr` | floats the toolbar right of nearby content within a callout |
| `nofloat` | `mnflt` | turns off float (default) |
| `left` | `mlft` | aligns items left (default) |
| `right` | `mrght` | aligns items right |
| `sticky` | `mstcky` | sticks toolbar to top on scroll |
| `nosticky` | `mnstcky` | turns off stickiness (default) |
 
Hovering over a style in settings will also show you the metadata to use in your callout's markdown, from the above list:

<img src="https://github.com/chrisgurney/obsidian-note-toolbar/assets/17337703/3a7dfcf9-65e1-4cfc-9533-8761b5bd0d51" alt="Hovering over a style shows a tooltip with the keyword" width="800"/>

## Examples

Use Note Toolbar Callouts anywhere in your notes, including in other callouts. Below is an example with the styles that are applied:

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/callout_examples.png" title="Examples of toolbars placed in notes" width="800"/>

[[Here's another example|Bookmarks]] that shows your bookmarks, thanks to Dataview.

### Next: [[Commands]]