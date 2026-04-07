Choose the position of the toolbar, separately for desktop and mobile (i.e., phone and tablet), using each toolbar's **Position** setting.

You can also access toolbars throughout the app, including: in the New tab view, the Navigation bar (on phones), and more. See [[Toolbars within the app]].

Toolbars can also be shown in [non-markdown files](#Non-markdown-files) such as canvases, PDFs, and video.

> [!note]
> Positioning items _within_ a toolbar (e.g., left/right/center) are done when [[styling toolbars]].

Adjust the Position via the toolbar's settings, or by right-clicking on a toolbar (long press on mobile):

## Top navigation

> Available in `v1.26+`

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

- If there are no Properties, the toolbar is generally placed where the properties would be (below your note's title, if they're configured to show). The `Below Properties` option is not shown in Source mode, and in non-Markdown files, 
- Use this position, in combination with the `sticky` style (in Editing/Source mode), to stick the toolbar to the top of the editor view on scroll.
- Use the Style Settings plugin to shift the toolbar up or down if a theme covers up the toolbar. 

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

See [[Toolbars within the app]] for additional ways to access toolbars including: the New tab view, mobile navigation bar, mobile editing bars, when text is selected, and more.

### File menu

_This documentation has been moved [[here|Toolbars within the app]]._

### New tab view

_This documentation has been moved [[here|Toolbars within the app]]._



---

### Read next: [[Defining where to show toolbars]]