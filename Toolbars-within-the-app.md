Access your toolbars across Obsidian.

## File menu

When the **File menu** setting is enabled, when right-clicking on an internal link, the toolbar for the linked note is accessible in Obsidian's File menu.

This allows you to execute actions on linked notes, such as updating their properties, without actually opening them.

<img src="https://github.com/user-attachments/assets/2066c677-128a-466f-bb99-d4a508f14630" width="600"/>

Notes:

- Commands are executed by temporarily opening the linked file in a sidebar, executing the command, then closing the sidebar, so you will see a flicker. _Note that I haven't tested this with longer commands/scripts, so I'm not sure how that might work._
- On desktop, the items are within a sub-menu that shows the toolbar's name (next to Note Toolbar's icon). On mobile, the items are added directly to the menu.
- Toolbars are _not_ shown in the File menu for the active file.

## New tab view


## Ribbon (mobile)


### Selected text

<img src="https://raw.githubusercontent.com/chrisgurney/obsidian-note-toolbar/master/docs/images/demo_text_toolbar.gif" width="600"/>

Choose a toolbar in settings: **Toolbar locations → Text toolbar**, and it will appear when text is selected.
- Right-click on the toolbar (long-press on mobile) to conveniently change its settings.

#### Styling text toolbars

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

#### `Focus in text toolbar` command

- The command `Note Toolbar: Focus in text toolbar` puts keyboard focus in the text toolbar.

> [!TIP]
> If the toolbar is not already displayed, this command will show the text toolbar at the current cursor position, and place focus in it. This provides yet another way to access frequently-used tools.

#### Selection variable

- A new `{{selection}}` [variable](https://github.com/chrisgurney/obsidian-note-toolbar/wiki/Variables) (for labels, tooltips, and URIs) is populated with the currently selected text, or with the word at the cursor position. Encode the selected text via `{{encode:selection}}` for inclusion in URIs.
- For example, search for the current selection with a [URI item](https://github.com/chrisgurney/obsidian-note-toolbar/wiki/URI-items) that has this URI: `obsidian://search?query={{encode:selection}}`

#### Known issues

- Toolbars with breaks will have empty gaps on the left and/or right sides. You will have to remove breaks and use the **Max width** [Style Setting ↗](https://github.com/mgmeyers/obsidian-style-settings) (or add a CSS snippet) to resolve this.

_Thanks to @daxmonson and others who [suggested this feature](https://github.com/chrisgurney/obsidian-note-toolbar/discussions/120)._


