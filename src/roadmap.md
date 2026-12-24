# Geplande Modules (Roadmap)

Overzicht van wat al klaarstaat in `veyra` en welke modules de volgende stappen vormen. Veyra wordt gebouwd als een **algemene, genre-onafhankelijke 2D/2.5D gereedschapskist** — geschikt voor uiteenlopende games zoals simulaties, RPG's, actie-, strategie- en arcadegames. Spelregels blijven altijd in de game zelf; herbruikbare bouwstenen wonen in `veyra`.

---

## Afgerond

- [x] [Toetsherhaling, modifiers en slepen](input.md) en [uitleesbare bindings](actions.md).
- [x] [Tekstselectie met de muis, woordnavigatie en bevestiging](text_edit.md).
- [x] [Geneste tekengebieden](canvas.md) voor geometrie, tekst, sprites en tegels.
- [x] [Animatiewissels, frameduren en gebeurtenissen](animation.md).
- [x] [Zoomanker en volgzone](camera.md) en [rasterzoekopdrachten](grid.md).
- [x] [Onderscheidbare assetfouten en veilig herladen](assets.md).
- [x] [Botsingsvormen tekenen](collision.md) en [framestatistieken](architecture.md).
- [x] [Gedeelde 5×7-letters](text.md), [handboekcontrole](agent_regels.md) en [tegelkeuze na resize](tilemap.md).

- [x] [Vensterbediening](window.md) met instelbare sneltoets, focus, resize, titel en gecontroleerd afsluiten.
- [x] [Schaal, tint en dekking](sprites.md) voor losse en gesorteerde sprites.

- [x] [Vier schaalmodi en bijpassende muisconversie](sprites.md) voor virtuele canvassen.

- [x] [Vensterfouten melden en invoer veilig afhandelen bij herstel](window.md).

- [x] [Gezamenlijke actiestatus voor toetsenbord en muis](actions.md) in `InputMap` en `Commands`.

- [x] [Camerazoom voor sprites](sprites.md) en [tegels met parallax, spiegeling en Y-sortering](tilemap.md).
- [x] [Texturebuffers, handles en spriteregio’s controleren](assets.md) en [ongeldige gridcoördinaten afwijzen](grid.md).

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
- [x] [Agent & Ontwikkelrichtlijnen](./agent_regels.md) — documentatie- en ontwikkelregels voor agents en mensen.

---

## Aanbevolen volgorde voor spritegames

Met [assets en atlassen](./assets.md), [spriteweergave](./sprites.md), [sprite-animaties](./animation.md), [Camera2D](./camera.md), [Grid](./grid.md), [Tilemap](./tilemap.md), [Botsingen & Interactie](./collision.md) en [Tekst & Fonts](./text.md) is Fase 1 afgerond en de modules voor tekst, UI, scènes, tijd, opslag en audio van Fase 2 klaar. `sprite_example` gebruikt de [renderer](./renderer.md) voor de spelwereld en de Performance-test. De keuze van sprites, bewegingen en geluiden blijft bij de game.

---

## Fase 2 — UI, Scènes, Tijd, Opslag & Audio (Speelbare Vertical Slice)

