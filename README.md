# Paralax-effect-animation-css-only

Open [index.html](index.html) for the standalone CSS demo.

## Inspect the computed background position

The shared `header, header:before` rule in [main.css](main.css) begins with a centered background shorthand, but `header::before` later sets `background: url(images/bg-image-first.jpg)` and only restores `background-size: cover`. The second shorthand also resets the position to its initial value. When replacing the scenery, inspect computed `background-position` and set the intended position on the pseudo-element before adjusting the parallax transform.
