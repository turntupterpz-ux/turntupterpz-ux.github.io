# Desktop drafts (mobile untouched)

> **STATUS (2027-01-01):** Draft B "Ledger" won and was promoted to the live homepage.
> Its rules now live in [assets/css/desktop.css](/C:/Users/Admin/Documents/GitHub/turntupterpz-ux.github.io/assets/css/desktop.css)
> (loaded by `index.html` only). Draft A below is kept for reference.

Two alternate **desktop-only** layouts for the live homepage. Both are pure CSS
overrides layered on top of the existing stylesheets — the HTML content, copy,
links, analytics hooks and every asset are identical to `index.html`.

## How mobile stays identical

Every rule in `shared.css` and in each draft's `style.css` sits inside
`@media (min-width: 900px)`. Below 900px the browser loads the exact same
`proof.css` / `night.css` / `coach.css` / JS as the live site and renders
pixel-for-pixel the same. Above 900px, the new rules take over.

## What was wrong with desktop (v1)

- The whole page was a single 560px column floating in empty space on wide screens.
- The hero headline stayed phone-sized (`clamp` capped at 3rem) with tiny 118px art.
- Vouch quotes were a horizontal swipe carousel — meaningless with a mouse.
- The fixed "thumb dock" overlapped content it didn't need to.
- No hover feedback anywhere (hover states are phone-heresy but desktop-standard).
- The vouch grid showed 4 tiny thumbnails where 8+ fit comfortably.
- The footer stacked shipping, FAQ, links and CTAs in one long single column.

## v2 changes (current)

- **Telegram/WhatsApp buttons are much bigger**: 96px tall, 68px icons, 1.5rem labels, in both hero and footer.
- **Full redesign of every section**: wider 1240px shell, 120px section rhythm, full-viewport hero, hover states everywhere, desktop chrome for the vouch viewer.
- Draft A hero: two-column editorial, headline up to 6rem, art up to 620px.
- Draft B hero: centered compact, menu-first with dense 2-column price list.
- Scam sections in both drafts become 4-wide text-only quote walls.

## Draft A — "Signal" (`a-signal/`)

Editorial direction. The hero becomes a two-column split: giant headline + CTAs on
the left, the diamond render large on the right, quotes in a 3-column grid beneath.
The scam section becomes a 4-wide quote wall, the vouch grid grows to 6 (8 on very
wide screens), and the footer splits into shipping | FAQ columns. Calm, magazine-like.

- [desktop-drafts/a-signal/index.html](/C:/Users/Admin/Documents/GitHub/turntupterpz-ux.github.io/desktop-drafts/a-signal/index.html)
- [desktop-drafts/a-signal/style.css](/C:/Users/Admin/Documents/GitHub/turntupterpz-ux.github.io/desktop-drafts/a-signal/style.css)

## Draft B — "Ledger" (`b-ledger/`)

Menu-first direction. The hero is centered and compact (headline, quotes, CTAs, art
as a small badge), then the menu becomes the dominant section as a dense 2-column
price list. Vouch wall runs 8-across with tight gutters, and the footer is a
shipping | FAQ | stacked-CTAs grid. Denser, more "price sheet" energy.

- [desktop-drafts/b-ledger/index.html](/C:/Users/Admin/Documents/GitHub/turntupterpz-ux.github.io/desktop-drafts/b-ledger/index.html)
- [desktop-drafts/b-ledger/style.css](/C:/Users/Admin/Documents/GitHub/turntupterpz-ux.github.io/desktop-drafts/b-ledger/style.css)

## Shared file

- [desktop-drafts/shared.css](/C:/Users/Admin/Documents/GitHub/turntupterpz-ux.github.io/desktop-drafts/shared.css) — the base desktop overrides (page shell, hover states, dock removal, tap-target relaxations) both drafts load.

## Viewing

Open either `index.html` directly in a browser (double-click works; all asset paths
point back at the real `assets/` folder), then widen the window past 900px. Narrow
the window and you'll see the untouched phone layout.

## Notes

- Both drafts are marked `noindex` so they won't leak into search results.
- Colors are reused verbatim from the Night Shift palette (`#070907`, `#0f1310`,
  `#b6ff3b`, `#eef3ea`, `#b4bdaf`) — no new colors introduced.
- If one is promoted to the live homepage, merge its `style.css` rules into
  `night.css` (or ship it as an additional stylesheet) and delete the draft folders.
