Here's a preview of new features I'm thinking of adding to Note Toolbar.

See [Releases](https://github.com/chrisgurney/obsidian-note-toolbar/releases) for individual updates, and keep an eye out for betas to try out new features.

Have a feature request? Check out the [Ideas discussion category](https://github.com/chrisgurney/obsidian-note-toolbar/discussions/categories/ideas).

## Active 👨‍💻

- Roadmap (this page)
- Fixes and small enhancements

## Planned ✏️

- `Item Groups`, which will allow you to embed items from other toolbars within toolbars. Example:
  - Say Toolbar 1 has these items: `A` `B` `C`, and Toolbar 2 has these items: `D` `E`
  - Add an _Item Group_ type item to the end of Toolbar 2 that's just a reference to Toolbar 1's items: Now Toolbar 2 has these items: `D` `E` `A` `B` `C`
  - (Toolbar 2 will continue to be styled and positioned per Toolbar 2's settings.)
- `Menu separators` (which will also be helpful for Item Groups) 
- `Tag` mapping type, so that toolbars can apply to types of notes, regardless of folder. Note: This can sort of be accomplished today by changing the notetoolbar property to tags in settings, assuming you name your toolbars according to your tags.
- `File Pattern` mapping type, so that those who name their folders based on dates for example (e.g., daily notes are in 2024/06) will be able to map a toolbar to a regular expression pattern.
- **Canvas** support.
  - I have this working but it would apply toolbars based on folder mappings. I suspect the need will be to map toolbars suited for canvases, so we'll need more granular mapping to handle this. The `File Pattern` mapping type would be one solution here: e.g., mapping to `*.canvas`
  - The `top` and `floating button` positions are supported. Toolbars in the `props` position are changed to the `top` position on render.

## Released 🎉

- Menus [`1.9`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.9.1)
- Link to folders [`1.9`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.9.1)
- _Usage_ section in Settings [`1.9`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.9.1)
- _Don't wrap items_ style (mobile) [`1.9`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.9.1)
- Use variables in labels and tooltips [`1.8.3`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.8.3)
- Settings UX improvements: expand/collapse and drag-and-drop within lists [`1.8`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.8)
- _Fold properties_ command [`1.8`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.8)
- _Auto-hide_ style (desktop) [`1.7.27`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.7.27)
- Toolbar positioning by platform [`1.7.21`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.7.21)
- Floating button (mobile) [`1.7.21`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.7.21)
- _Hidden_ position [`1.7.21`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.7.21)
- Navigation bar access (mobile) [`1.7.21`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.7.21)
- Right click > toggle position [`1.7.21`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.7.21)
- Icon/Label visibility by platform [`1.7.21`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.7.21)
- [`1.6.2`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.6.2)
- [`1.5.20`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.5.20)
- [`1.5.14`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.5.14)
- [`1.4.8`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.4.8)
- [`1.4.3`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.4.3)
- [`1.4.0`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.4.0)
- [`1.3.7`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.3.7)
- [`1.3.6`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.3.6)
- [`1.3.1`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.3.1)
- [`1.3.0`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.3.0)
- [`1.2`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.2)
- [`1.1.0`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.1.0)