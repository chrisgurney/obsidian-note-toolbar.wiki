## ℹ️ _Example:_ Open the bookmarks view

**Steps**

1. Create a toolbar item of type `Command`. If you'd rather use `URI` here are [instructions](https://github.com/chrisgurney/obsidian-note-toolbar/wiki/Get-a-URI-with-Advanced-URI).
2. Search for the command: `Bookmarks: Show bookmarks`

## ℹ️ _Example:_ Generate a toolbar callout containing your bookmarks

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