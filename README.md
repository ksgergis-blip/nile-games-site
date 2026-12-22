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
| `estimation/delete-account.html` | Account deletion URL for Google Play: `https://nile-games.com/estimation/delete-account.html`. How to delete the online account in the app or by email, and what is deleted and kept. |
| `t/index.html` | The invite page for online tables: a friend's link is `https://nile-games.com/t/?K7P2QX`, the table's code after the `?` (one static page for every table: GitHub Pages cannot serve a page per code). It shows the code, "Open in Estimation" on Android (an `intent://` link with Google Play as the fallback) and Google Play with the code as the install referrer (`table=K7P2QX`), which the app reads at its first start. Its link preview is the same for every table. Not indexed by search engines. |
| `.well-known/assetlinks.json` | Lets Android open `nile-games.com/t/` links straight in the app (App Links, package `com.nilegames.estimation`). It lists four SHA-256 fingerprints: the three keys Google Play signs the app with, and the owner's Mac's debug key, so builds on the emulators open links too (safe to remove; only that Mac holds the key). The three Play keys, from the Play Console (Protected with Play, App signing): the classic one (`EC:3D…`) and the post-quantum one (`85:C8…`) for Android 17 and later, and the one the page calls "previous" (`9E:E2…`, added 2026-12-22), which copies on phones before Android 17 carry. A new key (a Play key upgrade) is added to the list, not swapped in. Served because of `.nojekyll`; the site must not redirect it. |
| `support.html`, `privacy.html` | Forward the old addresses to the Estimation pages. |
| `app-ads.txt` | Tells ad buyers which ad accounts may sell ads in our apps (Google AdMob, publisher `pub-8606065692084437`). Must stay at the site's root; one file covers every game. |
| `style.css` | All styles. Colours and the Outfit font come from `packages/card_assets`. |
| `assets/logo-mark.svg` | The studio mark (owner's pick, 2026-12-03): the sun over three Nile waves, redrawn by hand from a Higgsfield concept. Also `favicon.svg`. The app intro still draws the older `SunOnRiver` (`studio_drawn.dart`). |
| `assets/estimation-icon.jpg`, `assets/apple-touch-icon.png` | The Estimation app icon, scaled down from `games/estimation/branding/icon/app-icon-1024.png` in card-games. |

Plain HTML, no build step. Simple and modern on purpose (owner, 2026-12-03):
a light sand page with the app icon, the name, the store badges and four short
features. The store badges say "Coming soon" until launch: swap in Apple's and Google's
official badges, with links, once the app is live. The header and footer are repeated in each page:
change them all when you change one. A new game gets its own folder and a
card on the studio home. After changing `style.css`, raise the `?v=` number
where each page links it, so phones do not keep the old styles.

Keep `estimation/privacy.html` true to the app. The game is free to play
with ads (Google AdMob) and an optional Estimation Pro purchase (owner,
2026-12-03). Solo play collects nothing ourselves; online play with friends
keeps an online account on the game server (updated 2026-12-13: the
profile, the games, conduct records, request logs), and release builds send
crash logs and technical diagnostics to Firebase Crashlytics (updated
2026-12-14). Anything else the app
starts to collect means updating that page (and the stores' privacy
answers) before that release, and `estimation/delete-account.html` with
it.

"Nile Games" and "Estimation" are working names (docs/product-notes.md).
