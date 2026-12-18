# Geplande Modules (Roadmap)

Overzicht van wat al klaarstaat in `veyra` en welke modules de volgende stappen vormen. Veyra wordt gebouwd als een **algemene, genre-onafhankelijke 2D/2.5D gereedschapskist** — geschikt voor uiteenlopende games zoals simulaties, RPG's, actie-, strategie- en arcadegames. Spelregels blijven altijd in de game zelf; herbruikbare bouwstenen wonen in `veyra`.

---

## Afgerond

- [x] **`canvas.rs`** — Software pixelbuffer (`Canvas`) met `clear`, `set_pixel`, `fill_rect`/`fill_bounds` en `stroke_rect`/`stroke_bounds`.
- [x] **`window.rs`** — `WindowConfig` (FPS-limiet, Escape-instelling), `softbuffer`-presentatie en `run_window`.
- [x] **`game.rs`** — `Game`-trait (`update` / `draw`), `dt`-meting en energiezuinige frame-pacing via `run_game` en een instelbare FPS-limiet tijdens het spelen via `Game::frame_limit`.
- [x] **`input.rs`** — Tekstinvoer per frame via `Input::text()` en volledige toetsenbord-, muis- en scrollwielstatus met key-repeat- en focus-beveiliging.
- [x] **`actions.rs`** — `InputMap` (rebindable acties + genormaliseerde `axis_2d` / `axis_vec2`, voorbereid op latere gamepad-bindings) en `Commands` (Command Pattern voor zowel closures als `Command`-structs).
- [x] **`color.rs` & `math.rs`** — `Color` (incl. alpha-blending op `Canvas`), `Vec2` (met operatoren), `Rect` (AABB-collision) en `Region`.
- [x] **`assets.rs`** — Centrale `AssetStore` met PNG-decoding (`png`), automatische pad-/byte-caching achter `TextureId`-handles, `Sprite` (met `Region` & `pivot`) en `Atlas` voor spritesheets.
- [x] **`sprite.rs`** — `Canvas::draw_sprite` (alpha-blending, rand-clipping & `flip_x`), 2.5D Y-sorting (`SpriteDraw` & `draw_sprites_sorted`) en scherpe integer pixel-art schaling + muis-mapping (`present_to` & `PixelViewport`).
- [x] **[Orbit Lab](./dev_tools.md)** — Voorbeeld met `imgui-rs`, objectinspectie en frametijden op `Canvas`.

---

## Fase 1 — Beweging, Wereld & Camera

- [ ] **`animation.rs` — Sprite-animaties**
  - Framerate-onafhankelijke animatie-clips (`Clip` / `Animator`, zowel *looping* als *one-shot*) voor personages, objecten en effecten.
- [ ] **`camera.rs` — 2D Camera**
  - `Camera2D` met soepele `follow`, wereldgrenzen (`clamp`), zoom én `world_to_screen` / `screen_to_world` voor directe muisinteractie in de spelwereld.
