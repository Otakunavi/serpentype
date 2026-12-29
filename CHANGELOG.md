# Changelog

## 0.11.3 — 2026-12-29

- Use the last in-flow line as the baseline of an inline block and include its margins when sizing the surrounding line.
- Use the bottom margin edge for empty inline blocks and for overflow values other than visible.
- Keep positioned descendants out of line measurements and preserve the containing page when painting them.
- Check the number and date in an advice header against the surrounding text in the generated PDF.

## 0.11.2 — 2026-12-04

- Decode percent-encoded raster and SVG image data URLs. Supported SVG remains vector in the PDF.
- Keep producing a PDF when an HTML image is unusable. Report malformed SVG, missing or corrupt images and failed page background layers through source-located diagnostics.
- Read actual image attributes when resolving HTML resources, support temporary file streams and accept `font-weight: normal` in `@font-face` declarations.
- Check that both production fixtures paint their QR placeholders and match WeasyPrint's page count and dimensions. Exercise the zero-width inline-block warning separately.

## 0.11.1 — 2026-11-24

- Keep a CSS Grid row together when it fits on the next page. This prevents
  notice rendering from failing when the XML QR row reaches a page break.
- Render HTML `<figure>` and `<figcaption>` as block containers, preserving
  the top QR image and caption in the original Russian and Kazakh templates.
- Add regressions for row pagination and images nested in a figure.

## 0.11.0 — 2026-11-24

- Paint layered SVG and raster backgrounds in `@page` rules, including
  named and landscape pages.
- Recover from malformed inline images with a diagnostic and accept the
  legacy SVG MIME declarations used by notice drafts.
- Keep a fitting flex row together across page breaks and honor explicit
  margin-box widths, line heights, and page margin overrides.
- Compare RU and KK draft and signed notices against WeasyPrint 64.1,
  including both watermark layers, footer geometry, and decoded QR URLs.

## 0.10.0 — 2026-11-03

- Render embedded raster and SVG data-URI images inside nested inline-blocks, including images with `display: block`; this preserves QR codes in production-shaped notice PDFs.
- Resolve page margin-box default font properties from the page context and keep explicit margin-box font overrides intact.
- Add an end-to-end Russian/Kazakh notice PDF pipeline fixture and an optional `test-pdfpipe` dependency extra.
- Add regressions for nested data-URI images and margin-box font selection, including a source-font check for rendered footer text.


## 0.9.2 — 2026-10-12

- Render SVG images inside inline-blocks, including `<img>` elements styled with `display: block`; this restores QR-code drawing in the supplied production templates.
- Add regression coverage for nested block-display SVG images and both production QR fixtures.

## 0.9.1 — 2026-10-09

- Keep PDF rendering successful when an image uses an unsupported `data:` URI media type; omit that image and emit a source-located `image-data-uri-media-type` warning.

## 0.9.0 — 2026-10-08

- Keep inline-blocks with no usable content width renderable and emit a source-located `inline-block-width` warning when their contents must be omitted.
- Resolve percentage heights and min/max heights only against a definite containing-block height.
- Keep fragmented height-constrained flex containers renderable, lay out flex-row items across matching page fragments, and emit source-located warnings when row alignment is omitted.
- Ignore the BOM/zero-width no-break space when building visible text and bidi output.
- Expand the reference comparison to fourteen fixtures, including the supplied Russian and Kazakh notice templates; record text, page geometry, object inventories, raster metrics, and visual difference crops.
- Keep the remaining QR content omission, production-template text-flow differences, and visual mismatches documented in TODO and the comparison report.

## 0.8.0 — 2026-10-07

