# Nile Games website

The studio's public site, served with GitHub Pages at nile-games.com. Each
game has its own folder (owner, 2026-12-03: one site, a folder per game,
rather than a subdomain per game), holding the pages the app stores require.

| File | What |
| --- | --- |
| `index.html` | Studio home: the logo and a card for each game. |
| `estimation/index.html` | The Estimation page. |
| `estimation/support.html` | Support URL for the stores: `https://nile-games.com/estimation/support.html`. |
| `estimation/privacy.html` | Privacy Policy URL for the stores: `https://nile-games.com/estimation/privacy.html`. |
| `support.html`, `privacy.html` | Forward the old addresses to the Estimation pages. |
| `app-ads.txt` | Tells ad buyers which ad accounts may sell ads in our apps (Google AdMob, publisher `pub-8606065692084437`). Must stay at the site's root; one file covers every game. |
| `style.css` | All styles. Colours and the Outfit font come from `packages/card_assets`. |
| `assets/logo-mark.svg` | The studio mark (owner's pick, 2026-12-03): the sun over three Nile waves, redrawn by hand from a Higgsfield concept. Also `favicon.svg`. The app intro still draws the older `SunOnRiver` (`studio_drawn.dart`). |
| `assets/estimation-icon.jpg`, `assets/apple-touch-icon.png` | The Estimation app icon, scaled down from `games/estimation/branding/icon/app-icon-1024.png` in card-games. |

Plain HTML, no build step. Simple and modern on purpose (owner, 2026-12-03):
a light sand page with the app icon, the name, the store badges and four short
features. Online private games are marked "Coming soon" until they ship, and
the store badges say "Coming soon" until launch: swap in Apple's and Google's
official badges, with links, once the app is live. The header and footer are repeated in each page:
change them all when you change one. A new game gets its own folder and a
card on the studio home. After changing `style.css`, raise the `?v=` number
where each page links it, so phones do not keep the old styles.

Keep `estimation/privacy.html` true to the app. The game is free to play
with ads (Google AdMob) and an optional Estimation Pro purchase (owner,
2026-12-03); we collect nothing ourselves. Adding analytics, sign-in or
online play means updating that page (and the stores' privacy answers)
before that release.

"Nile Games" and "Estimation" are working names (docs/product-notes.md).
