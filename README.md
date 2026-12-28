# Pure CSS parallax

Open [index.html](index.html) for the standalone browser demo. Styles: [main.css](main.css).

## Allow article copy to scale with font size

The article sets `line-height: 30px` independently of font size, and uses `padding: 40px`. At larger text sizes fixed line height may become insufficient, while the fixed horizontal padding reduces room for wrapping on mobile. Use a relative line-height and check the article at 200% text zoom, separately from the parallax scene.