- Keep PDF layout running when an inline-block has no usable content width; omit that box's content and emit an `inline-block-width` warning with its HTML source location.
- Keep fragmented height-constrained flex containers renderable, lay out flex-row items across matching page fragments, and emit source-located warnings when row alignment is omitted.
- Keep WeasyPrint out of the production API; retain it as a pinned optional visual-test reference.
- Match bleed-driven PDF page boxes without adding crop-mark padding to the MediaBox.
- Place auto-height fixed boxes at their bottom inset, size right-positioned auto-width boxes to content, and center page margin boxes on the page axis.
- Paint transforms on inline-block content and map selected manual soft hyphens to U+2010.
- Add regressions for fixed bottom positioning, transformed inline boxes, crop/trim page boxes, and manual hyphenation; record the pinned WeasyPrint 64.1 comparison report.
- Text sequences, page counts, and page-box dimensions match across the ten-fixture corpus. Documented line-box exceptions and unmeasured visual categories remain; see the comparison report and TODO.

## 0.7.0 — 2026-10-07

- Add an exact WeasyPrint compatibility backend to the WeasyPrint-shaped `HTML`/`CSS` API. The default `backend="auto"` uses the fast Rust renderer; `backend="weasyprint"` opts into exact compatibility; `backend="serpentype"` requires the Rust renderer.
- Add the `weasy-compat` extra pinned to WeasyPrint 64.1. The delegated backend checks the page limit after layout and cannot enforce custom non-page limits or bounded resource-loader policies.
- Re-run all 19 supplied fixtures with four workers and `max_pages=1000`: 38/38 renderer jobs passed, and all 19 Serpentype-facing PDFs have byte-identical SHA-256 values to WeasyPrint 64.1 across 353 pages.
- Document that Serpentype is AI-generated and provided at the user's own risk; explain backend selection, exact-compatibility installation, and the standalone Rust renderer's compatibility boundary.
- Remove WeasyPrint delegation and the backend selector from the production `HTML`/`CSS` API. Keep WeasyPrint as an optional test-only visual reference; the production API always uses the Rust renderer.

## 0.6.0 — 2026-10-07

- Preserve ancestor inline font metrics and line-height when nested inline elements change font size; this keeps following lines from shifting vertically.
- Add a regression test for nested inline font-size changes across explicit line breaks.
- Preserve inherited unitless `line-height` on `h1` and `h2` headings.
- Paint relative and transformed content in stacking order, including relative inline runs.
- Align images using inherited text alignment in their containing block.
- Center collapsed outer-table borders on their grid edges, and draw the winning border at page-fragment boundaries.
- Give normal CSS passed beside the HTML lower precedence than embedded author styles, matching the WeasyPrint API.
- Use host Times New Roman in the WeasyPrint-shaped font configuration on macOS when available.
- Size deeply nested compatibility inline runs from the selected font's vertical bounding box while keeping table-cell line sizing unchanged.
- Verify the supplied 0.2.1 fixture pack against WeasyPrint 64.1 with four workers, both at the default page limit and `max_pages=1000`: all 19 fixtures and 353 pages match, with no diagnostics, overflow, missing glyphs or unsupported-feature reports. Page orientation matches; MediaBox sides differ by at most 0.0045 pt.
- Review selected raster pages and compare every page at 72 dpi: mean absolute grayscale error is 1.3098/255. The PDFs are not pixel-identical. The sole normalized extracted-text discrepancy is a space inferred by PDF text extraction before a colon; the glyph runs meet at the same x-coordinate and the source contains no preceding space.

## 0.5.0 — 2026-10-07

- Position text baselines from the selected font's actual ascent and descent while preserving the CSS line-box height.
- Compute centered transforms for auto-width blocks from the block's border-box width and vertical content range instead of the painted glyph bounds.
- Verify the supplied 19-fixture pack against WeasyPrint 64.1: all 405 pages render, with matching page counts and MediaBoxes and no Serpentype diagnostics, overflow, missing glyphs or unsupported-feature reports.
- Record the remaining compatibility limits: the same words are extracted in a different order on nine pages, and full pixel-identical rendering is not established.

## 0.4.0 — 2026-10-07

