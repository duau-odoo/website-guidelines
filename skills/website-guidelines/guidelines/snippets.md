# Reuse what exists

Any snippet can be created, but it reuses existing pieces as much as possible:

- Bootstrap classes rather than custom CSS;
- Bootstrap components rather than reimplementations (a carousel, a modal);
- existing (inner) snippets: `s_card` for a card, `s_rating` for a review block,
  and so on.

# Snippet SCSS assets

When Bootstrap is not enough, add a style file for the snippet. Its `<asset>` is
declared at the bottom of the snippet's XML template file and named
`<Snippet Name> 000 SCSS` (id `website.s_<snippet>_000_scss`).

When a revamp needs a new style file, do not remove the old file and asset: add a
`001` file and asset, and set the **old** asset to `active="False"` (the new one
stays active). The old asset is re-enabled while old snippets remain on pages,
and a weekly cron (`website.website_disable_unused_snippets_assets`) disables it
again when none remain. See [Snippet versioning](#snippet-versioning).

```xml
<asset id="website.s_dummy_000_scss" name="Dummy 000 SCSS" active="False">...</asset>
<asset id="website.s_dummy_001_scss" name="Dummy 001 SCSS">...</asset>
```

# Snippet CSS

Snippets follow the same CSS rules as everything else (see [CSS](css.md)). Their
CSS variables are named `--<snippet-name>-<variable-name>`, without the `s_`
prefix:

```scss
--avatars-size     // size of the avatars in s_avatars
--tabs-bg-color    // background color in s_tabs
```

# Define the base behaviors

Decide, for each inner element, how the builder may handle it:

- **Remove**: if removing it breaks the layout or the options, or removes the
  point of the snippet, prevent it (`oe_unremovable`).
- **Clone**: if the element must be unique, disable cloning.
- **Move** (arrows, drag and drop): can it move, and can it be dropped anywhere or
  only inside its own snippet? Define the dropzone selectors accordingly.

# Reuse the base structure and options

Add as many options as needed, but do not redefine existing ones. Build the
snippet on the standard structure so the main options work:

- a `section` and a `.container` give the background, content width, height
  options and so on; the rest of the snippet lives inside the container;
- columns or grid layout need a `.row` inside the container, with columns or grid
  items inside it. Build the structure with the builder and compare with existing
  snippets to be sure of it;
- reuse existing inner snippets.

# Write markup the builder can edit

A snippet uses only the markup, classes and styles the builder itself produces,
so a user can recreate and edit every part of it with the options:

- Alignment is an inline `text-align` on each text element (`h*`, `p`), never
  `text-center` or `text-align` on a column, grid item, card body or container:
  with wrapper alignment, users can no longer align one element, and a button
  stays centered when the text moves.
- Each standalone `<a class="btn">` sits in its own `<p>`; bare text nodes, icons
  and `<br/>` directly in a column are wrapped in a `<p>`. Several buttons in one
  wrapper go one per line in the XML. An unwrapped button drags the paragraphs
  with it when aligned, and a column holding only text nodes gives users nowhere
  to write a paragraph.
- Vertical spacing is a sibling `<p><br/></p>`, not a `<br/>` added at the start
  or end of a heading or a content paragraph to make space: the empty paragraph
  keeps the editor's hint, and a `<br/>` sharing a paragraph with text makes that
  paragraph take the title's style when removed.
- Font-size classes (`display-2-fs`, `h2-fs`) go on the `<h*>` or `<p>` itself, not
  on a `<span>` added to carry them.
- Columns are sized with `col-lg-*`; a smaller-breakpoint class (`col-6`) is added
  only when the mobile layout differs, and never `col-12` next to `col-lg-*`.
- An image column holds a real `<img>`, not an empty column with a background
  image (it collapses to zero height on mobile). A decorative backdrop is a
  section background (`oe_img_bg o_bg_img_center o_bg_img_origin_border_box`), not
  a grid item `<img>`.
- Content layout uses a regular `row` with Bootstrap columns, not the editor's
  `o_text_columns` wrapper.
- Vertical padding is a section `pt*`/`pb*` value the padding option offers, not a
  template-only utility such as `mt-4`; for `o_full_screen_height` snippets it
  sits on the `<section>`, small enough that the section does not grow past the
  screen.
- Markup that only repeats a default or something the framework adds is left
  out: `order-*` matching the DOM order, `style="text-align: left"`,
  `contenteditable="false"` next to `o_not_editable`, `d-flex` where the
  component CSS already sets flex, `o_force_ltr` on phone links, `&nbsp;` to
  space buttons, `o_colored_level` on columns, cards or image-only elements (the
  editor adds it; on inner cards only, a dark preset hides the card titles; put it
  on the section if a wrapper is needed).
- Read-only display elements (a currency label) are marked non-editable, and an
  existing `contenteditable="false"` survives a refactor unless shown redundant.
- Nodes with dynamic `t-att-*`/`t-attf-*` attributes stay outside the savable
  zone; on a snippet root they come with `t-ignore="true"` and the attributes are
  stripped through `_get_allowed_root_attrs`, so the editor never saves what the
  server renders.

Deviate only after an explicit design decision.

# Grid layout

- **Row**: only `row o_grid_mode` classes, no Bootstrap `justify-*`/`align-*`
  classes (they break the layout). `data-row-count` equals the total row span of
  the grid items (the lowest grid item's row end − 1), otherwise the preview grid
  is wrong. Its only style is the gap (`gap`, `column-gap` or `row-gap`).
- **Grid item**: always `o_grid_item`, plus `o_grid_item_image` when it contains
  **only** an image. Its padding comes from the `--grid-item-padding-x` /
  `--grid-item-padding-y` variables, so no `pt*`/`pb*` classes. It always has
  `col-lg-*`, `g-col-lg-*` and `g-height-*` classes matching its column and row
  span: `grid-area` sets the size and position, but these classes drive resizing.
  `z-index` starts at 1 and increases by one per grid item.
- For everything else, do it with the builder and copy the resulting styles.
- If the grid layout is not relevant for the snippet, or breaks it, disable the
  option for that snippet.

# Columns

- Avoid flex on columns: it has side effects (images stretch to the full width
  and become huge). If content alignment needs flex, allow it only on columns
  unlikely to hold an image (see `%flex-column-container`).
- One container and one row per snippet; avoid nested rows. If they are really
  needed:
  - check that drag and drop works for outer and inner columns in both column
    and grid modes;
  - restrict options on the inner columns as needed: `s_col_no_bgcolor` excludes
    the background color option, `s_col_no_resize` disables resizing; exclude
    other options by adding the snippet to their `exclude` selector.

# Buttons

Buttons get the `o_translate_inline` class (see
[Sentences in website templates](translations.md#sentences-in-website-templates)).

# Colors

Do not use Bootstrap color classes (`bg-white`, `text-white`, `bg-dark`) in
snippets: use the theme color presets (`o_cc1` for a light background, ...) or
apply the color the way the builder's color option does. A snippet whose purpose
is a Bootstrap color component is the exception (the Alert snippet uses the alert
color classes and has an option to change them). Page layouts may use Bootstrap
color classes freely on their non-editable parts.

# Derive variants from the original

- A snippet that embeds another one uses `<t t-snippet-call="website.s_xxx"
  string="..."/>`; when the copy needs different text, padding, classes or
  visibility, the base template gets parameters. Never `t-call` (the embedded
  snippet misses its snippet attributes) and never pasted markup (copies lose
  `data-snippet`/`data-name` and drift). Markup shared by several variants of one
  snippet goes in its own template included with `t-call`.
- A layout or mirror variant (text-image / image-text) reuses the original's root
  class and copies its `data-vcss`, instead of a new class and SCSS file.
- A snippet started from another one drops everything that does not apply:
  unused classes (`o_not-animable`, a `s_x_body` nothing styles), unneeded
  options and wrappers, the copied `data-vxml` (a new snippet has no version), a
  root class named after the source, comments that are no longer true. Nested
  elements that are snippets themselves keep their `data-snippet` and
  `data-name`.

# Snippet versioning

A revamped snippet stays compatible with its old version (options, style,
interaction) as far as possible. When it cannot, version it:

- **Markup**: when the structure changes so that the options no longer work on
  the old markup, set `data-vxml="00N"` (last version + 1).
- **Style**: when the old style no longer applies, set `data-vcss="00N"`. The old
  style file excludes the new version (`.s_dummy:not([data-vcss])`) and the new
  file targets it (`.s_dummy[data-vcss]`, or `[data-vcss="00N"]` when there are
  more versions).
- **Interaction**: when the old JS interaction no longer works, set `data-vjs`,
  and use it the same way to keep the old interaction off the new version and the
  new one on it only.

To check that an old snippet still works with the new options and style: copy it
from the DOM of an old version (a runbot of that version) and paste it into the
new DOM before entering edit mode, or upgrade a database that has the old snippet
on a page (slower). If it looks right and every option works, it is compatible;
otherwise adapt the options, and if it is really broken, consider an upgrade
script.
