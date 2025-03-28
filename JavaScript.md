Support for executing JavaScript is built-in to Note Toolbar. (Though consider the [JS Engine plugin ↗](https://github.com/mProjectsCode/obsidian-js-engine-plugin) for more advanced usage.) Note Toolbar's _Scripting_ option must be enabled in order to use this feature.

> [!tip]
> Example scripts that work with Note Toolbar's JavaScript support can be found [in the JS Engine folder ↗](https://github.com/chrisgurney/obsidian-note-toolbar/tree/master/examples/Scripts/JsEngine)

## Use JavaScript expressions in any toolbar item

TBD

## Functions available

After creating a new `JavaScript` toolbar item, select from one of the below functions.

### `Evaluate JavaScript`
- Interprets the provided JavaScript expression (which can be multiple lines) and returns the result.

_Expression example:_
```javascript
console.log("👋 Hello console!");
new Notice("👋 Hello notice!");
```

### `Execute JavaScript file`
- Executes the provided script, optionally putting output in the provided Output callout. File path should be relative to your vault's root.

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

## Note Toolbar Callout support

For Note Toolbar Callouts, use these data attributes:

TBD

## Where does output go, and where are errors reported?

For how output and errors are handled, see [[Executing scripts|Executing scripts#where-does-output-go]].

### Return To: [[Executing scripts]]