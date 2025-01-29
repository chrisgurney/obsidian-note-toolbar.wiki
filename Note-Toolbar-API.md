The first Note Toolbar APIs allow you to show suggester and prompt modals, enabling Dataview JS or JS Engine scripts to prompt the user for information.

>[!warning]
> Documentation reflects [v1.17](https://github.com/chrisgurney/obsidian-note-toolbar/discussions/218).
> 
> The API is considered BETA, until more functions are added in the future (e.g., manipulating toolbars, and other UI components) and I consider naming and organization of the methods available. Functions may change.
> 
> I would appreciate your feedback, which you can leave on the [release announcement](https://github.com/chrisgurney/obsidian-note-toolbar/discussions/214).

### INoteToolbarApi\<T\>

Defined in: [INoteToolbarApi.ts:37](https://github.com/chrisgurney/obsidian-note-toolbar/blob/82f50ae992da024fd4d9ff3888bc4cb02ec6466f/src/Api/INoteToolbarApi.ts#L37)

This interface defines the functions that can be accessed from scripts (Dataview, Templater, JavaScript via JS Engine) -- that are executed from Note Toolbar items -- using the `ntb` object.

#### Type Parameters

• **T**

#### Properties

##### clipboard()

> **clipboard**: () => `Promise`\<`null` \| `string`\>

Defined in: [INoteToolbarApi.ts:44](https://github.com/chrisgurney/obsidian-note-toolbar/blob/82f50ae992da024fd4d9ff3888bc4cb02ec6466f/src/Api/INoteToolbarApi.ts#L44)

Gets the clipboard value.

###### Returns

`Promise`\<`null` \| `string`\>

##### prompt()

> **prompt**: (`options`?) => `Promise`\<`null` \| `string`\>

Defined in: [INoteToolbarApi.ts:51](https://github.com/chrisgurney/obsidian-note-toolbar/blob/82f50ae992da024fd4d9ff3888bc4cb02ec6466f/src/Api/INoteToolbarApi.ts#L51)

Shows the prompt modal and waits for the user's input.

###### Parameters

###### options?

[`NtbPromptOptions`](index.md#ntbpromptoptions)

Optional display options.

###### Returns

`Promise`\<`null` \| `string`\>

The user's input.

##### suggester()

> **suggester**: (`values`, `keys`?, `options`?) => `Promise`\<`null` \| `T`\>

Defined in: [INoteToolbarApi.ts:60](https://github.com/chrisgurney/obsidian-note-toolbar/blob/82f50ae992da024fd4d9ff3888bc4cb02ec6466f/src/Api/INoteToolbarApi.ts#L60)

Shows a suggester modal and waits for the user's selection.

###### Parameters

###### values

Array of strings representing the text that will be displayed for each item in the suggester prompt. This can also be a function that maps an item to its text representation. Rendered as markdown.

`string`[] | (`value`) => `string`

###### keys?

`T`[]

Optional array containing the keys of each item in the correct order. If not provided, values are returned on selection.

###### options?

[`NtbSuggesterOptions`](index.md#ntbsuggesteroptions)

Optional display options.

###### Returns

`Promise`\<`null` \| `T`\>

The selected item.

***

### NtbPromptOptions

Defined in: [INoteToolbarApi.ts:4](https://github.com/chrisgurney/obsidian-note-toolbar/blob/82f50ae992da024fd4d9ff3888bc4cb02ec6466f/src/Api/INoteToolbarApi.ts#L4)

#### Properties

##### default?

> `optional` **default**: `string`

Defined in: [INoteToolbarApi.ts:20](https://github.com/chrisgurney/obsidian-note-toolbar/blob/82f50ae992da024fd4d9ff3888bc4cb02ec6466f/src/Api/INoteToolbarApi.ts#L20)

Optional default value for text field; if not provided, no default value is set.

##### label?

> `optional` **label**: `string`

Defined in: [INoteToolbarApi.ts:8](https://github.com/chrisgurney/obsidian-note-toolbar/blob/82f50ae992da024fd4d9ff3888bc4cb02ec6466f/src/Api/INoteToolbarApi.ts#L8)

Optional text shown above the text field, rendered as markdown; default none.

##### large?

> `optional` **large**: `boolean`

Defined in: [INoteToolbarApi.ts:12](https://github.com/chrisgurney/obsidian-note-toolbar/blob/82f50ae992da024fd4d9ff3888bc4cb02ec6466f/src/Api/INoteToolbarApi.ts#L12)

If set to true, the input field will be a multiline textarea. If not provided, defaults to false.

##### placeholder?

> `optional` **placeholder**: `string`

Defined in: [INoteToolbarApi.ts:16](https://github.com/chrisgurney/obsidian-note-toolbar/blob/82f50ae992da024fd4d9ff3888bc4cb02ec6466f/src/Api/INoteToolbarApi.ts#L16)

Optional text inside text field; defaults to preset message.

***

### NtbSuggesterOptions

Defined in: [INoteToolbarApi.ts:23](https://github.com/chrisgurney/obsidian-note-toolbar/blob/82f50ae992da024fd4d9ff3888bc4cb02ec6466f/src/Api/INoteToolbarApi.ts#L23)

#### Properties

##### limit?

> `optional` **limit**: `number`

Defined in: [INoteToolbarApi.ts:31](https://github.com/chrisgurney/obsidian-note-toolbar/blob/82f50ae992da024fd4d9ff3888bc4cb02ec6466f/src/Api/INoteToolbarApi.ts#L31)

Optional limit of the number of items rendered at once (useful to improve performance when displaying large lists).

##### placeholder?

> `optional` **placeholder**: `string`

Defined in: [INoteToolbarApi.ts:27](https://github.com/chrisgurney/obsidian-note-toolbar/blob/82f50ae992da024fd4d9ff3888bc4cb02ec6466f/src/Api/INoteToolbarApi.ts#L27)

Optional text inside text field; defaults to preset message.