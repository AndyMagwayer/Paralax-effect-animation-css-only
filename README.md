# Paralax-effect-animation-css-only

Open [index.html](index.html) for the standalone browser demo.

## Plan a static reading mode

[main.css](main.css) currently places the article at `top: 100vh` and the background behind the header with a negative Z transform. For a reduced-motion version, remove the depth transform and place the header and article in normal flow, preserving the scrollable article rather than simply hiding the entire scene. Check that the heading and the final paragraph remain reachable.

Source-level review; browser behavior not tested.
