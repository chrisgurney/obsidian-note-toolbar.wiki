There are several ways to organize and style toolbars, depending on what look you're trying to achieve:

- Add separators, gaps, and line breaks when [[creating toolbar items]].
- Use Note Toolbar's [[Styles|Styling toolbars#Styles]] section of settings: This allows you to individually style toolbars, and define their behavior.
- Use the [[Style Settings Plugin|Style Settings Plugin Support]] to customize even more details. Note that this applies styles to _all_ toolbars, overriding the defaults (which are designed to adapt to your themes). Consider using this plugin to fix certain issues you encounter with themes.
- Apply Custom styles, defined in CSS snippets, if you wish to make even more specific changes. See [[Custom styling]].

See [[Note Toolbar Callouts]] for how to apply styles in callouts specifically.

## Styles section

Style individual toolbars using the **Styles** section of the toolbar's settings, or right-click on a toolbar (long-press on mobile) and select **Style...**

Here's how it works:

- Styles added to the _Defaults_ section apply to both desktop and mobile (i.e., phone and tablet), unless they're overridden...
- ...in the _Mobile_ section. Here you can add equivalent styles that allow you to override the defaults.

In the example below, on mobile the toolbar will _not_ have a border, and be styled as buttons. The other styles will still apply.  

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/styles_settings.png" title="Styles settings example showing how default styles can be overridden" width="800"/>

## How styles are applied

| Style | Example/Clarification |
| --- | --- |
| active file | This style gets applied if the file you're currently viewing matches the item's filename, acting as if it were a tab. (This was previously named the `tab file item` style.)<br/><img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/style_filetabs.gif" width="600"/> |
| auto-hide 📱 | On phones, this style transitions toolbars off screen when in the _Top (fixed)_ position. (Toolbars in the _Bottom_ position automatically auto-hide as part of the bottom navigation.) Obsidian's **Appearance → Full screen** setting must be enabled. |
| auto-hide 🖥️ | On desktop, this style Hides the toolbar until you hover over it.<br/><img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/demo_auto_hide.gif" width="600"/> |
| border | Adds borders to the toolbar depending where it's positioned. Under properties, for example, a top and bottom border are added.<br/><img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/style_border_even.png" width="600"/> |
| button | Styles items to look like buttons.<br/><img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/style_button.png" width="600"/> |
| center items | <img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/style_center.png" width="600"/> |
| content width | Stretches out the toolbar to fit the content's full width. This is the default.<br/>⚠️ Only available in mobile styles, if needed to override the `editor width` style. |
| don't wrap items | When set, all items will be on one line making the toolbar horizontally scrollable.<br/>⚠️ For this to work best, ensure your items are not centered or evenly spaced (i.e., left-align them).<br/><img src="https://github.com/user-attachments/assets/12614b63-6870-4002-bde2-231758ec788c" title="Toolbar with items that are not wrapped" width="500"/> |
| editor width | Stretches out the toolbar to fit the editor's full width. This only works when the toolbar is in the `Top (fixed)` or `Bottom` position. |
| glass 📱 | Applies a Liquid Glass type look-and-feel.<br/><img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/style_glass.png" width="600"/> |
| hide in inactive views | Completely hides the toolbar when it's in views that are not active (i.e., tabs that are not in focus). |
| left align items | This is the default alignment; use this if you want left alignment on mobile.<br/><img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/style_left.png" width="600"/> |
| right align items | <img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/style_right.png" width="600"/> |
| space between items | <img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/style_border_between.png" width="600"/> |
| space items evenly | <img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/style_border_even.png" width="600"/> |
| sticky | Sticks toolbar to top on scroll, when toolbars are positioned `Below Properties`.<br/>⚠️ Not supported in Reading mode (see [this issue](https://github.com/chrisgurney/obsidian-note-toolbar/issues/20)). |

### Override Default styles

Use these styles on mobile to cancel out Default styles.

| Style | Example/Clarification |
| --- | --- |
| no active file | Disables the `active file` style on mobile. |
| no auto-hide | Disables the `auto-hide` style on mobile. |
| no border | Simply remove the `border` style if you don't want a border; use `no border` if you don't want a border specifically on mobile.<br/><img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/style_noborder.png" width="600"/> |
| not sticky | Simply remove the `sticky` style if you don't want it to stick; use `not sticky` if you don't want it to stick on mobile. |

## Precedence

Notes on the order in which styles are applied:

- Styles are applied in the order you add them. Per how CSS works, styles later in the lists take precedence.
- In case it helps, styles are defined alphabetically in [styles.css](https://github.com/chrisgurney/obsidian-note-toolbar/blob/master/styles.css) (with the exception of `float` which is at the top).

## Styling menus

To style menus:

1. First, Obsidian's native menus option must be _disabled_: **Settings → Appearance → Native Menus**
2. Use the [[Style Settings Plugin|Style Settings Plugin Support]] or [[custom styling]].

---

### Learn more: [[Custom styling]] • [[Style Settings plugin support]]

### Read next: [[Positioning toolbars]]