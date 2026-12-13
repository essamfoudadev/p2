# E-BookStore landing page

ملخص بالعربي: لاندنج بيدج لمكتبة كتب: هيدر بمنيو منسدل، أقسام كتب وترند وتقييمات وفوتر، HTML وCSS بس.

A landing page for an online bookstore: a two-row header (utility links and social icons, then the logo and a nav with a Pages dropdown), a hero band, three category cards, a "Trending This Week" row, a testimonial, a "You May Like" row, a "Latest News" row, four service badges, and a footer with a newsletter box and link columns.

## Stack

- HTML in one file, `index.html`
- CSS in `css/stley.css`, about 770 lines: hover effects built from `::before` and `::after`, a dropdown that opens on hover, image zoom on hover
- Font Awesome 6 copied locally as `css/all.css` with `webfonts/`
- No JavaScript at all

## Run it locally

```bash
git clone https://github.com/essamfoudadev/p2.git
cd p2
python3 -m http.server 8000
```

Open http://localhost:8000.

## What is deliberately out of scope

- No JavaScript: the dropdown and every hover are pure CSS, and nothing filters, adds to a cart or checks out.
- Every link is `#`. There are no book, cart or checkout pages.
- No media queries, so the page is laid out for a desktop width only.

## Next

Replace the repeated card blocks with one reusable class, add media queries for phone widths, and give the Pages dropdown a keyboard path.
