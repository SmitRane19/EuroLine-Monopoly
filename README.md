# Euroline · 3D Monopoly — European Capitals Edition

![Euroline · 3D Monopoly Cover](https://i.postimg.cc/MZnKSdCm/cover.jpg)

A browser-based 3D European Capitals Monopoly game built with Three.js, real `.glb` 3D architectural landmarks, synthesized Web Audio sound effects, and full solo AI or local multiplayer gameplay.

---

## Features

- **Real 3D European Landmarks**: 32 iconic European monuments (Eiffel Tower, Big Ben, Colosseum, Parthenon, Leaning Tower of Pisa, Brandenburg Gate, Versailles, Tower of London, Trevi Fountain, and more) mounted directly on the parchment board spaces with real-time 3D snapshots inside Title Deed cards.
- **Flexible Play Modes (2–6 Players)**:
  - **Solo vs AI Bots** (*Casual* or *Shrewd* difficulty presets)
  - **Pass & Play** (local hotseat on one screen)
  - **Mixed** human and AI seats with customizable player names and 3D sculpted tokens
- **Classic Rules & Strategic Depth**:
  - 40-space European Capitals board (22 cities across 8 color sets, 4 Euro Rail Hubs, 2 Utilities, Chance & Euro Fund decks, Taxes, and Jail)
  - Even-building Houses & Hotels, Mortgaging/Unmortgaging, Live Auctions, Player-to-Player Trading, and Debt/Bankruptcy resolution
  - Optional **Free Parking Jackpot** and **Quick Start** rules
- **Free 3D Camera Exploration**: Smooth orbiting, full-board panning, and close-up street-level zoom to inspect every monument up close.
- **100% Client-Side & Local Auto-Save**: Embedded Three.js (`r147`) and `GLTFLoader` with automatic match saving via browser `localStorage`.

---

## Controls

| Action | Input |
| --- | --- |
| **Orbit Camera** | Left-click + Drag |
| **Pan Across Board** | Right-click / Middle-click / `Shift` + Drag, Two-finger drag, or `W A S D` / Arrow keys |
| **Zoom In / Out** | Mouse Wheel, Pinch, or `+` / `-` |
| **Reset Camera View** | `R` (or cycle `Cam` button: `Auto` / `Free` / `Top`) |
| **Inspect Property / Title Deed** | Click any board tile or the right-hand Deed card |
| **Roll Dice / End Turn** | `Space` |
| **Manage Properties** | `M` |
| **Propose Trade** | `T` |
| **Pause / Menu** | `Esc` |

---

## Running Locally

Because browsers restrict `fetch()` on `.glb` files over `file://`, serve the folder with any local HTTP server:

```bash
python -m http.server 8780 --bind 127.0.0.1
```

Then open:

```text
http://127.0.0.1:8780/
```

---

## Project Structure

- `index.html` — Complete single-page game (UI, Monopoly rules & AI engine, Web Audio synthesizer, and embedded Three.js 3D scene)
- `models/` — 32 `.glb` European landmark 3D models (`Q*.glb`)
- `models/ATTRIBUTION.md` — Model credits & licenses (**Offlined Landmarks 3D**, CC BY 4.0 / CC0 1.0)
- `.nojekyll` — Disables Jekyll processing for static GitHub Pages hosting
- `cover.jpg` — Cover artwork

---

## Credits & Licenses

3D architectural landmark models sourced from **Offlined Landmarks 3D** under **CC BY 4.0 / CC0 1.0** — see [models/ATTRIBUTION.md](models/ATTRIBUTION.md) for per-model author credits.
