# Paralax-effect-animation-css-only

Open [index.html](index.html) to inspect the browser demo.

## Keep the text container in normal reading order

In [index.html](index.html) the paragraph container precedes the header in source, yet [main.css](main.css) places it at `top: 100vh` so the heading appears first visually. When replacing the demonstration with an article, put the header before the article in markup and review how the screen reader encounters the title and paragraphs. Visual absolute positioning should not dictate the reading sequence.
