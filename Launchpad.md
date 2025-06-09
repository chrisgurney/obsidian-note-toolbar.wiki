The Launchpad is an option to show a toolbar as a replacement for the New tab view.

> [!warning]
> This is an experimental feature you can try in version `1.23.05` or later. [I am looking for feedback.](https://github.com/chrisgurney/obsidian-note-toolbar/discussions/341)

<img src="https://github.com/user-attachments/assets/832e128a-b8ad-42be-bd2d-66f6a3ccb345" width="700"/>

## Instructions

`1.24` or later:

1. In Obsidian's settings, go to **New tab view** and select **New tab toolbar**.
2. Enable the **Replace view with toolbar** setting. 

`1.23.x` (using `1.23.05` or later):

1. Go to **File types and views → New tab view** and select a toolbar that will only be used for the New tab view.
2. Open a New tab view, to confirm the toolbar you selected is displayed.
3. Open the settings for the toolbar, and type in this **Custom** style: `note-toolbar-launchpad`

## Notes

- The existing New tab view might flash momentarily before it's replaced. (In a final version I will solve for this.)
- Styles: Only the `border` style works, putting a border around all of the buttons.

## What I will be adding

- [ ] [[Style Settings plugin support]], with ideally a way to control the number of columns
- [x] ~~Proper setting to enable/disable (versus using an undocumented style)~~
- [x] ~~Text line wrapping adjustments~~
- [ ] Example CSS to add a background image?

... and your ideas, if they don't stray far from the goal of Note Toolbar.

## What I *won't* be adding

I will **not** add features that aren't central to the goals of this plugin, such as a clock, search bar, etc.

## What I may consider

- Static markdown/text at the top.
- I would also entertain the idea of allowing plugins such as [Beautitab ↗](https://github.com/andrewmcgivery/obsidian-beautitab) or [Home Tab ↗](https://github.com/olrenso/obsidian-home-tab) to integrate with Note Toolbar via an API, if their authors are interested.

## Feedback?

Please add your feedback to this [discussion thread](https://github.com/chrisgurney/obsidian-note-toolbar/discussions/341).