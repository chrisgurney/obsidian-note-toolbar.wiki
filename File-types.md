Enable toolbars in canvases, PDFs, video, and other common file types under the **File types** settings. There you can toggle each type you would like to see your toolbars in.

- As with toolbars in notes, which toolbar appears in other file types depend on its [[Display rules|Defining-where-to-show-toolbars]].
- Toolbars appear based on their position, with the exception of the `Below Properties` position, in which case the toolbar appears in the `Top (fixed)` position instead.

## Other data types

Other file types not listed above can be manually added, if you can sort out their _data type_. Type in the name of a data type (e.g., `excalidraw`) under **Other data types**.

- This is _not_ the same as the file's extension. (e.g., Excalidraw files have a `.md` file extension.)
- This uses the **data type**, which can be found by:
  - inspecting the editor when you have a file open, and
  - searching for the `data-type` attribute.
- _Let me know if you need help trying to figure this out for a given plugin or file type._

| For this plugin/view... | ...enter this data type |
| --- | --- |
| Excalidraw | `excalidraw` |
| Graph view | `graph` (Uses the _New tab view_ toolbar, if one is configured.) |