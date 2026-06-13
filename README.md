# Mini Legends

A tiny, single-file MOBA inspired by Mobile Legends. No build step and no
dependencies — the whole game lives in [`index.html`](index.html). Just open it
in a browser and play.

## Play

- **Move:** `WASD` / arrow keys, or the on-screen joystick on touch devices
- **Attack:** automatic — your hero fires at the nearest enemy in range
- **Skill:** `Space` or the skill button — a cone burst that costs mana and has a cooldown
- **Win** by destroying the enemy tower; you **lose** if your tower falls

Minions spawn in waves, an enemy hero fights back, and towers punish anyone who
walks into their range. Last-hit minions and heroes for gold and kills.

## Run locally

It's a static page, so any of these work:

```bash
# open directly
xdg-open index.html        # Linux
open index.html            # macOS

# or serve it
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Deploy to Vercel

This is a zero-config static site, so Vercel serves `index.html` as-is. Deploy
it with one click:

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/realcodeuz/test-public)

Or import the repo manually at <https://vercel.com/new> — pick
`realcodeuz/test-public`, leave every build setting at its default, and click
**Deploy**. Your live URL will look like `https://test-public.vercel.app`.
