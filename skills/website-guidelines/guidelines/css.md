# Use Bootstrap before writing CSS

Before adding a rule, check whether a Bootstrap class or an existing custom class
does it.

- Page layouts (`/blog`, `/event`, ...): build the layout with Bootstrap classes in
  the XML template. Layouts stay consistent across the website and the SCSS stays
  small.
- Snippets and options: toggle Bootstrap classes rather than defining custom
  classes with their own rules.

# Precise selectors

When a custom rule is needed, it is specific to its use case:

- Target an element with its own class, or a parent/ancestor with a defined class
  (`.s_dummy_element`, `.s_dummy_parent > div`): such rules are also faster.
- No vague selectors that match unrelated elements.
- Prefer a pseudo-class to a complex selector: `.s_dummy:empty`, not
  `.s_dummy:not(:has(> *))`.
- Avoid `:has()`: toggle a class on the elements that need it instead. If there is
  really no alternative, make the selector very precise (specific classes).
- Avoid `calc()` when possible, as it makes rules less efficient: when possible,
  compute the values in JS and expose them as CSS variables used by the rules.

# Class naming

- Custom classes are snake_case (underscores), to tell them from Bootstrap's
  (hyphens).
- Elements specific to a snippet (with their own style and/or options) are
  prefixed `s_<snippet_name>_`.
- Other elements are prefixed at least `o_`. Follow the prefix already used in the
  area (`o_hb_` in the builder sidebar, `o_wblog_` on blog pages).

# Browser support

Only use properties and values supported for at least two years: many visitors do
not have the latest device or updates, and they must still be able to browse the
site. Check https://caniuse.com, https://browsersl.ist/#q=defaults, or the
"Baseline" banner and compatibility table on the MDN page of the property. The
rule is strict for website pages, lighter for builder (editor UI) code.

# Use variables, not hardcoded values

Use the existing SCSS/CSS variables instead of literal values:

- some are customizable by the user, which keeps their site consistent;
- a redesign changes one variable instead of values scattered across files;
- values stay consistent (every gray is the same gray).

Examples:

- Container/row/column padding and margin: `$grid-gutter-width`, not `15px` or
  `30px`.
- To put something above everything: a variable such as `$zindex-modal` plus an
  offset, never a huge value (which breaks the next element that must go above).
- Builder colors: `$o-we-color-accent` for the accent color (overlays and
  dropzones use the more precise `$o-we-handles-accent-color` and
  `$o-we-dropzone-accent-color`), `$o-we-color-danger` for red, and so on.

Find them in the variables files (`html_editor.variables.scss`,
`builder.variables.scss`; website's `primary_variables.scss` and
`secondary_variables.scss`; a snippet's `000_variables.scss`), or copy what an
element with a similar design already uses.

# Reuse mixins and placeholders

Use existing mixins and placeholders instead of rewriting their rules, and create
one when the same rules are duplicated and likely to be reused (or general
enough). Find them by grepping `@extend %` and then the placeholder's name.
Examples: `%s_carousel_variants`, `%o-we-background-layer`,
`%flex-column-container`.

# File format

- Order properties layout first, then style: position, float, flex, display,
  size, margin, padding, border, background, font, ...
- A space between the selector and `{`.
- 4-space indentation.
- Use the shorthand property when possible (`margin`, not `margin-top` +
  `margin-bottom` + ...).
- Do not nest levels that hold no rule of their own:

  ```scss
  // Don't
  .a {
      .b {
          .c {
              margin: 0;
          }
      }
  }

  // Do
  .a .b .c {
      margin: 0;
  }
  ```

- In a snippet file, wrap every variable and rule in the `.s_snippet_name`
  selector so it only applies to that snippet.
- Declare CSS variables first, then an empty line, then the other properties.
- A new file that needs no SCSS feature is a `.css` file, not `.scss`.

# Avoid flex when not needed

Do not use flex on every element. Browsers still differ on flex, more visibly in
deep hierarchies of flex elements, and the same layout is usually possible and
faster without it.
