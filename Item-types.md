When creating an item, select an item type to indicate how it will behave when clicked/tapped.

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/settings_edit_item_types.png" title="Item types dropdown" width="600"/>

| Type | What it is |
| --- | --- |
| [Command](Command-items) | Execute commands built in to Obsidian, or provided by a plugin.<br/>_Useful for:_ Formatting, navigating daily notes. |
| [[Dataview]]&nbsp;:two: | Execute Dataview queries, expressions, and scripts. |
| [File](File-items) | Open a specific file, or highlight a specific folder in the file explorer.<br/>_Useful for:_ Vault navigation.|
| [Item Group](Item-groups) | Embed a toolbar within another toolbar.<br/>_Useful for:_ Reusing groups of items across toolbars. |
| [Item Menu](Item-menus) | Select an existing toolbar to add as a drop-down menu to your toolbar.<br/>_Useful for:_ Accessing global items across toolbars. |
| [[JavaScript]]&nbsp;:one: | Execute JavaScript scripts and files. Built-in to Note Toolbar.<br/>_Useful for:_ Complex note manipulation, showing UI components. |
| [[JS Engine]]&nbsp;:two: | Execute JavaScript via the JS Engine plugin. |
| [[Templater]]&nbsp;:two: | Insert templates, create new notes from templates, and execute Templater commands. |
| [URI](Uri-items) | Open a website, or any internal or external location using this item type.<br/>_Useful for:_ Navigating to notes linked from properties, linking to files outside your vault, accessing websites. |

Notes:
- :one: Requires Note Toolbar's _Scripting_ option to be enabled.
- :two: Requires Note Toolbar's _Scripting_ option to be enabled, **and** the corresponding plugin to be installed _and enabled_.

## Advanced settings (⚙️)

Each item type may have advanced settings, accessible by clicking/tapping on the gear icon. See each item type's documentation for details on the options available.

---

### Read next: [[Command items]] or skip to [[Variables]]