# Reference 05 — Character counting & portal paste checklist

The Research.gov fields are unforgiving. A draft that fits in your editor can overflow in the portal. Follow this every time.

## Count the right thing
- Count the **plain-text body** that will actually be pasted — with markdown stripped (no `#`, `*`, `**`, backticks) and the section header removed.
- Do not count the formatted/markdown version; the asterisks and headers inflate or distort the count.

## Keep a real buffer
- Target **~100+ characters of headroom** per field, not 20-30.
- Reason: portals may count newlines as `\r\n` (two chars). A field with several paragraphs can silently gain a dozen+ characters. A thin buffer turns into an overflow at paste time.

## Make it ASCII-safe before pasting
Convert characters that can miscount or render oddly:
- em dash and en dash -> " - " or "-"
- ">=" for the >= symbol, "<=" for the <= symbol
- curly quotes/apostrophes -> straight ' and "
- arrows, multiplication signs, Greek letters -> spelled out or ASCII

## Paste discipline
- Paste each field's body separately into its matching box.
- Watch the portal's live counter land near your stated count.
- Re-read the final sentence of each field in the box to confirm nothing was truncated.

## A tiny script pattern (any language) to self-check
1. Extract each field's body text.
2. Strip markdown emphasis and headers; collapse blank lines.
3. Apply the ASCII substitutions above.
4. Print length vs. limit and the remaining buffer.
5. Assert zero remaining non-ASCII characters.

If buffer < ~80, trim verbosity (not claims): cut hedges, compress phrases, drop redundant adjectives. Never trim a metric, a citation, a vendor name, or a technical term to make space.
