# Diplomacy Globe Game — Global Command

A single-page browser game: the whole planet is the board. Spin a real
3D globe of Earth, pick a real nation, and make your moves against the
other 194.

## Play it

Hosted page:

https://intoxicateddogwalker.github.io/diplomacy-globe-game/

Or open `index.html` in a browser. It is one self-contained file — no
build step and no server needed.

## How to play

1. Go to **Select Nation** and claim your country. Every UN member plus
   observers is in the roster — all 195 nations.
2. Pick a target country on the globe.
3. In **Diplomacy**, act on the target: form an alliance, make a trade
   deal, sanction, send a spy mission, or declare war. Relations and
   your treasury change with every move, and every move is logged.
4. Check **Distances** before you move: distances are great-circle
   (haversine) distances between capitals at their real locations —
   Washington to Beijing is 11,150 km, and that matters.

## What is in this build

- Interactive 3D globe with a real photo texture of Earth (NASA Blue
  Marble, 4K), day/night texture, auto-spin, drag to spin, scroll to
  zoom.
- 48+ capitals plotted at their real latitude and longitude, so the
  spacing on the globe is the real spacing on the planet.
- 195 nations in the full roster; major powers have full stats.
- Turn-based play with a treasury (you start with $500B).
- Tabs: World Globe, Select Nation, Diplomacy, Distances, and a
  Concept / vision board.
- Command log and diplomatic log record every move.

## Status

This is a playable front-end prototype, built in parts and still in
development. It is single-player, against the board, in the browser.
True online multiplayer and a server are planned next steps — nothing
in this build pretends to be live multiplayer yet.

## Files

- `index.html` — the whole game in one file.
