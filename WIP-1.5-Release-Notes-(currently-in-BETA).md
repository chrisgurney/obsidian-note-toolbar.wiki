_To install via BRAT see the instructions in the readme._

This release folds in a bunch of suggestions provided by the community (thank you!).

The intent was also originally to get sticky toolbars working in Reading mode; unfortunately I have not been able to achieve this in a reliable way. Instead, I used what I've learned to implement the Position = top option, and other fixes.

# Features

- Initial support for setting the position of a toolbar:
  - Below Properties = default, respecting styles (including "sticky" on scroll) 
  - Top (fixed) = fixes the toolbar to the top of the tab
- New Folder Mapping options:
  - `/` = map toolbars for notes that _just_ live in the root folder
  - `*` = apply toolbars for all of your notes (note that you can still override this with more specific folder mappings or the property)
- Styling:
  - Support for styling via the [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) plugin (see below)
  - A new "button" style to make toolbar items look like buttons
- Commands:
  - A new `Open Settings` command, for convenient access to your toolbar configuration
  - A new `Toggle Properties` (and Open/Close Properties commands) to _completely_ expand/collapse the Properties section:
    - When expanding Properties, the command also completely unfolds the Properties heading.
    - Your Preference seems to stay maintained if operating within the same tab/window; opening a new tab/window requires the command to be run again.
    - As before saving the file remembers your fold preference (which includes Properties), though this only seems to work in Reading/Preview mode.
    - Disclaimer: I'm considering feature as experimental, as your mileage may vary. Getting it to work within Obsidian's boundaries took some experimentation. It may never quite work perfectly, but I do believe it's an improvement over the built-in `Toggle fold properties` command.

## Improvements

- Ability to search when selecting a File to link to in settings (thank you @LBF38)
- Better handling of displaying toolbars when switching tabs

## Fixes

- Hide on mobile _and_ desktop not working when both were set

# User Guide

## Style Settings Support

Via the [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) plugin, it is now possible to style Note Toolbar more easily, particularly if you don’t have knowledge of CSS. You can still style via CSS snippets if you require more advanced customization.

## Usage

[Install the Style Settings plugin](https://obsidian.md/plugins?id=obsidian-style-settings) from Community Plugins and enable it.

Open settings, and expand the Note Toolbar settings.

_SCREENSHOT_

Styles are broken up by…

To reset all changes, at the top click 🔄

_SCREENSHOT_

## More information about Style Settings

- GitHub: https://github.com/mgmeyers/obsidian-style-settings
- GitHub Issues: https://github.com/mgmeyers/obsidian-style-settings/issues
- #appearance channel on Obsidian Discord: https://discord.com/channels/686053708261228577/702656734631821413
- Style Settings on Obsidian Forums: https://forum.obsidian.md/t/style-settings-plugin/15901

# Examples

New use cases that this release enables include:

- Global Navigation - Use the `*` folder mapping to get a default toolbar to appear across your vault.