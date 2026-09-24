Use **JS Engine** to execute JavaScript with this item type.

- Install and enable the [JS Engine plugin ↗](https://obsidian.md/plugins?id=js-engine) to execute JavaScript from Note Toolbar.
- Note Toolbar's _Scripting_ option must be enabled in order to use this feature.

> [!tip]
> Example scripts that work with Note Toolbar can be found [in this folder ↗](https://github.com/chrisgurney/obsidian-note-toolbar/tree/master/docs/examples/scripts/JsEngine)

## Use JavaScript expressions in any toolbar item

Use JavaScript expressions in labels, tooltips, and URIs, to create dynamic toolbars.

For example, set your label to `{{js: return new Date().toLocaleDateString('en-US', { month: 'short', day: 'numeric' })}}` to show today's date, right in your toolbar.

## Functions available

After creating a new `JS Engine` toolbar item, select from one of the below functions.

### `Evaluate JavaScript`
- Interprets the provided JavaScript expression (which can be multiple lines) and returns the result.

_Expression example:_
```javascript
console.log("👋 Hello console!");
new Notice("👋 Hello notice!");
```

### `Execute JavaScript file`
- Executes the provided script, optionally putting output in the provided Output callout. File path should be relative to your vault's root.
- Uses the `internal.executeFile` API method.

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

#### Input parameters

If input parameters are passed to the script, such as:
```ts
param1: "value1", param2: 123
```

...they can be accessed within the script like so:
```ts
if (input) {
  ({param1, param2} = input)
  console.log(param1); // "value1"
}
```

### `Import and execute`
- Imports the provided JavaScript file, then executes a function within it. File path should be relative to your vault's root.
- Parameters can be passed in JSON format, e.g., `{ "name": "Chris" }`. See above for how to use them.
- ⚠️ Note that the JavaScript file is only imported _once_. You may have to restart Obsidian in order to pick up changes.
- Uses the `importJs` API method.

_JavaScript file with function and arguments example:_
```javascript
export function Hello(engine, args) {
    console.log(`👋 Hello ${args['name']}`);
    new Notice(`👋 Hello ${args['name']}`);
}
```

## Note Toolbar Callout support

For Note Toolbar Callouts, use these data attributes:

|Function|`data-js-engine`|`data-src`|`data-expr`|`data-func`|`data-args`|`data-callout`|
|---|---|---|---|---|---|---|
|Evaluate JavaScript|`evaluate`|_n/a_|expression|_n/a_|_n/a_|callout ID (_optional_)|
|Execute JavaScript|`exec`|JavaScript filename|_n/a_|_n/a_|_n/a_|callout ID (_optional_)|
|Import and execute JavaScript|`importExec`|JavaScript filename|_n/a_|function name (_optional_)|arguments (_optional_)|_n/a_|

Example:

```markdown
> [!note-toolbar] JS Engine Toolbar
> - [Hello World with JS Engine]()<data data-js-engine="exec" data-src="Scripts/JsEngine/HelloWorld.js"/>
```

## Advanced settings

### Output callout ID

Use this to create a callout for where script output can be sent.

See [[Executing scripts|Executing scripts#where-does-output-go]], which also covers how errors are handled.

### Focus in editor

After a script is executed, focus is placed in the editor by default. If set to `false`, it won't be.

This is useful for scripts that don't have an impact on the content of your notes, such as opening a menu with the [`ntb.menu` API](https://github.com/chrisgurney/obsidian-note-toolbar/wiki/Note-Toolbar-API#menu).

---

### Learn more: [[Executing scripts]]

### Read next: [[Templater]]