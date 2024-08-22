There are several ways to organize and style toolbars, depending on what look you're trying to achieve:

- Add separators and line breaks when [[creating toolbar items]].
- Using Note Toolbar's [[Styles|Styling toolbars#Styles]] section of settings: This allows you to individually style toolbars, and define their behavior.
- Using the [[Style Settings Plugin|Style Settings Plugin Support]]: Applies styles globally to all toolbars, overriding the defaults (which are designed to adapt to the theme). You can use this to fix certain issues you encounter with your theme.
- Using CSS snippets, if you wish to make even more specific changes. See [styles.css](https://github.com/chrisgurney/obsidian-note-toolbar/blob/master/styles.css).

See [[Note Toolbar Callouts]] for how to apply styles in callouts specifically.

## Styles section

Style individual toolbars using this section of the settings. Here's how it works:

- Styles added to the _Defaults_ section apply to both desktop and mobile (i.e., phone and tablet), unless they're overridden...
- ...in the _Mobile_ section. Here you can add equivalent styles that allow you to override the defaults.

In the example below, on mobile the toolbar will _not_ have a border, and _not_ be sticky, but the items will stay as right aligned.  

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/styles_settings.png" title="Styles settings example showing how default styles can be overridden" width="800"/>

## How styles are applied

| Style | Example/Clarification |
| --- | --- |
| auto-hide | Hides the toolbar until you hover over it.<br/>⚠️ Only applies on desktop.<br/><img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/demo_auto_hide.gif" width="600"/> |
| border | Adds a border to the top and bottom of the toolbar.<br/><img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/style_border_even.png" width="600"/> |
| no border | Simply remove the `border` style if you don't want a border; use `no border` if you don't want a border specifically on mobile.<br/><img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/style_noborder.png" width="600"/> |
| button | Styles items to look like buttons.<br/><img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/style_button.png" width="600"/> |
| center items | <img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/style_center.png" width="600"/> |
| space between items | <img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/style_border_between.png" width="600"/> |
| space items evenly | <img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/style_border_even.png" width="600"/> |
| left align items | This is the default alignment; use this if you want left alignment on mobile.<br/><img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/style_left.png" width="600"/> |
| right align items | <img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/style_right.png" width="600"/> |
| float left | Floats the toolbar left of nearby content within a callout. Works best with [Note Toolbar Callouts](https://github.com/chrisgurney/obsidian-note-toolbar/wiki/Note-Toolbar-Callouts). |
| float right | Floats the toolbar right of nearby content within a callout. Works best with [Note Toolbar Callouts](https://github.com/chrisgurney/obsidian-note-toolbar/wiki/Note-Toolbar-Callouts). |
| no float | Use in your Note Toolbar Callout if you don't want it to float on mobile. |
| sticky | Sticks toolbar to top on scroll, when toolbars are positioned `Below Properties`.<br/>⚠️ Not supported in Reading mode (see [this issue](https://github.com/chrisgurney/obsidian-note-toolbar/issues/20)). |
| not sticky | Simply remove the `sticky` style if you don't want it to stick; use `not sticky` if you don't want it to stick on mobile. |
| don't wrap items | _Mobile only._ When set, all items will be on one line making the toolbar horizontally scrollable.<br/>⚠️ For this to work best, ensure your items are not centered or evenly spaced (i.e., left-align them).<br/><img src="https://github.com/user-attachments/assets/12614b63-6870-4002-bde2-231758ec788c" title="Toolbar with items that are not wrapped" width="500"/> |

## Precedence

Notes on the order in which styles are applied:

- Styles are applied in the order you add them. Per how CSS works, styles later in the lists take precedence.
- In case it helps, styles are defined alphabetically in [styles.css](https://github.com/chrisgurney/obsidian-note-toolbar/blob/master/styles.css) (with the exception of `float` which is at the top).

### Read Next: [[Defining where to show toolbars]]