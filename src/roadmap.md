# Geplande Modules (Roadmap)

Overzicht van wat al klaarstaat in `veyra` en welke modules de volgende stappen vormen richting een volledige 2D/2.5D farming game.

---

## Afgerond

- [x] **`canvas.rs`** — Software pixelbuffer (`Canvas`) met `clear`, `set_pixel`, `fill_rect` en `stroke_rect`.
- [x] **`window.rs`** — `WindowConfig` (FPS-limiet, Escape-instelling), `softbuffer`-presentatie en `run_window`.
- [x] **`game.rs`** — `Game`-trait (`update` / `draw`), `dt`-meting en energiezuinige frame-pacing via `run_game`.
- [x] **`input.rs`** — Volledige toetsenbord-, muis- en scrollwielstatus met key-repeat- en focus-beveiliging.
- [x] **`actions.rs`** — `InputMap` (rebindable acties + genormaliseerde `axis_2d`) en `Commands` (Command Pattern voor zowel closures als `Command`-structs).

---

## Volgende stappen

1. **`math.rs` & `color.rs` — Basis-types**
   - `Vec2`, `Rect` / `IRect` en `Color` (incl. alpha) als schoon, gedeeld fundament voor rendering, camera, grid en physics.
2. **`texture.rs` & `sprite.rs` — Textures, Atlas & 2.5D Sprites**
   - PNG's eenmalig inladen via lichte `TextureId`-handles (`AssetStore`, GPU-vriendelijk ontwerp).
   - `Atlas` voor vaste `16×16` tilesets/spritesheets en `Sprite` met `pivot` & horizontale `flip`.
   - Alpha-blending, 2.5D Y-sorting (`draw_sorted`) en scherpe integer pixel-art schaling op `Canvas`.
3. **`animation.rs` — Sprite-animaties**
   - Framerate-onafhankelijke animatie-clips (`Clip` / `Animator`) voor 4-richtings karakters, dieren en omgeving.
4. **`camera.rs` — 2D Camera**
   - `Camera2D` met soepele `follow`, map-grenzen (`clamp`) én `world_to_screen` / `screen_to_world` voor muisklikken in de spelwereld.
5. **`grid.rs` — 2D/2.5D Tile-Grid & Basis-Collision**
   - Generieke `Grid<T>` bovenop één snelle, platte `Vec<T>` (`cols`, `rows`, `tile_size`).
   - `world_to_cell` / `cell_to_world`, buren-helpers en AABB/tile collision checks.
6. **`navigation.rs` — Pathfinding (`BFS` & `A*`)**
   - Gebouwd bovenop `Grid`: `find_path` (`A*`, incl. optionele loopkosten zodat NPC's netjes het tuinpad volgen i.p.v. door je gewassen lopen) en `find_nearest` (`BFS` voor meerdere doelen, dieren die hun hok zoeken of een quest-spoor).
7. **Latere uitbreidingen**
   - Audio, Scene-management en optionele GPU-backend (`wgpu`) achter dezelfde `TextureId`/`Sprite`-API.
