# Accessibility scope and standard

Applies to websites built with Odoo and the website builder, not (yet) to backend
pages and applications. Target: WCAG 2.1 AA.

The rules below are the target state (the team's accessibility Definition of
Done): not every feature meets every point at once. When a point conflicts with
the specification, raise it with the PO rather than silently dropping either.

# Semantic HTML first

- The DOM is valid HTML.
- Native elements (`<a>`, `<button>`, `<nav>`, `<header>`, `<input>`) rather than
  generic `<div>`s; ARIA only when native semantics are not enough.
- `<button>` for actions, `<a>` for navigation, even when a link is styled as a
  button.
- Headings (`<h1>`–`<h6>`) form a correct hierarchy.

# Labels and text alternatives

- Labels are short and descriptive, without unexplained acronyms or jargon. A
  tooltip does not replace a clear label.
- Form fields have a visible label, not only a placeholder.
- An icon used instead of text gets a text alternative (`visually-hidden` text,
  `aria-label`); decorative elements get `aria-hidden="true"` or
  `role="presentation"`.
- Color is never the only way to tell elements or states apart.

# Keyboard and focus

- Every interactive element is reachable and usable with the keyboard (Tab,
  Shift+Tab, Enter, Space, arrow keys, Escape) in the natural flow of the page,
  custom widgets included.
- A clear focus indicator is always visible: no `outline: none`; adjust it with
  an offset (ring/`outline-offset`) instead.
- Avoid `autofocus`.
- Modals and overlays: trap focus while open, set `aria-modal`, close on Escape
  and on a backdrop click, and return focus to where it was when closed.

# States, feedback and errors

- Hide a control when its action is irrelevant in the context; disable it when
  the action is relevant but temporarily unavailable (incomplete form). A disabled
  control keeps its label, looks disabled and is announced as disabled.
  Non-modifiable elements show a "not allowed" cursor.
- Every change is notified to the user (saved, loading, ...); dynamic updates
  (search results) are announced with `aria-live` when needed.
- Show an error only when it is blocking or critical; otherwise prefer automatic
  correction or silent recovery. Errors are clear, visible and announced.
- Search and inputs tolerate typos and normalize case and accents where it makes
  sense.

# Visual robustness

- Color contrast meets WCAG AA, in both light and dark modes/palettes.
- The layout holds at 200% zoom, with larger font sizes and with other fonts or
  predefined color themes.
- `prefers-reduced-motion` is respected for animations.
- Content renders correctly in both left-to-right and right-to-left languages.
- Touch targets are large enough (larger than the icon itself).
- Keep the DOM light and load few assets (images, fonts, scripts); content loads
  before decorative assets. The page loads in under 3 seconds and works on a slow
  network.

# Accessibility checks

Run the browser checks of
[feature-testing.md](feature-testing.md#test-it-in-chrome-with-chrome-devtools-mcp)
(keyboard, Lighthouse, reduced motion and contrast, slow network), plus zoom
(usable at 150%, legible at 200%) and increased font size. List as manual checks
left to the user:

- a screen reader pass (NVDA, Orca, VoiceOver, TalkBack): navigation order and
  label clarity;
- on a real phone: font scaling, pinch-zoom, rotation, modals and forms;
- an axe DevTools or Accessibility Insights audit with no blocking error left.
