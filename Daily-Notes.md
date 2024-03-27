## _Example:_ Open today's daily note

🧩 **Plugins used:**

- Core _Daily notes_ plugin
- [Advanced URI](https://github.com/Vinzent03/obsidian-advanced-uri) (install via `Community Plugins: Advanced URI`)

**Steps** (to get the URL)

1. In any note, run the command: `/Advanced URI: copy URI for command`
2. Select: `<Don't specify a file>`
3. Select: `Daily notes: Open today's daily note`
4. Paste the URL into the toolbar item URL. Example:

```
obsidian://advanced-uri?vault=MyVault&commandid=daily-notes
```

## _Example:_ ← Go to previous daily note

Repeat the steps above, but select the command: `Daily notes: Open previous daily note`. Example:

```
obsidian://advanced-uri?vault=MyVault&commandid=daily-notes%253Agoto-prev
```

## _Example:_ → Go to next daily note

Repeat the steps above, but select the command: `Daily notes: Open next daily note`. Example:

```
obsidian://advanced-uri?vault=MyVault&commandid=daily-notes%253Agoto-next
```

## Need help? 🛟

If you're having an issue with a particular plugin, please refer to their help documentation.

Otherwise, [ask a question](https://github.com/chrisgurney/obsidian-note-toolbar/discussions) or [request a feature](https://github.com/chrisgurney/obsidian-note-toolbar/discussions/categories/ideas)! If you run into something that looks like a bug, please [log an issue](https://github.com/chrisgurney/obsidian-note-toolbar/issues).