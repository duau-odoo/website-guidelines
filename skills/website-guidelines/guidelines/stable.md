# What a stable version is

Every released version is stable: databases already run on it. Treat every
version except master as stable. A version that was just frozen but not yet
released is a soft exception, depending on the change and on the upgrade team.

Changes that would break an existing database, or that existing databases would
never receive, are not allowed there. Official references:
https://github.com/odoo/odoo/wiki/Reviewing#targeting-stable and
https://github.com/odoo/odoo/wiki/Contributing#what-does-stable-mean. The rules
below are the ones that matter most for website.

The older the version, the stricter the review.

# XML in stable

Two kinds of XML templates:

- **Views** (stored in the database): do not modify them. Existing databases get
  the change only after a module update, so most users never receive the fix.
  For a version released only a few months ago, a view change is acceptable to
  give new databases a clean fix, but always together with a Python or JS fix
  for existing databases.
- **Static templates** (not stored): may be modified, but never remove anything.
  Customizations xpath into them, and any element, class, id or attribute may be
  their anchor. The same applies to views.

In short: never modify a view, and never remove anything from an XML template
(view or static). Exceptions exist, case by case.

# JS and Python in stable

Do not change a function's signature: customizations may call any function.
Renaming it, changing its parameters or removing it breaks them. When a fix stops
using a function, keep the function with a `TODO remove me in master` comment and
remove it only in the master forward-port.

# SCSS in stable

Users built their website and saved it looking the way they liked; they do not
want it to change color or layout after an update. Weigh value against risk for
every rule change. Acceptable example: the change moves some elements, but
everything ends up aligned and the overall look improves.

# No features, no cleanup in stable

- No new feature, unless it can be considered a fix (a confusing feature gets a
  screen that explains it), and even then no new view, field and so on.
- No code cleaning (file cleanup, linting, reformatting): that is for master.
  Improving the code around a function the fix already modifies is fine, but keep
  the **minimal diff**: change only what is necessary.

# Master

Anything is allowed, but stay compatible with existing content: run an upgrade
and check nothing broke, or paste the old version of a snippet into the new
version and check it still works (see
[Snippet versioning](snippets.md#snippet-versioning)).