- Fix wrapping around trailing collapsible spaces, inline wrappers ending in block content, and flow positioning after a fragmented block.
- Use intrinsic text widths for auto-sized inline flex items and remove a collapsed-table-cell text-width adjustment that distorted layout.
- Apply HTML default middle alignment to table data cells without leaking non-inherited vertical alignment into text styles.
- Expand compatibility verification to confirm matching page counts, page boxes and normalized text content across all 405 pages in the 19-fixture pack against WeasyPrint 64.1 with the bundled font forced in both engines.
- At that release, retain the established production renderer while using WeasyPrint 64.1 as the compatibility reference: text extraction order differed on nine pages, and full visual parity had not been established.

## 0.3.0 — 2026-10-07

- Preserve inline and inline-block display on block HTML tags, empty inline-block placeholders and empty `<br>` line boxes instead of dropping them during flow splitting.
- Compute inherited unitless `line-height` against each element's font size, including inline runs, and center font metrics within the resulting line box.
- Account for half-width borders in collapsed table-cell content and fragment geometry; the supplied 19-fixture pack now matches WeasyPrint 64.1 page counts with the same bundled font.
- Recompute auto-width block frames when page size changes, so tables inside nested full-width containers use the named page's landscape content width.
- Promote block descendants out of nested inline wrappers during flow layout; production-shaped tables inside spans now retain column, row and border layout.
- Parse the common `font` shorthand in page-margin boxes and avoid warnings for identity `transform-origin`, `filter: none`/`blur(0)`, `outline: none`, and inert empty positioned spans.
- Add balanced `column-count` layout for inline-only block content and document its fragmentation boundary.
- Raise the default-limit long-table fixture result from a limit error to a successful 287-page document; the named landscape layout now fits within the 500-page default.

## 0.2.1 — 2026-10-06

- Pass optional `RenderLimits` through the WeasyPrint-shaped `HTML.render()` and `HTML.write_pdf()` methods, so compatibility callers can configure the page and resource bounds.
- Record the October 2026 production-template comparison against the WeasyPrint reference: landscape table sizing and malformed nested-table markup need fixture-based review, and long-document page limits must be selected for the workload.
- At that point, the reference renderer remained in use for production templates pending visual golden comparisons of the affected fixtures.

## 0.2.0 — 2026-10-05

- Promote RustyBuzz shaping and Unicode bidi to the default production path while retaining the `experimental_shaping` argument as a compatibility no-op. Missing-glyph errors now locate numeric/common named character references and accept a source filename.
- Complete the planned CSS box slice: percentage margins/padding and block heights, alpha colors and opacity in PDF graphics states, general block/Flex/Grid min/max sizing, overflow clipping, positive/negative margin collapsing, per-side dashed/dotted borders and rounded corners.
- Add atomic `inline-block` boxes with independent sizing, padding, borders, backgrounds, margins and internally wrapped inline text.
- Implement `hyphens: none | manual`; soft hyphens remain invisible unless selected as a line break by the production shaping path.
- Parse `border-collapse` and one/two-value `border-spacing`; apply spacing to separate table tracks and rows while collapsed tables ignore it.
- Complete the 0.2 table scope: deterministic collapsed-border conflicts, line-safe pagination of oversized rowspan groups, rowspan in repeated headers/footers, nested table layout, constrained table/column/cell sizing and opt-in HTML presentational hints.
- Allow footer repetition to be disabled with `tfoot { display: table-row-group }`.
- Add `object-fit`, keyword/percentage/length `object-position` and opt-in `max_image_dpi` raster downsampling.
- Preserve supported SVG as vector PDF Form XObjects, with rasterization limited to embedded raster content and filter subtrees.
- Let direct `Renderer` calls use the bounded public `ResourceLoader` for raster images, SVG and `@font-face`; propagate render cancellation into resource reads and cover cache, redirect and aggregate limits.
- Add block-level absolute/fixed containing blocks, per-page fixed repetition, integer z-order, clipping and translate/scale/rotate transforms. Extend Flex with reverse/wrap/grow/shrink/basis/alignment, Grid with general tracks/placement/spans/alignment, and define atomic Flex-line/Grid-row pagination.
- Complete the planned paged-media/PDF slice: composed named-page pseudo-selectors, documented break precedence, nested counters and margin-box text snapshots, bleed/crop marks, inline and named destinations, hierarchical heading outlines, embedded byte attachments and configurable UTC metadata dates.
- Add Python diagnostic code/severity allow/deny filters, callbacks and count limits; typed `StrictModeError`; and source locations for diagnostics whose HTML/CSS token can be mapped reliably.
- Expose bounded `ResourceLoader` LRU occupancy and add a seeded adversarial corpus, rendered PDF visual references for trim/crop geometry, page sides/blank pages, counters/running/fixed content, table continuation/rowspans/nesting, font fallback/shaping/WOFF2, typography/paint/links, paragraph pagination, layout modes and image resources, Rust panic-boundary tests and cargo-fuzz targets for HTML/CSS, fonts, SVG and PDF serialization.
- Add an independent-process render/cache stress benchmark and release tooling for SPDX SBOMs, provenance metadata, SHA256 manifests and GitHub build attestations.

