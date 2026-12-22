# Tilemaps & Auto-tiling (`tilemap.rs`)

De module `veyra::tilemap` bouwt bovenop [`Grid`](./grid.md), [`Animation`](./animation.md) en [`Camera2D`](./camera.md) een compleet meerlaags tilemap-systeem met automatische camera-culling, geanimeerde tegels, 2.5D Y-sorting en 3 universele auto-tiling algoritmes.

---

## Wat zit er in `tilemap.rs`?

- **Meerdere naamgegeven lagen (`TileLayer` & `Tilemap`):** Combineer ondergrond, paden, water, meubels/muren en uitschakelbare daken (`set_layer_visible_by_name("dak", false)`), elk met eigen `offset` en `parallax`.
- **Statische én geanimeerde tegels (`Tile`, `TileAnimId`):** Plaats een gewone `Sprite` of een gedeelde `Animation` (met optionele `phase`-offset zodat watergolven of schermen niet allemaal exact synchroon knipperen), inclusief `flip_x` en `flip_y`.
- **Zichtbare tegels** worden voor beide tekenroutes bepaald met de zoom, laagoffset, parallax en een marge van één tegel. Bouw de wachtrij bij elke camerabeweging opnieuw op. De sorteerdiepte blijft de wereldhoogte van het celmidden plus de verticale laagoffset en de gekozen `depth_bias`.
- **2.5D Y-sorting integratie (`enqueue_layer_sorted`):** Schuif zichtbare muur-, hek- of meubeltegels rechtstreeks in je `SpriteDraw`-wachtrij zodat personages er zowel vóór als áchter langs kunnen lopen.
- **Auto-tiling (`autotile_mask_4`, `autotile_mask_8`, `autotile_9slice`):** Ondersteunt zowel 16-tile bitmasks, 47-tile blob-terrains (met corner-gating) als `3×3` eiland-sheets.

---

## 1. Een Tilemap met lagen, auto-tiling en geanimeerd water opbouwen

```rust,no_run
use veyra::{
    Animation, AssetStore, Grid, Tile, Tilemap, autotile_9slice,
};

#[derive(Clone, Copy, PartialEq)]
enum Terrein {
    Gras,
    Pad,
}

fn bouw_kaart(store: &mut AssetStore) -> Result<Tilemap, String> {
    let gras_atlas = store.load_atlas("Tilesets/Grass_free.png", (16, 16), (0, 0))?;
    let gras_sprite = gras_atlas.sprite(store, 0, 0)?;

    // 3x3 eiland-sprites (9 stuks: linksboven 0 t/m rechtsonder 8)
    let pad_atlas = store.load_atlas("Tilesets/Path_spring.png", (16, 16), (0, 0))?;
    let mut pad_9slice = Vec::new();
    for r in 0..3 {
        pad_9slice.extend(pad_atlas.row(store, r, 3)?);
    }

    // Geanimeerd water (bijv. 4 frames op rij 0)
    let water_atlas = store.load_atlas("Tilesets/Water_anim.png", (16, 16), (0, 0))?;
    let water_clip = Animation::new(water_atlas.row(store, 0, 4)?, 5.0)?;

    // 1. Maak een Tilemap van 80x60 vakjes van 16x16 pixels
    let mut map = Tilemap::new(80, 60, 16.0);
    let vloer = map.add_named_layer("vloer");
    let paden = map.add_named_layer("paden");
    let muren_25d = map.add_named_layer("muren");
    let dak = map.add_named_layer("dak");

    // 2. Basislaag vullen + een geanimeerde vijver registreren en plaatsen
    map.layer_mut(vloer).unwrap().fill(gras_sprite);
    let water_id = map.add_animation(water_clip);
    map.layer_mut(vloer).unwrap().fill_region(50, 20, 8, 6, water_id);

    // 3. Auto-tiling vanuit een logisch terrein-grid
    let mut logica = Grid::new(80, 60, 16.0, Terrein::Gras);
    logica.fill_region(10, 15, 30, 3, Terrein::Pad);

    map.layer_mut(paden).unwrap().rebuild_from(&logica, |c, r, &cel| {
        (cel == Terrein::Pad).then(|| {
            let idx = autotile_9slice(&logica, c, r, |&t| t == Terrein::Pad);
            Tile::new(pad_9slice[idx])
        })
    });

    // 4. Kamer-omtrek tekenen op de 2.5D muurlaag + dak erboven
    map.layer_mut(muren_25d).unwrap().stroke_region(20, 8, 6, 5, gras_sprite);
    map.layer_mut(dak).unwrap().fill_region(20, 8, 6, 5, gras_sprite);

    Ok(map)
}
```

---

## 2. Vlakke lagen + 2.5D Y-sorted lagen combineren in `draw`

Voor een geloofwaardige 2.5D wereld teken je eerst de vloerlagen, sorteer je daarna de muur-/meubellaag samen met je speler en NPC's op Y-diepte, en teken je als laatste eventuele daken erbovenop:

