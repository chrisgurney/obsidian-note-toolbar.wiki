<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/settings_edit_item_types.png" title="Item types dropdown" width="600"/>

When creating an item, select an item type to indicate how it will behave when clicked/tapped:

| Type | What it is |
| --- | --- |
| [Command](Command-items) | Execute commands built in to Obsidian, or provided by a plugin.<br/>**Useful for:** Formatting, navigating daily notes. |
| [[Dataview]] :two: | Execute Dataview queries, expressions, and scripts. |
| [File](File-items) | Open a specific file, or highlight a specific folder in the file explorer.<br/>**Useful for:** Vault navigation.|
| [Item Group](Item-groups) | Embed a toolbar within another toolbar.<br/>**Useful for:** Reusing groups of items across toolbars. |
| [Item Menu](Item-menus) | Select an existing toolbar to add as a drop-down menu to your toolbar.<br/>**Useful for:** Accessing global items across toolbars. |
| [[JavaScript]] :one: | Execute JavaScript scripts and files. Built-in to Note Toolbar.<br/>**Useful for:** Complex note manipulation, showing UI components. |
| [[JS Engine]] :two: | Execute JavaScript via the JS Engine plugin. |
| [[Templater]] :two: | Insert templates, create new notes from templates, and execute Templater commands. |
| [URI](Uri-items) | Open a website or any internal location using this item type.<br/>**Useful for:** Navigating to notes linked from properties, accessing websites. |

Notes:
- :one: Requires Note Toolbar's _Scripting_ option to be enabled.
- :two: Requires Note Toolbar's _Scripting_ option to be enabled, **and** the corresponding plugin to be installed _and enabled_.

## Advanced settings (⚙️)

Each item type may have advanced settings, accessible by clicking/tapping on the gear icon. See each item type's documentation for details on the options available.

---

### Read next: [[Command items]] or skip to [[Variables]]