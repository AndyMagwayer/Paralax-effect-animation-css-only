# Pure CSS parallax

Open [index.html](index.html) for the standalone prototype. Styles: [main.css](main.css).

## Keep the hero title readable when its background changes

The body paints white text and the header background is a photo on `header::before`; the centered title has no explicit text shadow or opaque backing in [main.css](main.css). Check the intended light and dark image crops behind the title at narrow and wide aspect ratios, and provide a contrast-preserving backing or overlay if needed. Do not infer text contrast from the original photo alone because `background-size: cover` crops it. Source-level review; browser behavior not tested.
