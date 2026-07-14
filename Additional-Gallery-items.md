This page provides more examples of items to add to your toolbars that make use of the clipboard, and reading/writing files within your vault.

> These items were previously included in the [[Gallery]] but have been moved here because they require access to external resources or vault content. Review the scripts before adding these items to a toolbar.

## Instructions

Use the _Add this item_ button to add it to Obsidian, or: 

1. Create a **JavaScript** type item (unless otherwise noted)
2. Select **Evaluate JavaScript**
3. Enter the script for the selected item, below

## List of items

### Clipboard

| Item | Description |
|------|-------------|
| [Copy to clipboard](#copy-to-clipboard) | Copies the selected text to the clipboard. |
| [Cut to clipboard](#cut-to-clipboard) | Cuts the selected text to the clipboard. |
| [Paste from clipboard](#paste-from-clipboard) | Inserts clipboard text at the cursor position in the editor. |
| [Copy link to block](#copy-link-to-block) | Copies a wiki link to the current block (based on block ID or line metadata). |
| [Copy note content](#copy-note-content) | Copies the note body to the clipboard, excluding frontmatter. |
| [Paste external embed](#paste-external-embed) | Pastes an embedded external link. Checks the clipboard for a link first, otherwise prompts for a link. |

### Files

| Item | Description |
|------|-------------|
| [Append text to file](#append-text-to-file) | Prompts for input text and appends it to a specified file in the vault. |
| [Display file list](#display-file-list) | Displays a list of files from a folder (defaults to current note folder, excludes current file). _Requires Dataview._ |
| [Open file in new tab](#open-file-in-new-tab) | Opens the selected file in a new tab. |

### Note Toolbar

| Item | Description |
|------|-------------|
| [Backup Note Toolbar data](#backup-note-toolbar-data) | Creates a timestamped backup of the plugin’s `data.json` configuration file in the vault. |
| [Export all toolbars to callouts](#export-all-toolbars-to-callouts) | Exports all toolbars into a markdown file formatted as callouts for sharing or reuse. |

---

## Clipboard

Move note text to and from the clipboard, for use in other applications.

### Copy to clipboard

Copies the selected text to the clipboard.

<a href="https://chrisgurney.github.io/obsidian-note-toolbar/open.htm?uri=obsidian%3A%2F%2Fnote-toolbar%3Fimport%3D%0A%3E%20-%20%5B%3ALiClipboardCopy%3A%5D()%3Cdata%20data-javascript%3D%22evaluate%22%20data-expr%3D%22const%20e%20%3D%20ntb.app.workspace.activeLeaf.view%3F.editor%3B%20try%20%7B%20await%20activeWindow.navigator.clipboard.writeText(e.getSelection())%3B%20e%3F.focus()%3B%20%7D%20catch%20(e)%20%7B%20console.error(e)%3B%20new%20Notice('Error%3A%20Please%20check%20console%20for%20details')%3B%20%7D%22%2F%3E%20%3C!--%20Copy%20--%3E"><img src="https://img.shields.io/badge/Add%20this%20item-8A5CF5?style=plastic
" title="Add this item to Obsidian"/></a>

<details>
<summary><code>View script...</code></summary>
<code>

```js
const e = ntb.app.workspace.activeLeaf.view?.editor;
try { 
  await activeWindow.navigator.clipboard.writeText(e.getSelection());
  e?.focus(); 
} 
catch (e) { 
  console.error(e); 
  new Notice('Error: Please check console for details'); 
}
```
</code>
</details>

### Cut to clipboard

Cuts the selected text to the clipboard.

<a href="https://chrisgurney.github.io/obsidian-note-toolbar/open.htm?uri=obsidian%3A%2F%2Fnote-toolbar%3Fimport%3D%0A%3E%20-%20%5B%3ALiScissors%3A%5D()%3Cdata%20data-javascript%3D%22evaluate%22%20data-expr%3D%22const%20e%20%3D%20ntb.app.workspace.activeLeaf.view%3F.editor%3B%20try%20%7B%20await%20activeWindow.navigator.clipboard.writeText(e.getSelection())%3B%20e.replaceSelection('')%3B%20e%3F.focus()%3B%20%7D%20catch%20(e)%20%7B%20console.error(e)%3B%20new%20Notice('Error%3A%20Please%20check%20console%20for%20details')%3B%20%7D%22%2F%3E%20%3C!--%20Cut%20--%3E"><img src="https://img.shields.io/badge/Add%20this%20item-8A5CF5?style=plastic
" title="Add this item to Obsidian"/></a>

<details>
<summary><code>View script...</code></summary>
<code>

```js
const e = ntb.app.workspace.activeLeaf.view?.editor;
try { 
  await activeWindow.navigator.clipboard.writeText(e.getSelection()); 
  e.replaceSelection(''); 
  e?.focus(); 
} 
catch (e) { 
  console.error(e); 
  new Notice('Error: Please check console for details'); 
}
```
</code>
</details>

### Paste from clipboard

Pastes the text from the clipboard into your note.

<a href="https://chrisgurney.github.io/obsidian-note-toolbar/open.htm?uri=obsidian%3A%2F%2Fnote-toolbar%3Fimport%3D%0A%3E%20-%20%5B%3ALiClipboardPaste%3A%5D()%3Cdata%20data-javascript%3D%22evaluate%22%20data-expr%3D%22const%20e%20%3D%20ntb.app.workspace.activeLeaf.view%3F.editor%3B%20try%20%7B%20let%20rs%20%3D%20e.replaceSelection%3B%20let%20text%20%3D%20await%20activeWindow.navigator.clipboard.readText()%3B%20if%20(text)%20rs.apply(e%2C%20%5Btext%5D)%3B%20e%3F.focus()%3B%20%7D%20catch%20(e)%20%7B%20console.error(e)%3B%20new%20Notice('Error%3A%20Please%20check%20console%20for%20details')%3B%20%7D%22%2F%3E%20%3C!--%20Paste%20--%3E"><img src="https://img.shields.io/badge/Add%20this%20item-8A5CF5?style=plastic
" title="Add this item to Obsidian"/></a>

<details>
<summary><code>View script...</code></summary>
<code>

```js
const e = ntb.app.workspace.activeLeaf.view?.editor;
try { 
  let rs = e.replaceSelection;
  let text = await activeWindow.navigator.clipboard.readText();
  if (text) rs.apply(e, [text]); e?.focus();
}
catch (e) { 
  console.error(e);
  new Notice('Error: Please check console for details');
}
```
</code>
</details>

### Copy link to block

Copies a [link to the current block ↗](https://obsidian.md/help/links#Link+to+a+block+in+a+note) to the clipboard, if there is one.

<a href="https://chrisgurney.github.io/obsidian-note-toolbar/open.htm?uri=obsidian%3A%2F%2Fnote-toolbar%3Fimport%3D%0A%3E%20-%20%5B%3ALiLink2%3A%5D()%3Cdata%20data-javascript%3D%22evaluate%22%20data-expr%3D%22const%20editor%20%3D%20ntb.app.workspace.activeEditor%3F.editor%3B%20const%20file%20%3D%20ntb.app.workspace.getActiveFile()%3B%20const%20line%20%3D%20editor%3F.getCursor().line%3B%20const%20blockId%20%3D%20editor%3F.getLine(line).match(%2F%5C%5E(%5B%5Cw-%5D%2B)%2F)%3F.%5B1%5D%20%3F%3F%20app.metadataCache.getFileCache(file)%3F.blocks%3F.%5Bline%5D%3F.id%3B%20if%20(blockId)%20%7B%20window.navigator.clipboard.writeText(%60%5B%5B%24%7Bfile.path%7D%23%5E%24%7BblockId%7D%5D%5D%60)%3B%20new%20Notice('Copied%20to%20clipboard')%3B%20%7D%20else%20%7B%20new%20Notice('No%20block%20ID%20found')%3B%20%7D%22%2F%3E%20%3C!--%20Copy%20link%20to%20block%20--%3E"><img src="https://img.shields.io/badge/Add%20this%20item-8A5CF5?style=plastic
" title="Add this item to Obsidian"/></a>

<details>
<summary><code>View script...</code></summary>
<code>

```js
const editor = ntb.app.workspace.activeEditor?.editor;
const file = ntb.app.workspace.getActiveFile();
const line = editor?.getCursor().line;

const blockId =
    editor?.getLine(line).match(/\^([\w-]+)/)?.[1] ??
    app.metadataCache.getFileCache(file)?.blocks?.[line]?.id;

if (blockId) {
    window.navigator.clipboard.writeText(`[[${file.path}#^${blockId}]]`);
    new Notice('Copied to clipboard');
}
else {
    new Notice('No block ID found');
}
```
</code>
</details>

### Copy note content

Copy body of the note to the clipboard, ignoring frontmatter.

<a href="https://chrisgurney.github.io/obsidian-note-toolbar/open.htm?uri=obsidian%3A%2F%2Fnote-toolbar%3Fimport%3D%0A%3E%20-%20%5B%3ALiClipboardCheck%3A%5D()%3Cdata%20data-javascript%3D%22evaluate%22%20data-expr%3D%22const%20editor%20%3D%20ntb.app.workspace.activeLeaf.view%3F.editor%3B%20if%20(!editor)%20return%3B%20const%20body%20%3D%20editor%20.getValue()%20.replace(%2F%5E---%5Cn%5B%5Cs%5CS%5D*%3F%5Cn---%5Cn*%2F%2C%20'')%3B%20await%20activeWindow.navigator.clipboard.writeText(body)%3B%20new%20Notice('Copied%20to%20clipboard')%3B%22%2F%3E%20%3C!--%20Copy%20note%20content%20--%3E"><img src="https://img.shields.io/badge/Add%20this%20item-8A5CF5?style=plastic
" title="Add this item to Obsidian"/></a>

<details>
<summary><code>View script...</code></summary>
<code>

```js
const editor = ntb.app.workspace.activeLeaf.view?.editor;
if (!editor) return;

const body = editor
    .getValue()
    .replace(/^---\n[\s\S]*?\n---\n*/, '');

await activeWindow.navigator.clipboard.writeText(body);
new Notice('Copied to clipboard');
```
</code>
</details>

### Paste external embed

Add an embedded external link. Checks the clipboard for a valid media link first (defined in the list of allowed hosts), otherwise prompts for a link.

<a href="https://chrisgurney.github.io/obsidian-note-toolbar/open.htm?uri=obsidian%3A%2F%2Fnote-toolbar%3Fimport%3D%0A%3E%20-%20%5B%3ALiImagePlay%3A%5D()%3Cdata%20data-javascript%3D%22evaluate%22%20data-expr%3D%22let%20url%20%3D%20''%3B%20try%20%7B%20url%20%3D%20(await%20activeWindow.navigator.clipboard.readText()).trim()%3B%20%7D%20catch%20%7B%7D%20const%20allowedHosts%20%3D%20%5B'youtube'%5D%3B%20const%20isAllowed%20%3D%20(u)%20%3D%26gt%3B%20%7B%20if%20(!URL.canParse(u))%20return%20false%3B%20const%20host%20%3D%20new%20URL(u).hostname%3B%20return%20allowedHosts.some(h%20%3D%26gt%3B%20host.includes(h))%3B%20%7D%3B%20if%20(!isAllowed(url))%20%7B%20url%20%3D%20(await%20ntb.prompt(%7B%20placeholder%3A%20'Paste%20a%20supported%20media%20URL'%20%7D))%20%3F%3F%20''%3B%20%7D%20if%20(isAllowed(url))%20ntb.setSelection(%60!%5B%5D(%24%7Burl%7D)%60)%3B%22%2F%3E%20%3C!--%20Paste%20external%20embed%20--%3E"><img src="https://img.shields.io/badge/Add%20this%20item-8A5CF5?style=plastic
" title="Add this item to Obsidian"/></a>

<details>
<summary><code>View script...</code></summary>
<code>

```js
let url = '';

try { url = (await activeWindow.navigator.clipboard.readText()).trim(); } catch {}

const allowedHosts = ['youtube'];

const isAllowed = (u) => {
    if (!URL.canParse(u)) return false;
    const host = new URL(u).hostname;
    return allowedHosts.some(h => host.includes(h));
};

if (!isAllowed(url)) {
    url = (await ntb.prompt({ placeholder: 'Paste a supported media URL' })) ?? '';
}

if (isAllowed(url)) ntb.setSelection(`![](${url})`);
```
</code>
</details>

## Files

Tools for working with files.

### Append text to file

Appends the prompted text to a file you specify.

<details>
<summary><code>View script...</code></summary>
<code>

```js
const filePath = 'File.md'; // CHANGE THIS TO ANY FILE

const file = ntb.app.vault.getAbstractFileByPath(filePath);
if (!file) {
    new Notice('File does not exist');
    return;
}

const text = await ntb.prompt({ large: true });
if (!text) return;

const content = await ntb.app.vault.read(file);
await ntb.app.vault.modify(file, `${content}\n\n${text}`);
```
</code>
</details>

### Open file in new tab

Opens the selected file in a new tab and switches to it.

<a href="https://chrisgurney.github.io/obsidian-note-toolbar/open.htm?uri=obsidian%3A%2F%2Fnote-toolbar%3Fimport%3D%0A%3E%20-%20%5B%3ALiFilePlus%3A%5D()%3Cdata%20data-javascript%3D%22evaluate%22%20data-expr%3D%22const%20file%20%3D%20await%20ntb.fileSuggester(%20ntb.app.vault.getAllLoadedFiles()%2C%20%7Bfilesonly%3A%20true%7D%20)%3B%20if%20(file)%20%7B%20const%20leaf%20%3D%20ntb.app.workspace.getLeaf(true)%3B%20await%20leaf.openFile(file)%3B%20ntb.app.workspace.setActiveLeaf(leaf%2C%20%7Bfocus%3A%20true%7D)%3B%20%7D%22%2F%3E%20%3C!--%20Open%20file%20in%20new%20tab%20--%3E"><img src="https://img.shields.io/badge/Add%20this%20item-8A5CF5?style=plastic
" title="Add this item to Obsidian"/></a>

<details>
<summary><code>View script...</code></summary>
<code>

```js
const file = await ntb.fileSuggester(
  ntb.app.vault.getAllLoadedFiles(),
  {filesonly: true}
);
if (file) {
  const leaf = ntb.app.workspace.getLeaf(true);
  await leaf.openFile(file);
  ntb.app.workspace.setActiveLeaf(leaf, {focus: true});
}
```
</code>
</details>

### Display file list

🧩 Requires the [Dataview ↗](https://github.com/blacksmithgu/obsidian-dataview) plugin.

Shows a list of files in the specified folder (and subfolders), in the current note.
Excludes the current file. Defaults to current folder if folder not provided. Sorts alphabetically.

**Instructions**

1. Paste this script into a .js file in your vault.
2. Create a **Dataview** type item.
3. Select **Execute JavaScript file**.
4. Enter the script below.
5. In the **Arguments** field, enter: `fileFolder: "Scripts"` where "Scripts" is the name of the folder you want to list files for.
6. Add a **Note Toolbar Output Callout** and **add its ID under Advanced settings** ([instructions](Executing-scripts#output-callout)) to render the output in.

```js
function FileList(input) {
    let fileFolder;

    if (input) {
        ({fileFolder} = input);
    }
    /* if fileFolder is not provided... */
    else {
        /* ...default to the folder of the calling note */
        fileFolder = dv.current().file.folder;
    }
    fileFolder = fileFolder ?? "";

    const files = app.vault.getFiles()
        .filter(file => (fileFolder === ""
            ? !file.path.includes("/")
            : file.path.startsWith(
                fileFolder.endsWith("/") ? fileFolder : fileFolder + "/"))
            && file.path !== dv.current().file.path)
        .sort((a, b) => a.name.localeCompare(b.name));

    dv.paragraph("📂 `" + fileFolder + "`:");
    dv.list(files.map(file => dv.fileLink(file.path)));
}

FileList(input);
```

## Note Toolbar

### Backup Note Toolbar data

Copies Note Toolbar's settings (data.json) file into the vault.

<a href="https://chrisgurney.github.io/obsidian-note-toolbar/open.htm?uri=obsidian%3A%2F%2Fnote-toolbar%3Fimport%3D%0A%3E%20-%20%5B%3ALiFileStack%3A%5D()%3Cdata%20data-javascript%3D%22evaluate%22%20data-expr%3D%22const%20src%20%3D%20%60%24%7Bntb.app.vault.configDir%7D%2Fplugins%2Fnote-toolbar%2Fdata.json%60%3B%20const%20date%20%3D%20new%20Date().toISOString().slice(0%2C%2010).replace(%2F-%2Fg%2C%20'')%3B%20const%20dest%20%3D%20%60note-toolbar-%24%7Bdate%7D-data.json%60%3B%20ntb.app.vault.adapter.read(src).then(data%20%3D%26gt%3B%20%7B%20ntb.app.vault.adapter.write(dest%2C%20data)%3B%20new%20Notice(%60Created%3A%20%24%7Bdest%7D%60)%3B%20%7D)%3B%22%2F%3E%20%3C!--%20Backup%20Note%20Toolbar%20data%20--%3E"><img src="https://img.shields.io/badge/Add%20this%20item-8A5CF5?style=plastic
" title="Add this item to Obsidian"/></a>

<details>
<summary><code>View script...</code></summary>
<code>

```js
const src = `${ntb.app.vault.configDir}/plugins/note-toolbar/data.json`;
const date = new Date().toISOString().slice(0, 10).replace(/-/g, '');
const dest = `note-toolbar-${date}-data.json`;

ntb.app.vault.adapter.read(src).then(data => { 
  ntb.app.vault.adapter.write(dest, data); 
  new Notice(`Created: ${dest}`); 
});
```
</code>
</details>

### Export all toolbars to callouts

Writes an export file containing all toolbars as callouts.

<a href="https://chrisgurney.github.io/obsidian-note-toolbar/open.htm?uri=obsidian%3A%2F%2Fnote-toolbar%3Fimport%3D%0A%3E%20-%20%5B%3ALiForm%3A%5D()%3Cdata%20data-javascript%3D%22evaluate%22%20data-expr%3D%22const%20toolbars%20%3D%20ntb.getToolbars()%3B%20let%20callouts%20%3D%20''%3B%20for%20(let%20toolbar%20of%20toolbars)%20%7B%20callouts%20%2B%3D%20%60%23%23%20%24%7Btoolbar.getName()%7D%5Cn%5Cn%60%3B%20callouts%20%2B%3D%20await%20ntb.export(toolbar)%3B%20callouts%20%2B%3D%20'%5Cn'%3B%20%7D%20const%20datestamp%20%3D%20new%20Date().toISOString().replace(%2F%5B%3A.%5D%2Fg%2C%20'').replace('T'%2C%20'-').split('Z')%5B0%5D%3B%20const%20filename%20%3D%20%60TOOLBARS%20%24%7Bdatestamp%7D.md%60%3B%20await%20ntb.app.vault.create(filename%2C%20callouts)%3B%20new%20Notice(%60Toolbars%20exported%20to%3A%5Cn%24%7Bfilename%7D%60)%3B%22%2F%3E%20%3C!--%20Export%20all%20toolbars%20as%20callouts%20--%3E"><img src="https://img.shields.io/badge/Add%20this%20item-8A5CF5?style=plastic
" title="Add this item to Obsidian"/></a>

<details>
<summary><code>View script...</code></summary>
<code>

```js
const toolbars = ntb.getToolbars();
let callouts = '';

for (let toolbar of toolbars) {
    callouts += `## ${toolbar.getName()}\n\n`;
    callouts += await ntb.export(toolbar);
    callouts += '\n';
}

const datestamp = new Date().toISOString().replace(/[:.]/g, '').replace('T', '-').split('Z')[0];
const filename = `TOOLBARS ${datestamp}.md`;
await ntb.app.vault.create(filename, callouts);

new Notice(`Toolbars exported to:\n${filename}`);
```
</code>
</details>