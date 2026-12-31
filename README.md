# Paralax-effect-animation-css-only

Open [index.html](index.html) for the standalone browser demo.

## Check keyboard scrolling on the nested document

The page styles hide overflow on `html` and explicitly scroll the `body`; [index.html](index.html) is primarily text and heading markup rather than focusable controls. Test Page Down, Home and End without first using a pointer, and verify that the intended scroll region receives keyboard scrolling in the target browser. If adapting to a nested component rather than the full document, make the reading region keyboard-reachable with a visible focus indicator.

Source-level review; browser behavior not tested.
