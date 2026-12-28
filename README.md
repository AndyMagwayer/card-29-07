# Profile overlay cards

Open [index.html](index.html) for the standalone browser demo. Styles: [main.css](main.css).

## Distinguish image sizing from thumbnail sizing

The main `.card__image` has `width: 100%` and `height: auto`, while `.card__thumb` is constrained to a fixed 50×50px box with no object-fit declaration. New portrait or landscape thumbnails may be squeezed to square before the round clip; retain aspect ratio with intentional cropping. Compare a square and non-square replacement independently from the main photo and overlay.
