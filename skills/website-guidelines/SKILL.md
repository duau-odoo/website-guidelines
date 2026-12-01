---
name: website-guidelines
description: >-
  The website team's coding guidelines: commit messages, the stable policy,
  code style, JavaScript and builder plugins, Hoot tests and tours, Python,
  CSS/SCSS, XML templates and page layouts, translations, snippets (structure, options, grid
  layout, versioning), themes, accessibility, and what to test on a feature,
  with a semgrep pre-check and browser testing through chrome-devtools-mcp.
  Use when reviewing a PR, commit or diff, or preparing one for review, in
  website, website_*, html_builder, html_editor or design-themes.
---

# Website coding guidelines

The website team's shared rules. They target the current version (the
`html_builder` editor). 18.0 still runs the older `web_editor` builder: the
builder plugin, option and normalizer rules do not apply there, and names that
live in `html_builder` (variables files, `o_hb_` classes, image shape URLs)
differ.

One file per topic in `guidelines/`. Read only the files that match the change.

| File | Read it when | Sections |
| --- | --- | --- |
| [commit.md](guidelines/commit.md) | writing or reviewing a commit message, splitting commits | format, body (FIX/IMP, refs, task id), splitting |
| [stable.md](guidelines/stable.md) | the target branch is not master | views vs static templates, signatures, SCSS, no features/cleanup, master |
| [code-style.md](guidelines/code-style.md) | any code change | layout, comments and docs, reuse, keep it simple |
| [javascript.md](guidelines/javascript.md) | JS or Owl code, builder plugins | naming, plugins, resources, module layering, when the page may change, `useDomState`, iframe window/document, mutex/history, `_t`, comment length, container variants |
| [tests.md](guidelines/tests.md) | Hoot tests or tours | `contains` helpers, `animationFrame`, undo/redo, Hoot vs tour |
| [python.md](guidelines/python.md) | Python models or controllers | `request` in models, current website, dependency graph, route access |
| [css.md](guidelines/css.md) | `.css` / `.scss` files | Bootstrap first, selectors, class naming, browser support, variables, mixins, file format, flex |
| [xml.md](guidelines/xml.md) | QWeb/Owl templates, page layouts | file basics, line breaks, class order, `t-snippet-call`, `t-ignore`, COW isolation |
| [snippets.md](guidelines/snippets.md) | creating or changing a snippet or its options | reuse, assets, CSS variables, remove/clone/move, structure, markup the builder can edit, grid, columns, buttons, colors, variants, versioning |
| [themes.md](guidelines/themes.md) | anything in design-themes | files, variables, images, customizations, manifest, `_theme_<name>_post_copy` |
| [translations.md](guidelines/translations.md) | user-visible strings in JS, Owl/QWeb templates or Python; links in template text; translate mode | `_t` and placeholders, `.translate` props, `self.env._`/`_lt`, terms and `o_translate_inline`, translate-mode markers and plugins, long translations |
| [accessibility.md](guidelines/accessibility.md) | frontend markup, widgets, dialogs, forms | Definition of Done: semantics, labels, keyboard and focus, feedback, visual robustness and speed, checks |
| [feature-testing.md](guidelines/feature-testing.md) | testing a PR, writing its test plan | configurations, breaking it, user friendliness, performance |

`code-style.md` applies to every change; `stable.md` to every change that does not
target master.

## Reviewing a PR or diff

1. Note the target branch; if it is not master, read `stable.md` first: a stable
   violation outweighs everything else.
2. Look for bugs before conventions. Understand what the change does and trace
   it: errors thrown, cases and element variants it misses, async ordering and
   races, undo/redo, listeners and state left behind, APIs used in the wrong
   place. The guidelines do not list these, so do this pass first.
3. Run the [Semgrep pre-check](#semgrep-pre-check) on the changed files.
4. For each changed file, read the guideline files its type and area call for
   (table above), and check the diff against them.
   - Only the lines the change adds or modifies are in scope: a problem in code
     the change does not touch, or that existed before it, is not a finding.
   - Cite a rule only for what it states. Do not stretch it to a nearby case, and
     do not report code that already follows it.
5. Report each finding with `file:line`, the rule broken (`file.md#section`, or
   none for a bug), why it matters, and the fix. Order by impact: stable policy
   and broken behavior first, conventions last.
6. Check the commit messages against `commit.md`, and give the remarks in one
   short section after the findings, not as numbered findings. Skip it when the
   message is fine.
7. Test the feature: from `feature-testing.md` (and `accessibility.md` for
   frontend UI), for the area the change touches, including all options and base
   behaviors there, not only the new ones. When chrome-devtools-mcp is available,
   run the tests in the browser
   ([how](guidelines/feature-testing.md#test-it-in-chrome-with-chrome-devtools-mcp));
   otherwise give them as a test plan and suggest installing it.

## Preparing a PR

Run the same checks on your own diff before asking for review: commit message,
stable policy if relevant, the Semgrep pre-check, the topic files, then the
feature tests. Fix what you find instead of listing it.

## Semgrep pre-check

`semgrep.yml` next to this file holds the part of these rules that a pattern can
find. Before judging the diff against the guidelines, run it on the changed
files:

```bash
BASE=$(git merge-base HEAD origin/<target>)   # or the base of the range under review
{ git diff --name-only --diff-filter=d "$BASE"; git ls-files --others --exclude-standard; } | sort -u \
  | xargs -r semgrep scan --metrics=off --baseline-commit "$BASE" \
      --config "${CLAUDE_SKILL_DIR}/semgrep.yml"
```

- If `semgrep` is not installed, say so, suggest installing it
  (`pipx install semgrep`, or `pip install --user semgrep`), and continue the
  review without it.
- Run it exactly as shown (file list through `xargs`, `--baseline-commit`, no
  `--quiet`, which also hides errors): it then reports only the findings the diff
  adds. Never scan a whole module.
- Each message starts with the guideline file and section it comes from.
  `WARNING` (`❯❱`) is a likely violation: read the section and report it unless
  an exception there applies. `INFO` (`❱`) is a pointer: report it only if the
  rule is really broken.
- No hit does not mean clean: the review against the guidelines still happens.
  A false hit is mentioned in the report as a rule to narrow.

## Names in the guidelines

The rules name real classes, attributes, variables, resources and templates
(`o_cc1`, `data-vcss`, `$o-we-color-accent`, `theme.utils`). They are checked
against the code, but code moves: before quoting a name as a requirement in a
review, grep for it.
