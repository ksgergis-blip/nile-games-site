# Nile Games website

The studio's public site, served with GitHub Pages. Its main job is the two
pages the App Store requires: a privacy policy and a support page.

| File | What |
| --- | --- |
| `index.html` | Home: the studio and its games. |
| `support.html` | Support URL for App Store Connect. |
| `privacy.html` | Privacy Policy URL for App Store Connect. |
| `style.css` | All styles. Colours and the Outfit font come from `packages/card_assets`. |
| `assets/logo-mark.svg` | The studio mark, redrawn from the app's `SunOnRiver` (`studio_drawn.dart`). Also `favicon.svg`. |
| `assets/sunrise.jpg` | A still from the intro film (`nile_sunrise.mp4`, at 3.4 s). |
| `assets/estimation-icon.jpg`, `assets/apple-touch-icon.png` | The Estimation app icon, scaled down from `games/estimation/branding/icon/app-icon-1024.png` in card-games. |
| `assets/scenes/` | The six rooms, one per level, cropped around their table circle from `games/estimation/app/assets/rooms/` in card-games (Teta's house is cropped lower, to show her corner). |

Plain HTML, no build step. The home page walks through the game's six rooms in
the order the levels climb; each section's words sit on a round panel over the
room's empty table circle. Online private games are marked "Coming soon"
until they ship, and the store badges say "Coming soon" until launch: swap in
Apple's and Google's official badges, with links, once the app is live. The header and footer are repeated in each page:
change all three when you change one.

Keep `privacy.html` true to the app. Today the app collects nothing:
no accounts, ads, analytics or tracking; settings and progress stay on the
phone. Adding ads, analytics, sign-in or online play means updating this
page (and App Store Connect's App Privacy answers) before that release.

"Nile Games" and "Estimation" are working names (docs/product-notes.md).
