> ⚠️ This feature is in beta. Install the latest beta via BRAT ([instructions](https://github.com/chrisgurney/obsidian-note-toolbar?tab=readme-ov-file#installation)). [Please leave feedback!](https://github.com/chrisgurney/obsidian-note-toolbar/discussions/171) ⚠️

JavaScript can be executed from Note Toolbar with the [JS Engine ↗](https://obsidian.md/plugins?id=js-engine) plugin.

> [!tip]
> Example scripts can be found [in this folder ↗](https://github.com/chrisgurney/obsidian-note-toolbar/tree/master/examples/Scripts/JsEngine)

## Functions available

After creating a new `JS Engine` toolbar item, select from one of the below functions.

### Execute
- Executes the provided script, optionally putting output in the provided Output callout.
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

## Note Toolbar Callout support

For Note Toolbar Callouts, use these data attributes:

|Function|`data-js-engine`|`data-src`|`data-func`|`data-args`|`data-callout`|
|---|---|---|---|---|---|
|Execute JavaScript|`exec`|JavaScript filename|_n/a_|_n/a_|callout ID (_optional_)|
|Import and execute JavaScript|`importExec`|JavaScript filename|function name (_optional_)|arguments (_optional_)|_n/a_|

Example:

```markdown
> [!note-toolbar] JS Engine Toolbar
> - [Hello World with JS Engine]()<data data-js-engine="exec" data-src="Scripts/JsEngine/HelloWorld.js"/>
```

## Where does output go, and where are errors reported?

For how output and errors are handled, see [[Executing scripts|Executing scripts#where-does-output-go]].

### Return To: [[Executing scripts]]