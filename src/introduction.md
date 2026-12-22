# Veyra Engine

**Veyra** (`veyra`) is een modulaire game engine in **Rust**, die start vanuit een eigen, transparante software-renderer (`Canvas`) en doorgroeit naar hardware-versnelde **GPU-rendering (`wgpu`) voor zowel 2D, 2.5D als 3D**.

De engine is ontworpen als een **genre-onafhankelijke gereedschapskist** voor games op Windows en macOS (van simulaties en RPG's tot actie-, strategie-, arcade- en 3D/HD-2D-games), zonder verborgen magie of over-engineering. Spelregels blijven in de game; herbruikbare bouwstenen zitten in `veyra`.

---

## Ontwerpprincipes

1. **Kleine, gefocuste modules binnen één crate:** Elke module (`canvas`, `window`, `game`, `input`, `actions`) heeft precies één verantwoordelijkheid.
2. **Schone broncode:** Uitgebreide uitleg en praktijkvoorbeelden wonen in deze documentatie-site in plaats van lange commentblokken midden in de code.
3. **Geen globale `ServiceLocator`:** State, delta-time (`dt`), [`Input`](./input.md) en [`Canvas`](./canvas.md) worden expliciet doorgegeven via duidelijke Rust-types en ownership.
4. **Keuzevrijheid in abstractie:** Je kunt rechtstreeks op ruwe toetsen en pixels werken voor snelle prototypes, of gebruikmaken van `InputMap` en het Command Pattern (`Commands`) voor grotere games.

---

## Workspace-structuur

De engine, voorbeelden, tools en documentatie hebben elk een eigen Git-repository. Volg de [installatie van Veyra Tools](./tools.md) voor een bestaande workspace of [stel een nieuwe workspace samen](./workspace.md).

```text
Project Veyra/
├── Cargo.toml           # Cargo workspace root
├── Cargo.lock           # Vastgelegde dependencyversies
├── veyra/               # De Veyra Engine library-crate
│   └── src/
│       ├── lib.rs       # Publieke API re-exports
│       ├── color.rs     # Color (RGB/RGBA/hex + snelle alpha-blending)
│       ├── math.rs      # Vec2, Rect & Region geometrie-primitieven
│       ├── assets.rs    # AssetStore, PNG-decoding, TextureId, Sprite & Atlas
│       ├── sprite.rs    # Sprite-blitter, 2.5D Y-sorting & PixelViewport schaling
│       ├── animation.rs # Tijdgebaseerde Animation-clips (Loop/Once) & Animator
│       ├── camera.rs    # Camera2D (smooth follow, bounds, zoom & muis-picking)
│       ├── grid.rs      # Generiek 2D-raster Grid<T> (wereld-omrekening & culling)
│       ├── tilemap.rs   # Multi-layer Tilemap (culling, animaties, 2.5D & auto-tiling)
│       ├── collision.rs # Move-and-slide collision, raycasts & TriggerZones
│       ├── text.rs      # FontStore (3 builtin fonts, TTF/OTF & sprite-fonts) + word-wrap
│       ├── canvas.rs    # Software pixelbuffer & 2D-primitieven
│       ├── window.rs    # WindowConfig, OS-surface & run_window
│       ├── game.rs      # Game-trait, dt-klok & 60 FPS game-loop
│       ├── input.rs     # Hardware-status (toetsenbord, muis, scrollwiel)
│       └── actions.rs   # InputMap (2D-assen) & Commands (Command Pattern)
├── examples/            # Losse voorbeeld- en testgames op Veyra
├── tools/               # Python-scripts voor distributie en tests
└── docs/                # Deze mdBook documentatie-site
```
