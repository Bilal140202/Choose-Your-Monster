# Choose Your Monster

A fan roster site for BABYMONSTER. Each of the seven members gets a card on the home page and its own themed "universe" page: its own colour pair, background style, portal style and sound snippet.

## What it does

- Home page grid of member cards, built from `choose-your-monster/src/data/members.json` (7 entries, each with a name, face image, theme colours, background and portal style, a sound snippet and a one-line "universe vibe").
- `/member/:memberName` opens that member's page with the themed styling.
- `memes.json` and `tiktoks.json` hold the clip and meme data shown on the pages.
- React + Vite + Tailwind, with Framer Motion for the animated cards.

## Run it

```bash
cd choose-your-monster
npm install
npm run dev
```

## What it does not do

- No backend, no accounts: everything is static JSON plus local assets.
- The images and sounds referenced in `members.json` point at `/assets/placeholders/...` and `/assets/sounds/...`; only `react.svg` is actually in `src/assets`, so the cards render without their faces and sounds until you add those files.
- Unofficial fan project. Not affiliated with the group or its label; all media belongs to its owners.
