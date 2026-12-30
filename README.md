# Invoice

A single-page invoice builder. Fill in the form on the left, a formatted invoice
builds itself on the right, print it to PDF. No build step, no dependencies, no
server — one HTML file and four font files.

![Invoice](docs/preview.png)

## Use it

Open `index.html` in a browser. That's it.

To put it online, push this repo and turn on GitHub Pages
(Settings → Pages → Deploy from branch → `main` / root). It's fully static, so
it works as-is.

## Printing

`⌘P` / `Ctrl+P`. The form panel, the grey stage and all placeholder text drop
out, leaving the invoice alone on a US Letter page with half-inch margins.
Use "Save as PDF" in the print dialog to get a file.

Nothing is sent anywhere. Everything you type stays in the page.

## What's on the invoice

The eleven things an invoice needs, and nothing else:

| | |
|---|---|
| The word "Invoice" | running head, top right |
| Invoice number | the headline |
| Issue date, due date, terms | under the headline |
| Your details | FROM |
| Client details | BILL TO |
| Itemised lines | description, qty, rate, amount |
| Subtotal, tax, total due | right-aligned block |
| Payment instructions | foot of the page |

Line totals, subtotal, tax and the total all calculate. Add and remove lines
with the controls in the form panel.

## Making it yours

Everything worth changing is at the top of `index.html`:

```css
:root{
  --ink:#0E0E10;      /* body text and rules   */
  --gray:#7E7E82;     /* secondary labels      */
  --accent:#5BC72E;   /* mark, number, total   */
}
```

The logo is a text glyph, not an image — search `◥◣_◢◤` in `index.html` and
replace it with your own mark, or swap the `<span class="mk">` for an `<img>`.

The invoice number splits itself: the prefix stays black and the trailing digits
pick up the accent colour. `INV-0042`, `2027-14` and `A-7` all work.

## Type

- **Headline / total** — TeX Gyre Heros Cn Bold
- **Everything else** — DejaVu Sans Mono

Both ship in `fonts/`. See [fonts/NOTICE.md](fonts/NOTICE.md) for licences.

## Layout notes

US Letter, 0.5in margins, 6pt tracked uppercase labels, 8pt monospace values,
hairline rules at every column head. The payment block is anchored to the foot
of the page so it holds position whether the invoice runs three lines or ten.
On screen the page scales to fit its pane; print is always 1:1.

## Licence

Code: yours to do what you like with — add a `LICENSE` file if you want to make
that explicit. The bundled fonts keep their own licences, see
[fonts/NOTICE.md](fonts/NOTICE.md).
