# Paralax-effect-animation-css-only

## Keep the content layer above the moving scene

[main.css](main.css) gives the header image a negative z-index and the black content layer a positive one. If a new background appears in front of the article during scroll, inspect stacking and positioning as well as the image itself; changing only the parallax depth does not change the content’s stacking order.
