Create toolbars from Note Toolbar Callouts in one of two ways:

1. Import callout items directly into an existing toolbar, with the new import button (above the toolbar's item list).
    - The callout's heading is not required. If provided, styles, and the imported callout toolbar name, are ignored.
2. Select some Note Toolbar Callout markdown in a note, then right-click for two new menu items:
    - _About Note Toolbar Callouts_, which links to the help documentation/syntax in the User Guide.
    - _Create Note Toolbar from callout_, which attempts to import the callout as a new toolbar.
    - The callout must start with `> [!note-toolbar]` in order to be recognized.

Notes:

- Icons are imported if they're built-in to Obsidian (Lucide) and in [Iconize](https://github.com/FlorianWoelki/obsidian-iconize) format (e.g., `:LiHome:`).
- Note Toolbar Obsidian URIs can be imported for command/menu/folder items, and are translated into the appropriate item types.