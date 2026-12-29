# Serpentype 0.11.3

Text in an inline block with `vertical-align: baseline` now lines up with
the surrounding text. A multiline inline block uses the baseline of its
last line in normal flow. An empty inline block or one with non-visible
overflow uses its bottom margin edge, as specified by
[CSS 2.1 §10.8.1](https://www.w3.org/TR/CSS21/visudet.html#leading).

Existing templates can keep `display: inline-block`. Lines that previously
reserved extra space below inline blocks may become shorter. Check page
breaks in documents that relied on that extra space.
