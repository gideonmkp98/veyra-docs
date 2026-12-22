# Assets, Textures & Atlas

De module `veyra::assets` beheert het inladen en cachen van PNG-afbeeldingen achter lichte `TextureId`-handles en het uitsnijden van spritesheets op een vast raster via `Atlas`.

---

## Waarom handle-based (`TextureId`)?

In plaats van zware pixel-arrays (`Vec<u32>`) door je hele game heen te kopiëren, bewaart `AssetStore` elke geladen `Texture` op één centrale plek en geeft een kleine `TextureId` (`Copy`) terug:
- **Automatische caching:** Vraag je hetzelfde bestandspad twee keer op via `store.load(...)`, dan wordt de PNG maar één keer gedecodeerd en krijg je direct dezelfde `TextureId` terug.
- **Klaar voor GPU-rendering:** Omdat je game-objecten alleen `TextureId` en `Sprite`-metadata vasthouden, kan de achterkant later uitgebreid worden met een `wgpu`-renderer zonder dat bestaande game-code verandert.

---

## 1. PNG's laden met `AssetStore`

Je kunt PNG-afbeeldingen zowel vanaf een map op schijf laden als rechtstreeks uit het geheugen (bijvoorbeeld meeverpakt in één losse `.exe` met `include_bytes!`):

```rust,no_run
use veyra::AssetStore;

// 1. Vanaf een sprites-map op schijf
let mut assets = AssetStore::new("sprites");
let gras_tex = assets.load("Tilesets/Grass_free.png")?;
let boom_tex = assets.load("Enviroment/Trees/Trees_free.png")?;

// Dezelfde PNG nog eens opvragen decodeert niets opnieuw (geeft hetzelfde ID):
assert_eq!(gras_tex, assets.load("Tilesets/Grass_free.png")?);

// 2. Of direct vanuit geheugen / ingebakken in je .exe:
// let icoon_tex = assets.load_png_bytes("icoon", include_bytes!("../assets/icon.png"))?;
# Ok::<(), String>(())
```

*(Alle kleurtypes in PNG — RGBA, RGB, Grayscale en Indexed paletten — worden automatisch uitgepakt naar 32-bit `0xAARRGGBB` pixels met behoud van transparantie.)*

---

## 2. `Sprite` en `pivot` (ankerpunt)

Een `Sprite` verwijst naar een `TextureId`, een pixel-uitsnede (`Region`) en een `pivot: (i32, i32)`:

```rust,no_run
use veyra::{AssetStore, Region};

let mut assets = AssetStore::new("sprites");
let kist_id = assets.load("Objects/chest.png")?;

// Volledige afbeelding als één Sprite (pivot onderaan in het midden: x=8, y=16)
let hele_sprite = assets.full_sprite(kist_id, (8, 16))?;

// Specifieke rechthoek uit een grotere sheet uitsnijden (gecontroleerd op texture-grenzen)
let losse_boom = assets
    .sprite(kist_id, Region::new(0, 0, 32, 48), (16, 46))?
    .with_pivot(16, 44); // Pivot achteraf bijstellen kan altijd met .with_pivot()
# Ok::<(), String>(())
```

> **Tip voor 2.5D games:** Zet de `pivot` van staande objecten (speler, dieren, bomen, hekken) **onderaan bij de voeten of boomstam** — bijvoorbeeld `(8, 15)` bij een `16×16` sprite of `(16, 46)` bij een `32×48` boom. Dat maakt zowel collision als 2.5D Y-sorting straks heel natuurlijk!

---

## 3. `16×16` Spritesheets snijden met `Atlas`

Voor tilesets en animatie-strips op een vast raster gebruik je `Atlas`. Coördinaten in een `Atlas` zijn **(kolom, rij)** in vakjes in plaats van losse pixels:

