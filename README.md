# card-29-07

Open [index.html](index.html) for the standalone CSS demo.

## Plan how long descriptions remain available

The `.card__description` in [main.css](main.css) uses `-webkit-line-clamp: 3` in a vertical box with `overflow: hidden`. Longer replacement descriptions can therefore be visually cut after three lines even when the card has enough data. Keep the card summary short or provide a separate accessible detail view that exposes the full text.
