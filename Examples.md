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


## 📅 Daily Notes

### *Open today's daily note.*

**Plugins used**: Core _Daily notes_ plugin and [Advanced URI](obsidian://show-plugin?id=obsidian-advanced-uri)

**Steps** (to get the URL)

1. In any note, run the command: `/Advanced URI: copy URI for command`
2. Select: `<Don't specify a file>`
3. Select: `Daily notes: Open today's daily note`
4. Paste the URL into the toolbar item URL. Example:

```
obsidian://advanced-uri?vault=MyVault&commandid=daily-notes
```

### ← *Go to previous daily note.

Repeat the steps above, but select the command: `Daily notes: Open previous daily note`. Example:

```
obsidian://advanced-uri?vault=MyVault&commandid=daily-notes%253Agoto-prev
```

### → *Go to next daily note.*

Repeat the steps above, but select the command: `Daily notes: Open next daily note`. Example:

```
obsidian://advanced-uri?vault=MyVault&commandid=daily-notes%253Agoto-next
```


## Insert Template 

### *Select a template and insert it at my cursor position.*

Plugins used: [Templater](obsidian://show-plugin?id=templater-obsidian) and [Advanced URI](obsidian://show-plugin?id=obsidian-advanced-uri)

**Steps** (to get the URL)

1. In any note, run the command: `/Advanced URI: copy URI for command`
2. Select: `<Don't specify a file>`
3. Select: `Templater: Open Insert Template modal`
4. Paste the URL into the toolbar item URL. Example:

```
obsidian://advanced-uri?vault=MyVault&commandid=templater-obsidian%253Ainsert-templater
```
