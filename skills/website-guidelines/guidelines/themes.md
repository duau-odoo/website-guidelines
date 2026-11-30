# Theme structure

A theme is SCSS variable definitions and overrides, image records, snippet
customizations (XML) and some views enabled or disabled in Python.

A new theme has every file the recent themes have. Use the recent themes as the
reference, since older ones carry years of compatibility code: `theme_brutalist`,
`theme_care`, `theme_eclipse`, `theme_linea`, `theme_muse`, `theme_pawtastic`,
`theme_zenith`. The `LICENSE`, cover and index files are needed by the store, so
they are added even if currently unused.

# Theme variables

- Bootstrap variable overrides go in `static/src/scss/bootstrap_overridden.scss`,
  primary variables in `static/src/scss/primary_variables.scss`. Any variable can
  be overridden; the full list of primary variables is in
  `website/static/src/scss/primary_variables.scss`.
- The values must be compatible with the website options: some variables go
  together, some exclude each other. When unsure, reproduce the style with the
  options, or read the options' code, and check the variables end in the same
  state.

# Theme images

- Theme images are `theme.ir.attachment` records (not `ir.attachment`). Every
  image has a record, and every record is correct (existing URL, ...).
- Themes use the industry images, which come in defined sets: each set is
  complete, with no duplicated image.
- Most images are AI-generated: look at them and report any that look wrong.

# Snippet customizations

Only the blocks dropped by the configurator are customized; other snippets stay
as default. Two files, in `views/`:

- `global_customizations.xml`: artistic customizations (artistic shapes, layout
  and color changes);
- `homepage_customizations.xml`: what the homepage layout needs on top of the
  artistic ones (padding between blocks, connection shapes).

The split lets users reuse the homepage blocks without them looking odd in the
snippet dialog (stray connection shape, big or asymmetric padding). Older themes
do not all follow it yet. Use the snippet naming that matches each file.

Theme snippets extend the base snippet templates with xpaths. **Every**
customization must be reachable with the builder options and written the way the
builder writes it: if the builder cannot reach a state, the customization is
wrong. Check by reproducing it manually in the builder and comparing classes,
attributes, styles and added elements. Accepted exceptions:

- Font-size classes go directly on the `<p>` instead of on a `<span>` inside it
  (shorter than what the editor writes).
- Image shapes use the shape URL as `src`:
  `/html_editor/image_shape/<image_xmlid>/html_builder/<shape_category>/<shape>.svg`
  (e.g. `/html_editor/image_shape/website.set_2_square_md_5/html_builder/panel/panel_duo_step.svg`).
- The border width and radius options write CSS variables
  (`--box-border-width`, `--box-border-radius` and their per-side and per-corner
  variants) so inner elements get the right radius. Themes may use plain
  `border-width` and `border-radius` instead, which the options also read, to keep
  the template short, but only on elements without an image: an image needs the
  variables to get the right radius.

# Theme manifest

Every manifest has the same structure; compare with existing ones.

- `description` matches the homepage (right snippet sequence and a correct
  description): the configurator uses it to suggest the theme.
- `summary` holds the main keywords.
- `configurator_snippets_addons` adds snippets from other modules (such as the
  eCommerce dynamic snippets), placed relative to the configurator snippets
  (after one, or replacing one):

  ```python
  'configurator_snippets_addons': {
      '<module>': {
          '<page>': [
              ('<module>.<snippet>', 'after|replace', '<configurator_snippet>'),
          ],
      },
  },
  ```

- `theme_customizations` customizes the dynamic snippets, keyed by snippet: data
  attributes, classes to add or remove, background, even shapes (see existing
  examples).

# Theme Python

The theme's model file (`models/theme_<name>.py`, inheriting `theme.utils`) only
defines `_theme_<name>_post_copy`, run after the theme is installed. It enables or
disables templates (a specific header and footer) and sets page options (header
over the content, ...).

- Enabling a template comes with the matching variable in
  `primary_variables.scss`; check the option's parameters for which views and
  variables go together. Example: the hamburger header template goes with
  `'header-template': 'hamburger'`.
- Enabling `website.template_header_hamburger` also requires enabling
  `website.no_autohide_menu`, otherwise the whole menu collapses into the "+"
  menu for lack of space.
- Every template a theme enables or disables must be handled by `theme.utils`
  (`ThemeUtils` in `website/models/theme_models.py`, e.g. its `_header_templates`
  list). If it is not, add it there: that is what keeps templates consistent when
  switching themes (switching from a theme with the "Vertical" header to one with
  "Hamburger" must disable "Vertical", or both headers are active).
