The first Note Toolbar APIs allow you to show suggester and prompt modals, enabling Dataview JS or JS Engine scripts to prompt the user for information.

>[!warning]
> Documentation is for version [v1.17](https://github.com/chrisgurney/obsidian-note-toolbar/discussions/218).
> 
> The API is considered BETA, until more functions are added in the future (e.g., manipulating toolbars, and other UI components) and I consider naming and organization of the methods available. Functions may change.
> 
> I would appreciate your feedback, which you can leave on the [release announcement](https://github.com/chrisgurney/obsidian-note-toolbar/discussions/214).

---

### clipboard()

> **clipboard**: () => `Promise`\<`null` \| `string`\>

Defined in: [INoteToolbarApi.ts:51](https://github.com/chrisgurney/obsidian-note-toolbar/blob/82f50ae992da024fd4d9ff3888bc4cb02ec6466f/src/Api/INoteToolbarApi.ts#L51)

Gets the clipboard value.

#### Returns

`Promise`\<`null` \| `string`\>

***

### prompt()

> **prompt**: (`options`?) => `Promise`\<`null` \| `string`\>

Defined in: [INoteToolbarApi.ts:72](https://github.com/chrisgurney/obsidian-note-toolbar/blob/82f50ae992da024fd4d9ff3888bc4cb02ec6466f/src/Api/INoteToolbarApi.ts#L72)

Shows the prompt modal and waits for the user's input.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `options`? | \{ `default`: `string`; `label`: `string`; `large`: `boolean`; `placeholder`: `string`; \} | Optional display options. |
| `options.default`? | `string` | Optional default value for text field. If not provided, no default value is set. |
| `options.label`? | `string` | Optional text shown above the text field, rendered as markdown. Default is no label. |
| `options.large`? | `boolean` | If set to true, the input field will be multi line. If not provided, defaults to false. |
| `options.placeholder`? | `string` | Optional text inside text field. Defaults to a preset message. |

#### Returns

`Promise`\<`null` \| `string`\>

The user's input.

#### Example

```ts
// default (one-line) prompt with message, overridden placeholder, and default value 
const result = await ntb.prompt({
  label: "Enter some text",
  placeholder: "Placeholder",
  default: "Default"
});

new Notice(result);
```

#### See

[Script examples](https://github.com/chrisgurney/obsidian-note-toolbar/tree/master/examples/Scripts)

***

### suggester()

> **suggester**: (`values`, `keys`?, `options`?) => `Promise`\<`null` \| `T`\>

Defined in: [INoteToolbarApi.ts:99](https://github.com/chrisgurney/obsidian-note-toolbar/blob/82f50ae992da024fd4d9ff3888bc4cb02ec6466f/src/Api/INoteToolbarApi.ts#L99)

Shows a suggester modal and waits for the user's selection.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `values` | `string`[] \| (`value`) => `string` | Array of strings representing the text that will be displayed for each item in the suggester prompt. This can also be a function that maps an item to its text representation. Rendered as markdown. |
| `keys`? | `T`[] | Optional array containing the keys of each item in the correct order. If not provided, values are returned on selection. |
| `options`? | \{ `limit`: `number`; `placeholder`: `string`; \} | Optional display options. |
| `options.limit`? | `number` | Optional limit of the number of items rendered at once (useful to improve performance when displaying large lists). |
| `options.placeholder`? | `string` | Optional text inside text field; defaults to preset message. |

#### Returns

`Promise`\<`null` \| `T`\>

The selected value, or corresponding key if keys are provided.

#### Example

```ts
// values are shown in the selector; optionally mix in Obsidian 
// and plugin markdown (e.g., Iconize) to have it rendered
const values = ["value `1`", "value `2`"];
// keys are optional, but can be used to return a key corresponding to the selected value
const keys = ["key1", "key2"];

// returns a key corresponding to the selected value, overrides placeholder text
const result = await ntb.suggester(values, keys, {
  placeholder: "Pick something"
});

new Notice(result);
```

#### See

[Script examples](https://github.com/chrisgurney/obsidian-note-toolbar/tree/master/examples/Scripts)

