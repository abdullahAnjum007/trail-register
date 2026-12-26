# The Trail Register

A travel blog built as plain HTML and CSS. No build step, no framework, no dependencies —
open `index.html` in a browser and it works.

```
index.html                    the register (home)
trips/the-long-way-up.html    one trip
css/site.css                  all styling, shared
img/                          put your photos here
```

## Fill these in before publishing

Search the project for `[` — every placeholder is in square brackets.

- `[YOUR NAME]`, `[YOUR EMAIL]`, `[YOUR INSTAGRAM URL]`
- `[MONTH YEAR]`, `[REGION]` on the register rows
- the bracketed sentences on the trip page — these are example copy, write your own
- `[ KM ]` — the distance you actually walked

**Check the altitudes.** 2,000 / 2,300 / 2,900 / 3,420 / 3,600 m are approximate figures
for this route. Replace them with your own recorded numbers.

## Photos

Drop files into `img/`, then on the trip page swap each placeholder:

```html
<div class="photo">PHOTO — USHU FOREST</div>
```

for a real image:

```html
<img src="../img/ushu-forest.jpg" alt="Cedar forest above the Ushu river">
```

Keep the `alt` text descriptive — it is what a blind reader and a search engine get.
Resize photos to about 1600 px wide before uploading so pages stay fast.

## Adding a trip

1. Copy `trips/the-long-way-up.html` to `trips/your-trip-name.html`
2. Rewrite the waypoints — add or remove `<section class="wp">` blocks freely
3. Add a row to `index.html`, copying the first `<a class="row">` block
4. Draw its profile: the `<path>` in that row is a sparkline of the climb, `d="M2 44 L36 38 …"`,
   where a smaller second number means higher ground

## Changing the look

Everything lives in `:root` at the top of `css/site.css`. Changing `--accent` re-tints
the whole site.

## Publishing

**GitHub Pages** — push this folder to a repository, then Settings → Pages → Deploy from
branch → `main` / `root`. Live at `https://<user>.github.io/<repo>/`.

**Netlify** — drag this folder onto app.netlify.com. Live in a few seconds, free, and a
custom domain can be added afterwards.

Both serve static files, so there is no server to run and nothing to maintain.

## Notes

- The scroll animations use CSS scroll-driven timelines. In browsers that do not support
  them, every element simply shows in its finished state — nothing breaks and nothing hides.
- Anyone who has "reduce motion" switched on gets the site with no animation at all.
