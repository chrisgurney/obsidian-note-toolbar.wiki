**Dataview** items run Dataview queries, evaluate expressions, and execute scripts (like with `dv.view`).

- Note Toolbar's _Scripting_ option must be enabled in order to use this feature.
- The [Dataview plugin ↗](https://obsidian.md/plugins?id=dataview) must also be installed _and enabled_.

## Examples

See the `examples` folder in this repo for [example scripts ↗](https://github.com/chrisgurney/obsidian-note-toolbar/tree/master/docs/examples/scripts/Dataview) that work with Note Toolbar.

See also the [Example Vault for Dataview Queries ↗](https://github.com/s-blu/obsidian_dataview_example_vault) and the [Basic Dataview Query Builder ↗](https://s-blu.github.io/basic-dataview-query-builder/) thanks to @s-blu.

## Use Dataview expressions in any toolbar item

You can use Dataview expressions in labels, tooltips, and URIs, to create dynamic toolbars. (Dataview JS expressions are not supported.)

For example, set your label or tooltip to:

- `=dateformat(date(today), "MMM d")` to show today's date, right in your toolbar (assuming your Dataview prefix is set to `=`); alternately use this syntax: `{{dv: dateformat(date(today), "MMM d")}}`
- `{{dv: durationformat(dur(this.somedateproperty - date(today)), "d") }}` to show the number of days from today to some date property in the note

## Functions available

After creating a new `Dataview` toolbar item, select from one of the below functions.

### `Execute query`

- Executes the provided query and renders the result.
- Uses the `queryMarkdown` API method.

_Query example:_
```sql
TABLE file.mtime AS "Last Modified" 
FROM "SomeFolder" 
SORT file.mtime DESC
```

### `Execute JavaScript file`
- Executes the provided script file, much like `dv.view()` (but missing the CSS features).
- Parameters can be passed in JSON format, e.g., `"name": "Chris"`

_JavaScript file example:_
```javascript
dv.paragraph("👋 Hello note!"); // must use Output callout ID for this to appear
console.log("👋 Hello console!");
new Notice("👋 Hello notice!");
```

_JavaScript file with parameters:_
```javascript
(async () => {
    let name
    if (input) {
        ({name} = input)
    }
    console.log(`👋 Hello ${name}`);
    new Notice(`👋 Hello ${name}`);
})();
```

_JavaScript file with parameters, with Dataview output:_
```javascript
// Shows a list of files in the specified folder (and subfolders).
// Excludes the current file. Defaults to current folder if folder not provided. Sorts alphabetically.
function FileList(input) {
    let fileFolder

    if (input) {
        ({fileFolder} = input)
    }
    /* if fileFolder is not provided... */
    else {
        /* ...default to the folder of the calling note */
        fileFolder = dv.current().file.folder
    }

    const files = app.vault.getFiles()
        .filter(file => file.path.startsWith(
            fileFolder.endsWith("/") ? fileFolder : fileFolder + `/`) && 
            (file.path !== dv.current().file.path))
        .sort((a, b) => a.name.localeCompare(b.name))

    dv.paragraph("📂 `" + fileFolder + "`:")
    dv.list(files.map(file => dv.fileLink(file.path)))
}

FileList(input)
```

### `Evaluate Dataview expression`
- Interprets the provided Dataview expression and returns the result.
- Uses the `evaluateInline` API method.

_Dataview expression example:_
```javascript
dateformat(this.file.mtime, "yyyy.MM.dd - HH:mm")
```

### `Evaluate Dataview JS expression`
- Interprets the provided Dataview JS expression and returns the result.
- Uses the `executeJs` API method.

_Dataview JS expression example:_
```javascript
dv.el('p', dv.current().file.mtime)
```

## Note Toolbar Callout support

For Note Toolbar Callouts, use these data attributes:

|Function|`data-dataview`|`data-expr`|`data-src`|`data-args`|`data-callout`|
|---|---|---|---|---|---|
|Execute query|`query`|query|_n/a_|_n/a_|callout ID (_optional_)|
|Execute script|`exec`|_n/a_|script filename|arguments (_optional_)|callout ID (_optional_)|
|Evaluate Dataview expression|`evaluate`|expression|_n/a_|_n/a_|callout ID (_optional_)|
|Evaluate Dataview JS expression|`executeJs`|expression|_n/a_|_n/a_|callout ID (_optional_)|

Example:

```markdown
> [!note-toolbar] Dataview Toolbar
> - [Dataview Query Example]()<data data-dataview="query" data-expr="TABLE file.mtime AS &quot;Last Modified&quot; FROM &quot;Templater&quot; SORT file.mtime DESC" data-callout="asf"/>
```

## Advanced settings

Clicking on the gear (⚙️) icon opens advanced options:

### Output callout ID

Use this to create a callout for where script output can be sent.

See [[Executing scripts|Executing scripts#where-does-output-go]], which also covers how errors are handled.

### Focus in editor

After a script is executed, focus is placed in the editor by default. If set to `false`, it won't be.

This is useful for scripts that don't have an impact on the content of your notes, such as opening a menu with the [`ntb.menu` API](https://github.com/chrisgurney/obsidian-note-toolbar/wiki/Note-Toolbar-API#menu).

---

### Learn more: [[Executing scripts]]

### Read next: [[File items]]