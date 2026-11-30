# Commit message format

Follow the Odoo commit structure
(https://www.odoo.com/documentation/master/contributing/development/git_guidelines.html#commit-message-structure):

```sh
[TAG] modules: title

Message

[1]: reference

task-id
```

- **Modules**: list every module the commit touches. When there are too many,
  shorten the title with `*` and list the rest on the first line of the body:

  ```sh
  [TAG] module_1, module_2, *: long title

  *: module_3, module_4, ...

  Rest of the message
  ```

- **Title**: completes the sentence "when applied, this commit will…"
  (`prevent X from doing Y`, `allow X to do Y`, `not block X`).
- **Lines**: at most 72 characters, and filled up to 72 (do not break early).

The commit message is how people understand the change years later: take the
time to write it properly.

# Commit message body

Do not describe the code: the diff shows it. Say briefly what is done, and
explain **why**.

- **FIX**: give steps to reproduce precise enough for anyone to follow, and
  reference the commit that introduced the bug ("Since commit [1], ...").
  Reference the **merged** commit (the one pushed by the merge bot), with its
  full URL, listed as `[1]: <url>` at the end of the body, before the task id.
- **IMP**: describe the feature, why it is needed and the choices made: anything
  that helps a future fixer understand it at once. When code looks wrong but is
  intended, say why here, in addition to a code comment (not instead of it).
- **Task id** (last line):
  - `task-XXX` for a task (the last number of the task URL);
  - `opw-XXX` for a customer ticket (the task id in the Help project);
  - `runbot-XXX` for a runbot error (the runbot issue id);
  - a fix or follow-up without its own task: `Related to task-XXX` with the
    original task.
- At the very end of the message, `Fixes #XXX` closes a GitHub issue on merge
  and `Closes #XXX` closes a related GitHub PR on merge.

# Split into relevant commits

Split a large PR into commits that each have one role, and only then. Do not
split for the sake of splitting: ten small commits are as hard to review as one
commit of +1000 lines, especially when the same lines change in several of them.
After rebases and review adaptations, check that every line still sits in the
commit it belongs to.
