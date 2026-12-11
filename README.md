# Yu-Gi-Oh Card Studio

A Windows app for designing your own Yu-Gi-Oh cards and archetypes, building and testing decks, and duelling with real and custom cards.

This repository holds only the releases. To download the app, go to **[Releases](https://github.com/Rowstar10/Yu-Gi-Oh-Card-Studio-Releases/releases/latest)**.

## What it does

- **Designer:** make cards with a live card preview, and keep each card's history.
- **Library:** your cards in archetypes and folders, with search, sorting and the archetype board.
- **Decks:** build decks with role tags, opening-hand odds, a hand simulator and advice.
- **Sandbox and Simulator:** play your decks on EDOPro's rules engine against an opponent that plans its own turn, record combos and watch replays.
- **Scripter:** build your own cards' effects from blocks and turn them into scripts for the rules engine.
- **Export:** card images, card data as JSON, and archetype packs for EDOPro.
- **Optional Claude features** (wording and scripts) need your own Anthropic API key, which is paid. Everything else is free, and the Claude buttons can be switched off in Settings.

## Install

1. Download `Card-Studio-<version>-windows.zip` from the [latest release](https://github.com/Rowstar10/Yu-Gi-Oh-Card-Studio-Releases/releases/latest).
2. Unzip it to a folder of your choice.
3. Open `Card Studio.exe`.

Windows may say "Windows protected your PC", because the app is not code-signed. Click **More info**, then **Run anyway**.

**Needs:** Windows 10 or 11 (64-bit), about 500 MB of disk space, and an internet connection on the first start.

### The first start

The loading screen downloads what the app needs, about 35 MB, which takes a minute or two:

- the real card database, from [YGOPRODeck](https://ygoprodeck.com/)
- the rules engine (EDOPro's ocgcore) and the card scripts, from [Project Ignis](https://github.com/ProjectIgnis)

Real cards' pictures download one at a time, the first time each card is shown.

### Updating

Download the new zip and unzip it over the old folder, or into a new folder. Your cards, decks and downloads are kept in `Documents\Yu-Gi-Oh Card Studio\library`, outside the app's folder. Settings, Downloads & EDOPro, Library folder can move the library elsewhere.

## Card frames

The app does not include card frame artwork. Without it, cards are drawn in a simplified style. If you have your own card template files, put them in your library's `card-templates` folder (`image` for PNG and SVG files, `font` for WOFF2 fonts) and restart the app.

## Credits

- **Music** by Kevin MacLeod ([incompetech.com](https://incompetech.com)), licensed under [Creative Commons: By Attribution 4.0](https://creativecommons.org/licenses/by/4.0/): Teller of the Tales, The Path of the Goblin King, Mystery Bazaar, Dreamy Flashback, Five Armies, Volatile Reaction, Heroic Age, Clash Defiant, Curse of the Scarab and Achilles.
- **Rules engine:** [EDOPro's ocgcore](https://github.com/edo9300/ygopro-core) by Project Ignis, licensed under the AGPL-3.0, through [ocgcore-wasm](https://www.npmjs.com/package/ocgcore-wasm). It is not included in the download: the app downloads it from npm on its first start.
- **Card scripts:** [ProjectIgnis/CardScripts](https://github.com/ProjectIgnis/CardScripts).
- **Card data and pictures:** [YGOPRODeck](https://ygoprodeck.com/).

## Disclaimer

Yu-Gi-Oh Card Studio is an unofficial, fan-made tool. It is not affiliated with, endorsed or sponsored by Konami. Yu-Gi-Oh! and its card designs are trademarks of Konami Digital Entertainment and Kazuki Takahashi.
