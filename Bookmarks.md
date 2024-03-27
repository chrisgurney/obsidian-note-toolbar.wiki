## _Example:_ Open the bookmarks view

🧩 **Plugins used:**

- [Advanced URI](https://github.com/Vinzent03/obsidian-advanced-uri) (install via `Community plugins: Advanced URI`)

**Steps**

1. In any note, run the command: `/Advanced URI: copy URI for command`
2. Select: `<Don't specify a file>`
3. Select: `Bookmarks: Show bookmarks`
4. Paste the URL into the toolbar item URL. Example:

```
obsidian://advanced-uri?vault=MyVault&commandid=bookmarks%253Aopen
```

## _Example:_ Generate a toolbar callout containing your bookmarks

Using [[Note Toolbar Callouts]], you can dynamically generate a toolbar containing bookmarks. (This example works best if you have a small amount of bookmarks.)

🧩 **Plugins used:**

- [Dataview](https://github.com/blacksmithgu/obsidian-dataview) (install via `Community Plugins: Dataview`)

**Example Note Toolbar Callout**

```
> [!note-toolbar|even]
> ```dataview
> LIST 
> WHERE file.starred
> SORT file.name
> ```
```

## Need help? 🛟

If you're having an issue with a particular plugin, please refer to their help documentation.

Otherwise, [ask a question](https://github.com/chrisgurney/obsidian-note-toolbar/discussions) or [request a feature](https://github.com/chrisgurney/obsidian-note-toolbar/discussions/categories/ideas)! If you run into something that looks like a bug, please [log an issue](https://github.com/chrisgurney/obsidian-note-toolbar/issues).