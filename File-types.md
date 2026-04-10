Under the **File types** settings, toggle whether toolbars appear in canvases, PDFs, video, and in other common file types.

- Which toolbar appears in these file types depend on its [[Display rules|Defining-where-to-show-toolbars]], as they do with notes.
- Toolbars appear based on their **Position** setting, with the exception of the `Below Properties` position, in which case the toolbar appears in the `Top (fixed)` position instead.

## Other data types

In the **Other data types** setting, you can manually list out other file types not shown above, if you can figure out their _data type_ (e.g., `excalidraw`). Here are some hints on how to figure out what to enter here:

- This uses the **data type**, which can be found by:
  1. inspecting the editor with the developer console when you have a file open, and
  2. searching for the `data-type` attribute.
- This is _not_ the same as the file's extension (e.g., Excalidraw files actually have a `.md` file extension).

| For this plugin/view... | ...enter this data type |
| --- | --- |
| Excalidraw | `excalidraw` |
| Graph view | `graph`<br/>(Uses the _New tab view_ toolbar, if one is configured.) |

_Let me know if you need help trying to figure this out for a given plugin or file type._

## Known issues

- In Canvas files, note that you are unable to connect Canvas cards when the toolbar is in Top (fixed) position. See [#415](https://github.com/chrisgurney/obsidian-note-toolbar/issues/415).

---

### Read next: [[Quick Tools]]