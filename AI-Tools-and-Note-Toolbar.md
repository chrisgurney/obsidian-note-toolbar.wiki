External AI tools can help you get more out of Note Toolbar, whether you want to build custom workflows, write scripts, or configure toolbars.

Note Toolbar does _not_ include native AI integrations. The approaches described here use external tools and optional resources.

For details about data handling and the use of AI during development, see [[Privacy and AI]].

## Use AI in your workflows

You can build toolbar items that send instructions and selected content from your vault to an external AI service, then display the response in Obsidian.

For example, you could create a toolbar item to:

- Summarize the current note.
- Rewrite or expand selected text.
- Extract action items from meeting notes.
- Generate ideas or questions based on your notes.

These workflows require you to configure the connection to an AI service and decide what information to send.

**Example:** [Integrating AI with Note Toolbar](https://github.com/chrisgurney/obsidian-note-toolbar/discussions/627).

## Use AI to learn and configure Note Toolbar

Compatible AI tools can also help you understand Note Toolbar, write scripts, and manage toolbar configurations. The resources below provide instructions and tools to help them do that more effectively.

### Skills

[Browse Note Toolbar skills](https://github.com/chrisgurney/obsidian-note-toolbar/tree/master/skills)

Skills are sets of instructions that help compatible AI tools perform specific tasks. Note Toolbar's skills provide guidance on using its API, writing scripts, and configuring toolbars.

Use a relevant skill when asking an AI tool for help with a Note Toolbar task. The instructions give it plugin-specific context that it might not otherwise know.

### CLI (command-line interface)

[Read the Note Toolbar CLI guide](https://github.com/chrisgurney/obsidian-note-toolbar/wiki/Note-Toolbar-CLI)

The CLI lets you manage Note Toolbar configurations using commands rather than the plugin's graphical interface.

It is designed to let compatible tools, including AI coding assistants such as Codex, inspect and modify toolbar configurations through supported commands.

For AI-assisted configuration, use the CLI alongside the relevant Note Toolbar skill. Review proposed changes before relying on them, especially if they affect existing toolbars.

## Which approach should I use?

- **I want AI to work with my notes:** Start with the [AI integration example](https://github.com/chrisgurney/obsidian-note-toolbar/discussions/627).
- **I want help writing a script:** Start with the [Note Toolbar skills](https://github.com/chrisgurney/obsidian-note-toolbar/tree/master/skills).
- **I want AI to create or modify toolbar configurations:** Read about the [[Note Toolbar CLI]] and add the [Note Toolbar skills](https://github.com/chrisgurney/obsidian-note-toolbar/tree/master/skills).