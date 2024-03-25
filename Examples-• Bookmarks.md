## ⭐️ Bookmarks

### *Open the bookmarks view.*

**Plugins used**: [Advanced URI](obsidian://show-plugin?id=obsidian-advanced-uri)

**Steps**

1. In any note, run the command: `/Advanced URI: copy URI for command`
2. Select: `<Don't specify a file>`
3. Select: `Bookmarks: Show bookmarks`
4. Paste the URL into the toolbar item URL. Example:

```
obsidian://advanced-uri?vault=MyVault&commandid=bookmarks%253Aopen
```

### *Generate a toolbar callout containing your top bookmarks.*

Using note toolbar callouts, you can dynamically generate a toolbar containing bookmarks.
Works well if you have a small amount of bookmarks.

**Plugins used**: [Dataview](obsidian://show-plugin?id=dataview)

**Example Note Toolbar Callout**

```
> [!note-toolbar|even]
> ```dataview
> LIST 
> WHERE file.starred
> SORT file.name
> ```
```