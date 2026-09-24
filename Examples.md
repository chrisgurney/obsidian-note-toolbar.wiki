> [!important]
> As of version `1.21`, Note Toolbar includes a [[built-in Gallery|Gallery]] which features 130+ items that can be added in one click/tap.
> 
> Below is an archive of the old Examples and ideas that could be added/imported in batch. [[The Gallery|Gallery]] features all of these, and more. [[Give it a try!|Gallery]]

---

Here are some ideas on how to use Note Toolbar.

Review the markdown at the bottom of each example to see what each icon does. All use built-in commands, unless otherwise mentioned.

These are just ideas. Mix and match these to create a toolbar that's uniquely yours. [Share your own examples](https://github.com/chrisgurney/obsidian-note-toolbar/discussions/categories/show-and-tell) or see what the community has contributed, and help me make this even better.

For example scripts, check out the [examples folder](https://github.com/chrisgurney/obsidian-note-toolbar/tree/master/docs/examples).

> [!tip]
> With Note Toolbar v1.14 or later, you can use the buttons below to easily add each toolbar directly to Obsidian. Alternately, copy the markdown shown, then add it as a new or existing toolbar, using the import button <img src="https://github.com/user-attachments/assets/05de8c9f-04ff-4ef3-b91d-5aa0e88213ce" width="24"/> in Note Toolbar's Settings.

## Daily Notes

Quickly navigate between daily notes.

🧩 Requires the core Daily Notes plugin. You could also use the [Periodic Notes](https://obsidian.md/plugins?id=periodic-notes) plugin to link to weekly and monthly notes.

![CleanShot 2024-10-14 at 17 41 43](https://github.com/user-attachments/assets/33668663-6e3e-44cd-b462-6f3f7b73d110)

<a href="https://chrisgurney.github.io/obsidian-note-toolbar/open.htm?uri=obsidian%3A%2F%2Fnote-toolbar%3Fimport%3D%3E%20%5B!note-toolbar%5D%20Daily%20Notes%0A%3E%20-%20%5B%3ALiArrowLeft%3A%5D()%3Cdata%20data-ntb-command%3D%22daily-notes%3Agoto-prev%22%2F%3E%20%3C!--%20Previous%20daily%20note%20--%3E%0A%3E%20-%20%5B%3ALiCalendarCheck%3A%5D()%3Cdata%20data-ntb-command%3D%22daily-notes%22%2F%3E%20%3C!--%20Today's%20daily%20note%20--%3E%0A%3E%20-%20%5B%3ALiArrowRight%3A%5D()%3Cdata%20data-ntb-command%3D%22daily-notes%3Agoto-next%22%2F%3E%20%3C!--%20Next%20daily%20note%20--%3E%0A"><img src="https://img.shields.io/badge/Add%20this%20toolbar-8A5CF5?style=plastic
" title="Add this toolbar to Obsidian"/></a>

<details>
<summary>View callout markdown</summary>

```markdown
> [!note-toolbar] Daily Notes
> - [:LiArrowLeft:]()<data data-ntb-command="daily-notes:goto-prev"/> <!-- Previous daily note -->
> - [:LiCalendarCheck:]()<data data-ntb-command="daily-notes"/> <!-- Today's daily note -->
> - [:LiArrowRight:]()<data data-ntb-command="daily-notes:goto-next"/> <!-- Next daily note -->
```
</details>

## Formatting

Add a bunch of note formatting commands. 

🧩 Some items require [Dataview ↗](https://obsidian.md/plugins?id=dataview), [Templater ↗](https://obsidian.md/plugins?id=templater-obsidian), [JS Engine ↗](https://obsidian.md/plugins?id=js-engine), and scripts from the [examples folder](https://github.com/chrisgurney/obsidian-note-toolbar/tree/master/docs/examples/scripts).

![CleanShot 2024-12-26 at 10 36 00@2x](https://github.com/user-attachments/assets/48cd46e0-e412-4eee-b97f-b46ad4bdfda4)

<a href="https://chrisgurney.github.io/obsidian-note-toolbar/open.htm?uri=obsidian%3A%2F%2Fnote-toolbar%3Fimport%3D%3E%20%5B!note-toolbar%7Cborder-even-sticky%5D%20Formatting%0A%3E%20-%20%5B%3ALiCopy%3A%5D()%3Cdata%20data-dataview%3D%22exec%22%20data-src%3D%22Scripts%2FDataview%2FCopy.js%22%2F%3E%20%3C!--%20Copy%20--%3E%0A%3E%20-%20%5B%3ALiCopy%3A%5D()%3Cdata%20data-js-engine%3D%22importExec%22%20data-src%3D%22Scripts%2FJsEngine%2FClipboard.js%22%20data-func%3D%22copy%22%2F%3E%20%3C!--%20Copy%20--%3E%0A%3E%20-%20%5B%3ALiScissors%3A%5D()%3Cdata%20data-dataview%3D%22exec%22%20data-src%3D%22Scripts%2FDataview%2FCut.js%22%2F%3E%20%3C!--%20Cut%20--%3E%0A%3E%20-%20%5B%3ALiScissors%3A%5D()%3Cdata%20data-js-engine%3D%22importExec%22%20data-src%3D%22Scripts%2FJsEngine%2FClipboard.js%22%20data-func%3D%22cut%22%2F%3E%20%3C!--%20Cut%20--%3E%0A%3E%20-%20%5B%3ALiClipboardPaste%3A%5D()%3Cdata%20data-dataview%3D%22exec%22%20data-src%3D%22Scripts%2FDataview%2FPaste.js%22%2F%3E%20%3C!--%20Paste%20--%3E%0A%3E%20-%20%5B%3ALiClipboardPaste%3A%5D()%3Cdata%20data-js-engine%3D%22importExec%22%20data-src%3D%22Scripts%2FJsEngine%2FClipboard.js%22%20data-func%3D%22paste%22%2F%3E%20%3C!--%20Paste%20--%3E%0A%3E%20-%20%5B%3ALiUndo2%3A%5D()%3Cdata%20data-dataview%3D%22executeJs%22%20data-expr%3D%22app.workspace.activeLeaf.view%3F.editor.undo()%22%2F%3E%20%3C!--%20Undo%20--%3E%0A%3E%20-%20%5B%3ALiUndo2%3A%5D()%3Cdata%20data-templater-obsidian%3D%22parseTemplate%22%20data-expr%3D%22app.workspace.activeLeaf.view%3F.editor.undo()%22%2F%3E%20%3C!--%20Undo%20--%3E%0A%3E%20-%20%5B%3ALiRedo2%3A%5D()%3Cdata%20data-dataview%3D%22executeJs%22%20data-expr%3D%22app.workspace.activeLeaf.view%3F.editor.redo()%22%2F%3E%20%3C!--%20Redo%20--%3E%0A%3E%20-%20%5B%3ALiRedo2%3A%5D()%3Cdata%20data-templater-obsidian%3D%22parseTemplate%22%20data-expr%3D%22app.workspace.activeLeaf.view%3F.editor.redo()%22%2F%3E%20%3C!--%20Redo%20--%3E%0A%3E%20-%20%5B%3ALiEraser%3A%5D()%3Cdata%20data-ntb-command%3D%22editor%3Aclear-formatting%22%2F%3E%20%3C!--%20Clear%20formatting%20--%3E%0A%3E%20-%20%5B%3ALiBold%3A%5D()%3Cdata%20data-ntb-command%3D%22editor%3Atoggle-bold%22%2F%3E%20%3C!--%20Toggle%20bold%20--%3E%0A%3E%20-%20%5B%3ALiItalic%3A%5D()%3Cdata%20data-ntb-command%3D%22editor%3Atoggle-italics%22%2F%3E%20%3C!--%20Toggle%20italics%20--%3E%0A%3E%20-%20%5B%3ALiStrikethrough%3A%5D()%3Cdata%20data-ntb-command%3D%22editor%3Atoggle-strikethrough%22%2F%3E%20%3C!--%20Toggle%20strikethrough%20--%3E%0A%3E%20-%20%5B%3ALiCode%3A%5D()%3Cdata%20data-ntb-command%3D%22editor%3Atoggle-code%22%2F%3E%20%3C!--%20Toggle%20code%20--%3E%0A%3E%20-%20%5B%3ALiCodeSquare%3A%5D()%3Cdata%20data-ntb-command%3D%22editor%3Ainsert-codeblock%22%2F%3E%20%3C!--%20Insert%20code%20block%20--%3E%0A%3E%20-%20%5B%3ALiQuote%3A%5D()%3Cdata%20data-ntb-command%3D%22editor%3Ainsert-callout%22%2F%3E%20%3C!--%20Insert%20callout%20--%3E%0A%3E%20-%20%5B%3ALiTextQuote%3A%5D()%3Cdata%20data-ntb-command%3D%22editor%3Atoggle-blockquote%22%2F%3E%20%3C!--%20Toggle%20blockquote%20--%3E%0A%3E%20-%20%5B%3ALiIndent%3A%5D()%3Cdata%20data-dataview%3D%22executeJs%22%20data-expr%3D%22app.workspace.activeLeaf.view%3F.editor.indentList()%22%2F%3E%20%3C!--%20Indent%20--%3E%0A%3E%20-%20%5B%3ALiIndent%3A%5D()%3Cdata%20data-templater-obsidian%3D%22parseTemplate%22%20data-expr%3D%22app.workspace.activeLeaf.view%3F.editor.indentList()%22%2F%3E%20%3C!--%20Indent%20--%3E%0A%3E%20-%20%5B%3ALiIndentDecrease%3A%5D()%3Cdata%20data-dataview%3D%22executeJs%22%20data-expr%3D%22app.workspace.activeLeaf.view%3F.editor.unindentList()%22%2F%3E%20%3C!--%20Unindent%20--%3E%0A%3E%20-%20%5B%3ALiIndentDecrease%3A%5D()%3Cdata%20data-templater-obsidian%3D%22parseTemplate%22%20data-expr%3D%22app.workspace.activeLeaf.view%3F.editor.unindentList()%22%2F%3E%20%3C!--%20Unindent%20--%3E%0A%3E%20-%20%5B%3ALiHighlighter%3A%5D()%3Cdata%20data-ntb-command%3D%22editor%3Atoggle-highlight%22%2F%3E%20%3C!--%20Toggle%20highlight%20--%3E%0A%3E%20-%20%5B%3ALiStickyNote%3A%5D()%3Cdata%20data-ntb-command%3D%22editor%3Ainsert-embed%22%2F%3E%20%3C!--%20Add%20embed%20--%3E%0A%3E%20-%20%5B%3ALiLink%3A%5D()%3Cdata%20data-ntb-command%3D%22editor%3Ainsert-link%22%2F%3E%20%3C!--%20Insert%20markdown%20link%20--%3E%0A%3E%20-%20%5B%3ALiTag%3A%5D()%3Cdata%20data-ntb-command%3D%22editor%3Ainsert-tag%22%2F%3E%20%3C!--%20Add%20tag%20--%3E%0A%3E%20-%20%5B%3ALiBrackets%3A%5D()%3Cdata%20data-ntb-command%3D%22editor%3Ainsert-wikilink%22%2F%3E%20%3C!--%20Add%20internal%20link%20--%3E%0A%3E%20-%20%5B%3ALiList%3A%5D()%3Cdata%20data-ntb-command%3D%22editor%3Atoggle-bullet-list%22%2F%3E%20%3C!--%20Toggle%20bullet%20--%3E%0A%3E%20-%20%5B%3ALiListChecks%3A%5D()%3Cdata%20data-ntb-command%3D%22editor%3Atoggle-checklist-status%22%2F%3E%20%3C!--%20Toggle%20checkbox%20status%20--%3E%0A%3E%20-%20%5B%3ALiPercent%3A%5D()%3Cdata%20data-ntb-command%3D%22editor%3Atoggle-comments%22%2F%3E%20%3C!--%20Toggle%20comment%20--%3E%0A%3E%20-%20%5B%3ALiListOrdered%3A%5D()%3Cdata%20data-ntb-command%3D%22editor%3Atoggle-numbered-list%22%2F%3E%20%3C!--%20Toggle%20numbered%20list%20--%3E%0A%3E%20-%20%5B%3ALiSigmaSquare%3A%5D()%3Cdata%20data-ntb-command%3D%22editor%3Ainsert-mathblock%22%2F%3E%20%3C!--%20Insert%20math%20block%20--%3E%0A%3E%20-%20%5B%3ALiSigma%3A%5D()%3Cdata%20data-ntb-command%3D%22editor%3Atoggle-inline-math%22%2F%3E%20%3C!--%20Toggle%20inline%20math%20--%3E%0A%3E%20-%20%5B%3ALiTable%3A%5D()%3Cdata%20data-ntb-command%3D%22editor%3Ainsert-table%22%2F%3E%20%3C!--%20Insert%20table%20--%3E%0A%3E%20-%20%5B%3ALiCornerRightUp%3A%5D()%3Cdata%20data-ntb-command%3D%22editor%3Aswap-line-up%22%2F%3E%20%3C!--%20Move%20line%20up%20--%3E%0A%3E%20-%20%5B%3ALiCornerRightDown%3A%5D()%3Cdata%20data-ntb-command%3D%22editor%3Aswap-line-down%22%2F%3E%20%3C!--%20Move%20line%20down%20--%3E%0A%3E%20-%20%5B%3ALiPaperclip%3A%5D()%3Cdata%20data-ntb-command%3D%22editor%3Aattach-file%22%2F%3E%20%3C!--%20Insert%20attachment%20--%3E%0A%3E%20-%20%5B%3ALiCheckSquare%3A%5D()%3Cdata%20data-ntb-command%3D%22editor%3Acycle-list-checklist%22%2F%3E%20%3C!--%20Cycle%20bullet%2Fcheckbox%20--%3E%0A"><img src="https://img.shields.io/badge/Add%20this%20toolbar-8A5CF5?style=plastic
" title="Add this toolbar to Obsidian"/></a>

<details>
<summary>View callout markdown</summary>

```markdown

> [!note-toolbar] Formatting
> - [:LiCopy:]()<data data-dataview="exec" data-src="Scripts/Dataview/Copy.js"/> <!-- Copy -->
> - [:LiCopy:]()<data data-js-engine="importExec" data-src="Scripts/JsEngine/Clipboard.js" data-func="copy"/> <!-- Copy -->
> - [:LiScissors:]()<data data-dataview="exec" data-src="Scripts/Dataview/Cut.js"/> <!-- Cut -->
> - [:LiScissors:]()<data data-js-engine="importExec" data-src="Scripts/JsEngine/Clipboard.js" data-func="cut"/> <!-- Cut -->
> - [:LiClipboardPaste:]()<data data-dataview="exec" data-src="Scripts/Dataview/Paste.js"/> <!-- Paste -->
> - [:LiClipboardPaste:]()<data data-js-engine="importExec" data-src="Scripts/JsEngine/Clipboard.js" data-func="paste"/> <!-- Paste -->
> - [:LiUndo2:]()<data data-dataview="executeJs" data-expr="app.workspace.activeLeaf.view?.editor.undo()"/> <!-- Undo -->
> - [:LiUndo2:]()<data data-templater-obsidian="parseTemplate" data-expr="app.workspace.activeLeaf.view?.editor.undo()"/> <!-- Undo -->
> - [:LiRedo2:]()<data data-dataview="executeJs" data-expr="app.workspace.activeLeaf.view?.editor.redo()"/> <!-- Redo -->
> - [:LiRedo2:]()<data data-templater-obsidian="parseTemplate" data-expr="app.workspace.activeLeaf.view?.editor.redo()"/> <!-- Redo -->
> - [:LiEraser:]()<data data-ntb-command="editor:clear-formatting"/> <!-- Clear formatting -->
> - [:LiBold:]()<data data-ntb-command="editor:toggle-bold"/> <!-- Toggle bold -->
> - [:LiItalic:]()<data data-ntb-command="editor:toggle-italics"/> <!-- Toggle italics -->
> - [:LiStrikethrough:]()<data data-ntb-command="editor:toggle-strikethrough"/> <!-- Toggle strikethrough -->
> - [:LiCode:]()<data data-ntb-command="editor:toggle-code"/> <!-- Toggle code -->
> - [:LiCodeSquare:]()<data data-ntb-command="editor:insert-codeblock"/> <!-- Insert code block -->
> - [:LiQuote:]()<data data-ntb-command="editor:insert-callout"/> <!-- Insert callout -->
> - [:LiTextQuote:]()<data data-ntb-command="editor:toggle-blockquote"/> <!-- Toggle blockquote -->
> - [:LiIndent:]()<data data-dataview="executeJs" data-expr="app.workspace.activeLeaf.view?.editor.indentList()"/> <!-- Indent -->
> - [:LiIndent:]()<data data-templater-obsidian="parseTemplate" data-expr="app.workspace.activeLeaf.view?.editor.indentList()"/> <!-- Indent -->
> - [:LiIndentDecrease:]()<data data-dataview="executeJs" data-expr="app.workspace.activeLeaf.view?.editor.unindentList()"/> <!-- Unindent -->
> - [:LiIndentDecrease:]()<data data-templater-obsidian="parseTemplate" data-expr="app.workspace.activeLeaf.view?.editor.unindentList()"/> <!-- Unindent -->
> - [:LiHighlighter:]()<data data-ntb-command="editor:toggle-highlight"/> <!-- Toggle highlight -->
> - [:LiStickyNote:]()<data data-ntb-command="editor:insert-embed"/> <!-- Add embed -->
> - [:LiLink:]()<data data-ntb-command="editor:insert-link"/> <!-- Insert markdown link -->
> - [:LiTag:]()<data data-ntb-command="editor:insert-tag"/> <!-- Add tag -->
> - [:LiBrackets:]()<data data-ntb-command="editor:insert-wikilink"/> <!-- Add internal link -->
> - [:LiList:]()<data data-ntb-command="editor:toggle-bullet-list"/> <!-- Toggle bullet -->
> - [:LiListChecks:]()<data data-ntb-command="editor:toggle-checklist-status"/> <!-- Toggle checkbox status -->
> - [:LiPercent:]()<data data-ntb-command="editor:toggle-comments"/> <!-- Toggle comment -->
> - [:LiListOrdered:]()<data data-ntb-command="editor:toggle-numbered-list"/> <!-- Toggle numbered list -->
> - [:LiSigmaSquare:]()<data data-ntb-command="editor:insert-mathblock"/> <!-- Insert math block -->
> - [:LiSigma:]()<data data-ntb-command="editor:toggle-inline-math"/> <!-- Toggle inline math -->
> - [:LiTable:]()<data data-ntb-command="editor:insert-table"/> <!-- Insert table -->
> - [:LiCornerRightUp:]()<data data-ntb-command="editor:swap-line-up"/> <!-- Move line up -->
> - [:LiCornerRightDown:]()<data data-ntb-command="editor:swap-line-down"/> <!-- Move line down -->
> - [:LiPaperclip:]()<data data-ntb-command="editor:attach-file"/> <!-- Insert attachment -->
> - [:LiCheckSquare:]()<data data-ntb-command="editor:cycle-list-checklist"/> <!-- Cycle bullet/checkbox -->
```

</details>

## Insert items

Insert attachments, callouts, tables, and other items into your notes.

![CleanShot 2024-10-14 at 17 42 34](https://github.com/user-attachments/assets/9b55d19e-5867-46b0-b970-d0e79cd7e473)

<a href="https://chrisgurney.github.io/obsidian-note-toolbar/open.htm?uri=obsidian%3A%2F%2Fnote-toolbar%3Fimport%3D%3E%20%5B!note-toolbar%5D%20Insert...%0A%3E%20-%20%5B%3ALiPaperclip%3A%5D()%3Cdata%20data-ntb-command%3D%22editor%3Aattach-file%22%2F%3E%20%3C!--%20Insert%20attachment%20--%3E%0A%3E%20-%20%5B%3ALiAlertTriangle%3A%5D()%3Cdata%20data-ntb-command%3D%22editor%3Ainsert-callout%22%2F%3E%20%3C!--%20Insert%20callout%20--%3E%0A%3E%20-%20%5B%3ALiSquareCode%3A%5D()%3Cdata%20data-ntb-command%3D%22editor%3Ainsert-codeblock%22%2F%3E%20%3C!--%20Insert%20code%20block%20--%3E%0A%3E%20-%20%5B%3ALiLineHorizontal%3A%5D()%3Cdata%20data-ntb-command%3D%22editor%3Ainsert-horizontal-rule%22%2F%3E%20%3C!--%20Insert%20horizontal%20rule%20--%3E%0A%3E%20-%20%5B%3ALiFunctionSquare%3A%5D()%3Cdata%20data-ntb-command%3D%22editor%3Ainsert-mathblock%22%2F%3E%20%3C!--%20Insert%20math%20block%20--%3E%0A%3E%20-%20%5B%3ALiTable2%3A%5D()%3Cdata%20data-ntb-command%3D%22editor%3Ainsert-table%22%2F%3E%20%3C!--%20Insert%20table%20--%3E%0A"><img src="https://img.shields.io/badge/Add%20this%20toolbar-8A5CF5?style=plastic
" title="Add this toolbar to Obsidian"/></a>

<details>
<summary>View callout markdown</summary>

```markdown
> [!note-toolbar] Insert...
> - [:LiPaperclip:]()<data data-ntb-command="editor:attach-file"/> <!-- Insert attachment -->
> - [:LiAlertTriangle:]()<data data-ntb-command="editor:insert-callout"/> <!-- Insert callout -->
> - [:LiSquareCode:]()<data data-ntb-command="editor:insert-codeblock"/> <!-- Insert code block -->
> - [:LiLineHorizontal:]()<data data-ntb-command="editor:insert-horizontal-rule"/> <!-- Insert horizontal rule -->
> - [:LiFunctionSquare:]()<data data-ntb-command="editor:insert-mathblock"/> <!-- Insert math block -->
> - [:LiTable2:]()<data data-ntb-command="editor:insert-table"/> <!-- Insert table -->
```

</details>

## Note Toolbar shortcuts

Access to the Quick Tools window, the current toolbar's settings, and help documentation.

![CleanShot 2024-10-14 at 17 43 31](https://github.com/user-attachments/assets/933af86d-31da-44ab-9958-590b43918da0)

<a href="https://chrisgurney.github.io/obsidian-note-toolbar/open.htm?uri=obsidian%3A%2F%2Fnote-toolbar%3Fimport%3D%3E%20%5B!note-toolbar%5D%20Note%20Toolbar%0A%3E%20-%20%5B%3ALiPackageSearch%3A%5D()%3Cdata%20data-ntb-command%3D%22note-toolbar%3Aopen-toolbar-suggester%22%2F%3E%20%3C!--%20Open%20quick%20toolbars%20--%3E%0A%3E%20-%20%5B%3ALiRocket%3A%5D()%3Cdata%20data-ntb-command%3D%22note-toolbar%3Aopen-item-suggester%22%2F%3E%20%3C!--%20Open%20quick%20tools%20--%3E%0A%3E%20-%20%5B%3ALiSettings2%3A%5D()%3Cdata%20data-ntb-command%3D%22note-toolbar%3Aopen-toolbar-settings%22%2F%3E%20%3C!--%20Open%20toolbar%20settings%20--%3E%0A%3E%20-%20%5B%3ALiBook%3A%5D(%3Chttps%3A%2F%2Fgithub.com%2Fchrisgurney%2Fobsidian-note-toolbar%2Fwiki%3E)%20%3C!--%20Note%20Toolbar%20User%20Guide%20--%3E%0A"><img src="https://img.shields.io/badge/Add%20this%20toolbar-8A5CF5?style=plastic
" title="Add this toolbar to Obsidian"/></a>

<details>
<summary>View callout markdown</summary>

```markdown
> [!note-toolbar] Note Toolbar
> - [:LiPackageSearch:]()<data data-ntb-command="note-toolbar:open-toolbar-suggester"/> <!-- Open quick toolbars -->
> - [:LiRocket:]()<data data-ntb-command="note-toolbar:open-item-suggester"/> <!-- Open quick tools -->
> - [:LiSettings2:]()<data data-ntb-command="note-toolbar:open-toolbar-settings"/> <!-- Open toolbar settings -->
> - [:LiBook:](https://github.com/chrisgurney/obsidian-note-toolbar/wiki) <!-- Note Toolbar User Guide -->
```

</details>

## Note tools

A few tools you might want in most notes. Mix and match with other tools from other toolbars.

![CleanShot 2024-10-14 at 17 44 46](https://github.com/user-attachments/assets/fce77f8c-03da-46da-9f3a-d817ee67d751)

<a href="https://chrisgurney.github.io/obsidian-note-toolbar/open.htm?uri=obsidian%3A%2F%2Fnote-toolbar%3Fimport%3D%3E%20%5B!note-toolbar%5D%20Note%20Tools%0A%3E%20-%20%5B%3ALiFile%3A%5D()%3Cdata%20data-ntb-command%3D%22file-explorer%3Anew-file%22%2F%3E%20%3C!--%20New%20note%20--%3E%0A%3E%20-%20%5B%3ALiTableProperties%3A%5D()%3Cdata%20data-ntb-command%3D%22note-toolbar%3Atoggle-properties%22%2F%3E%20%3C!--%20Toggle%20Properties%20--%3E%0A%3E%20-%20%5B%3ALiPin%3A%5D()%3Cdata%20data-ntb-command%3D%22workspace%3Atoggle-pin%22%2F%3E%20%3C!--%20Toggle%20pin%20--%3E%0A%3E%20-%20%5B%3ALiShare%3A%5D()%3Cdata%20data-ntb-command%3D%22workspace%3Acopy-url%22%2F%3E%20%3C!--%20Copy%20Obsidian%20URL%20--%3E%0A"><img src="https://img.shields.io/badge/Add%20this%20toolbar-8A5CF5?style=plastic
" title="Add this toolbar to Obsidian"/></a>

<details>
<summary>View callout markdown</summary>

```markdown
> [!note-toolbar] Note Tools
> - [:LiFile:]()<data data-ntb-command="file-explorer:new-file"/> <!-- New note -->
> - [:LiTableProperties:]()<data data-ntb-command="note-toolbar:toggle-properties"/> <!-- Toggle Properties -->
> - [:LiPin:]()<data data-ntb-command="workspace:toggle-pin"/> <!-- Toggle pin -->
> - [:LiShare:]()<data data-ntb-command="workspace:copy-url"/> <!-- Copy Obsidian URL -->
```

</details>

## Obsidian Help

Items that give you quick access to Obsidian's help documentation, Markdown reference, other resources, and settings.

![CleanShot 2024-10-14 at 17 40 33](https://github.com/user-attachments/assets/5dba051d-341f-4971-a947-0178441b464b)

<a href="https://chrisgurney.github.io/obsidian-note-toolbar/open.htm?uri=obsidian%3A%2F%2Fnote-toolbar%3Fimport%3D%3E%20%5B!note-toolbar%5D%20Obsidian%20Help%0A%3E%20-%20%5B%3ALiBook%3A%5D(%3Chttps%3A%2F%2Fhelp.obsidian.md%2F%3E)%20%3C!--%20Obsidian%20help%20site%20--%3E%0A%3E%20-%20%5B%3ALiBookDown%3A%5D(%3Chttps%3A%2F%2Fhelp.obsidian.md%2FEditing%2Band%2Bformatting%2FBasic%2Bformatting%2Bsyntax%3E)%20%3C!--%20Markdown%20reference%20--%3E%0A%3E%20-%20%5B%3ALiMessageCircle%3A%5D(%3Chttps%3A%2F%2Fforum.obsidian.md%2F%3E)%20%3C!--%20Obsidian%20forum%20--%3E%0A%3E%20-%20%5B%3ALiMessagesSquare%3A%5D(%3Chttps%3A%2F%2Fwww.reddit.com%2Fr%2FObsidianMD%2F%3E)%20%3C!--%20Obsidian%20subreddit%20--%3E%0A%3E%20-%20%5B%3ALiDiscord%3A%5D(%3Chttps%3A%2F%2Fdiscord.gg%2Fobsidianmd%3E)%20%3C!--%20Obsidian%20Discord%20--%3E%0A%3E%20-%20%5B%3ALiSettings%3A%5D()%3Cdata%20data-ntb-command%3D%22app%3Aopen-settings%22%2F%3E%20%3C!--%20Open%20settings%20--%3E%0A"><img src="https://img.shields.io/badge/Add%20this%20toolbar-8A5CF5?style=plastic
" title="Add this toolbar to Obsidian"/></a>

<details>
<summary>View callout markdown</summary>

```markdown
> [!note-toolbar] Obsidian Help
> - [:LiBook:](https://help.obsidian.md/) <!-- Obsidian help site -->
> - [:LiBookDown:](https://help.obsidian.md/Editing+and+formatting/Basic+formatting+syntax) <!-- Markdown reference -->
> - [:LiMessageCircle:](https://forum.obsidian.md/) <!-- Obsidian forum -->
> - [:LiMessagesSquare:](https://www.reddit.com/r/ObsidianMD/) <!-- Obsidian subreddit -->
> - [:LiDiscord:](https://discord.gg/obsidianmd) <!-- Obsidian Discord -->
> - [:LiSettings:]()<data data-ntb-command="app:open-settings"/> <!-- Open settings -->
```

</details>

## Obsidian Sync

If you're an Obsidian Sync user, see the change history of your current note.

🧩 Requires the [Obsidian Sync ↗](https://obsidian.md/sync) service.

![CleanShot 2024-10-14 at 17 46 01](https://github.com/user-attachments/assets/a1801a43-cad7-4ced-82e5-e9290581c30e)

<a href="https://chrisgurney.github.io/obsidian-note-toolbar/open.htm?uri=obsidian%3A%2F%2Fnote-toolbar%3Fimport%3D%3E%20%5B!note-toolbar%5D%20Obsidian%20Sync%0A%3E%20-%20%5B%3ALiFileClock%3A%5D()%3Cdata%20data-ntb-command%3D%22sync%3Aview-version-history%22%2F%3E%20%3C!--%20Version%20history%20for%20current%20file%20--%3E%0A"><img src="https://img.shields.io/badge/Add%20this%20toolbar-8A5CF5?style=plastic
" title="Add this toolbar to Obsidian"/></a>

<details>
<summary>View callout markdown</summary>

```markdown
> [!note-toolbar] Obsidian Sync
> - [:LiFileClock:]()<data data-ntb-command="sync:view-version-history"/> <!-- Version history for current file -->
```

</details>

## Search

Search across all files or the current file. Open the bookmarks panel.

![CleanShot 2024-10-14 at 17 46 51](https://github.com/user-attachments/assets/69b0b402-0f62-40fd-bb9f-7c85f03bdfb9)

<a href="https://chrisgurney.github.io/obsidian-note-toolbar/open.htm?uri=obsidian%3A%2F%2Fnote-toolbar%3Fimport%3D%3E%20%5B!note-toolbar%5D%20Search%0A%3E%20-%20%5B%3ALiFileSearch%3A%5D()%3Cdata%20data-ntb-command%3D%22editor%3Aopen-search-replace%22%2F%3E%20%3C!--%20Search%20%26%20replace%20in%20current%20file%20--%3E%0A%3E%20-%20%5B%3ALiSearch%3A%5D()%3Cdata%20data-ntb-command%3D%22global-search%3Aopen%22%2F%3E%20%3C!--%20Search%20in%20all%20files%20--%3E%0A%3E%20-%20%5B%3ALiBookmark%3A%5D()%3Cdata%20data-ntb-command%3D%22bookmarks%3Aopen%22%2F%3E%20%3C!--%20Show%20bookmarks%20--%3E%0A"><img src="https://img.shields.io/badge/Add%20this%20toolbar-8A5CF5?style=plastic
" title="Add this toolbar to Obsidian"/></a>

<details>
<summary>View callout markdown</summary>

```markdown
> [!note-toolbar] Search
> - [:LiFileSearch:]()<data data-ntb-command="editor:open-search-replace"/> <!-- Search & replace in current file -->
> - [:LiSearch:]()<data data-ntb-command="global-search:open"/> <!-- Search in all files -->
> - [:LiBookmark:]()<data data-ntb-command="bookmarks:open"/> <!-- Show bookmarks -->
```

</details>

## Switch themes and views

Move between different themes and modes.

![CleanShot 2024-10-14 at 17 47 18](https://github.com/user-attachments/assets/ed3a72a1-adc2-4940-853f-3615ef7b2fbc)

<a href="https://chrisgurney.github.io/obsidian-note-toolbar/open.htm?uri=obsidian%3A%2F%2Fnote-toolbar%3Fimport%3D%3E%20%5B!note-toolbar%5D%20Theme%20Tools%0A%3E%20-%20%5B%3ALiSun%3A%5D()%3Cdata%20data-ntb-command%3D%22theme%3Ause-light%22%2F%3E%20%3C!--%20Use%20light%20mode%20--%3E%0A%3E%20-%20%5B%3ALiMoon%3A%5D()%3Cdata%20data-ntb-command%3D%22theme%3Ause-dark%22%2F%3E%20%3C!--%20Use%20dark%20mode%20--%3E%0A%3E%20-%20%5B%3ALiVenetianMask%3A%5D()%3Cdata%20data-ntb-command%3D%22theme%3Aswitch%22%2F%3E%20%3C!--%20Change%20theme%20--%3E%0A%3E%20-%20%5B%3ALiBookOpen%3A%5D()%3Cdata%20data-ntb-command%3D%22markdown%3Atoggle-preview%22%2F%3E%20%3C!--%20Toggle%20reading%20view%20--%3E%0A%3E%20-%20%5B%3ALiCode2%3A%5D()%3Cdata%20data-ntb-command%3D%22editor%3Atoggle-source%22%2F%3E%20%3C!--%20Toggle%20Live%20Preview%2FSource%20mode%20--%3E%0A"><img src="https://img.shields.io/badge/Add%20this%20toolbar-8A5CF5?style=plastic
" title="Add this toolbar to Obsidian"/></a>

<details>
<summary>View callout markdown</summary>

```markdown
> [!note-toolbar] Theme Tools
> - [:LiSun:]()<data data-ntb-command="theme:use-light"/> <!-- Use light mode -->
> - [:LiMoon:]()<data data-ntb-command="theme:use-dark"/> <!-- Use dark mode -->
> - [:LiVenetianMask:]()<data data-ntb-command="theme:switch"/> <!-- Change theme -->
> - [:LiBookOpen:]()<data data-ntb-command="markdown:toggle-preview"/> <!-- Toggle reading view -->
> - [:LiCode2:]()<data data-ntb-command="editor:toggle-source"/> <!-- Toggle Live Preview/Source mode -->
```

</details>

## Templater

Insert and create new notes from templates.

Use the [[Templater item type|Templater]], or bind your template to a hotkey in Templater's settings to expose a command you can use from Note Toolbar.

🧩 Requires the [Templater ↗](https://obsidian.md/plugins?id=templater-obsidian) plugin.

![CleanShot 2024-10-14 at 17 47 47](https://github.com/user-attachments/assets/69cd3af6-84e8-43b3-af8c-2efd364fb6cb)

<a href="https://chrisgurney.github.io/obsidian-note-toolbar/open.htm?uri=obsidian%3A%2F%2Fnote-toolbar%3Fimport%3D%3E%20%5B!note-toolbar%5D%20Templater%0A%3E%20-%20%5B%3ALiTemplaterIcon%3A%5D()%3Cdata%20data-ntb-command%3D%22templater-obsidian%3Ainsert-templater%22%2F%3E%20%3C!--%20Insert%20template%20--%3E%0A%3E%20-%20%5B%3ALiPercentSquare%3A%5D()%3Cdata%20data-ntb-command%3D%22templater-obsidian%3Acreate-new-note-from-template%22%2F%3E%20%3C!--%20New%20note%20from%20template%20--%3E%0A"><img src="https://img.shields.io/badge/Add%20this%20toolbar-8A5CF5?style=plastic
" title="Add this toolbar to Obsidian"/></a>

<details>
<summary>View callout markdown</summary>

```markdown
> [!note-toolbar] Templater
> - [:LiTemplaterIcon:]()<data data-ntb-command="templater-obsidian:insert-templater"/> <!-- Insert template -->
> - [:LiPercentSquare:]()<data data-ntb-command="templater-obsidian:create-new-note-from-template"/> <!-- New note from template -->
```

</details>

## Vault navigation

Get around your vault quickly: Use [[variables]] to use a property (`Up` in this case) to move to a related note. Add a shortcut back to your _Home_ note or dashboard. Consider adding the `Navigate back` and `Navigate forward` commands for convenient access, or the `Go to... tab` commands for quicker access on mobile.

![CleanShot 2024-10-14 at 17 48 12](https://github.com/user-attachments/assets/37f33231-3d9c-473f-84bd-a71ad9fec9d7)

<a href="https://chrisgurney.github.io/obsidian-note-toolbar/open.htm?uri=obsidian%3A%2F%2Fnote-toolbar%3Fimport%3D%3E%20%5B!note-toolbar%5D%20Vault%20Navigation%0A%3E%20-%20%5B%3ALiArrowUpLeft%3A%20%7B%7Bprop_up%7D%7D%5D(%3C%7B%7Bprop_up%7D%7D%3E)%20%3C!--%20Go%20up%20--%3E%0A%3E%20-%20%5B%5BHome.md%7C%3ALiHome%3A%5D%5D%20%3C!--%20Home%20--%3E%0A%3E%20-%20%5B%3ALiBookmark%3A%5D()%3Cdata%20data-ntb-command%3D%22bookmarks%3Aopen%22%2F%3E%20%3C!--%20Show%20bookmarks%20--%3E%0A"><img src="https://img.shields.io/badge/Add%20this%20toolbar-8A5CF5?style=plastic
" title="Add this toolbar to Obsidian"/></a>

<details>
<summary>View callout markdown</summary>

```markdown
> [!note-toolbar] Vault Navigation
> - [:LiArrowUpLeft: {{prop_up}}]({{prop_up}}) <!-- Go up -->
> - [[Home|:LiHome:]] <!-- Home -->
> - [:LiBookmark:]()<data data-ntb-command="bookmarks:open"/> <!-- Show bookmarks -->
```

</details>

More about [[Navigation]].

## More ideas

- Show your [[actual bookmarks|Bookmarks]] in a toolbar with Dataview
- Execute [[Shell Commands]] with the Shell Commands plugin
- Launch Apple Shortcuts (via [Shortcut Launcher](https://github.com/macstories/obsidian-shortcut-launcher)) • [Related reading ↗](https://heydingus.net/blog/2022/2/shortcuts-tips-contextualize-your-tasks-with-shortcuts-run-from-urls/)
- Start Pomodoro timer (via `Status Bar Pomodoro Timer: Start pomodoro` command from [Status Bar Pomo Timer](https://github.com/kzhovn/statusbar-pomo-obsidian))

See the [Show and Tell](https://github.com/chrisgurney/obsidian-note-toolbar/discussions/categories/show-and-tell) discussion for examples of toolbars in practice... and help add to it!

## Need help? 🛟

If you're having an issue with a particular plugin, please refer to their help documentation.

Otherwise, [ask a question](https://github.com/chrisgurney/obsidian-note-toolbar/discussions) or [request a feature](https://github.com/chrisgurney/obsidian-note-toolbar/discussions/categories/ideas)! If you run into something that looks like a bug, please [log an issue](https://github.com/chrisgurney/obsidian-note-toolbar/issues).