**File** items allow you to open a specific file, or highlight a specific folder, from your toolbar.

After selecting the **File** item type, search for any file within your vault, including other file types (e.g., PDFs, images). You can also link to folders, which when selected in the toolbar, will reveal the folder in the file explorer (just like bookmarking the folder).

To link to files _outside_ of your vault, use [[URI items]].

> [!tip]
> When clicking on a file item in the toolbar, you can use [modifier keys](https://help.obsidian.md/User+interface/Tabs#Open+a+link) to open it in a new tab, tab group, or window.

## Advanced settings

Clicking on the gear (⚙️) icon opens advanced options:

### Where to open file

Choose where to open files: _Default_ (current tab), in a _Modal_ (read only), _New tab_, _Split pane_, or in a _New window_.

- By default, files will open in the current tab.
- Using modifier keys when clicking on file items will override this setting.
- Modal window width can be adjusted (on desktop) via [Style Settings](https://github.com/chrisgurney/obsidian-note-toolbar/wiki/Style-Settings-plugin-support/).
- When opening files in modals, set the **Use originating file as context** option to specify that the active file that opened the modal should be used as context on rendering.
  - For example, this allows you to open a Base file that shows backlinks in a modal, and have it show the backlinks in the file that _opened_ the modal.
  - To specify a different file altogether to use as context, see the `ntb.modal` [[Note Toolbar API]].

---

### Read next: [[Item Groups]]