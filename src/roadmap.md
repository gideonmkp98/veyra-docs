# Geplande Modules (Roadmap)

Overzicht van wat al klaarstaat in `veyra` en welke modules de volgende stappen vormen richting een volledige 2D/2.5D farming game.

---

## Afgerond

- [x] **[Orbit Lab](./dev_tools.md)** — Voorbeeld met imgui-rs, objectinspectie en frametijden op Canvas.

- [x] **`canvas.rs`** — Software pixelbuffer (`Canvas`) met `clear`, `set_pixel`, `fill_rect` en `stroke_rect`.
- [x] **`window.rs`** — `WindowConfig` (FPS-limiet, Escape-instelling), `softbuffer`-presentatie en `run_window`.
- [x] **`game.rs`** — `Game`-trait (`update` / `draw`), `dt`-meting en energiezuinige frame-pacing via `run_game` en een instelbare FPS-limiet tijdens het spelen via `Game::frame_limit`.
- [x] **`input.rs`** — Tekstinvoer per frame via `Input::text()` en volledige toetsenbord-, muis- en scrollwielstatus met key-repeat- en focus-beveiliging.
- [x] **`actions.rs`** — `InputMap` (rebindable acties + genormaliseerde `axis_2d` / `axis_vec2`) en `Commands` (Command Pattern voor zowel closures als `Command`-structs).
- [x] **`color.rs` & `math.rs`** — `Color` (incl. alpha-blending op `Canvas`), `Vec2` (met operatoren), `Rect` (AABB-collision) en `Region`.
- [x] **`assets.rs`** — Centrale `AssetStore` met PNG-decoding (`png`), automatische pad-/byte-caching achter `TextureId`-handles, `Sprite` (met `Region` & `pivot`) en `Atlas` voor `16×16` spritesheets.

---

## Fase 1 — Eerstvolgende Kernmodules (Sprites & Wereld)

- [ ] **`sprite.rs` — 2.5D Sprite-rendering & Pixel-Art Schaling**
  - `Sprite` tekenen op `Canvas` met rand-clipping, horizontale `flip` en snelle alpha-blending.
  - 2.5D Y-sorting (`draw_sorted`) en scherpe integer pixel-art schaling op `Canvas`.
- [ ] **`animation.rs` — Sprite-animaties**
  - Framerate-onafhankelijke animatie-clips (`Clip` / `Animator`, zowel looping als one-shot) voor karakters, dieren en tools.
- [ ] **`camera.rs` — 2D Camera**
  - `Camera2D` met soepele `follow`, map-grenzen (`clamp`), zoom én `world_to_screen` / `screen_to_world` voor muisklikken in de wereld.
- [ ] **`grid.rs` & `tilemap.rs` — Grids, Tilemaps & Collision**
  - Generieke `Grid<T>` (`cols`, `rows`, `tile_size`, `world_to_cell` / `cell_to_world`) en **multi-layer Tilemaps** (inclusief auto-tiling voor paden/water en camera-culling).
  - **Collision:** AABB- en tile-collision met soepele slide-beweging langs obstakels.
- [ ] **`navigation.rs` — Pathfinding (`BFS` & `A*`)**
  - Gebouwd bovenop `Grid`: `find_path` (`A*` met tile-loopkosten zodat NPC's op tuinpaden blijven) en `find_nearest` (`BFS` voor meerdere doelen, dieren of quest-sporen).

---

## Fase 2 — Development Tools, Gamemanagement & Sfeer

### Development Tools
- [ ] **Ingebouwde Tekst & Debug-overlay (`debug.rs`)** — Ingebouwd pixel-font + togglebare overlay (bijv. `F3`) voor FPS, entiteit-tellers, muis-/wereldcoördinaten, zichtbare grid-lijnen en collision-hitboxes.
- [ ] **Frame Profiler (`profiler.rs`)** — Lichte sectie-timers voor `update`, `draw` en `present` (min / gem. / max ms en 1% lows) om bottlenecks direct te zien.
- [ ] **Uitgebreid Asset Management** — Centrale opslag, foutafhandeling en optionele hot-reloading voor textures, audio en data-bestanden.

### Gamemanagement
- [ ] **Scenes (`scene.rs`)** — Overzichtelijke scene-structuur / scene-stack met nette overgangen (Titelmenu, Boerderij, Huis-interieur, Pauze/Inventaris).
- [ ] **Savegames (`save.rs`)** — Versie-veilig opslaan en inladen van wereldstatus, gewassen, inventaris en voortgang op schijf.
- [ ] **Instellingen (`settings.rs`)** — Persistente configuratie voor resolutie/fullscreen, FPS-limiet, audiovolumes en opgeslagen keybindings voor `InputMap`.

### Effecten & Audio
- [ ] **Particles (`particles.rs`)** — Lichtgewicht 2D particle-systeem voor stofwolkjes, waterdruppels, vallende bladeren, vuurvliegjes en oogst-effecten.
- [ ] **2D Lighting & Dag/Nacht-cyclus (`lighting.rs`)** — Dag-/avondkleuring, zachte lichtcirkels (lantaarns, ramen in het donker) en schaduwen.
- [ ] **Audio (`audio.rs`)** — Geluidseffecten en achtergrondmuziek met volumeregeling per kanaal.

---

## Fase 3 — GPU Rendering & Geavanceerde Graphics

- [ ] **GPU-backend (`wgpu`)** — Hardware-versnelde sprite- en tilemap-batching achter dezelfde `TextureId`- en `Sprite`-API, zodat bestaande games nauwelijks aangepast hoeven te worden.
- [ ] **Custom Shaders & Post-processing** — WGSL 2D-shaders voor o.a. kabbelend water, wind door gras/bomen, kleurcorrectie en gloed/lighting.
- [ ] **Uitgebreide Devtools UI (`egui`)** — Optionele ImGui-achtige debug-vensters en live inspectors bovenop de `wgpu`-backend.
