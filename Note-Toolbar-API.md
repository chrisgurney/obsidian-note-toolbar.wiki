The first Note Toolbar APIs allow you to show suggester and prompt modals, enabling Dataview JS or JS Engine scripts to prompt the user for information.

>[!warning]
> The API will be considered BETA beyond this plugin beta release, until more functions are added in the future (e.g., manipulating toolbars, and other UI components) and I consider naming and organization of the methods available. Functions may change. Provide feedback on the [release announcement](https://github.com/chrisgurney/obsidian-note-toolbar/discussions/207).

## Open a Suggester modal

`NoteToolbarApi.suggester()`: Shows a suggester modal and returns the user's selection.

- The parameters are the same as Templater's function that does the same thing, accepting: 
  - `text_items`: Array of strings representing the text that will be displayed for each item in the suggester prompt. This can also be a function that maps an item to its text representation.
  - `items`: Array containing the values of each item in the correct order.
  - `throw_on_cancel`: Throws an error if the prompt is canceled, instead of returning a `null` value.
  - `placeholder`: Placeholder string of the prompt.
  - `limit` (optional): Limit the number of items rendered at once (useful to improve performance when displaying large lists).
- Returns the user's chosen item.
- _Huge thanks to Templater's code and documentation!_

See an example below that works with both Dataview and JS Engine:

```javascript
/**
 * Opens a suggester to allow the user to make a selection.
 * Uses the BETA Note Toolbar API.
 * 
 * Usage:
 * - Add a Dataview or JS Engine item to your toolbar and select "Execute JavaScript".
 * - Add the path to this JavaScript file.
 */

const options = ["option 1", "option 2"];
const selection = await NoteToolbarApi.suggester((item) => item, options, false, "Select an option:");
console.log(selection);
```

## Open a prompt modal
 
`NoteToolbarApi.prompt()`: Shows a prompt modal and returns the user's input.

- The parameters are the same as Templater's function that does the same thing, accepting:
  - `prompt_text`: Text placed above the input field.
  - `default_value`: A default value for the input field.
  - `throw_on_cancel`: Throws an error if the prompt is canceled, instead of returning a null value.
  - `multiline`: If set to true, the input field will be a multiline textarea. Defaults to false.
- Returns the user's input.

## Return clipboard contents

`NoteToolbarApi.clipboard()`: Returns the clipboard's contents.