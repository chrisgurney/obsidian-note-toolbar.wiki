Enable toolbars in canvases, PDFs, video, and other common file types under the **File types** settings. There you can toggle each type you would like to see your toolbars in.

Other file types not listed above can be manually added, if you can sort out their _data type_. Type in the name of a data type (e.g., `excalidraw`) under **File types and views → Other data types**.

- This is _not_ the same as the file's extension. (e.g., Excalidraw files have a `.md` file extension.)
- This uses the **data type**, which can be found by:
  - inspecting the editor when you have a file open, and
  - searching for the `data-type` attribute.
- _Let me know if you need help trying to figure this out for a given plugin or file type._

| For this plugin/view... | ...enter this data type |
| --- | --- |
| Excalidraw | `excalidraw` |
| Graph view | `graph` (Uses the _New tab view_ toolbar, if one is configured.) |