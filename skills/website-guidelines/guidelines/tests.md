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

# Tours

Prefer a Hoot test to a tour: tours are much slower. Use a tour only to test a
real flow: navigation between pages, interaction with the backend, and so on.
