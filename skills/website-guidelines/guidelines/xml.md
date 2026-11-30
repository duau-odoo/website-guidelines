# File and template basics

- An XML file starts with `<?xml version="1.0" encoding="utf-8"?>`.
- Template names: snake_case for QWeb templates (`theme_colors_preview`),
  PascalCase for Owl templates (`ThemeColorsPreviewDialog`).
- The first level inside `<templates>`/`<odoo>` is not indented, to save one
  level.

# Line breaks and attributes

There is no strict line limit in XML; stay under 200 characters. Over-breaking
makes the structure harder to read than one long line. Break a line only for a
technical reason (props, dynamic values) and only when it is really long.

- **Owl templates**: attributes are often props used in JS, so keep them easy to
  spot: plain attributes (`class`, `style`, ...) together, then a new line for the
  props.
- **Builder option templates**: always the same shape (id, action, value, label,
  related props). Keep each on one line so builder buttons are easy to compare; if
  really too long, use a few lines, never one attribute per line.
- **Snippets, page layouts**: the structure matters most; do not split lines
  unless really long or holding dynamic data (records, variables).

The first attribute stays on the tag's line and the closing `>` or `/>` stays on
the last attribute's line. Continuation lines are indented one level, or aligned
with the first attribute:

```xml
<!-- Don't -->
<div
    class="long-dummy-class"
    style="long-dummy-style"
>

<!-- Do (indented) -->
<div class="long-dummy-class"
    style="long-dummy-style">
<!-- Or (aligned) -->
<div class="long-dummy-class"
     style="long-dummy-style">
```

# Custom classes first

Put custom classes before Bootstrap ones, so it is visible at a glance that the
element has JS or style attached: `class="o_my_custom_class align-items-center"`.

# Calling snippets

Call another template with `t-call`, but a snippet with `t-snippet-call`, which
adds the snippet attributes. Give it a `string` with the snippet's name, otherwise
it is named "Block" in the sidebar:

```xml
<t t-snippet-call="website.s_website_form" string="Form"/>
```

A snippet called in a page is not editable when it contains dynamic parts
(`t-if`, `t-att-*`, ...). Wrap it in an element with `t-ignore="true"` to make it
editable:

```xml
<div t-ignore="true">
    <t t-snippet-call="website.s_social_media" string="Social Media"/>
</div>
```

# Isolate editable parts of page layouts

A page layout (`/blog`, `/shop`, `/event`) mixes fixed and editable parts. Each
editable part must be isolated, otherwise saving copies the whole view (COW, copy
on write) and the page stops receiving updates of the base view. Ways to isolate:

- simple text: wrap it in a `<p>`, which receives the branding and is saved alone;
- an `oe_structure` element, when snippets may also be dropped there;
- add the part through an xpath, so it receives its own branding.

To check: inspect the DOM for the branding on the editable elements, then save a
change and list the views created (debug mode, Ctrl+K, `/views`). If the main
view was duplicated, the isolation is wrong.