- [x] [Herbruikbare 2D-interface](./ui.md) met thema’s, panelen, knoppen, schuifregelaars, tekstvelden, focus, scrollgebieden en dialoogvensters. Probeer `cargo run -p ui_showcase`.
- [x] [Scènes en overgangen](./scene.md) met gedeelde spelstatus, pauzelagen, invoerafhandeling, ingangen en visuele overgangen. Start `cargo run -p scene_showcase`.
- [x] [Simulatietijd en timers](./time.md) met pauze, snelheden, onafhankelijke klokken, timers, cooldowns, vaste stappen en kalendergebeurtenissen.
- [x] [Savegames en instellingen](./save.md) met versiecontrole, veilig vervangen van bestanden, vensterformaat, volledig scherm, FPS-limiet, volumes en aanpasbare toetsen en muisknoppen.
- [x] [Muziek en geluidseffecten](./audio.md) met master-, muziek- en effectvolume. De mixertest in `sprite_example` controleert dat de muziek doorspeelt onder de drie overlappende effecten voor verzamelen, mijnen en vissen.
- [x] [Menu’s van Clover Crossing](./ui.md#in-de-praktijk-met-clover-crossing) met automatische indeling, selectievakjes, profielvelden en scrollbare lijsten voor winkel en inventaris.
- [x] Integratie in `sprite_example` met schermovergangen, dagcyclus, groeisnelheid, drie opslagvakken, automatisch opslaan, geluid en toetsinstellingen. Zie [het spelprofiel](./save.md#clover-crossing).
- [x] [Portable builds](./portable.md) op Windows x86_64. De pakkettest controleert de ZIP buiten de repository, Unicode in paden, ontbrekende sprites en beide varianten van `--assets`. De profieltest controleert instellingen, handmatige saves en autosaves na verplaatsing.
- [x] [Veyra Tools installeren](./tools.md), [de workspace inrichten](./workspace.md) en [de tools testen](./tools_testing.md) zijn gedocumenteerd.
- [x] [Portable builds in de praktijk](./portable.md#controle-per-platform) bevestigd op Windows en macOS, inclusief invoer op macOS.
- [x] [Portable build lokaal bouwen op macOS](./portable.md#controle-per-platform) bevestigd.
- [x] [Portable build op een schone Mac met Apple Silicon](./portable.md#controle-per-platform) gecontroleerd op starten via Finder, invoer, geluid en het herladen van een save.
- [ ] [Portable build op een schone Windows-machine](./portable.md#controle-per-platform) controleren zonder ontwikkeltools. Test starten via Verkenner, invoer, geluid en het herladen van een save.

---

## Fase 3 — AI/Navigatie, Devtools & Visuele Afwerking

- [x] **[Navigatie met A* en BFS](./navigation.md)** in `navigation.rs`
  - `find_path` zoekt de goedkoopste route op een `Grid` en `find_nearest` het dichtstbijzijnde bereikbare doel. Het Q-spoor in Clover Crossing gebruikt `find_nearest_from` met meerdere startpunten.
- [x] **[Debugweergave en profiler](./debug.md)** in `debug.rs` en `profiler.rs`
  - Clover Crossing toont met F6 de actieve scène, frametijden, botsingsvlakken, tekenvolgorde, spritesheets, pivots en animatieframes.
- [x] **[Dear ImGui als optionele ontwikkeltool](./imgui.md)**
  - De Cargo-feature `imgui` staat standaard uit. [Orbit Lab](./dev_tools.md) en Clover Crossing delen invoer en CPU-rendering. De spelinterface blijft in `ui.rs`.
  - F10 opent in Clover Crossing met `--features imgui` de scène- en objectinspectie, assetbrowser, animatieviewer, camera, profiler en console. De game bepaalt welke eigenschappen bewerkbaar zijn.
  - [x] Windows-build met en zonder de feature.
  - [x] ImGui opent op macOS volgens de praktijktest.
  - [x] Schaal ImGui-layout, tekengebied en muisinvoer mee met de DPI-schaal van het venster.
  - [x] Clover Crossing bouwt op macOS met Apple Silicon met en zonder `imgui`.
  - [x] ImGui werkt op macOS met Apple Silicon volgens de interactieve praktijktest.
- [x] **[2D-particles](./particles.md)** in `particles.rs`
  - Begrensde emitters voor uitbarstingen en doorlopende effecten met versnelling, kleurverloop en cameraschaling.
- [x] **[2D-belichting en schaduwen](./lighting.md)** in `lighting.rs`
  - Dag- en avondtinten, gekleurde puntlichten en harde schaduwen van rechthoekige obstakels.
- [x] **[Gamepads](./gamepad.md)** met optionele Cargo-feature `gamepad`
  - Knoppen in `Binding`, `InputMap` en `Settings`, analoge sticks en triggers.
  - [x] Controllerinvoer bevestigd in een praktijktest.
  - [x] Fysieke controller getest op macOS met Apple Silicon.
  - [x] Fysieke controller getest op Windows. Loskoppelen en opnieuw verbinden gecontroleerd per platform.
- [x] **[UI-schaling](./ui.md#de-interface-schalen)** voor widgets, tekstvelden, muisinvoer en scrollgebieden.
- [x] **[Lokalisatie](./localization.md)** met JSON-taalbestanden, taalkeuze, terugval per tekst en benoemde parameters.

### Prestaties van de CPU-renderer meten

De overstap naar centrale spriteweergave maakt het mogelijk om alle games tegelijk te optimaliseren. Een snelheidswinst door die overstap is nog niet aangetoond. De engine tekent sprites nog steeds op de CPU.

- [x] **[CPU-nulmeting](./render-benchmarks.md)** — Meet tekenen en schalen bij 0, 500 en 5.000 sprites met `cargo bench -p veyra --bench render`.

- [x] **[Vergelijking in de game](./render-benchmarks.md#meting-in-clover-crossing)** — Windows-meting bij 0, 500 en 5.000 sprites. Start vanuit de workspace een releasebuild en kies **Performance** in het hoofdmenu om de meting te herhalen.

  ```powershell
  cargo run --release -p sprite_example -- --fps unlimited
  ```

  Meet vóór en na een wijziging met dezelfde hardware, venstergrootte en meetduur. Noteer FPS en gemiddelde frametijd in milliseconden bij 0, 500 en 5.000 sprites. De meting met 0 sprites laat zien hoeveel tijd de achtergrond, interface, schaling en presentatie samen al kosten.

- [x] **[Renderer en tekenwachtrij](./renderer.md)** in `renderer.rs`
  - `RenderQueue` verzamelt en sorteert `SpriteDraw`-opdrachten. `Canvas` implementeert de trait `Renderer`. Tests controleren transparantie, spiegeling, camerazoom en dieptevolgorde. De GPU-backend volgt in fase 4.

---

## Fase 4 — GPU-Rendering (`wgpu`) & Shaders

GPU-versnelling via **`wgpu`** (DirectX 12 / Vulkan op Windows, Metal op macOS) is een vast einddoel van Veyra:

- [ ] **GPU-proef in `examples/wgpu_probe/`** — Open een `winit`-venster, teken een pixel-art sprite met `wgpu` en controleer op Windows en Apple Silicon of schaling en transparantie goed blijven bij het vergroten en verkleinen van het venster. Gebruik de [software-renderer](./renderer.md) als referentie voor de tekenvolgorde.
- [ ] GPU-atlas voor letters op basis van `TextLayout` en `FontId` zodra de GPU-backend beschikbaar is.
- [ ] **`wgpu` Render-backend** — Hardware-versnelde 2D/2.5D pipeline voor sprites, tilemaps, vormen en UI achter dezelfde handle-gebaseerde API (`TextureId`, `Sprite`, `Color`), met behoud van de software-`Canvas` als lichte referentie/fallback.
- [ ] **Custom 2D Shaders & Post-processing (WGSL)** — Eigen shaders voor belichting, water, wind, bloom, schaduwen en scherm-effecten.
- [ ] **ImGui op de GPU** — Laat de ontwikkelpanelen uit fase 3 via `wgpu` tekenen en voeg live bewerking van materialen en shaders toe.

---

## Fase 5 — 3D Rendering & Hybride 2.5D/3D

Bovenop de `wgpu`-backend groeit Veyra door naar 3D-ondersteuning:

- [ ] **3D Wiskunde (`math3d`)** — `Vec3`, `Vec4`, `Mat4`, `Quat` en `Transform3D` (positie, rotatie, schaal).
- [ ] **`Camera3D` & Depth-buffer** — Perspectief- en orthografische projectie, frustum-instellingen en Z-buffer dieptetests.
- [ ] **Meshes, Materialen & 3D Belichting** — Vertex-/index-buffers, textured 3D-meshes (bijv. kubussen, vlakken en OBJ/glTF-modellen) en basisbelichting (directional / point lights).
- [ ] **Hybride 2.5D ("HD-2D") & Volledig 3D** — Mogelijkheid om zowel volledig 3D-scènes te bouwen als 2D pixel-art billboards in een echte belichte 3D-omgeving te plaatsen.
- [ ] [Optionele distributie en platformintegraties](./distribution.md) zoals SteamPipe, Steam-achievements en Steam Cloud.
