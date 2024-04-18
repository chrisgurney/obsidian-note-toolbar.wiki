Styles define how the toolbar will look (and behave).

Add them to the _Defaults_ section. In the _Mobile_ section, you can add equivalent styles that allow you to override these defaults, on mobile.

In the example below, on mobile the toolbar will _not_ have a border, and _not_ be sticky, but the items will stay as right aligned.  

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/styles_settings.png" title="Styles settings example showing how default styles can be overridden" width="800"/>

## How styles are applied

| Style | Example/Clarification |
| --- | --- |
| border | <img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/style_border_even.png" width="600"/> |
| no border | <img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/style_noborder.png" width="600"/><br/>Simply remove the `border` style if you don't want a border; use `no border` if you don't want a border on mobile. |
| button | <img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/style_button.png" width="600"/><br/>Styles items to look like buttons. |
| center items | <img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/style_center.png" width="600"/> |
| evenly space items | <img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/style_border_even.png" width="600"/> |
| left align items | <img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/style_left.png" width="600"/><br/>This is the default alignment; use this if you want left alignment on mobile. |
| right align items | <img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/style_right.png" width="600"/> |
| float left | Floats the toolbar left of nearby content. Works best with [Note Toolbar Callouts](https://github.com/chrisgurney/obsidian-note-toolbar/wiki/Note-Toolbar-Callouts). |
| float right | Floats the toolbar right of nearby content. Works best with [Note Toolbar Callouts](https://github.com/chrisgurney/obsidian-note-toolbar/wiki/Note-Toolbar-Callouts). |
| no float | |
| sticky | Sticks toolbar to top on scroll. Not supported in Reading mode (see [this issue](https://github.com/chrisgurney/obsidian-note-toolbar/issues/20)). |
| not sticky | Simply remove the `sticky` style if you don't it to stick; use `not sticky` if you don't want it to stick on mobile. |

## Precedence:

Notes on precedence:

- Styles are applied in the order you add them in settings. Per how CSS works, styles later in the lists take precedence.
- In case it helps, styles are defined alphabetically in [styles.css](https://github.com/chrisgurney/obsidian-note-toolbar/blob/master/styles.css) (with the exception of float being at the top).

### Next: [[Defining where to show toolbars]]