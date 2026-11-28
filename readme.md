<p align="center">
	<img width="340" src="og-mustafatufan-com-tr.png" alt="mustafatufan.com.tr in white on navy">
</p>

---
# mustafatufan.com.tr
[**`mustafatufan.com.tr`**](https://mustafatufan.com.tr) is my site for very small businesses in Turkey, in Turkish, hosted on GitHub Pages. It sells one thing: a plain static website with a 5-year domain and a Google Maps entry, for one fee. It is one page: the headline on a band at the top, my name and title, two sentences and two buttons, then the fee and what it covers, my references, how to reach me, and a footnote on custom software.

My resume lives on its own site, [mustafatufan.de](https://mustafatufan.de). This site does not link to it.

## Brand
The site follows the Mustafa Tufan Brand Kit, which is read off the printed card: its colours, one typeface in two weights (Poppins Regular and Medium), the short bar under the name and under each heading, square corners, and the navy band with the address as the footer. It departs from the kit in these points:

- The entries of a section stand three in a row on a desktop, as the sections of the customers' sites do. The kit sets one column.
- The references carry pictures of the customers' sites. The kit knows one photograph. The pictures have square corners and a 1px outline, and show the sites in their own colours. A sentence above each picture says where the site stands in a Google search.
- The band at the top carries the headline of the page, a sentence, as on tufan.ee, and under it a line that says what the fee buys, Regular, as the title stands under the name. On the card the back holds an address.
- The headline is the `<h1>` of the page, so that a search engine reads the offer as its subject. The name in the name block is a paragraph in the style of the name.
- The title line is the card's, in Turkish: "Yazılım Mühendisi". The contact rows are those of this site, not those of the card: the Turkish number, written as it is dialled in Turkey, and the address at this domain.
- The two buttons in the header are 2.75rem high, so that a finger hits them.

The kit is kept outside this repository: `mustafa-tufan-brand-kit/` is in `.gitignore`.

## Tech Stack
- Plain HTML and CSS
- No framework, no build step
- One script: the Google Tag Manager tag (`GTM-NX859LDN`) in the head of both pages, which loads from Google and carries the analytics
- Everything else is served by the site itself, including the fonts in `fonts/`

## Structure
| File | Purpose |
|---|---|
| `index.html` | The page: the headline, the name block, the buttons, the fee and what it covers, references, contact, the footnote, the footer band |
| `404.html` | Shown by GitHub Pages for unknown addresses |
| `css/style.css` | Three parts: the kit's tokens, the kit's `components/bundle.css` unchanged, the rules of this site. To take a newer kit, replace the first two parts |
| `fonts/` | Poppins Regular and Medium 4.004 as woff2, Latin and Latin Extended, with their licence |
| `img/` | The pictures of the references, 720 by 540 pixels, WebP |
| `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`, `icon-*.png`, `site.webmanifest` | Site icons from the kit: the first letter of the name with the bar centred under it, white on navy |
| `og-mustafatufan-com-tr.png` | Link preview image: the address in white on navy, 1200 by 630 pixels |
| `robots.txt`, `sitemap.xml` | For search engines |
| `CNAME`, `.nojekyll` | For GitHub Pages |

## Editing
- Change the headline: edit the `<h1>` inside `<header class="mt-band headline">` in `index.html`. The meta description and the Open Graph description start with the same sentence. The line under the sentence is the `<span>` inside the `<h1>`: its two inner `<span>` elements are the halves it breaks into on a phone.
- The amount of the fee is not on the site: the sentence under the heading of the first section says to ask for it. Keep the amount out of the `<title>`, the meta description, the Open Graph title and description, the text of the WhatsApp link and the structured data as well.
- Change what the fee covers: edit the `<li>` elements inside the first `<ul class="entries">`, and the `description` of the `Service` in the structured data.
- Change the footnote: edit the `<p class="mt-note footnote">` at the end of `<main>`.
- Add a reference: copy one `<li>` inside `<ul class="entries refs">` and put its picture into `img/` (see below). Only the address under a reference is a link, the picture and the lines above it are not. The address is written in lowercase, without "www" and without "https://".
- The sentence above each picture says where the customer's site stands in a Google search (`<p class="ref-rank">`). Places change: search again before changing the page, and correct the line.
- Change the phone number: it stands in five places in `index.html`. The two buttons, the contact row (the number, which calls, and the word "WhatsApp" after it, which opens WhatsApp) and the structured data.
- Change or remove the analytics: it is the block marked "Google Tag Manager" at the top of the `<head>` in `index.html` and `404.html`. What it measures is set up in Tag Manager, not here.
- After changing the page: set `<lastmod>` in `sitemap.xml` to the date, and keep the meta description, the Open Graph description and the structured data in line with what the page shows.
- Change colours, type or spacing: change them in the brand kit first, then copy its token block and its `bundle.css` to the top of `css/style.css`.

### Picture of a reference
A picture is the top of the customer's home page in a window of 1024 by 768 pixels, scaled to 720 by 540. It needs Google Chrome and `cwebp`:

```sh
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --hide-scrollbars \
  --enable-unsafe-swiftshader --use-angle=swiftshader --virtual-time-budget=12000 \
  --window-size=1024,768 --screenshot=shot.png https://ozanteknik.com
cwebp -q 80 -resize 720 540 shot.png -o img/ozanteknik.webp
```

The two graphics options let a map on the page draw itself. Take the picture again when a customer's site changes.

## License
Poppins is licensed under the [SIL Open Font License 1.1](https://openfontlicense.org), see `fonts/OFL.txt`.
