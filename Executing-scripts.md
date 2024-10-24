> In beta release. Install via BRAT ([instructions](https://github.com/chrisgurney/obsidian-note-toolbar?tab=readme-ov-file#installation)). It's recommended that you try out this feature in a sandbox vault.

Note Toolbar now supports execution of Dataview, JS Engine, and Templater queries, expressions, and scripts.

## Enable scripting

In Note Toolbar’s settings, toggle the _Scripting_ setting (under _Other_) to ON and any plugins you have installed will show in the _Item Type_ list, when creating new items.

> [!note]
> Reset the toggle if you need to install any of those plugins, in order for them to become available. Don’t forget to enable them.

## Script item types

Assuming the corresponding plugins are installed and enabled, you should have the item types below available. Each type has a number of functions to choose from, each of which behaves differently. Read on for how output can be handled.

(Under the covers, the API function noted below is wrapped in order to make sure it has the correct parameters and the results are properly returned, and errors are handled consistently.)

### Dataview

- Execute query
  - Executes the provided query and renders the result.
  - Uses the `queryMarkdown` API method.
- Execute script 
  - Executes the provided script, much like `dv.view()` (but missing the CSS features).
- Evaluate Dataview expression
  - Interprets the provided Dataview expression and returns the result.
  - Uses the `evaluateInline` API method.
- Evaluate Dataview JS expression
  - Interprets the provided Dataview JS expression and returns the result.
  - Uses the `executeJs` API method.

### JS Engine

- Import and execute
  - Imports the provided script, then executes a function within it, with optional arguments.
  - Uses the `importJs` API method.
- Execute
  - Executes the provided script, putting output in the provided container.
  - Use the `internal.executeFile` API method.

### Templater

When selecting templates, files listed are from the _Template folder location_ setting.

- Insert template
  - Inserts the provided template in the current file, and the current cursor position.
  - Uses the `append_template_to_active_file` API method.
- Create new note from template
  - Creates a new note from the provided template.
  - _I’ll be adding support for an output file parameter._
  - Uses the `create_new_note_from_template` API method.
- Evaluate Templater expression
  - Executes the provided Templater expression and returns the result.
  - Uses the `parse_template` API function.
- Evaluate Templater file
  - Executes the provided file and returns the result.
  - Uses the `read_and_parse_template` API method.

## How does output work?

Unless otherwise mentioned, output returned or rendered in the script (e.g., via Dataview’s `dv.paragraph()`, JS Engine’s `engine.markdown.create()`) are returned and:

- put in the provided container (see below); or
- inserted where the cursor is located.

### Output containers (Note Toolbar Script callouts)

_Experimental feature. Feedback needed._

For those functions that accept a _Container ID_ parameter.

1. Create a `note-toolbar-script` callout somewhere in your note, and put the ID you want to use in the meta field, like so:
```
> [!note-toolbar-script|idgoeshere]
```

2. Provide the ID (i.e., `idgoeshere`) in the _Container ID_ field.

The container’s previous content is replaced.

The content in these callout containers is temporary, and disappears after a time. I may replace this feature with inserting content directly into the callout. I’d like feedback on this.

### Errors

Errors with scripts are returned as results where possible (e.g., in output containers), and/or reported to the development console.

## To Do

- [ ] Documentation to be written: [Executing scripts](https://github.com/chrisgurney/obsidian-note-toolbar/wiki/Executing-scripts) (this page) • [Dataview](https://github.com/chrisgurney/obsidian-note-toolbar/wiki/Dataview) • [JS Engine](https://github.com/chrisgurney/obsidian-note-toolbar/wiki/JS-Engine) • [Templater](https://github.com/chrisgurney/obsidian-note-toolbar/wiki/Templater)
- [ ] Sample scripts
- [ ] Parameters: I’m going to look at removing the need for brackets and potentially the quotes.
- [ ] Templater: Create new note from template: Output file parameter.
- [ ] Support for Dataview + Templater expressions in fields. For example, for the output filename field for creating new templates.
- [ ] Support for scripting items from Note Toolbar Callouts (+ Sharing and importing).
- [ ] String localization

# Please provide feedback

1. How do your existing scripts work as expected?
    - If not, what changes did you have to make in order for it to work as desired?
2. Does configuration make sense?
3. Try out the Note Toolbar Script components for output, and let me know what you think.
4. Does the documentation and help text make sense?