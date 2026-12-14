# Emberfall Tactics

A complete, original, offline turn-based tactics game in a **single static HTML file**
(`index.html`, embedded CSS/JS, zero network requests, no build step).
Open it in any desktop browser — keyboard + mouse.

## How to play
- Click a blue unit: **yellow tiles** = move range, **red** = attackable enemy,
  **green** = healable ally. Click again to act. Each unit moves + acts once per turn.
- **End Turn** (or `Space`) hands over to the enemy AI. `Tab` cycles ready units,
  `Esc` deselects. Win by defeating every enemy; lose if your warband falls.

## Units
| Unit | Role | HP | ATK | DEF | Move | Range |
|---|---|---|---|---|---|---|
| 🛡 Knight | melee tank | 30 | 9 | 4 | 4 | 1 |
| 🏹 Archer | ranged | 20 | 8 | 1 | 4 | 2–3 (dead zone up close) |
| 🔮 Mage | splash damage | 18 | 11 | 0 | 3 | 1–2 (+3 splash to adjacent) |
| ✚ Cleric | healer | 20 | 4 | 1 | 4 | heals 10 within 2 |
| 👹 Brute / 🗡 Raider / 🦴 Shaman | enemy AI units | — | — | — | — | — |

## Depth
- **Terrain matters**: forest +2 DEF, mountain +3 DEF (both slow movement),
  river is impassable (choke points at crossings), fort +3 DEF and heals 3 HP/turn.
- **Pathfinding movement** with per-terrain costs (Dijkstra), blocked by enemies.
- **Enemy AI** advances toward your weakest reachable unit, prefers defensive
  terrain, focuses fire on low-HP targets, and respects ranged dead zones.
- **3 levels**: River Crossing → Forest Ambush → Fortress Siege, escalating
  enemy count and composition.
- Combat log, floating damage numbers, HP bars, turn counter, phase banner,
  victory/defeat screen with turn count.

## Screenshots
`screenshots/` — unit selected with move/attack highlights, mid-battle with
combat log, late battle after kills.

## Tech
Vanilla JavaScript + CSS grid. No assets, no fonts, no network — fully offline.
