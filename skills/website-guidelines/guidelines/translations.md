# Translatable strings in JavaScript

Every user-visible string goes through `_t` (`@web/core/l10n/translation`). `_t`
at module level is fine: it is lazy.

Only a string literal as the first argument of `_t`, in `static/src`, is
extracted. Values go in the call as placeholders, never around it:

```js
_t("Hello %s", name);                       // positional
_t("%(count)s pages in %(name)s", { count, name });  // named

// Broken extraction
_t(`Hello ${name}`);                        // extracts a truncated, wrong term
_t(label);                                  // nothing extracted
_t(isNew ? "Create" : "Edit");              // only "Edit" extracted
_t("Hello") + " " + name + _t("!");         // fragments: word order untranslatable
```

HTML inside a translated sentence goes in a `markup` argument, so the translated
text stays escaped: `_t("%s is typing...", markup\`<b>${name}</b>\`)`.

# Translatable strings in Owl templates

- Text nodes are translated, and on plain HTML elements so are `alt`,
  `aria-label`, `aria-placeholder`, `aria-roledescription`, `aria-valuetext`,
  `data-tooltip`, `label`, `placeholder` and `title`.
- **Component props are never translated automatically.** Literal text on a
  component (builder components included) uses the `.translate` suffix:
  `<BuilderRow label.translate="Animation" tooltip.translate="...">`. Without
  it the value is a JS expression, and a string literal inside an expression
  (`label="cond ? 'Desktop' : 'Mobile'"`, a template literal) is not translated:
  build it with `_t` in the JS, or in a `<t t-set="x">Text</t>` body.
- Text props of the builder components: `BuilderButton` (`label`, `title`,
  `titleActive`, `iconImgAlt`, its slot), `BuilderSelectItem` (`label`, `title`,
  its slot), `BuilderRow` (`label`, `tooltip`), `BuilderColorPicker` (`title`,
  `tooltip`), text/number/URL/date inputs (`placeholder`, `title`, `tooltip`),
  `BuilderList` (`addItemTitle`), `BuilderSlidingPanel` (`label`),
  `BuilderOptionsSection` (`title`). `BuilderButtonGroup`, `BuilderSelect`,
  `BuilderCheckbox` and `BuilderRange` take no text: their label is the enclosing
  `BuilderRow`'s.
- A string rendered with `t-out`/`t-esc` or `t-att-*` is translated only if the
  JS built it with `_t`: a `title: "Text"` in a JS object is the usual miss.
- `t-translation="off"` excludes content that must not be translated (dynamic
  values, code, names).

# Translatable strings in Python

- In model code, use `self.env._("...")`: it translates in the environment's
  language. Bare `_()` guesses the language from the call stack and can pick the
  wrong one under `sudo()` or `with_context(lang=...)`; it is still common in
  existing code, so do not flag untouched lines.
- Strings evaluated at import time (module constants, route options such as
  `list_as_website_content=`) use `_lt = LazyTranslate(__name__)`, translated
  where used with `self.env._(LAZY_STRING)`.
- Values go in the call: `_("%(company)s form", company=name)`. An f-string,
  `.format()` or `%` applied to the string is not extracted or not translated.
- Field `string`, `help` and selection labels are exported automatically; a data
  record's field is translated only when the field has `translate=True`.
  `<template name="...">` is not translated; a snippet's label is the `string` of
  its `t-snippet` entry, which is.

# Sentences in website templates

Views are translated per term: a term is the text of an element plus its inline
children (`span`, `strong`, `em`, `b`, `i`, `u`, `small`, `br`, `font`, `code`,
...). Any other tag (`a`, `div`, `p`, `button`) or any node with a `t-*` attribute
splits the sentence into separate terms, and translators then cannot reorder its
words.

- Keep a sentence in one element.
- An `<a>` (or button) inside a sentence gets `o_translate_inline`, which makes
  the element and its content part of one term (links created in the editor get
  it automatically). It has no effect on a node with a `t-*`, `groups` or
  `.translate` attribute.
- Only translatable attributes are translated (`title`, `alt`, `placeholder`,
  `aria-label`, `data-tooltip`, `string`, `help`, `label`, ...), not `data-*` or
  `href`. A hidden input whose `value` is user-visible text gets
  `o_translatable_input_hidden`.
- Changing a term's source text creates a new term: existing translations of it
  are lost. Changing how a view splits into terms (wrapping a word in a link
  without `o_translate_inline`) makes translate mode drop every translation of
  that view. Weigh both in stable.

# Translate mode

Translate mode is the builder opened on a page in another language
(`?edit_translations=1`).

- Write only these markers in templates: `o_translate_inline`,
  `t-translation="off"`, `o_translatable_input_hidden`, and
  `o_translate_mode_hidden` for an element to hide while translating. The
  framework adds the others (`data-oe-translation-state`,
  `data-oe-translation-source-sha`, `o_translatable_attribute`,
  `o_translatable_text`, `o_translation_select`, `o_savable_attribute`): never
  write them by hand.
- Translate mode loads only the plugins registered in the `translation-plugins`
  registry and the `website.TranslationBuilderOptions` options. A plugin or option
  that must work while translating is registered there too.
- Test it: translate the new feature's texts and attributes in translate mode,
  save, reload, and check they stay translated.

# Long translations

A label that fits in English can be twice as long in German or French. Layout
never depends on the English length:

- No fixed `width`/`height` or `white-space: nowrap` on translatable text; let it
  wrap, and let long words break (`overflow-wrap`) rather than overflow.
- Buttons, badges, tabs and labels grow with their text; in the builder sidebar a
  long label wraps, or is truncated with its full text in a tooltip.
- Never a horizontal scrollbar. Check with a long-word language (German) and an
  RTL one.
