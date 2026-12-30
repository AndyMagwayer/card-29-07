# card-29-07

Open [index.html](index.html) for the standalone browser demo.

## Check the text contrast before theming

[main.css](main.css) sets `.card__status`, `.card__tagline` and `.card__description` to `#D7BDCA` against the default white surface. The two colors have only about 1.7:1 contrast. If using this layout for actual content, choose a darker foreground on light surfaces and recheck each text role after applying a theme; keep the overlay animation independent of these contrast adjustments.

Source-level review; browser behavior not tested.
