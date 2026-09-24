Execute **JavaScript** with built-in support in Note Toolbar. (Consider using the [JS Engine plugin ↗](https://github.com/mProjectsCode/obsidian-js-engine-plugin) for more advanced usage.)

- Note Toolbar's _Scripting_ option must be enabled in order to use this feature.

> [!tip]
> The [[Note Toolbar API]] documentation provides examples of how to access Note Toolbar's utility functions. Try also adding items from the [[Gallery]], then editing them, to see usage of JavaScript expressions. For even more, see the script files [in the JS Engine folder ↗](https://github.com/chrisgurney/obsidian-note-toolbar/tree/master/docs/examples/scripts/JsEngine).

## Use JavaScript expressions in any toolbar item

Use JavaScript expressions in labels, tooltips, and URIs, to create dynamic toolbars.

For example, set your label or tooltip to:

- `{{js: return new Date().toLocaleDateString('en-US', { month: 'short', day: 'numeric' }) }}` to show today's date.
- `{{js: return ntb.getProperty('created') }}` to show the `created` property from your note.
- `{{js: return Math.ceil((new Date(ntb.getProperty('due')) - new Date()) / (1000*60*60*24)).toString() + " day(s)"}}` to show the number of days between now and the date in the `due` property.

> [!warning]
> Expressions using `await` will not return a value, as it's wrapped in `(async () => { ... })` before execution.

## Functions available

After creating a new `JavaScript` toolbar item, select from one of the below functions.

### `Evaluate JavaScript`

Interprets the provided JavaScript expression (which can be multiple lines) and returns the result.

_Expression example:_
```javascript
console.log("👋 Hello console!");
new Notice("👋 Hello notice!");
```

### `Execute JavaScript file`

Executes the provided script, optionally putting output in the provided Output callout. File path should be relative to your vault's root.

_JavaScript file example:_
```javascript
console.log("👋 Hello console!");
new Notice("👋 Hello notice!");
return "👋 Hello note!";
```

_JavaScript file with markdown rendering:_
```javascript
return '*test*'; // must use Output callout ID for this to render into
```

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

## Note Toolbar Callout support

For Note Toolbar Callouts, use these data attributes:

|Function|`data-javascript`|`data-src`|`data-expr`|`data-args`|`data-callout`|
|---|---|---|---|---|---|
|Evaluate JavaScript|`evaluate`|_n/a_|expression|_n/a_|callout ID (_optional_)|
|Execute JavaScript|`exec`|JavaScript filename|_n/a_|_n/a_|callout ID (_optional_)|

Example:

```markdown
> [!note-toolbar] JavaScript Toolbar
> - [Hello World with JavaScript]()<data data-javascript="evaluate" data-expr="console.log('Hello World!');"/>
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

### Read next: [[JS Engine]]