```rust,no_run
use veyra::{AssetStore, Camera2D, Canvas, Sprite, SpriteDraw, Tilemap, Vec2};

fn teken_wereld(
    canvas: &mut Canvas,
    store: &AssetStore,
    map: &Tilemap,
    cam: &Camera2D,
    speler_sprite: Sprite,
    speler_pos: Vec2,
) {
    // 1. Vlakke ondergrond (laag 0 = vloer, laag 1 = paden) met camera-culling
    map.draw_layer_with_camera(0, canvas, store, cam);
    map.draw_layer_with_camera(1, canvas, store, cam);

    // 2. 2.5D muur-/heklaag (laag 2) samen met de speler op Y-diepte sorteren
    let mut queue = vec![SpriteDraw::new(speler_sprite, speler_pos)];
    map.enqueue_layer_sorted(2, &mut queue, cam, 6.0);
    canvas.draw_sprites_sorted_with_camera(store, &mut queue, cam);

    // 3. Dak-laag (laag 3) helemaal bovenop (wordt automatisch overgeslagen als visible == false)
    map.draw_layer_with_camera(3, canvas, store, cam);
}
```

*(Vergeet in `Game::update` niet `map.update(dt)` aan te roepen als je geanimeerde tegels gebruikt, en `map.set_layer_visible_by_name("dak", !speler_is_binnen)` wanneer de speler een gebouw binnenloopt!)*

---

## 3. Welke Auto-tile functie kies ik?

| Functie | Bereik | Wanneer gebruiken? |
|---|---|---|
| `autotile_9slice(&grid, c, r, pred)` | `0..9` (`cy * 3 + cx`) | `3×3` eiland-sheets voor gras, zand, akkers, paden en water. |
| `autotile_mask_4(&grid, c, r, pred)` | `0..16` (`u8` bitmask) | Hekken, muren, leidingen en smalle wegen (`TileMask::NORTH/EAST/SOUTH/WEST`). |
| `autotile_mask_8(&grid, c, r, pred)` | `0..=255` (`u8` bitmask) | Uitgebreide 47-tile *blob*-terrains inclusief binnenhoeken (diagonaal-bits worden alleen gezet als beide aanliggende zijden ook verbinden). |

---

## Overzicht van de API

| Type / Methode | Beschrijving |
|---|---|
| `Tile::new(sprite)` / `Tile::animated(id)` | Maakt een statische of geanimeerde tegel (`Sprite` en `TileAnimId` werken ook direct via `Into<Tile>`). |
| `tile.with_flip_x(b)` / `with_flip_y(b)` | Spiegelt de tegel horizontaal of verticaal. |
| `Tilemap::new(cols, rows, tile_size)` | Maakt een lege tilemap (optioneel `.with_origin(pos)`). |
| `map.add_layer()` / `add_named_layer(naam)` | Voegt een nieuwe `TileLayer` toe en geeft de laag-index terug. |
| `map.add_animation(anim)` / `map.update(dt)` | Registreert een gedeelde `Animation` (`TileAnimId`) en werkt de animatieklok bij. |
| `map.put_tile(layer, col, row, tile)` | Plaatst een `Sprite`, `TileAnimId` of `Tile` op een specifieke laag. |
| `map.set_layer_visible_by_name(naam, zichtbaar)` | Schakelt een naamgegeven laag (zoals `"dak"`) direct aan of uit. |
| `layer.fill(tile)` / `fill_region(...)` / `clear_region(...)` | Vult of wist de hele laag of een rechthoekig gebied. |
| `layer.stroke_region(c, r, w, h, tile)` | Tekent een holle rechthoek (ideaal voor kamermuren of omheiningen). |
| `layer.rebuild_from(&bron_grid, mapper)` | Genereert alle tegels in een laag vanuit je eigen speldata-`Grid<T>`. |
| `layer.with_parallax(vec)` / `with_offset(vec)` | Stelt parallax-scrollsnelheid of een vaste pixel-offset per laag in. |
| `map.draw_with_camera(canvas, store, &cam)` | Tekent alle zichtbare lagen met automatische camera-culling en geeft het aantal getekende tegels terug. |
| `map.draw_layer_with_camera(idx, canvas, store, &cam)` | Tekent één specifieke laag met camera-culling. |
| `map.enqueue_layer_sorted(idx, &mut queue, &cam, bias)` | Voegt zichtbare tegels van één laag toe aan een 2.5D `SpriteDraw`-wachtrij. |

## Een cel kiezen na een vensterwijziging

Maak in `Game::window_changed` de viewport opnieuw met de schaalmodus van de tekenbeurt. Reken in `update` de muispositie via de camera terug naar de kaart. Een klik op een balk of buiten de kaart geeft `None`. Dit voorbeeld gebruikt de basislaag zonder parallax. De integratietest `cargo test -p veyra --test viewport` vergelijkt de aangeklikte cel met de pixel in alle vier schaalmodi.

```rust,no_run
use veyra::{Camera2D, Input, MouseButton, PixelViewport, Tilemap};

fn klik(input: &Input, view: PixelViewport, cam: &Camera2D, map: &Tilemap)
    -> Option<(usize, usize)> {
    if !input.is_mouse_just_pressed(MouseButton::Left) {
        return None;
    }
    map.world_to_cell(cam.window_to_world(view, input.mouse_vec())?)
}
```
