# Test the feature, not only the code

Reading the code is not a review: the feature is tested too, for correctness,
user friendliness and performance.

# Every configuration

- **Palettes and themes**: light and dark color palettes on the website pages, and
  light and dark backend theme for backend screens, dialogs, configurator, ...
- **Mobile**: look and behavior in mobile view.
- **Responsiveness**: every screen size, not only desktop and the mobile preview:
  resize the window continuously and watch.
- **RTL**: a frontend layout needs the website language switched between LTR and
  RTL. Builder UI (overlay, drag and drop, sidebar) also needs an RTL backend,
  since the whole interface flips (the sidebar moves left): test LTR/LTR, LTR/RTL,
  RTL/LTR and RTL/RTL (backend/website).
- **Long words**: a language with long words (German) to check text overflow;
  there must never be a horizontal scrollbar. Hardcoding long words also works,
  but switching the language is more realistic.
- **Browsers**: several browsers, including Safari; a real phone when relevant.

# Beyond what the PR does

- Try to break it: complex flows, and clicking around like a user who does not
  know the builder.
- Undo and redo give the expected result.
- New texts and attributes can be translated in translate mode and stay
  translated after saving (see [Translate mode](translations.md#translate-mode)).
- For a new snippet or option, **every** option works on it, not only the new
  ones, along with the base behaviors: remove, clone, drag and drop, text editing.
- Old content still works: paste the old DOM into the new version or run an
  upgrade, then test (see [Snippet versioning](snippets.md#snippet-versioning)).

# User friendliness

- The screen is clear: fitting title, a tooltip where needed, icons that do not
  mean something else elsewhere.
- The option is easy to use (a number input rather than a range when precise
  values are needed).
- Keyboard navigation works, for speed and for accessibility (see
  [Accessibility](accessibility.md)).

# Performance and regressions

A feature that works but is slow, laggy or flickers is not done: it gives a bad
impression of the builder. Check that nothing that worked before is lost.

# Test it in Chrome with chrome-devtools-mcp

When the `chrome-devtools-mcp` plugin is available (its tools are named
`mcp__plugin_chrome-devtools-mcp_chrome-devtools__*`, its skills
`chrome-devtools-mcp:*`), run the checks above in a real browser instead of only
listing them. If it is not installed, suggest installing it, then restarting
Claude Code:

```bash
claude plugin marketplace add ChromeDevTools/chrome-devtools-mcp
claude plugin install chrome-devtools-mcp@chrome-devtools-plugins
```

Load the `chrome-devtools-mcp:chrome-devtools` skill first (and
`chrome-devtools-mcp:a11y-debugging` for accessibility). Test on an instance that
runs the change. Ask the user which one:

- a local server already running on a database (its URL);
- or permission to start one on a local database: a new database with the
  modules the change touches, never an existing one the user did not name. Stop
  the server when done;
- or a runbot build of the branch.

Log in with `admin` / `admin`, the default on local and runbot databases; ask the
user only if it fails.

| Check | How |
| --- | --- |
| The flow itself | `new_page` / `navigate_page`, then `take_snapshot` to find elements and `click` / `fill` / `drag` / `press_key` to drive the builder; `take_screenshot` of each meaningful state |
| Errors | `list_console_messages` after each step: a new error or warning is a finding |
| Undo / redo | `press_key` `Control+z` / `Control+y` after each action, screenshot the result |
| Mobile | `emulate` with `viewport: "390x844x3,mobile,touch"`; also the builder's own mobile preview |
| Responsiveness | `resize_page` across the Bootstrap breakpoints (e.g. 360, 576, 768, 992, 1200, 1400 px wide), screenshot each; `evaluate_script` `document.documentElement.scrollWidth > document.documentElement.clientWidth` must stay false (in the edit iframe when editing) |
| Dark / light | the website palette and the backend theme are Odoo settings: switch them in Odoo. `emulate` `colorScheme` only changes `prefers-color-scheme` |
| RTL / long words | switch the website language through its URL prefix (an RTL language and German must be installed); for the builder UI, switch the user's language too |
| Reduced motion, contrast | `emulate` with `prefersReducedMotion: "reduce"`, `prefersContrast: "more"`, `forcedColors: "active"` |
| Keyboard | `press_key` `Tab` / `Shift+Tab` / `Enter` / `Escape`, `take_snapshot` to see where the focus is |
| Accessibility audit | `lighthouse_audit` (desktop and mobile) on the frontend page |
| Performance | `performance_start_trace` / `performance_stop_trace` around the action, `emulate` `cpuThrottlingRate: 4` to mimic a slow device and `networkConditions: "Slow 4G"` for a slow network (page load under 3 s) |

`emulate` replaces every emulation setting at each call: pass all the settings
needed in one call. Report what was tested and attach the screenshots that show
a problem. Safari and real phones cannot be tested this way: list them as manual
checks left to do.
