Via the [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) plugin, it is possible to style Note Toolbar more easily, particularly if you don’t have knowledge of CSS. Note that you can still style via CSS snippets, if you require more advanced customization.

## Usage

1. [Install the Style Settings plugin](https://obsidian.md/plugins?id=obsidian-style-settings) from Community Plugins and enable it.
2. Open settings, and expand the Note Toolbar settings.

> 💡 Tip: To see your changes more easily, open Style Settings in a new tab by running the `Show style settings view` command.

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/plugin_style_settings.png" title="Style Settings plugin screenshot showing where styles can be overridden" width="800"/>

## Available styles

The following styles can be modified using this plugin (see the Style Settings plugin for the most up-to-date list):

- Toolbar
  - Border color
  - Background color
  - Left + Right padding (in `em` units)
  - Top sticky offset desktop (in `px` units)
  - Top sticky offset mobile (in `rem` units)
- Toolbar Items
  - Background color (on hover)
  - Border radius (in `px` units)
  - Text color
  - Text color (on hover)
- Toolbar Items (“button” style)
  - Background color

## Tips

- The second slider in the color picker allows you to set transparency for the toolbar itself, or buttons/links on top of it.
  - When `Position = Below Properties` note content will be able to show through the toolbar, as the toolbar which floats above it.
  - When `Position = Top` the toolbar is inserted underneath the tab's header. In this case, unfortunately it's not possible to have a transparent background.
- To reset all changes, at the top to the right of "Note Toolbar" click the 🔄 icon (`Reset all settings to default`).
  - ⚠️ Note that it's not possible in that plugin to reset each color/style to the theme's styles, so you'll need to reset everything (or set the style).

## More information about Style Settings

Get support for the Style Settings plugin here:

- GitHub: https://github.com/mgmeyers/obsidian-style-settings
- GitHub Issues: https://github.com/mgmeyers/obsidian-style-settings/issues
- #appearance channel on Obsidian Discord: https://discord.com/channels/686053708261228577/702656734631821413
- Style Settings on Obsidian Forums: https://forum.obsidian.md/t/style-settings-plugin/15901