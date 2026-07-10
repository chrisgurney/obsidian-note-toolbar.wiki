Here's how Note Toolbar has evolved, and a preview of new features I'm thinking of adding.

See [Releases](https://github.com/chrisgurney/obsidian-note-toolbar/releases) for individual updates, and keep an eye out for betas to try out new features.

Have an idea? Check out the [_Ideas_ discussion category](https://github.com/chrisgurney/obsidian-note-toolbar/discussions/categories/ideas).

## 👨‍💻 In Development

- Bug fixes and stabilization.

## ✏️ Planned

> _The order and content of this list is subject to change at any time._ 

- Update to the Obsidian 1.13 [declarative settings API ↗](https://docs.obsidian.md/Plugins/User+interface/Settings) (searchable)
- Contexts/States that can be used for finer-grained item visibility + active states.
  - This work sets the stage for _Rules_, below.
- _Rules_ for finer-grained toolbars ([Discussion](https://github.com/chrisgurney/obsidian-note-toolbar/discussions/120#discussioncomment-10639663))
  - Apply toolbars to subfolders.
  - `Tag` mapping type, so that toolbars can apply to types of notes, regardless of folder.
    - Note: This can sort of be accomplished today by changing the `notetoolbar` property to `tags` in settings, assuming you name your toolbars according to your tags.
  - Future support for other mapping types for file types, etc.
- Localization: [CrowdIn ↗](https://crowdin.com/) support

## 🎉 Released

- Access toolbars and items from the Ribbon [`1.34`](https://github.com/chrisgurney/obsidian-note-toolbar/blob/master/src/Help/Releases/en/1.34.md) ([Discussion](https://github.com/chrisgurney/obsidian-note-toolbar/discussions/567))
- Toolbar icons and descriptions [`1.34`](https://github.com/chrisgurney/obsidian-note-toolbar/blob/master/src/Help/Releases/en/1.34.md) ([Discussion](https://github.com/chrisgurney/obsidian-note-toolbar/discussions/329))
- Command-line interface [`1.31`](https://github.com/chrisgurney/obsidian-note-toolbar/blob/master/docs/releases/en/1.31.md)
- Hide Obsidian's top navigation (on phones) [`1.30`](https://github.com/chrisgurney/obsidian-note-toolbar/blob/master/docs/releases/en/1.30.md)
- Visibility indicators [`1.29`](https://github.com/chrisgurney/obsidian-note-toolbar/blob/master/docs/releases/en/1.29.md)
- Spreaders [`1.28`](https://github.com/chrisgurney/obsidian-note-toolbar/blob/master/docs/releases/en/1.28.md)
- Callout "Card" style [`1.28`](https://github.com/chrisgurney/obsidian-note-toolbar/blob/master/docs/releases/en/1.28.md)
- Visibility: Reading and Editing mode [`1.28`](https://github.com/chrisgurney/obsidian-note-toolbar/blob/master/docs/releases/en/1.28.md)
- Obsidian 1.11 support [`1.27`](https://github.com/chrisgurney/obsidian-note-toolbar/blob/master/docs/releases/en/1.27.md)
- More ways to display other toolbars: with commands, and via the API [`1.27`](https://github.com/chrisgurney/obsidian-note-toolbar/blob/master/docs/releases/en/1.27.md)
- Toolbars that appear when selecting text [`1.26.01`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.26.01) ([Discussion](https://github.com/chrisgurney/obsidian-note-toolbar/discussions/120))
- Toolbars in the tab bar [`1.26.01`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.26.01)
- New style: Hide toolbar in inactive views [`1.25.21`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.25.21)
- Prevent editing of Note Toolbar callouts [`1.25.12`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.25.12)
- Replace New tab view with toolbar (Launchpad) [`1.24.01`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.24.01)
- Support for Bases, Excalidraw and other file types [`1.24.01`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.24.01)
- Open links in modals and other views with Web Viewer [`1.23.01`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.23.01)
- ~~Settings sync~~ [`1.23.01`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.23.01)
- Auto-hide properties [`1.23.01`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.23.01)
- Open files in modals [`1.22.01`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.22.01)
- Gallery [`1.21.1`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.21.1)
- Choose where to open files [`1.21.1`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.21.1)
- Swap toolbars via menu [`1.20.0`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.20.0)
- Support for Audio, Images, PDF, and Video [`1.20.0`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.20.0)
- Commands for individual items [`1.20.0`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.20.0)
- Edit items via toolbar context menu [`1.19.1`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.19.1)
- Default item for floating buttons [`1.19.1`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.19.1)
- Canvas support [`1.19.1`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.19.1)
- Note Toolbar API: Basic Toolbar API and Export [`1.19.1`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.19.1)
- Toolbar for New tab view [`1.18.1`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.18.1)
- Commands for individual toolbars [`1.18.1`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.18.1)
- Note Toolbar API: Modals [`1.17.1`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.17.1)
- Bottom-positioned toolbars [`1.17.0`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.17.0)
- Edit toolbar style via toolbar context menu [`1.17.0`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.17.0)
- 🏆 _Runner up in the [Gems of the Year 2024](https://obsidian.md/blog/2024-goty-winners/) New plugins category: January 21, 2025_
- Toolbar rendering improvements [`1.16.0`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.16.0)
- Note Toolbar API: Suggesters & Prompts [`1.16.0`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.16.0)
- Custom styles (CSS classes) [`1.16.0`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.16.0)
- Dataview, JavaScript (via JS Engine), and Templater support [`1.15.0`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.15.0)
- Sharing toolbars [`1.14.0`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.14.0)
- Creating toolbars from callouts [`1.14.0`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.14.0)
- Creating callouts from toolbars [`1.14.0`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.14.0)
- Missing Settings UX [`1.14.0`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.14.0)
- _What's New_ and _Help_ windows [`1.13`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.13)
- _Quick Tools_ and _Quick Toolbars_ [`1.12.1`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.12.1)
- New translation: Chinese Simplified (简体中文) by @Moyf [`1.12.1`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.12.1)
- New translation: German (Deutsch) by @hartimd [`1.12.1`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.12.1)
- New translation: Ukrainian (Український) by @laktiv [`1.12.1`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.12.1)
- Localization groundwork [`1.12.1`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.12.1)
- Copy toolbars + items [`1.11.0`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.11.0)
- _Editor width_ and _Content width_ styles [`1.10.5`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.10.5)
- Callout support for menus and folders [`1.10.1`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.10.1)
- Note Toolbar URIs [`1.10.1`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.10.1)
- Separators for toolbars and callouts [`1.10.1`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.10.1)
- Line breaks for toolbars and callouts [`1.10.1`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.10.1)
- Item Groups [`1.10.1`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.10.1)
- Internal IDs [`1.10.1`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.10.1)
- Roadmap (this page)
- Floating button (desktop) [`1.9.6`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.9.6)
- Protocol handler to execute commands [`1.9.4`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.9.4)
- Menus [`1.9.1`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.9.1)
- Link to folders [`1.9.1`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.9.1)
- _Usage_ section in Settings [`1.9.1`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.9.1)
- _Don't wrap items_ style (mobile) [`1.9.1`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.9.1)
- Use variables in labels and tooltips [`1.8.3`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.8.3)
- Settings UX improvements: expand/collapse and drag-and-drop [`1.8.0`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.8)
- _Fold properties_ command [`1.8.0`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.8)
- _Auto-hide_ style (desktop) [`1.7.27`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.7.27)
- Material floating button design (Android) [`1.7.27`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.7.27)
- Position by platform [`1.7.21`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.7.21)
- Floating button (mobile) [`1.7.21`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.7.21)
- _Hidden_ position [`1.7.21`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.7.21)
- Navigation bar access (mobile) [`1.7.21`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.7.21)
- Context menu access to toggle position [`1.7.21`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.7.21)
- Icon/Label visibility by platform [`1.7.21`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.7.21)
- Set note property = none to hide toolbar on note [`1.6.2`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.6.2)
- Context menu access to Edit toolbar [`1.5.20`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.5.20)
- _Top (fixed)_ position [`1.5.14`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.5.14)
- Folder mappings for root and all notes [`1.5.14`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.5.14)
- Style Settings plugin support [`1.5.14`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.5.14)
- _Button_ style [`1.5.14`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.5.14)
- Context menu access to plugin configuration [`1.5.14`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.5.14)
- _Open Settings_ command [`1.5.14`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.5.14)
- _Toggle Properties_ command [`1.5.14`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.5.14)
- Toolbar previews in Settings [`1.4.8`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.4.8)
- Icon selector in Settings [`1.4.3`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.4.3)
- Commands, Files, URIs [`1.4.0`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.4.0)
- Scroll position in Settings maintained after changes [`1.4.0`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.4.0)
- Settings UI keyboard accessibility [`1.3.7`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.3.7)
- _Focus_ command [`1.3.1`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.3.1)
- 🚩 _First public release (as a beta)_ [`1.3.0`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.3.0)
- URLs can be note names [`1.2`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.2)
- URLs can use props as variables [`1.1.0`](https://github.com/chrisgurney/obsidian-note-toolbar/releases/tag/1.1.0)
- 🚩 _First commit: March 10, 2024_