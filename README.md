# card-29-07

Open [index.html](index.html) for the standalone browser demo. Styles: [main.css](main.css).

## Keep the curved corner color aligned with the header

The header and overlay both use `--surface-color`, and the `.card__arc path` fills with the same property. For a per-card theme override, set the custom property on the `.card` ancestor (not just the header) so the curve, header, and overlay inherit a consistent surface. Check the curved join with a contrasting replacement color.

Source-level review; browser behavior not tested.
