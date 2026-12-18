# Veyra Engine

**Veyra** (`veyra`) is een lichte, modulaire 2D/2.5D game engine in **Rust**, gebouwd rond een eigen software-pixelbuffer (`Canvas`) met minimale externe dependencies (`winit` en `softbuffer`).

De engine is ontworpen als een **genre-onafhankelijke gereedschapskist** voor 2D- en 2.5D-games op Windows en macOS (van simulaties en top-down RPG's tot actie-, strategie- en arcadegames), zonder verborgen magie of over-engineering. Spelregels blijven in de game; herbruikbare bouwstenen zitten in `veyra`.

---

## Ontwerpprincipes

1. **Kleine, gefocuste modules binnen één crate:** Elke module (`canvas`, `window`, `game`, `input`, `actions`) heeft precies één verantwoordelijkheid.
2. **Schone broncode:** Uitgebreide uitleg en praktijkvoorbeelden wonen in deze documentatie-site in plaats van lange commentblokken midden in de code.
3. **Geen globale `ServiceLocator`:** State, delta-time (`dt`), [`Input`](./input.md) en [`Canvas`](./canvas.md) worden expliciet doorgegeven via duidelijke Rust-types en ownership.
4. **Keuzevrijheid in abstractie:** Je kunt rechtstreeks op ruwe toetsen en pixels werken voor snelle prototypes, of gebruikmaken van `InputMap` en het Command Pattern (`Commands`) voor grotere games.

---

## Workspace-structuur

```text
Project Veyra/
├── Cargo.toml           # Cargo workspace root
├── veyra/               # De Veyra Engine library-crate
│   └── src/
│       ├── lib.rs       # Publieke API re-exports
│       ├── color.rs     # Color (RGB/RGBA/hex + snelle alpha-blending)
│       ├── math.rs      # Vec2, Rect & Region geometrie-primitieven
│       ├── assets.rs    # AssetStore, PNG-decoding, TextureId, Sprite & Atlas
│       ├── sprite.rs    # Sprite-blitter, 2.5D Y-sorting & PixelViewport schaling
│       ├── canvas.rs    # Software pixelbuffer & 2D-primitieven
│       ├── window.rs    # WindowConfig, OS-surface & run_window
│       ├── game.rs      # Game-trait, dt-klok & 60 FPS game-loop
│       ├── input.rs     # Hardware-status (toetsenbord, muis, scrollwiel)
│       └── actions.rs   # InputMap (2D-assen) & Commands (Command Pattern)
├── examples/            # Losse voorbeeld- en testgames op Veyra
└── docs/                # Deze mdBook documentatie-site
```
