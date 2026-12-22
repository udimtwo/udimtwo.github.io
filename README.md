# UDimTwo — portfolio

Personal portfolio for **UDimTwo** (Ryan) — Roblox scripter.

Static site, no build step and no dependencies. Three files do everything:

| File | What's in it |
|---|---|
| `index.html` | All content and structure |
| `style.css` | Design system, layout, responsive rules |
| `main.js` | Hero canvas, screenshot lightbox, PST clock |

## Run it locally

Any static server works. With Python:

```bash
python -m http.server 5173
```

Then open <http://localhost:5173>.

## Deploy

Hosted on GitHub Pages. Pushing to `main` publishes automatically — there is no
build step, GitHub serves the files as-is.

```bash
git add -A && git commit -m "Update site" && git push
```

## After editing `style.css` or `main.js` — bump the cache buster

GitHub Pages serves assets with a ~10 minute browser cache, but `index.html`
revalidates on every load. Without a version marker a returning visitor can end up
running **new HTML against old CSS/JS**, which silently breaks whatever you just
changed. So both are linked with a `?v=` query in `index.html`:

```html
<link rel="stylesheet" href="style.css?v=3">
<script src="main.js?v=3"></script>
```

Increment both numbers whenever you change either file. Changing the query makes it
a new URL, so browsers must refetch. Editing only `index.html` needs no bump.

## Editing notes

- **Colours** — every colour is a CSS variable in the `:root` block at the top of
  `style.css`. `--trail` is the orange → violet → cyan gradient used throughout.
- **Timezone** — the clock reads `America/Los_Angeles`, so it follows PST/PDT
  automatically. The "usually reachable" window is 09:00–24:00 local, set in the
  `tick()` function in `main.js`.
- **Adding a project** — copy an `<article class="proj">` block in the `#work`
  section of `index.html`.
- **Link preview** — `media/og.jpg` (1200×630) is what Discord and other sites show when
  the link is pasted.
- **Visit counts** — the figures on the cards are rounded down from Roblox, last checked
  December 2026. Only link a game while its Roblox page opens for logged-out visitors.
