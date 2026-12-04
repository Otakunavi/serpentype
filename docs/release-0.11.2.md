# Serpentype 0.11.2

Serpentype accepts percent-encoded SVG and raster `data:` images. A valid SVG is
kept as vector content in the PDF.

`HTML.render()` records source-located diagnostics and continues rendering when
an HTML image is missing or damaged, or a page background layer cannot be
decoded. Render limits, cancellation and resource policy errors still interrupt
rendering.

The production notice and appendix regressions verify that the QR placeholder
is painted on the first page and that page counts and sizes match WeasyPrint
64.1. The zero-width inline-block fallback has dedicated regression coverage.
