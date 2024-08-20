Toolbars can be added to your notes as callouts!

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/callout_demo.gif" title="Demo of a callout turning into a toolbar" width="800"/>

Note Toolbar Callouts allow for more flexibility, and using other plugins (e.g., Templater, Dataview) to generate the contents of the toolbar. Note that you can't add an existing toolbar you've created as a callout.

Start by creating a callout containing a list of links, like this:
```markdown
> [!note-toolbar]
> - [Some Website](https://google.com)
> - [Some Command](obsidian://...)
> - [[Some Note]]
```

## Line breaks and separators

For separators use `<hr>` and for line breaks use `<br>`:

```markdown
> [!note-toolbar]
> - [Item before line break](...)
> - <br>
> - [Item after line break](...)
> - [Item before separator](...)
> - <hr>
> - [Item after separator](...)
```

## Styling

To control its appearance, optionally add metadata by adding a `|` and listing styles (separated with space or some character).

For example, here's the above callout with three styles applied:

```markdown
> [!note-toolbar|border-right-sticky]
> - [Some Website](https://google.com)
> - [Some Command](obsidian://...)
> - [[Some Note]]
```

**Style metadata**

Here's a complete list of style callout metadata you can use in Note Toolbar callouts:

| Default Style | Mobile Style | Description |
| --- | --- | --- |
| `border` | `mbrder` | Adds a top and bottom border |
| `noborder` | `mnbrder` | Turns off border (default) |
| `button` | `mbtn` | Applies a button-like appearance |
| `center` | `mctr` | Aligns items center |
| `even` | `mevn` | Distributes items evenly |
| `floatl` | `mfltl` | Floats the toolbar left of nearby content within a callout |
| `floatr` | `mfltr` | Floats the toolbar right of nearby content within a callout |
| `nofloat` | `mnflt` | Turns off float (default) |
| `left` | `mlft` | Aligns items left (default) |
| `right` | `mrght` | Aligns items right |
| `sticky` | `mstcky` | Sticks toolbar to top on scroll |
| `nosticky` | `mnstcky` | Turns off stickiness (default) |
| n/a | `mnwrp` | _Mobile only:_ When set, all items will be on one line making the toolbar horizontally scrollable.<br/>⚠️ For this to work best, ensure your items are not centered or evenly spaced (i.e., left-align them). |
 
> 💡 Tip: Hovering over a style in settings will show you the metadata to use in your callout, from the above list:
> 
> <img src="https://github.com/chrisgurney/obsidian-note-toolbar/assets/17337703/3a7dfcf9-65e1-4cfc-9533-8761b5bd0d51" alt="Hovering over a style shows a tooltip with the keyword" width="600"/>

## Adding icons

The [Iconize ↗](https://github.com/FlorianWoelki/obsidian-iconize) plugin allows you to add icons to your notes, and works well in callouts. For example:

```markdown
>[!note-toolbar]
> - [:LiPin: Pin note](obsidian://note-toolbar?commandid=workspace%3Atoggle-pin)
```

...appears as:

<img src="https://github.com/user-attachments/assets/1af43091-41fe-494f-b3eb-a4515802ae7b" alt="Example of an Iconize icon in a Note Toolbar Callout item" width="150"/>

## Executing commands

The [Advanced URI ↗](https://github.com/Vinzent03/obsidian-advanced-uri) plugin lets you generate links to commands for your markdown links, see: [How to get a URI with Advanced URI](https://github.com/chrisgurney/obsidian-note-toolbar/wiki/How-to-get-a-URI-with-Advanced-URI).

As an alternative to the Advanced URI plugin, Note Toolbar can also execute commands, assuming you know the command ID. For example: 

```markdown
>[!note-toolbar]
> - [Toggle pin](<obsidian://note-toolbar?commandid=workspace:toggle-pin>)
```

Notes:

- Surround the Obsidian URL with `<` and `>`, otherwise special characters must be encoded: e.g., `:` = `%3A`
- You will have to figure out command IDs on your own in order for this to work. I will very likely add a _Copy URI for command_ helper/command in the future, but for now there's a number of ways to do this:
  - add a command item to a toolbar and inspect it
  - use a Templater script: `<% (await tp.system.suggester((item) => item.name, app.commands.listCommands(f => f.name))).id %>` _Thanks [@Moyf](https://github.com/Moyf)!_
  - [use Advanced URI](https://github.com/chrisgurney/obsidian-note-toolbar/wiki/How-to-get-a-URI-with-Advanced-URI)

## Examples

Use Note Toolbar Callouts anywhere in your notes, including in other callouts. Below is an example with the styles that are applied:

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/callout_examples.png" title="Examples of toolbars placed in notes" width="800"/>

[[Here's another example|Bookmarks]] that shows your bookmarks, thanks to Dataview.

### Read Next: [[Commands]]