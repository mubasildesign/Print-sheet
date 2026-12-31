# Print sheet

Fill a page with cards, stickers or photos at their real size, with cut marks.

![Print sheet](cover.jpg)

**Free. No AI. No sign up. Runs in the browser.**

Try it: https://print-sheet.mubasil.me

## Why it exists

Setting out ten business cards on an A4 page by hand means measuring, copying and hoping it lines up. Here you type the real size and the page fills itself, ready to print and cut.

## How it helps

| When you are | It helps you |
| --- | --- |
| Business cards | Print a small batch at home or at a local shop |
| Stickers and labels | Fill a page with one design or mix several |
| Passport photos | A ready 35 × 45 mm size |
| Two-sided cards | The backs are placed to land behind their fronts |

## How to use it

1. Add your design under **Front**. Add another under **Back** if you need one.
2. Pick a ready size, or type the width and height in millimetres.
3. Choose the paper.
4. Set the edge, the gap and the bleed. Leave **Copies** empty to fill the page.
5. Turn on **Cut marks** if you will trim by hand.
6. Press **Export** and save the PDF.
7. Print at **100%** or **Actual size**, not "Fit to page".

## What is inside

| Part | What it does |
| --- | --- |
| Ready sizes | Business card, square sticker, postcard, passport photo, A6 and bookmark |
| Paper | A4, A3, Letter and 12 × 18 in |
| Bleed | Extra picture past the cut line, so no white edge shows |
| Rotate to fit | Turns the pieces if more of them fit that way |
| Sharpness warning | Tells you when a picture is too small to print well |
| Export | True-size PDF, or one sheet as a 300 dpi PNG |

## Shortcuts

| Key | Action |
| --- | --- |
| Ctrl/Cmd + E | Open Export |

## Your files and privacy

- Nothing you add is uploaded.
- Only your settings are remembered. Add your designs again next time.
- The fonts load from Google Fonts.

## Good to know

- Print one test page on plain paper and measure it first.
- For two-sided printing, choose "flip on long edge".
- Colours are RGB. Ask your print shop if they need CMYK.

## How it works

The tool works out how many pieces fit, draws them at 300 dots per inch, and writes a PDF with the exact page size in it.

The whole tool is one file, `index.html`, written in plain HTML, CSS and JavaScript. There is nothing to install or build.

## Run it on your computer

Open `index.html` in a browser.

## Put it online

1. Push these files to a Git repo, with `index.html` at the top.
2. In Cloudflare, open Workers & Pages and create a **Pages** project from the repo.
3. Leave the build command empty and set the output folder to `/`.
4. In the project's Custom domains, add `print-sheet.mubasil.me`. If your DNS is somewhere else, also add a CNAME record there named `print-sheet`, pointing to the `pages.dev` address.

For a different address, replace `print-sheet.mubasil.me` in `index.html` and in this file.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole tool |
| `cover.jpg` | The picture shown when the link is shared |
| `icon.svg`, `icon.png` | The icon |
| `THIRD-PARTY.txt` | Licence of the icons used inside |

Made by [Mubasil](https://mubasil.me).
