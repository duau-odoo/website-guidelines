# Variable naming

Names say what the variable holds.

- An HTML element ends with `El`; a collection of elements (NodeList, array) ends
  with `Els`.
- A boolean answers yes/no: it starts with a verb (`is`, `has`, `should`, `was`).
  Use positive names to avoid double negation.
- An array name is plural; the loop variable is the same name in singular.
- Avoid very long names (the linter keeps breaking the lines); explain the
  variable in a comment above its declaration instead.

```js
// Elements
const carouselItemEl = this.el.querySelector(".carousel-item");
const carouselItemEls = this.el.querySelectorAll(".carousel-item");

// Booleans
const isCarouselItem = this.el.matches(".carousel-item");
const wasUpdated = ...;

// Confusing (double negation)
const isNotVisible = true;
if (!isNotVisible) { ... }

// Better
const isVisible = false;
if (isVisible) { ... }

// Plural array, singular item
const imageSources = imgEls.map((imgEl) => imgEl.src);
for (const imageSource of imageSources) { ... }
```

# Builder plugins

- The plugin class name is PascalCase and ends with `Plugin`; its `id` is the
  same name with a lowercase first letter and without `Plugin`
  (`DummyOptionPlugin` → `static id = "dummyOption"`).
- The plugin class is the first class in its file. `BuilderAction` classes go at
  the end of the file, even if the linter reports them as used before defined.
- Resources follow the naming conventions of their kind (`_handlers`,
  `_predicates`, `_providers`, `_processors`, ...).
- `setup()`, when there is one, is the first method.
- Share (expose) only the functions other plugins need, and check every declared
  dependency is actually used.
- Normalization runs at every history step, on the common ancestor of all the
  step's mutations. Scope a normalizer (`normalize_processors`,
  `on_normalized_handlers`) to its use case: check the concerned element is in
  the normalized tree. First check whether a narrower resource or an edit
  interaction would do instead.

# Extend generic plugins through resources

When a generic plugin (html_builder, html_editor) needs selectors, exclusions,
predicates, providers or handlers that other modules may extend, it reads a
resource (`getResource(...)`, `dispatchTo("*_handlers")`) and the plugin of the
module that owns each entry registers it. The generic plugin hardcodes no
module-specific selector, keeps no inline exception next to `getResource(...)`,
and is not patched from the same addon or subclassed per editor. Before adding a
new resource, custom event or editor-wide handler, check that an existing
mechanism cannot handle the case.

Other modules (website_sale, appointment, ...) then add their entries without
editing or duplicating the core plugin.

```js
// Bad: generic plugin
const exclude = [".o_dummy_no_save", ...this.getResource("dummy_selectors")].join(", ");

// Good: owning plugin
resources = { dummy_selectors: ".o_dummy_no_save" };
// generic plugin
const exclude = this.getResource("dummy_selectors").join(", ");
```

A list of selectors is joined into one selector with `", "` (comma and space),
not `","`.

# Lower-level modules never name higher-level ones

Code and comments in a lower-level module (html_editor, html_builder, website) do
not name a module, snippet, selector or feature of a module above or beside it
(`.s_popup`, `#website_cookies_bar`, mass_mailing snippets, "website_sale",
"forum"). They use the generic concept (`.modal`, "a module") or a resource the
owning module fills. html_builder must work without website.

# Change the page only from a user action or a start-time migration

The edited page changes only from an explicit user step (a drop handler, an
action). Nothing writes to the edited DOM when an option component starts
(`setup`, an `onWillStart` prefill). Migrations of legacy content run in a
builder plugin's `setup` when the editor starts, not in `cleanForSave`.

A change without a user action surprises the user and is not tied to any history
step, so undo misbehaves, and it changes how a block renders the moment the user
selects it. Migrating in `cleanForSave` is too late: the user already worked on
unmigrated content. At editor start, nothing is marked dirty.

This rule is about migrations and option components. It does not forbid
`cleanForSave` from removing what should not be saved (editor-only markup, an
element left empty by the user).

# Derive option state with useDomState

State an option component derives from the editing element or related DOM
(visibility flags, disabled reasons, the section's color combination) is computed
in `useDomState` and read as `state.x`. It is not computed once in `setup`, read
through getters on `getEditingElement()`, passed as a prop computed upstream, or
refreshed by custom handlers. `useDomState` refreshes after every DOM change;
anything else goes stale.

# Use the edited page's window and document

- Inside a plugin, reach the edited content through `this.editable`, not
  `this.document.querySelector(...)`.
- Code acting on edited content uses the iframe's globals: `this.window`,
  `el.ownerDocument`, `el.ownerDocument.defaultView.getComputedStyle`. The
  editor's `window`/`document` resolves the wrong styles and creates a second,
  conflicting instance of a Bootstrap component on the same element.

# DOM changes go through the mutex or bypass history

Every DOM modification is either run inside the operation mutex
(`this.dependencies.operation.next(...)`, or through a builder action applied
with `applyAction`), or produces no mutation recorded by the history. Anything
else makes the history inconsistent.

# Translations

Every string shown to the user is translated with `_t`; see
[translations.md](translations.md) for what breaks extraction.

# Comments length

Wrap comments at 80 characters; the hard limit is 100.

# Query every possible state

When querying or matching an element, cover every form it can take. A container
can be `.container`, `.container-fluid` or `.o_container_small`: code that acts on
"the container" handles all three.
