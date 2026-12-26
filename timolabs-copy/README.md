# Offline copy of timolabs.dev

A personal-reference snapshot of https://www.timolabs.dev/ taken 5 December 2026:
164 pages with their CSS, JS, fonts and images. The content belongs to
Timo Labs / Amotion AI. It's here so you can study the design, not to
republish.

## View it

Easiest: open `site/index.html` in a browser.

To serve it like a real site:

```bash
python3 -m http.server 8000 --directory site
# then visit http://localhost:8000/
```

## What's inside

- `site/`: the mirrored website (start at `index.html`)
- `DESIGN.md`: breakdown of the design system (colours, type, layout,
  components, page structure) and a list of what was changed for offline use
- `design-screenshots/`: screenshots of the homepage (light, dark, mobile)
  and a certification guide page

Forms, sign-in and checkout don't work offline, because they need the live
site's `/api` backend. Analytics were stubbed out.

> Only `README.md` and `DESIGN.md` are committed to this (public) repository.
> The mirrored `site/` folder and `design-screenshots/` are third-party content.
> They were left out of git on purpose and shipped as `timolabs-copy.zip` instead.
