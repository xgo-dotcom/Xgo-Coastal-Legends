# Coastal Legends

© 2026 Joel Garland / Xgo — All rights reserved. Do not copy, redistribute or use commercially without permission.

An original, single-file HTML5 coastal-city game. Open `game.html` in any modern browser — no install, no server, no account needed.

**You are Cole Mercer** — dark jacket, jeans, boots, short dark hair. The same look in every scene, unless the story requires a change. A courier job on the coast turns into a ten-mission run across Luxury Beach, Ocean Drive, Downtown, the Financial District, the Harbor, the Airport, the Industrial Zone, the Casinos, the Bridges and the Luxury Mansions.

## How to play

1. Open `game.html` (double-click, or serve the folder with any static server).
2. Tap **START GAME**.
3. Follow the gold mission marker and the objective line at the top-left. Finish a mission to unlock the next one, in order, 1–10.
4. The story ends after Mission 10, **Final Stand at the Mansions**.

## Controls

| Action | Touch | Keyboard |
|---|---|---|
| Walk / run | Left thumbstick (push further to run) | WASD / arrow keys |
| Shoot | Red SHOOT button (hold) | Space (hold) |
| Enter / exit vehicle | ENTER VEHICLE / GET OUT button | E |
| Reload | RELOAD button | R |
| Interact | ACT button | E near a car |

Drive by walking up to a car on the road and tapping ENTER VEHICLE. While driving, the thumbstick steers and accelerates, and your speed shows in km/h at the bottom-right. Tap GET OUT to leave the car.

## Missions (in order)

1. **Beachfront Pickup** — collect 3 parcels on Luxury Beach.
2. **Ocean Drive Getaway** — take a car on Ocean Drive and drive to the marker.
3. **Downtown Deal** — reach the Downtown deal spot.
4. **Financial District Heist** — defeat 4 vault guards, then reach the marker.
5. **Harbor Escape** — drive to the Harbor docks.
6. **Airport Runway** — cross the runway to the departure marker.
7. **Industrial Zone Sabotage** — smash 5 crates, then reach the marker.
8. **Casino Night** — collect 4 chip cases in the Casinos district.
9. **Bridge Chase** — drive across the Bridges district to the far marker.
10. **Final Stand at the Mansions** — defeat 6 rivals, then reach the final marker.

Each mission pays $200 on completion, plus money picked up along the way.

## HUD

- **Health bar** and **armor bar** (top-left)
- **Wanted stars, 1–5** — stars rise when you commit crimes (stealing a car, defeating rivals); they fall when you lay low for a while
- **Weapon icon, ammo counter** (e.g. `Pistol — 12/48`), **money counter**
- **Mission objective line** with progress (e.g. `2/3`)
- **Minimap** (top-right; 56 px on phones, larger on desktop) with the gold mission marker and your position
- **GPS route marker** — a dashed gold line from Cole to the mission target
- **Vehicle speed** in km/h while driving
- Interaction prompts via the ENTER VEHICLE / ACT buttons

## Pickups & combat

- **Health** (green `+`), **ammo** (gold `A`), **money** (gold `$`) pickups are scattered near mission targets.
- **Crates and barriers** are destructible — shoot them to break them.
- Police cars appear when your wanted level reaches 2 stars or more and will chase you.
- Traffic cars cruise the roads; pedestrians wander the districts and scatter from trouble.

## Phone-first layout

Designed for a 375 px-wide phone (Galaxy A17 5G size): thumbstick bottom-left, face buttons bottom-right with no overlap, slim HUD, small 56 px minimap, safe-area padding, no horizontal scrolling. Works with touch or keyboard, portrait or landscape.

## Honest limits

- **Original only.** All art is drawn in code on canvas; all names, characters, districts and story are original. There is no Rockstar Games / GTA affiliation, and no Rockstar / GTA logos, characters, text, assets or code are used. The feel and layout are inspired by open-world city games in general.
- **Demo game.** This is a single-file demo, not a commercial release. Difficulty, traffic and police AI are simple by design.
- **No real money.** Money in the game is in-game coins only. There is no real-money store, no gambling, and nothing can be bought or sold for real money.
- **No online features.** No accounts, no multiplayer, no data leaves your device.

