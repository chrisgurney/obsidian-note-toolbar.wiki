Choose the position of the toolbar, on desktop and mobile (i.e., phone and tablet).

> [!tip]
> Right-click on a toolbar (long press on mobile) and use the Position options to quickly change positions.

> [!note]
> Positioning items left/right/center within a toolbar are done when [[styling toolbars]].

## Top (fixed)

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/demo_pos_top_fixed.gif" width="600"/>

Fixes the toolbar to the top of the editor window, above the note's title, regardless of the scroll position.

## Below Properties

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/demo_pos_below_props.gif" width="600"/>

Places the toolbar below the note's Properties.

- If there are no Properties, the toolbar is placed where the properties would be (below your note's title, if they're configured to show).
- Use this position, in combination with the `sticky` style (in Editing/Source mode), to stick the toolbar to the top of the editor view on scroll.

## Bottom

Fixes the toolbar at the bottom of the editor window, regardless of the scroll position.

> [!tip]
> Adjust distance from the bottom, left/right padding, and border radius using the [[Style Settings plugin|Style Settings plugin support]] or by changing CSS variables.

Limitations / Known issues:
1. Toolbars with breaks have a gap on the right side (equivalent to the size of the wrapped items).
2. Bottom toolbars + Floating buttons: On mobile, the built-in toolbar disappearing makes it hard to use certain toolbar items (e.g., select text → bold).

## Floating button

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/demo_mobile_floating_button.gif" width="400px"/>

Adds a button that floats over your content in the lower left or right corner of the editor. 

- Make adjustments to the button with the [[Style Settings plugin|Style Settings plugin support]], including the precise position of the button.
- Change the icon in settings.
- Optionally display a link to the toolbar's configuration in the menu, to more easily make changes.
- How toolbar items are shown in the "toolbar menu":
  - Each item in the menu consists of the item’s icon, the label, or if the label’s blank, the tooltip.

> [!tip]
> Use tooltips to add text to in menus, while keeping the toolbar simple, if you would prefer not to use labels. Note that even if the icon or label is set to hidden for both desktop and mobile, it will still be shown in the menu.

## Nav bar access (mobile only)

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/mobile_nav_ribbon_bar.png" width="400px"/>

Your toolbars are also available from the nav bar (ribbon) on mobile. To add Note Toolbar to your navigation bar:

1. In the mobile app, go to Obsidian settings: `Appearance > Ribbon menu > Manage`
2. Set the `Quick access ribbon item` to `Note Toolbar`.

Notes: 
- Items completely hidden on mobile will _not_ appear in this menu.
- You can change the icon in settings.

> [!tip]
> Adding the toolbar to the nav bar might allow you access to the toolbar from a canvas on mobile (based on where the canvas file is located and your folder mappings).

Read more about [[Navigation bar]] access.

## Hidden

Completely hide the toolbar on that platform.

> [!tip]
> Set your toolbar to `Hidden` and add Note Toolbar to the nav bar, for a more minimal way to access your toolbars, on mobile.

### Read Next: [[Styling toolbars]]