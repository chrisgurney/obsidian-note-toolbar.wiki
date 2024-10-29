> This feature is available in the latest beta. Install via BRAT ([instructions](https://github.com/chrisgurney/obsidian-note-toolbar?tab=readme-ov-file#installation)). It's recommended that you try out this feature in a sandbox vault. [Please leave feedback!](https://github.com/chrisgurney/obsidian-note-toolbar/discussions/171)

Note Toolbar supports items that execute Dataview, JavaScript (via JS Engine), and Templater queries, expressions, and scripts.

## Enable scripting

In Note Toolbar’s settings, toggle the _Other → Scripting_ setting to _ON_, and any plugins (Dataview, JS Engine, and/or Templater) you have installed will show in the _Item Type_ list, when creating new items.

> [!note]
> Reset the toggle if you need to install any of those plugins, in order for them to become available. Don’t forget to enable these plugins.

## Script item types

Assuming the corresponding plugins are installed and enabled, you should have the item types below available.

Each type has a number of functions to choose from, each of which behaves differently. Read further on for how output can be handled.

(Under the covers, the API functions noted below are wrapped in order to make sure it has the correct parameters and the results are properly returned, and errors are handled consistently.)

<img src="https://github.com/user-attachments/assets/56225123-145d-4500-aaf1-7b438d299a52" width="600"/>

## Dataview

> [!tip]
> Example scripts can be found [in this folder ↗](https://github.com/chrisgurney/obsidian-note-toolbar/tree/master/examples/Scripts/Dataview)

Functions available:

### Execute query

- Executes the provided query and renders the result.
- Uses the `queryMarkdown` API method.

_Query example:_
```sql
TABLE file.mtime AS "Last Modified" 
FROM "SomeFolder" 
SORT file.mtime DESC
```

### Execute script
- Executes the provided script file, much like `dv.view()` (but missing the CSS features).
- Parameters can be passed in JSON format, e.g., `{ "name": "Chris" }`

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

### Evaluate Dataview expression
- Interprets the provided Dataview expression and returns the result.
- Uses the `evaluateInline` API method.

_Dataview expression example:_
```javascript
dateformat(this.file.mtime, "yyyy.MM.dd - HH:mm")
```

### Evaluate Dataview JS expression
- Interprets the provided Dataview JS expression and returns the result.
- Uses the `executeJs` API method.

_Dataview JS expression example:_
```javascript
dv.el('p', dv.current().file.mtime)
```

## JS Engine

> [!tip]
> Example scripts can be found [in this folder ↗](https://github.com/chrisgurney/obsidian-note-toolbar/tree/master/examples/Scripts/JsEngine)

Functions available:

### Execute
- Executes the provided script, optionally putting output in the provided Output callout.
- Use the `internal.executeFile` API method.

_JavaScript file example:_
```javascript
console.log("👋 Hello console!");
new Notice("👋 Hello notice!");
return "👋 Hello note!";
```

_JavaScript file with markdown rendering:_
```javascript
return engine.markdown.create('*test*'); // must use Output callout ID for this to render into
```

The JS Engine Markdown Builder works as well. See the [JS Engine documentation ↗](https://github.com/mProjectsCode/obsidian-js-engine-plugin#examples)

### Import and execute
- Imports the provided JavaScript file, then executes a function within it.
- Parameters can be passed in JSON format, e.g., `{ "name": "Chris" }`
- ⚠️ Note that JavaScript file is only imported _once_. You may have to restart Obsidian in order to pick up changes.
- Uses the `importJs` API method.

_JavaScript file with function and arguments example:_
```javascript
export function Hello(engine, args) {
    console.log(`👋 Hello ${args['name']}`);
    new Notice(`👋 Hello ${args['name']}`);
}
```

## Templater

> [!note]
> When selecting templates, files listed are based on Templater's _Template folder location_ setting.

Functions available:

### Insert template
- Inserts the provided template in the current file, at the current cursor position.
- Uses the `append_template_to_active_file` API method.

### Create new note from template
- Creates a new note from the provided template.
- _I’ll be adding support for an output file parameter._
- Uses the `create_new_note_from_template` API method.

### Execute Templater command
- Executes the provided Templater command and returns the result.
- The tags `<%` and `%>` are optional.
- Execute user scripts with `tp.user...`
- Uses the `parse_template` API function.

_Example expression:_
```javascript
<%tp.file.creation_date()%>
```

### Execute Templater file
- Executes the provided file and returns the result.
- Uses the `read_and_parse_template` API method.

_Example file:_
```javascript
<%
tp.file.creation_date()
%>
```

## Where does output go?

Unless otherwise mentioned, output returned or rendered in the script (e.g., via Dataview’s `dv.paragraph()`, JS Engine’s `engine.markdown.create()`) are returned and:

- inserted where the cursor is located; or
- (optionally, depending on function selected) put in the provided Output callout.

### Output callout

> [!warning]
> Output callouts are an experimental feature, which means it may disappear or change. I would love to hear your feedback on whether this is useful or not!

For those functions that accept a _Output callout ID_ parameter:

1. **Create a `note-toolbar-output` callout** somewhere in your note, and put the ID you want to use in the meta field, like so:
```markdown
> [!note-toolbar-output|idgoeshere]
```

This is what an empty `note-toolbar-output` callout looks like in your note:

<img src="https://github.com/user-attachments/assets/8ed36bea-0b75-41dd-9c3d-264182361e75" width="700"/>

2. **Provide the ID (i.e., `idgoeshere`) in the _Output callout ID_ field.**

On script execution:

- The Output callout’s previous content is replaced with the script's output.
- Note that the content in these callouts is temporary, and disappears after a time.
- If the provided ID does not match a callout in the note, a message will be displayed. _I'm wondering if output should fallback to cursor output in these cases?_
- ⚠️ I believe in longer notes the callout needs to be within view when clicking your button, in order for Note Toolbar to be able to find the callout, due to how Obsidian [displays longer notes ↗](https://docs.obsidian.md/Plugins/Editor/Viewport).

_I may replace this feature with inserting content directly into the callout. I’d love feedback on this._

## How are errors handled?

Errors with scripts are returned as results where possible (e.g., as a summary at the cursor, or in Output callouts), and/or reported to the development console.