```rust,no_run
use veyra::{AssetStore, Atlas, Sprite};

struct BoerderijCatalogus {
    pub store: AssetStore,
    pub gras_tiles: Vec<Sprite>,
    pub speler_idle_omlaag: Vec<Sprite>,
    pub schuur: Sprite,
}

impl BoerderijCatalogus {
    pub fn load() -> Result<Self, String> {
        let mut store = AssetStore::new("sprites");

        // 1. 16x16 vloer-tileset in één aanroep laden + uitsnijden (pivot linksboven op (0, 0))
        let gras_atlas = store.load_atlas("Tilesets/Grass_free.png", (16, 16), (0, 0))?;
        let gras_tiles = vec![
            gras_atlas.sprite(&store, 0, 0)?,
            gras_atlas.sprite(&store, 1, 0)?,
        ];

        // 2. Horizontale animatie-strip (bijv. 6 frames van 32x32 op rij 0, pivot bij de voeten)
        let idle_atlas = store.load_atlas("Character/Boy/Idle/idle_down.png", (32, 32), (16, 28))?;
        let speler_idle_omlaag = idle_atlas.row(&store, 0, 6)?;

        // 3. Los groot gebouw uit een sheet via een exacte pixel-Region
        let gebouwen_id = store.load("Buildings/premade.png")?;
        let schuur = store.sprite(gebouwen_id, veyra::Region::new(0, 0, 80, 96), (40, 92))?;

        Ok(Self {
            store,
            gras_tiles,
            speler_idle_omlaag,
            schuur,
        })
    }
}
```

---

## Overzicht van de API

| Type / Methode | Beschrijving |
|---|---|
| `AssetStore::new(root)` | Maakt een asset-opslag met basispad `root` (`AssetStore::default()` gebruikt `"."`). |
| `store.load(relatief_pad)` | Decodeert en cachet een PNG vanaf schijf en geeft `Result<TextureId, String>`. |
| `store.load_png_bytes(key, bytes)` | Decodeert en cachet een PNG vanuit een `&[u8]` byte-slice. |
| `store.load_atlas(pad, (cel_w, cel_h), pivot)` | Laadt een PNG en bouwt direct een gecontroleerde `Atlas` in één aanroep. |
| `store.load_atlas_bytes(key, bytes, cel, pivot)` | Zelfde als `load_atlas`, maar vanuit een `&[u8]` byte-slice. |
| `store.texture(id)` | Geeft `Option<&Texture>` terug (`width`, `height`, `pixels` in `0xAARRGGBB`). |
| `store.sprite(id, region, pivot)` | Valideert dat `region` binnen de texture past en maakt een `Sprite`. |
| `store.full_sprite(id, pivot)` | Maakt een `Sprite` die de hele texture beslaat. |
| `Atlas::new(&store, id, (cel_w, cel_h), pivot)` | Legt een gecontroleerd cel-raster over een al geladen `TextureId`. |
| `atlas.texture_id()` | Geeft het onderliggende `TextureId` van de atlas terug. |
| `atlas.sprite(&store, col, row)` | Haalt de `Sprite` op cel `(col, row)` op. |
| `atlas.row(&store, row, aantal)` | Haalt `aantal` opeenvolgende `Sprite`s uit één horizontale rij op. |

## Zelf een texture invoegen

Een handle hoort bij de store die hem heeft uitgegeven. Gebruik `try_insert_texture` voor buffers die je zelf opbouwt. De store weigert lege buffers, een afwijkend aantal pixels en afmetingen waarvan het product niet in een `usize` past.

```rust,no_run
use veyra::{AssetStore, Sprite, Texture};

fn rode_pixel(store: &mut AssetStore) -> Result<Sprite, String> {
    let id = store.try_insert_texture(Texture {
        width: 1,
        height: 1,
        pixels: vec![0xffff0000],
    })?;
    store.full_sprite(id, (0, 0))
}
```

De bestaande methode `insert_texture` meldt een fout op stderr en geeft bij een ongeldige buffer een onbruikbare handle terug. De tekenfuncties controleren ook later gewijzigde regio’s en slaan ongeldige sprites met een foutmelding over.

## Fouten onderscheiden en opnieuw laden

`try_load` en `try_load_png_bytes` bewaren het pad of de sleutel in `AssetError`. `File` bevat de bestandsfout en `Decode` bewaart de decoderfout. Beide zijn via `std::error::Error::source` bereikbaar. Gebruik `try_sprite` voor `Region` en `try_atlas` voor `Atlas`. De bestaande methoden die een `String` teruggeven blijven werken.

`reload` leest een bestand opnieuw onder dezelfde `TextureId`. Bij een ander formaat, een onbekende handle of een texture uit bytes kan de vervanging niet doorgaan. De oude pixels blijven ook bij lees- en decodeerfouten beschikbaar.

```rust,no_run
use veyra::{AssetError, AssetStore, Region};

fn ververs(store: &mut AssetStore) -> Result<(), AssetError> {
    let id = store.try_load("tegels.png")?;
    let atlas = store.try_atlas(id, (16, 16), (0, 0))?;
    let sprite = store.try_sprite(id, Region::new(0, 0, 16, 16), (0, 0))?;
    store.reload(id)?;
    assert_eq!(atlas.texture_id(), sprite.texture);
    Ok(())
}
```
