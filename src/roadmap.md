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
- [x] **`assets.rs`** — Centrale `AssetStore` met PNG-decoding (`png`), automatische pad-/byte-caching achter `TextureId`-handles, `Sprite` (met `Region` & `pivot`), `Atlas` en `load_atlas` / `load_atlas_bytes` helpers.
- [x] **`sprite.rs`** — `Canvas::draw_sprite` (alpha-blending, rand-clipping & `flip_x`), 2.5D Y-sorting (`SpriteDraw` & `draw_sprites_sorted`) en scherpe integer pixel-art schaling + muis-mapping (`present_to` & `PixelViewport`).
- [x] **`animation.rs`** — Tijdgebaseerde `Animation`-clips (`PlaybackMode::Loop` & `Once`, `.sample(seconds)`) en lifetime-vrije `Animator` (`Copy`) zodat talloze entiteiten dezelfde clip framerate-onafhankelijk kunnen delen.
- [x] **`camera.rs`** — `Camera2D` (`Copy`) met framerate-onafhankelijke `follow`, veilige wereldgrenzen (`bounds`, incl. centreren van kleine kamers), `zoom` en `world_to_screen` / `screen_to_world` / `window_to_world`.
- [x] **`grid.rs`** — Generieke `Grid<T>` (`cols`, `rows`, `tile_size`, `origin`), wereld-naar-cel en cel-naar-wereld omrekening, `fill_region`, `overlapping_region` (voor camera- en hitbox-culling) en borrow-vrije `neighbors_4`.
- [x] **`tilemap.rs`** — Meerlaagse `Tilemap` & `TileLayer` met camera-culling, geanimeerde tegels (`TileAnimId`), `flip_x`/`flip_y`, `parallax`/`offset`, 2.5D Y-sorting (`enqueue_layer_sorted`) en 3 auto-tiling helpers (`autotile_9slice`, `autotile_mask_4`, `autotile_mask_8`).
- [x] **`collision.rs`** — *Move-and-slide* tegen AABB-obstakels, solide `Grid`-tegels en wereldgrenzen (met anti-tunneling *swept corridor*), `Circle`, `aabb_overlap`, 2D raycasts (`raycast_obstacles`, `segment_hits_any`) en interactie-/triggerzones (`TriggerZone`, `nearest_interactable`).
- [x] **`text.rs`** — `FontStore` & `FontId` met 3 ingebouwde fonts (`DEFAULT`, `MONO`, `COMPACT`), `.ttf`/`.otf`-ondersteuning (`fontdue` met glyph-cache, `Smooth` & `Pixel`), PNG sprite-fonts, `TextStyle` (bold, shadow, outline, `Left/Center/Right`, `Top/Middle/Bottom`), meerkleurige `TextSpan`s, *word-wrap*, paneel-clipping en typewriter-modus.
- [x] [Tekstlay-out](./text_layout.md) met herbruikbare posities, kerning, reservefont, cachelimiet, afbreken, inkorten en verkleinen.
- [x] Opmaak met geneste tags, inline sprites, kleurverloop, randbreedte, golf- en trileffecten.
- [x] [TextEdit](./text_edit.md) met toetsenbordselectie, grafeemlimiet, horizontaal scrollen en optioneel systeemklembord.
- [x] **[Orbit Lab](./dev_tools.md)** — Voorbeeld met `imgui-rs`, objectinspectie en frametijden op `Canvas`.

---

## Aanbevolen volgorde voor spritegames

Met [assets en atlassen](./assets.md), [spriteweergave](./sprites.md), [sprite-animaties](./animation.md), [Camera2D](./camera.md), [Grid](./grid.md), [Tilemap](./tilemap.md), [Botsingen & Interactie](./collision.md) en [Tekst & Fonts](./text.md) is Fase 1 afgerond en de tekstlaag van Fase 2 klaar. Voor `sprite_example` is de aanbevolen vervolgstap **audio → renderer** (en in Fase 2 `ui.rs`, `scene.rs`, `time.rs` en `save.rs`). De keuze van sprites, bewegingen en geluiden blijft bij de game.

---

## Fase 2 — UI, Scènes, Tijd, Opslag & Audio (Speelbare Vertical Slice)

- [ ] **`ui.rs` — Herbruikbare 2D Interface**
  - Herbruikbare UI-bouwstenen bovenop `text.rs` met **focus en lagen**: vensters/panelen, knoppen, lijsten, scrollgebieden, dialoogvensters en focusbeheer voor `TextEdit` (gekoppeld aan `Input::text()`, `scroll_y()` en `PixelViewport`).
- [ ] **`scene.rs` — Scènes & Overgangen**
  - Nette scene-structuur / scene-stack om tussen kamers, gebieden en menu's te wisselen met behoud van wereld- en spelstatus en ondersteuning voor in-/uitgangen (spawnpoints).
- [ ] **`time.rs` — Simulatietijd (`SimClock`)**
  - Een klok die je kunt **pauzeren en versnellen** (`0×`, `1×`, `2×`, `4×`) voor game- en simulatielogica, terwijl de ruwe `dt` voor UI, tekstinvoer en camera gewoon soepel doorloopt.
- [ ] **`save.rs` & `settings.rs` — Opslaan, Laden & Instellingen**
  - Versie-veilige savegames waarmee een game zijn eigen spelstatus betrouwbaar naar schijf wegschrijft en herstelt.
  - Persistente engine-/spelinstellingen (resolutie/fullscreen, FPS-limiet, audiovolumes en aanpasbare keybindings).
- [ ] **`audio.rs` & Portable Builds — Geluid, Muziek & Distributie**
  - Muziek en geluidseffecten met aparte volumeregeling per kanaal (master / muziek / sfx).
  - Test in `sprite_example` of achtergrondmuziek blijft doorlopen terwijl korte effecten voor verzamelen, mijnen en vissen elkaar kunnen overlappen.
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

### Prestaties van de CPU-renderer meten

De overstap naar centrale spriteweergave maakt het mogelijk om alle games tegelijk te optimaliseren. Een snelheidswinst door die overstap is nog niet aangetoond. De engine tekent sprites nog steeds op de CPU.

- [ ] **Nulmeting en vergelijking** — Start vanuit de workspace een releasebuild en kies **Performance** in het hoofdmenu.

  ```powershell
  cargo run --release -p sprite_example -- --fps unlimited
  ```

  Meet vóór en na een wijziging met dezelfde hardware, venstergrootte en meetduur. Noteer FPS en gemiddelde frametijd in milliseconden bij 0, 500 en 5.000 sprites. De meting met 0 sprites laat zien hoeveel tijd de achtergrond, interface, schaling en presentatie samen al kosten.

- [ ] **`renderer.rs` — GPU-rendering voorbereiden**  
  Scheid het verzamelen en sorteren van `SpriteDraw`-opdrachten van het tekenen op `Canvas`. Behoud `TextureId` en `Sprite` als gedeelde invoer voor de CPU-renderer en de toekomstige GPU-backend. Controleer met dezelfde scène of transparantie, spiegeling en dieptevolgorde behouden blijven.

---

## Fase 4 — GPU-Rendering (`wgpu`) & Shaders

GPU-versnelling via **`wgpu`** (DirectX 12 / Vulkan op Windows, Metal op macOS) is een vast einddoel van Veyra:

- [ ] GPU-atlas voor letters op basis van `TextLayout` en `FontId` zodra de GPU-backend beschikbaar is.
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
