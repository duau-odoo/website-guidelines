# Hoot tests

- Prefer the `contains` helpers to manual DOM manipulation. They already wait for
  the animation frame, so they are more reliable and shorter.

  ```js
  // Do this
  await contains(selector).click();

  // Instead of this
  const el = queryOne(selector);
  el.click();
  await animationFrame();
  ```

- Do not sprinkle `await animationFrame()`: the helpers you call often already
  wait for it.
- Undo and redo with the `undo(editor)` / `redo(editor)` helpers of
  `@html_editor/../tests/_helpers/user_actions` (the editor comes from the
  `getEditor` that the builder setup helpers return), or by clicking the
  sidebar's undo/redo buttons. Not by pressing `Control+z` / `Control+y`.
- After an undo and after a redo, check the option's state (its input value,
  its active button) as well as the DOM: both must follow the history.

  ```js
  const { getEditor } = await setupWebsiteBuilderWithSnippet("s_rating");
  const editor = getEditor();
  ...
  undo(editor);
  await animationFrame();
  expect(":iframe .s_rating_icons i.oi-filled").toHaveCount(3);
  expect("[data-action-id='activeIconsNumber'] input").toHaveValue(3);
  ```

# Tours

Prefer a Hoot test to a tour: tours are much slower. Use a tour only to test a
real flow: navigation between pages, interaction with the backend, and so on.
