# Grandmaster 3D — Ultra-Realistic HD Chess

An ultra-realistic 3D HD chess game built by **Chakravarthi** in a single self-contained HTML file (`index.html`). No build step, no server, and no installation required—works smoothly on desktop and mobile Chrome.

## Live Demo

Host this repository on GitHub Pages to play at:
`[https://chakravarthi-vr.github.io/grandmaster-3d/](https://chakravarthi-vr.github.io/grandmaster-3d/)`

## Features

- **3D Visuals & Audio**
  - Sculpted Staunton chess pieces built with Three.js (`LatheGeometry` and `ExtrudeGeometry`) with felt bases, brass crown pearls, and cross finials.
  - Procedural **Walnut**, **Marble**, and **Obsidian** board textures, brass inlay border, etched algebraic coordinates, ACES filmic studio lighting, and soft PCF shadows.
  - Synthesised Web Audio foley (wood placement knocks, captures, castling double-tap, check chime, promotion chord, and mute toggle).
  - Responsive portrait-phone framing (`100dvh` + automatic aspect-ratio camera scaling).

- **Full Official Chess Rules**
  - Legal move generation including pins and checks.
  - Castling (kingside & queenside), en passant, and pawn promotion picker.
  - Checkmate, stalemate, threefold repetition, 50-move rule, and insufficient material draw detection.
  - Optional chess clocks (`None`, `3+2`, `10m`, `15+10`).

- **Built-In Chess AI Engine**
  - Curated opening book (Italian Game, Ruy Lopez, Sicilian Defence, Queen's Gambit, French Defence, Caro-Kann Defence, King's Indian, and more).
  - Zobrist-hashed transposition table, iterative deepening with late move reductions (LMR), killer/history move ordering, check extensions, and deep quiescence search.
  - Tapered middlegame/endgame positional evaluation (passed, isolated, and doubled pawns; bishop pair; open/semi-open rook files; king pawn shield; mobility).
  - Four strength tiers: **Novice**, **Club**, **Master**, and **GM**, plus local 2-player mode.

- **Game Archive & Analysis Studio**
  - Automatic saving of completed matches in browser `localStorage` (plus manual save, delete, and **Copy PGN** / **.PGN download** / **Import PGN**).
  - Live opening detection and step-by-step replay (`|<`, `<`, `Play/Pause`, `>`, `>|`).
  - Interactive evaluation graph—click anywhere on the graph to jump to that ply.
  - One-click **Run Full Analysis** classifying every move (`★` Best, Good, `?!` Inaccuracy, `?` Mistake, `??` Blunder), calculating White and Black accuracy percentages, highlighting the engine's best reply on the board, and letting you click **Play Here** to resume live from any position.

## Controls

| Action | Control |
| --- | --- |
| Orbit camera | Click/touch and drag |
| Zoom | Scroll wheel or pinch |
| Select / Move piece | Click or tap piece, then destination |
| Flip board | `F` key or **Flip** button |
| Best-move hint | `H` key or **Hint** button |
| Undo move | `Ctrl+Z` / `Cmd+Z` or **Undo** button |
| Replay navigation | `←` / `→` arrows, `Home` / `End`, `Space` to play/pause |

## Quick GitHub Pages Deployment

1. Create a new **public** repository on GitHub (for example, `grandmaster-3d`).
2. Upload all files from this folder (`index.html`, `README.md`, `LICENSE`, and `.nojekyll`) to the repository root on the `main` branch.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select **`main`** and **`/ (root)`**, and click **Save**.
5. Wait ~1 minute, then open `https://<your-username>.github.io/grandmaster-3d/`.

## Built With

- [Three.js](https://threejs.org/) (`r128`)
- [Tailwind CSS](https://tailwindcss.com/) (`3.4.17` CDN)
- Web Audio API & Vanilla JavaScript

## Author

Built by **Chakravarthi**. Released under the [MIT License](LICENSE).
