Choose the position of the toolbar, separately for desktop and mobile (i.e., phone and tablet), using each toolbar's **Position** setting.

You can also access toolbars from:

- the [[New tab view|Positioning-toolbars#new-tab-view]], or completely replace the New tab view with a toolbar;
- in [[non-markdown files|Positioning-toolbars#Non-markdown-files]] such as canvases, PDFs, and video;
- on mobile, from the [[Navigation bar|Positioning-toolbars#navigation-bar-access-mobile-only-]]; and
- on mobile, from the [[Editing bar|Positioning-toolbars#editing-bar-access-mobile-only-]].

> [!note]
> Positioning items _within_ a toolbar (e.g., left/right/center) are done when [[styling toolbars]].

Adjust the Position via the toolbar's settings, or by right-clicking on a toolbar (long press on mobile):

## Tab bar

> Available in the `v1.26 beta`.

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/demo_pos_tabbar.png" width="600"/>

Places a toolbar button at the top of the editor, next to the _Reading/Preview mode_ and _File_ menu buttons.

- You can right-click on the button (long-press on mobile) to change its settings.
- Change the icon shown under Note Toolbar's settings: **Other → Icon**.

## Top (fixed)

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/demo_pos_top_fixed.gif" width="600"/>

Fixes the toolbar to the top of the editor window, above the note's title, regardless of the scroll position.

## Below Properties

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/demo_pos_below_props.gif" width="600"/>

Places the toolbar below the note's Properties.

Notes:

- If there are no Properties, the toolbar is placed where the properties would be (below your note's title, if they're configured to show).
- Use this position, in combination with the `sticky` style (in Editing/Source mode), to stick the toolbar to the top of the editor view on scroll.

## Bottom

Fixes the toolbar at the bottom of the editor window, regardless of the scroll position.

> [!tip]
> Adjust distance from the bottom, left/right padding, and border radius using the [[Style Settings plugin|Style Settings plugin support]] or by changing CSS variables.

Notes:

- Toolbars with breaks have a gap on the right side (equivalent to the size of the wrapped items).

## Floating button

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/demo_mobile_floating_button.gif" width="400px"/>

Adds a button that floats over your content in the lower left or right corner of the editor. When clicked it displays a menu containing the items in your toolbar. 

Notes:

- Change the toolbar icon in settings.
- Make adjustments to the button with the [[Style Settings plugin|Style Settings plugin support]], including the precise position of the button.
- How toolbar items are shown in the "toolbar menu":
  - Each item in the menu consists of the item’s icon, the label, or if the label’s blank, the tooltip.
  - Remember that the **Show "Edit toolbar" link in toolbar menus** setting can be enabled to add an item to edit the toolbar, if needed.

> [!tip]
> Use tooltips to add text to in menus, while keeping the toolbar simple, if you would prefer not to use labels. Note that even if the icon or label is set to hidden for both desktop and mobile, it will still be shown in the menu.

### Floating button default item

Set a **Floating button default item** to show an item which will execute when clicked/tapped. To get access to the toolbar's items, right-click on the button (or long-press on mobile).

> [!tip]
> Consider using this with a floating button in the [["New tab" view|Defining-where-to-show-toolbars#show-a-toolbar-in-the-new-tab-view]] and scripting, to create a convenient launching point for your vault.

Notes:

- The setting appears only when a floating button position is set for either the desktop or mobile.
- The icon for the item will be shown if one is set, otherwise it will use the toolbar's icon.
- Remember that the **Show "Edit toolbar" link in toolbar menus** setting can be enabled to add an item to edit the toolbar, if needed.

## Hidden

Completely hide the toolbar on that platform.

> [!tip]
> Set your toolbar to `Hidden` and add Note Toolbar to the nav bar, for a more minimal way to access your toolbars, on mobile.

## Other positions

Additional spots to place toolbars include:

### New tab view

A toolbar can also be shown on the New tab view, or completely replace the New tab view as a _launchpad_ for your vault.

Read more about the [[New tab view]].

### Non-markdown files

Enable toolbars in canvases, PDFs, video, and other common file types under the **File types and views** setting. There you can toggle each type you would like to see your toolbars in.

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

### Navigation bar access (mobile only) 📱

<img src="https://github.com/user-attachments/assets/ad35dd4d-e549-4e5c-8170-5501bc96f4c9" width="600"/>

Your toolbars are also available from the nav bar (ribbon) on mobile. To add Note Toolbar to your navigation bar:

1. In the mobile app, go to Obsidian settings: **Appearance → Ribbon menu → Manage**
2. Set the **Quick access ribbon item** to **Note Toolbar**.

Notes: 
- Items completely hidden on mobile will _not_ appear in this menu.
- You can change the icon in settings.

> [!tip]
> Adding the toolbar to the nav bar might be a clean option to access your toolbar from a canvas on mobile (based on where the canvas file is located and your folder mappings).

Read more about [[Navigation bar]] access.

### Editing bar access (mobile only) 📱

<img src="https://github.com/user-attachments/assets/6a801ce2-62a8-4930-a880-e1f36f5ee3b7" width="600"/>

On mobile, you can also access the current toolbar from Obsidian's mobile toolbar. Here's how to set it up:

1. **Settings → Toolbar → scroll to the bottom of Manage toolbar options → Add global command**
2. Select the `Note Toolbar: Open Quick Tools (for current toolbar)` command.

When using that item, it will open a [Quick Tools](https://github.com/chrisgurney/obsidian-note-toolbar/wiki/Quick-Tools) window that shows the items in the toolbar associated with the current note.

---

### Learn more: [[New tab view]] • [[Navigation bar]]

### Read next: [[Styling toolbars]]