# Code layout and comments

Applies to JS, Python and SCSS alike.

- Group related statements into blocks separated by one empty line, so the code
  is not one big block. Put an empty line after `if`/`else` blocks, loops and
  function definitions.
- Do not add more empty lines than needed: blank lines are part of the diff,
  which stays minimal. In tests, use the rhythm "actions > checks of these
  actions > empty line > actions > ...".
- Comment the code generously: comments help the reviewer, the bug fixer and the
  author two years later.
- A function's name states what it does, and its docstring/JSDoc gives the types
  of its parameters and return value, unless truly obvious.

# Reuse before writing

- Before writing something, look for an existing util, shared function or mixin
  that does it.
- Code repeated several times is extracted into a function; create a new util
  when the same code keeps appearing.

# Keep it simple

Every change should be as simple as possible: suggest whatever makes the code
shorter, clearer or more efficient, even if it rewrites the current approach.
When a feature that was expected to be small turns into thousands of lines, flag
it: the specification may need to be reduced or reconsidered rather than the code
accepted as is.
