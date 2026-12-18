# card-29-07

## Check keyboard behavior before reusing cards

The cards in [index.html](index.html) are anchors with empty `href` values; the overlay in [main.css](main.css) is revealed with `:hover`. If reusing the pattern, give each link a real destination and add a matching focus state so the description is also available with Tab.
