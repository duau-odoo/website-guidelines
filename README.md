# Website guidelines

A Claude Code plugin with the Odoo website team's coding guidelines. Claude uses
it to review a PR, a commit or a diff, or to prepare one for review, in
`website`, `website_*`, `html_builder`, `html_editor` and design-themes:

- the guidelines, one file per topic (commit, stable, JS and builder plugins,
  Python, CSS, XML, snippets, themes, translations, accessibility, tests,
  feature testing);
- a semgrep pre-check that reports only the issues a diff adds;
- feature testing in Chrome through the chrome-devtools-mcp plugin.

## Install

Once per person:

```bash
claude plugin marketplace add duau-odoo/website-guidelines
claude plugin install website-guidelines@odoo-website
```

The plugin is installed for your user, so it works in every repository
(community, enterprise, design-themes).

If the repository is private, git must be able to clone it without a prompt:
run `gh auth login`, then `gh auth setup-git`.

## Use

Claude loads the skill by itself when you ask it to review or prepare a PR in a
website module. To call it explicitly:

```
/website-guidelines:website-guidelines review my branch against 19.0
```

Optional tools the skill uses when they are installed (it suggests them
otherwise):

- semgrep, for the pre-check: `pipx install semgrep`
- chrome-devtools-mcp, to test the feature in a browser:

  ```bash
  claude plugin marketplace add ChromeDevTools/chrome-devtools-mcp
  claude plugin install chrome-devtools-mcp@chrome-devtools-plugins
  ```

## Update

Every commit pushed to `main` is a new version.

- Automatic: in Claude Code, `/plugin` > Marketplaces > `odoo-website` > enable
  auto-update. Claude Code then checks for updates in the background.
- Manual: `claude plugin update website-guidelines@odoo-website`.

After an update, run `/reload-plugins` or start a new session.

## Uninstall

```bash
claude plugin uninstall website-guidelines@odoo-website
claude plugin marketplace remove odoo-website
```

## Contribute

- Guidelines live in `skills/website-guidelines/guidelines/`, one file per
  topic, one rule per section; `SKILL.md` indexes them. Keep rules specific to
  the website team: Claude already follows generic good practice.
- The skill must stay self-contained: no links to other skills, no internal
  links, no personal names.
- Names in a rule (classes, attributes, variables, resources) must exist in the
  code: grep for them before writing one.
- A semgrep rule in `semgrep.yml` starts its message with
  `<file>.md > <section>:` and is tested on a bad and a good example before it
  is pushed.
- Test locally before pushing:

  ```bash
  claude plugin validate .
  claude --plugin-dir .
  ```
