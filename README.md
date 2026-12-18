# Paralax-effect-animation-css-only

## Inspect the nested scroll container

The outer page in [main.css](main.css) hides overflow, while the scene container explicitly scrolls vertically and clips horizontal overflow. A test that scrolls the document instead of the scene can miss the effect entirely. In an embed, give the scene a usable height and scroll over it.
