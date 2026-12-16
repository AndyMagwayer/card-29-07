# card-29-07

## Grid width and card shape

[main.css](main.css) lays out the cards with `repeat(auto-fit, minmax(300px, 1fr))`. The grid still requires a 300px-wide track plus side margins, so preview below that width before embedding it in a narrow column. `--curve` sets the rounding for the outer card and the overlay; the SVG arc itself uses a separate path.
