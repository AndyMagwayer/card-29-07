# card-29-07

Open [index.html](index.html) to inspect the browser demo.

## Keep a fallback for SVG arc geometry

In [index.html](index.html) each `.card__arc` contains an empty `<path />`; the geometry only appears through the CSS `d: path(...)` declaration in [main.css](main.css). If the curved header corner is missing in a renderer, confirm its support for CSS path geometry. For portable reuse, provide a `d` attribute in SVG markup as a fallback.
