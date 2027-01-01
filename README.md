# Paralax-effect-animation-css-only

Open [index.html](index.html) for the standalone browser demo.

## Avoid forcing header width across a scrollbar

[main.css](main.css) gives the scrollable body `width: 100%` but forces each header to `100vw`. A classic vertical scrollbar can reduce the available body content width without changing the viewport unit, shifting the centered visual title relative to the text below; horizontal overflow is hidden. Compare the header and article widths with a non-overlay scrollbar before modifying depth or background-position. A container-relative width may be more suitable for an embed.

Source-level review; browser behavior not tested.