- [ ] **`grid.rs`, `tilemap.rs` & `collision.rs` — Grids, Tilemaps & Botsingen**
  - Generieke `Grid<T>` (`cols`, `rows`, `tile_size`, `world_to_cell` / `cell_to_world`) en multi-layer **Tilemaps** met camera-culling en auto-tiling.
  - **Collision & Interactie:** AABB- en tile-collision met soepele *slide*-beweging langs meubels/muren en eenvoudige interactie-/triggerzones (deuren, objecten, NPC's).

---

## Fase 2 — UI, Scènes, Tijd, Opslag & Audio (Speelbare Vertical Slice)

- [ ] **`text.rs` & `ui.rs` — Tekst & Herbruikbare 2D Interface**
  - Ingebouwde tekstweergave op `Canvas` zodat games geen eigen font-renderer hoeven mee te nemen.
  - Herbruikbare UI-bouwstenen met **focus en lagen**: vensters/panelen, knoppen, lijsten, scrollgebieden, dialoogvensters en tekstinvoervelden (gekoppeld aan `Input::text()`, `scroll_y()` en `PixelViewport`).
- [ ] **`scene.rs` — Scènes & Overgangen**
  - Nette scene-structuur / scene-stack om tussen kamers, gebieden en menu's te wisselen met behoud van wereld- en spelstatus en ondersteuning voor in-/uitgangen (spawnpoints).
- [ ] **`time.rs` — Simulatietijd (`SimClock`)**
  - Een klok die je kunt **pauzeren en versnellen** (`0×`, `1×`, `2×`, `4×`) voor game- en simulatielogica, terwijl de ruwe `dt` voor UI, tekstinvoer en camera gewoon soepel doorloopt.
- [ ] **`save.rs` & `settings.rs` — Opslaan, Laden & Instellingen**
  - Versie-veilige savegames waarmee een game zijn eigen spelstatus betrouwbaar naar schijf wegschrijft en herstelt.
  - Persistente engine-/spelinstellingen (resolutie/fullscreen, FPS-limiet, audiovolumes en aanpasbare keybindings).
- [ ] **`audio.rs` & Portable Builds — Geluid, Muziek & Distributie**
  - Muziek en geluidseffecten met aparte volumeregeling per kanaal (master / muziek / sfx).
  - **Portable `.exe`-builds:** Automatische asset-resolutie relatief aan het uitvoerbare bestand (`current_exe`), zodat een gezipte build op elke andere Windows- of macOS-machine direct start zonder ontwikkeltools.

---

## Fase 3 — AI/Navigatie, Devtools & Visuele Afwerking

- [ ] **`navigation.rs` — Pathfinding (`BFS` & `A*`)**
  - Gebouwd bovenop `Grid`: `find_path` (`A*` met loopkosten voor NPC's/personeel/vijanden) en `find_nearest` (`BFS` voor dichtstbijzijnde doelen of controle of looproutes vrij blijven bij het plaatsen van objecten).
- [ ] **`debug.rs` & `profiler.rs` — Assetviewer, Debug-overlay & Profiler**
  - Togglebare debug-overlay en viewer om spritesheets, animaties, `pivot`-punten, collision-vlakken, tekenvolgorde, actieve scène en frametijden (`update` / `draw` / `present`) live te inspecteren.
- [ ] **`particles.rs` & `lighting.rs` — Particles & 2D Lichtwisselingen**
  - Lichtgewicht 2D particle-systeem en sfeer-/lichtwisselingen (dag/avond-tinten, lichtpunten en schaduwen).
- [ ] **Uitgebreide Invoer & Toegankelijkheid**
  - Gamepad/controller-ondersteuning in `Binding` / `InputMap`, UI-schaling en lokalisatie-helpers.

---

## Fase 4 — GPU-Rendering (`wgpu`) & Shaders

GPU-versnelling via **`wgpu`** (DirectX 12 / Vulkan op Windows, Metal op macOS) is een vast einddoel van Veyra:

- [ ] **`wgpu` Render-backend** — Hardware-versnelde 2D/2.5D pipeline voor sprites, tilemaps, vormen en UI achter dezelfde handle-gebaseerde API (`TextureId`, `Sprite`, `Color`), met behoud van de software-`Canvas` als lichte referentie/fallback.
- [ ] **Custom 2D Shaders & Post-processing (WGSL)** — Eigen shaders voor belichting, water, wind, bloom, schaduwen en scherm-effecten.
- [ ] **GPU Devtools (`egui` / `imgui`)** — Volwaardige debug-vensters, scene-inspectors en live materiaal-/shader-tweakers direct op de GPU.

---

## Fase 5 — 3D Rendering & Hybride 2.5D/3D

Bovenop de `wgpu`-backend groeit Veyra door naar 3D-ondersteuning:

- [ ] **3D Wiskunde (`math3d`)** — `Vec3`, `Vec4`, `Mat4`, `Quat` en `Transform3D` (positie, rotatie, schaal).
- [ ] **`Camera3D` & Depth-buffer** — Perspectief- en orthografische projectie, frustum-instellingen en Z-buffer dieptetests.
- [ ] **Meshes, Materialen & 3D Belichting** — Vertex-/index-buffers, textured 3D-meshes (bijv. kubussen, vlakken en OBJ/glTF-modellen) en basisbelichting (directional / point lights).
- [ ] **Hybride 2.5D ("HD-2D") & Volledig 3D** — Mogelijkheid om zowel volledig 3D-scènes te bouwen als 2D pixel-art billboards in een echte belichte 3D-omgeving te plaatsen.
- [ ] **Optionele Release-integraties** — Los te koppelen platform-modules zoals Steam-achievements en Steam Cloud.