## Files

- `game.html` — the complete playable game (single file)
- `README.md` — this file
- `GAME-DESIGN.md` — scene-by-scene design, image prompts, video prompts and voice-over lines for all 10 missions

Also included in this package: `.editorconfig` · `.gitattributes` · `.github` · `.gitignore` · `404.html` · `BRANCH-PROTECTION.md` · `CHANGELOG.md` · `CODEOWNERS` · `CODE_OF_CONDUCT.md` · `CONTRIBUTING.md` · `LICENSE` · `PRIVACY.md` · `SECURITY.md` · `SUPPORT.md` · `index.html` · `test.js` — support, privacy, security, licence and GitHub permission files where shown. Ask first / pull request only / only moelzy merges; never send passwords, card details or codes.

## Testing

See `GAME-DESIGN.md` / the test report in the delivery notes: `node --check` on the extracted game script, plus jsdom checks that the game loads, all 10 missions are defined in order, HUD elements are present, the player is drawn third-person from behind, vehicles can be entered/exited, wanted stars update, pickups work, and the layout fits 375 px with no overlap.

## Contribute

Want to help add to this project? See [CONTRIBUTING.md](CONTRIBUTING.md). Contributions are welcome via pull request and are licensed to Joel Garland / Xgo — see CONTRIBUTING.md for details.


## New specifications v1000.0 (28 Dec 2026)
- Phone-first responsive, dark terminal professional, left-hand scrolling icon rail, every button works.
- Honest demo/starter limits stated in-app; local/offline-first and privacy where relevant.
- How to use: open the main HTML file, use the left rail to jump to top / specifications / limits, follow the in-app steps.
- Guide picture (`guide.png`) and promo video (`promo.mp4`) live in the GitHub package where published.
- © Joel Garland / Xgo — All Rights Reserved. Ask first before coding: open an issue, pull request only, at least 1 approval, moelzy merges.

## 👑 Subscribe — A$20/month (Stripe or PayPal, subscription only)

- **Subscribe with Stripe — A$20/month:** live now — [subscribe safely on Stripe](https://buy.stripe.com/7sY14nbvdgUp8IebJM33W00) (pay only on Stripe checkout).
- **Subscribe with PayPal — A$20/month:** checkout being set up by the owner (not live yet, no payment taken here).
- Subscription only — no one-off purchase. Software package + app included; cancel any time with Stripe (or PayPal once live).
- Pay only on Stripe or PayPal checkout — never by bank transfer, gift card or code. No card details are entered in this app.
- PayPal subscription checkout is still being set up by the owner; the Stripe link above is the live checkout. Owner bank/tax setup stays inside Stripe/PayPal only — never in chat or this repo.


## Testing

With Node.js installed, run `node test.js` from this package folder. All checks should pass before any change is merged. Changes are ask-first and pull-request only, and only moelzy merges.

## Add to your phone Home Screen

Open this package's `index.html` in your phone browser, then use **Add to Home Screen** (iPhone Safari: Share button; Android Chrome: browser menu) to keep an Xgo shortcut with the rest of your apps. This is a browser shortcut, not an App Store or Google Play install: it opens the same page, needs the file or hosted page to stay where it is, and does not change the honest demo/starter limits above. It never asks for your password, card details or one-time codes.


## Support

See `SUPPORT.md` for how to get help, the honest demo/starter limits, and the permission-only contribution rules (ask first, pull request only, only moelzy merges).

See `PRIVACY.md` for what stays on your device, the external checkout/link rules, and the honest demo/starter limits (ask first, pull request only, only moelzy merges).


## Package picture

Xgo Coastal Legends uses the Xgo realistic professional v4 picture (deep navy/gold, adult presentation, no cartoon/kid look), embedded as the hero/guide picture in `index.html`. Image: AI-generated realistic picture — not a photograph. Honest limits: Demo/starter package with honest limits — check the package page for exactly what is included.