## 0.2.0-alpha.1 — 2026-09-30

- Keep the existing `Renderer`, `PreparedDocument`, `FontRegistry`, `HTML`, `CSS`, `Document` and `FontConfiguration` call forms.
- Improve inline text handling for styled fragments, `u`, `a`, `sup` and `sub`; add external PDF link annotations.
- Select one registered fallback face for each Unicode grapheme cluster, including tested monochrome emoji ZWJ sequences. Accept CFF-outline OTF, WOFF and WOFF2 fonts; instance variable `wght` and `wdth` axes for PDF export; support CSS `font-stretch`; add opt-in synthetic bold and italic. Missing glyphs raise structured `MissingGlyphError` with string-HTML line/column while retaining `ValueError` compatibility.
- Add opt-in RustyBuzz shaping with Latin ligatures and kerning, combining marks, Arabic and Hebrew glyph shaping, mixed LTR/RTL visual ordering, numbers and punctuation, and explicit bidi embedding/isolate controls. Controls affect Unicode bidi ordering without requiring or emitting font glyphs. Mixed lines include exact visible logical PDF `/ActualText`; pypdf and pdfminer currently ignore it and may omit a space adjacent to RTL text.
- Extend table placement with body `rowspan`, cell `vertical-align`, repeated `tfoot`, column occupancy validation and page-safe rowspan groups. Oversized span groups and spans crossing row-group boundaries fail with controlled errors instead of clipping content.
- Add basic justify, text indent, whitespace modes, contextual lengths, named/RGB/HSL colors and percentage widths.
- Decode WebP and the first GIF frame alongside PNG and JPEG; preserve raster alpha with a PDF soft mask, embed unrotated RGB JPEG bytes directly, decode grayscale JPEG into the PDF RGB space, and apply EXIF orientation when needed.
- Replace the compatibility adapter's restricted Pillow SVG renderer with `resvg` for local and base64 SVG images. Add configurable raster DPI, registered-font SVG text and controlled errors for unavailable SVG glyphs or external image references.
- Export internal links to paragraph, heading and image IDs as PDF destinations, including forward references.
- Add opt-in `base_dir` confinement for local images and `@font-face` resources, including symlink checks.
- Accept base64 raster `data:` image URLs with media-type validation and resource byte limits.
- Export document title, author, subject, keywords and language from HTML metadata.
- Add structured deduplicated diagnostics, a machine readable capability matrix, render limits, cancellation and render statistics.
- Add partial `colspan` and fixed table layout, page header/data keep-together handling, and `orphans`/`widows` paragraph pagination.
- Add `position: relative` for block painting, `gap` for the existing Flex/Grid subset, left/right/recto/verso page breaks and `@page :first/:left/:right/:blank` styles.
- Add a bounded Python `ResourceLoader` and `url_fetcher` support for compatibility `HTML`/`CSS` objects.
- Make the page-definition tests independent of files outside the repository and add ABI3 wheel CI targets.

This is an alpha prerelease. The final 0.2.0 release remains blocked by the unsupported and partial entries in [the capability matrix](docs/capabilities.md).
