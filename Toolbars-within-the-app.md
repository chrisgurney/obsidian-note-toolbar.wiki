The **Toolbars within the app** settings section lets you access your toolbars from other parts of the Obsidian user interface, including:

- the [Editor menu](#Editor-menu)
- the [File menu](#File-menu)
- the [New tab view](#New-tab-view)
- the [Ribbon (on phones)](#Ribbon-); and
- [when text is selected](#Selected-text)

You can also configure access from the [Editing bar (on phones)](#Editing-bar-).

## Editor menu

> Available in `v1.26.07+`

Choose a toolbar in the **Editor menu** setting, and it will _completely replace_ the Editor menu (which appears when you right-click in the Editor).

<img width="400" alt="Toolbar replaced the Editor menu" src="https://github.com/user-attachments/assets/1e95c271-127e-4941-a239-9627484554f6" />

Notes:

- [Variables](https://github.com/chrisgurney/obsidian-note-toolbar/wiki/Variables) used in item names or tooltips will not be replaced. Variables will still work if they're part of the item's URI.
- This menu is not available in Reading/Preview mode.
- Choose to either display the toolbar as a menu (default), or as a toolbar. If _enabled_, the toolbar uses the styles configured for that toolbar. _Available in `v1.27+`_

## File menu

When the **File menu** setting is enabled, when right-clicking on an internal link, the toolbar for the linked note is accessible in Obsidian's File menu.

This allows you to execute actions on linked notes, such as updating their properties, without actually opening them.

<img src="https://github.com/user-attachments/assets/2066c677-128a-466f-bb99-d4a508f14630" width="600"/>

Notes:

- Commands are executed by temporarily opening the linked file in a sidebar, executing the command, then closing the sidebar, so you will see a flicker. _Note that I haven't tested this with longer commands/scripts, so I'm not sure how that might work._
- On desktop, the items are within a sub-menu that shows the toolbar's name (next to Note Toolbar's icon). On mobile, the items are added directly to the menu.
- Toolbars are _not_ shown in the File menu for the active file.

## New tab view

A existing toolbar can be shown on the New tab view, using the **New tab view** setting.

> This setting also supports the [Home Tab ↗](https://github.com/olrenso/obsidian-home-tab) and [Beautitab ↗](https://github.com/andrewmcgivery/obsidian-beautitab) plugins.

### Replace view with toolbar

After selecting a toolbar, enable the **Replace view with toolbar** setting to completely replace the New tab view with a toolbar. Use this feature as a launchpad to get to places in your vault quickly. 

<img src="https://github.com/user-attachments/assets/832e128a-b8ad-42be-bd2d-66f6a3ccb345" width="700"/>

### Styling the Launchpad

- Look for the _New tab view (Launchpad)_ in the Style Settings plugin to customize color, columns, sizing, and more.
- Under the toolbar's styles, only the `border` style works, putting a border around all of the buttons.

## Navigation bars 📱

Customize Obsidian's phone navigation bars, via the **Navigation bars** settings.

This allows you to reduce redundancy if toolbar items replicate (or enhance upon) navigation bar actions.

### Hide the top navigation bar

> Available in `1.30+`

Completely hide Obsidian's top phone navigation bar via **Top navigation bar visibility**.

### Hide + Modify the bottom navigation bar

> Available in `1.27+`

To hide items in Obsidian's phone navigation bars, or to hide it completely, use the **Bottom navigation bar visibility** setting.

<img width="600" alt="List of items you can hide from the mobile Navbar" src="https://github.com/user-attachments/assets/94ede83e-eb42-4e64-9990-6305d85b362e" />

### Ribbon button

Access Note Toolbar from the ribbon button in the bottom navigation bar, in a couple taps.

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/mobile_nav_ribbon_menu.png" width="400px"/>

Or, replace the ribbon menu icon with Note Toolbar, for access with one tap, if you don't mind replacing one of your other items:

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/mobile_nav_ribbon_bar.png" width="400px"/>

> [!tip]
> You can still access your other navigation bar / ribbon items by holding your finger down on the Note Toolbar icon (i.e., long-press it). Note that you might be able to add your ribbon items to your toolbar, depending on what commands they provide.

> [!tip]
> You can optionally set the toolbar's position to `Hidden / Navigation bar` on mobile, which will _not_ show the toolbar within the note, for a cleaner experience.

#### How to add

To add Note Toolbar to your navigation bar (ribbon menu):

1. In the mobile app, go to Obsidian settings: `Appearance → Ribbon menu → Manage`
2. Set the `Quick access ribbon item` to `Note Toolbar`

#### Configure the ribbon button

In Note Toolbar's settings in the **Navigation bars** section, set the ribbon button action to:

- _Show all tools_, which opens the [[Quick Tools]] window;
- _Show all toolbars_, which opens the [[Quick Toolbars|Quick Tools]] window; or
- _Show current toolbar_, which is the toolbar mapped to the current note.

<img src="https://github.com/user-attachments/assets/59b52e45-66be-40f1-bad5-fb94e59ddbe3" width="700"/>

## Selected text

> Available in `v1.26+`

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/demo_text_toolbar.gif" width="600"/>

Choose a toolbar under **Selected text**, and it will appear when text is selected.
- Right-click on the toolbar (long-press on mobile) to conveniently change its settings.
- Disable **Toolbars within the app → Display for keyboard selections** to _not_ show the toolbar when using the keyboard to select text. This setting is _enabled_ by default. _Available in `v1.27+`_
- Pressing `Escape` closes the toolbar. _Available in `v1.27+`_

### Styling text toolbars

- Some of the selected toolbar's styles (e.g., `borders`) are applied, while others won't have an effect (e.g., `sticky`).
- Use [Style Settings ↗](https://github.com/mgmeyers/obsidian-style-settings) to further customize: item colors + sizes, border colors + radius, maximum width, and the toolbar's shadow.
- To set the maximum width of text toolbars:
  - using Style Settings, look for the **Max width on desktop/tablet** settings; OR
  - override these variables in a CSS snippet (defaults shown below):
```css
--cg-nt-tbar-text-max-width-desktop: 900px;
--cg-nt-tbar-text-max-width-phone: calc(100vw - 32px);
--cg-nt-tbar-text-max-width-tablet: 650px;
```

### `Focus in text toolbar` command

- The command `Note Toolbar: Focus in text toolbar` puts keyboard focus in the text toolbar.

> [!TIP]
> If the toolbar is not already displayed, this command will show the text toolbar at the current cursor position, and place focus in it. This provides yet another way to access frequently-used tools.

### Selection variable

- A new `{{selection}}` [variable](https://github.com/chrisgurney/obsidian-note-toolbar/wiki/Variables) (for labels, tooltips, and URIs) is populated with the currently selected text, or with the word at the cursor position. Encode the selected text via `{{encode:selection}}` for inclusion in URIs.
- For example, search for the current selection with a [URI item](https://github.com/chrisgurney/obsidian-note-toolbar/wiki/URI-items) that has this URI: `obsidian://search?query={{encode:selection}}`

### Known issues

- Toolbars with breaks will have empty gaps on the left and/or right sides. You will have to remove breaks and use the **Max width** [Style Setting ↗](https://github.com/mgmeyers/obsidian-style-settings) (or add a CSS snippet) to resolve this.

## Web viewer

> Available in `v1.29.12+`

Select a toolbar to appear in Web viewer tabs, under **Toolbars within the app → Web viewer**.

- The [Web viewer core plugin ↗](https://help.obsidian.md/plugins/web-viewer) must be enabled to see this setting.
- The toolbar can appear next to the address bar, underneath it, or floating above web content in the _Bottom_, or _Floating button_ positions.
- Use this to display bookmarks, or to access other tools that might be handy while browsing.
- _Thank you @azaol-aegnor for the suggestion!_

If needed, access the current page's title and URL with this script:

```js
const v = ntb.app.workspace.getActiveViewOfType(ntb.o.ItemView);
const s = v?.getState();
console.log(s.title, s.url);
```

# Editing bar 📱

<img src="https://github.com/user-attachments/assets/6a801ce2-62a8-4930-a880-e1f36f5ee3b7" width="600"/>

On mobile, you can also access the current toolbar from Obsidian's mobile toolbar. Here's how to set it up:

1. In Obsidian's settings on mobile, go to **Toolbar → scroll to the bottom of Manage toolbar options → Add global command**
2. Select the `Note Toolbar: Open Quick Tools (for current toolbar)` command.

When using that item, it will open a [Quick Tools](https://github.com/chrisgurney/obsidian-note-toolbar/wiki/Quick-Tools) window that shows the items in the toolbar associated with the current note.

---

### Read next: [[File types]]