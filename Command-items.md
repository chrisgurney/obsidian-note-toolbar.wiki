**Command** items execute commands built into Obsidian, or commands provided by plugins.

After selecting the **Commmand** item type, search for the command that will be executed when the toolbar item is clicked/tapped.

> [!tip]
> Can't find a command that does what you want? Explore the [[Gallery]] or learn about [[Executing scripts]].

## Advanced settings

Clicking on the gear (⚙️) icon opens advanced options:

### Disable if not available

Disables this item in the toolbar, if its command cannot be performed in the current context (e.g., if enabled, an item using the _Bold_ command is disabled in Reading mode). This setting is disabled by default.

>[!note]
> Not all commands offer this check (i.e., the _Disable if not available_ setting won't do anything). The easiest way to check if Note Toolbar should be disabling a command is to see if it is available in the command palette when you're in a different context (e.g., in Reading mode vs. Editing mode).

> [!note]
> Under the covers, Note Toolbar is calling [`editorCallback()` and `checkCallback()`](https://docs.obsidian.md/Plugins/User+interface/Commands#Conditional+commands) to confirm command availability.

### Focus in editor

Sets the focus in the editor after running the command.

- On mobile, if enabled, this keeps the keyboard visible.
- This can be useful for formatting commands, such as _Toggle bold_, _Toggle italics_, etc.
- Note Toolbar is unable to wait until the command is fully completed.

### Where to run command

Specify where the command should be executed: Default (current tab), in a _New tab_, or in a _Split pane_.

- This can be useful for commands such as creating a _Kanban: Create new board_, so that the board is created in a new tab instead of the current one.
- Some commands may override this setting as they do their own thing.

---

### Read next: [[Dataview]]