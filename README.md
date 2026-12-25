# Paralax-effect-animation-css-only

Open [index.html](index.html) for the standalone CSS demo.

## Keep depth and compensating scale coordinated

[main.css](main.css) uses `perspective: 1px` on the body and moves the background pseudo-element to `translateZ(-1px)` with `scale(2)`. The scale compensates for the smaller apparent size of a layer moved farther away. If retuning the depth, compare viewport coverage at both ends of a scroll before adjusting the separate image `background-size`.
