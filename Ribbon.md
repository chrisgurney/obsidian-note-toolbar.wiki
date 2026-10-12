Use Obsidian's **Ribbon** to access individual toolbars and toolbar items.

## Toolbars

> Available in `1.34+`

In a toolbar's settings, toggle **Add to ribbon**.

When the toolbar is added to the ribbon, the toolbar's icon is used; Note Toolbar's icon is used by default. Select an icon using the advanced settings (⚙️) next to the toolbar's name.

### How the toolbar is displayed

Choose an option under **How to display toolbar** which gives you these options when the ribbon's icon is clicked/tapped:

- _Floating toolbar_, displays a floating toolbar where the ribbin icon is;
- _Menu_, opens a menu where the ribbon icon is; or
- _Quick Tools window_, opens the toolbar as a [[Quick Tools]] window.

## Toolbar items

> Available in `1.34+`

In an item's **More options (...)** menu, select **Add to ribbon**.

When an item is added to the ribbon, the item's icon is used; Note Toolbar's icon is used by default.

## Notes for toolbars and toolbar items

- To order items in the ribbon, drag and drop (on desktop) or use Obsidian's settings: **Appearance / Interface → Ribbon menu configuration**
- For convenience on desktop, to edit the ribbon item, right-click on a ribbon icon.
- Removing toolbars or items from the ribbon will remove them immediately, and they won't be added on restart. However, they may still appear in Obsidian's configuration. On restarting Obsidian, they will no longer show in settings.
- Deleting toolbars also deletes their items, which will remove them from the ribbon.
- On tablets, enable the ribbon in Obsidian's settings: **Appearance/Interface → Show ribbon**

## Ribbon button 📱

> Available in `1.33 and earlier`. Replaced with the above ribbon options in `1.34+`.

<img width="400" src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/mobile_nav_ribbon_menu.png" />

On phones, Note Toolbar can be accessed from Obsidian's **Ribbon button** on the bottom navigation bar. Use this setting to customize what it does when tapped:

- _Show current toolbar_, shows the toolbar mapped to the current note;
- _Show selected toolbar_, shows the chosen toolbar;
- _Show all tools_, opens the [[Quick Tools]] window; or
- _Show all toolbars_, opens the [[Quick Toolbars|Quick Tools]] window.

<img width="400" src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/mobile_nav_ribbon_settings.png"/>

### Migrating to `1.34+`

Ribbon access works slightly differently in `1.34+`:

| Previous setting | Do this instead... |
| ------ | ----- |
| _Show current toolbar_ | Add item with command `Quick tools (for current toolbar)` |
| _Show selected toolbar_ | Open the toolbar's settings and toggle `Add to ribbon` |
| _Show all tools_ | Add item with command `Quick tools` |
| _Show all toolbars_ | Add item with command `Quick toolbars` |

### Quick access ribbon item

You can the ribbon button icon with Note Toolbar, for access with one tap, if you don't mind replacing one of your other items:

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/mobile_nav_ribbon_bar.png" width="400px"/>

To set Note Toolbar as the ribbon button itself:

1. Go to Obsidian settings: `Appearance → Ribbon menu → Manage`
2. Set the `Quick access ribbon item` to `Note Toolbar`

> [!tip]
> You can still access your other navigation bar / ribbon items by holding your finger down on the Note Toolbar icon (i.e., long-press it). Note that you might be able to add your ribbon items to your toolbar, depending on what commands they provide.

> [!tip]
> You can optionally set the toolbar's position to `Hidden / Navigation bar` on mobile, which will _not_ show the toolbar within the note, for a cleaner experience.

---

### Read next: [[Navigation bars]] 📱 or [[Toolbars within the app]]