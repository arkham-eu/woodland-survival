# Woodland Survival

Static marketing site for [Woodland Survival](https://www.woodland-survival.com/) — bushcraft and survival school in Baixo Alentejo, Southern Portugal, run by Tom Kaltenbach.

## Structure

Plain HTML, Tailwind via CDN, no build step.

- `index.html` — homepage
- `survival-intro.html` · `nature-awareness.html` · `survival-1.html` · `survival-2.html` · `bushcraft.html` · `lakeside-survival.html` · `nature-mysticism.html` — one page per course
- `styles.css` — shared custom CSS
- `site.js` — shared runtime (mobile menu, scroll reveals, year)

Booking forms submit via `mailto:` to `info@woodland-survival.com`.

## Local preview

Open `index.html` in a browser, or:

```sh
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Deploy

Auto-deploys to Netlify on push to `main`.
