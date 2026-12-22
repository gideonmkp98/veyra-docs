# 2.5D Sprites & Pixel-Art Schaling

De module `veyra::sprite` breidt [`Canvas`](./canvas.md) uit met methodes om geladen [`Sprite`](./assets.md)s te tekenen (inclusief transparantie, rand-clipping en horizontaal spiegelen), objecten op 2.5D Y-diepte te sorteren, en een virtueel pixel-art canvas haarscherp naar het venster op te schalen.

---

## 1. Een losse sprite tekenen (`draw_sprite`)

`canvas.draw_sprite(&store, sprite, pos, flip_x)` tekent een sprite zo dat zijn `pivot`-ankerpunt precies op `pos` (`Vec2`) landt:
- Volledig transparante pixels (`alpha == 0`) worden direct overgeslagen.
- Half-transparante pixels (`1..=254`, zoals zachte schaduwen of glas) blenden automatisch met de achtergrond via `Color::blend_over_rgb`.
- Sprites die deels of helemaal buiten het scherm vallen worden veilig geclipt zonder crashes.
- Met `flip_x = true` spiegel je een zijwaartse loop-animatie horizontaal (zodat één `walk_side.png` zowel naar rechts als naar links kan lopen).

```rust,no_run
use veyra::{AssetStore, Canvas, Color, Vec2};

fn teken_speler(canvas: &mut Canvas, assets: &AssetStore, speler_sprite: veyra::Sprite) {
    canvas.clear(Color::hex(0x101727));

    let kijkt_naar_links = true;
    canvas.draw_sprite(assets, speler_sprite, Vec2::new(240.0, 160.0), kijkt_naar_links);
}
```

---

## 2. 2.5D Diepte / Y-Sorting (`SpriteDraw` & `draw_sprites_sorted`)

In een top-down 2.5D wereld (zoals een farming RPG) wil je dat een speler **vóór** een boom of schuur staat wanneer zijn voeten lager op het scherm staan (`grotere y`), en **áchter** het bladerdak verdwijnt zodra hij erboven loopt (`kleinere y`).

Zet daarvoor bij zowel je speler als bomen/gewassen/dieren de `pivot` onderaan bij de voeten of stam, stop ze per frame in een `Vec<SpriteDraw>`, en roep `canvas.draw_sprites_sorted(...)` aan:

- `SpriteDraw::new(sprite, pos)` zet `depth` automatisch gelijk aan `pos.y`.
- Met `.with_flip_x(true)` spiegel je de sprite horizontaal.
- Met `.with_depth(waarde)` kun je handmatig afwijken (bijv. voor platte vloerschaduwen of overvliegende vogels).

```rust,no_run
use veyra::{AssetStore, Canvas, Sprite, SpriteDraw, Vec2};

fn teken_wereld(
    canvas: &mut Canvas,
    assets: &AssetStore,
    queue: &mut Vec<SpriteDraw>,
    boom: Sprite,
    speler: Sprite,
    speler_pos: Vec2,
    naar_links: bool,
    camera_offset: Vec2,
) {
    queue.clear();

    // Boom staat vast op y = 200.0
    queue.push(SpriteDraw::new(boom, Vec2::new(240.0, 200.0)));

    // Speler beweegt vrij rond: bij y < 200 tekent hij achter de boom, bij y > 200 ervoor!
    queue.push(SpriteDraw::new(speler, speler_pos).with_flip_x(naar_links));

    canvas.draw_sprites_sorted(assets, queue, camera_offset);
}
```

*(De sortering is stabiel, dus twee sprites met exact dezelfde `depth` flikkeren nooit om en om tussen frames.)*

---

## 3. Scherpe Pixel-Art Schaling & Muis-omrekening (`present_to` & `PixelViewport`)

Voor `16×16` pixel-art wil je intern op een vaste, lage resolutie tekenen (bijvoorbeeld **`480×270`** of **`480×320`**) en dat zonder wazige pixels naar elk mogelijk vensterformaat opschalen.

`virtueel_canvas.present_to(window_canvas, rand_kleur)` doet dit in één aanroep:
- Gebruikt automatisch **gehele schaalfactoren** (`1×`, `2×`, `3×`, `4×`, ...) met gecentreerde randen (*letterboxing*), zodat elke pixel exact even groot en scherp blijft.
- Geeft een **`PixelViewport`** terug waarmee je de venster-muispositie (`input.mouse_vec()`) direct terugrekent naar jouw virtuele pixel-art coördinaten via `viewport.window_to_canvas(...)`!

### Compleet voorbeeld: Virtueel `480×270` pixel-art spel met muis-interactie

```rust,no_run
use veyra::{
    AssetStore, Atlas, Canvas, Color, Game, Input, InputMap, Key, MouseButton,
    PixelViewport, Rect, Sprite, SpriteDraw, Vec2, WindowConfig, run_game,
};

struct MiniFarm {
    assets: AssetStore,
    speler_sprite: Sprite,
    boom_sprite: Sprite,
    controls: InputMap,
    virtueel: Canvas,
    viewport: PixelViewport,
    queue: Vec<SpriteDraw>,
    speler_pos: Vec2,
    naar_links: bool,
    klik_tegel: Option<Vec2>,
}

impl MiniFarm {
    fn load() -> Result<Self, String> {
        let mut assets = AssetStore::new("sprites");
        let speler_tex = assets.load("Character/Boy/Idle/idle_down.png")?;
        let speler_atlas = Atlas::new(&assets, speler_tex, (32, 32), (16, 28))?;
        let speler_sprite = speler_atlas.sprite(&assets, 0, 0)?;

        let boom_tex = assets.load("Enviroment/Trees/Trees_free.png")?;
        let boom_sprite = assets.sprite(boom_tex, veyra::Region::new(0, 0, 48, 64), (24, 60))?;

        let mut controls = InputMap::new();
        controls
            .bind("left", Key::A)
            .bind("right", Key::D)
            .bind("up", Key::W)
            .bind("down", Key::S);

        Ok(Self {
            assets,
            speler_sprite,
            boom_sprite,
            controls,
            virtueel: Canvas::new(480, 270),
            viewport: PixelViewport::new(480, 270, 1440, 810),
            queue: Vec::new(),
            speler_pos: Vec2::new(240.0, 150.0),
            naar_links: false,
            klik_tegel: None,
        })
    }
}

impl Game for MiniFarm {
    fn update(&mut self, dt: f32, input: &Input) {
        let dir = self.controls.axis_vec2(input, "left", "right", "up", "down");
        if dir.x < 0.0 {
            self.naar_links = true;
        } else if dir.x > 0.0 {
            self.naar_links = false;
        }
        self.speler_pos += dir * 90.0 * dt;

        // Reken venster-muisklik terug naar een 16x16 vakje op het virtuele canvas!
        if input.is_mouse_just_pressed(MouseButton::Left) {
            if let Some(canvas_pos) = self.viewport.window_to_canvas(input.mouse_vec()) {
                let snapped = (canvas_pos / 16.0).floor() * 16.0;
                self.klik_tegel = Some(snapped);
            }
        }
    }

    fn draw(&mut self, window_canvas: &mut Canvas) {
        self.virtueel.clear(Color::hex(0x6D9F5B));

        if let Some(tegel) = self.klik_tegel {
            self.virtueel.stroke_bounds(
                Rect::from_pos_size(tegel, Vec2::splat(16.0)),
                1.0,
                Color::hex(0xFFF0CA),
            );
        }

        self.queue.clear();
        self.queue.push(SpriteDraw::new(self.boom_sprite, Vec2::new(240.0, 140.0)));
        self.queue.push(
            SpriteDraw::new(self.speler_sprite, self.speler_pos).with_flip_x(self.naar_links),
        );
        self.virtueel
            .draw_sprites_sorted(&self.assets, &mut self.queue, Vec2::ZERO);

        // Schaal 480x270 haarscherp (bijv. 3x naar 1440x810) naar het echte venster:
        self.viewport = self.virtueel.present_to(window_canvas, Color::hex(0x080D17));
    }
}

fn main() {
    if let Ok(game) = MiniFarm::load() {
        run_game(WindowConfig::new("Veyra 2.5D Sprites", 1440, 810), game);
    }
}
```

## Tekenen met zoom

Geef de positie van het anker in wereldcoördinaten door. De camera projecteert beide randen van de sprite voordat de engine ze afrondt. Zo blijven aangrenzende tegels aansluiten. Gebruik `SpriteDraw::new` om alle velden met hun standaardwaarden te vullen. Bij een bestaande struct literal zijn ook `flip_y`, `scale`, `tint` en `transparency` nodig.

```rust,no_run
use veyra::{AssetStore, Camera2D, Canvas, Sprite, SpriteDraw, Vec2};

fn teken(canvas: &mut Canvas, store: &AssetStore, sprite: Sprite, camera: &Camera2D) {
    let item = SpriteDraw::new(sprite, Vec2::new(32.0, 48.0)).with_flip_y(true);
    canvas.draw_sprite_with_camera(store, item, camera);
}
```

## Vensterschaling en muisposities

Bewaar de teruggegeven viewport na elke tekenbeurt. Gebruik diezelfde viewport voor de muis, ook na een resize. Een positie op een balk geeft `None`.

```rust,no_run
use veyra::{Canvas, Color, ScaleMode, Vec2};

let wereld = Canvas::new(432, 240);
let mut venster = Canvas::new(1920, 1080);
let beeld = wereld.present_to_with_mode(&mut venster, Color::BLACK, ScaleMode::Fit);
assert_eq!((beeld.width, beeld.height), (1920, 1067));
let p = beeld.window_to_canvas(Vec2::new(960.0, 540.0)).unwrap();
assert_eq!((p.x as usize, p.y as usize), (216, 120));
```

| Modus | Resultaat |
| --- | --- |
| `IntegerFit` | Standaard van `present_to`. Vergroot in gehele stappen en verkleint proportioneel. In het voorbeeld wordt dit 1728 × 960. |
| `Fit` | Past het hele beeld proportioneel in het venster met eventuele balken. |
| `Stretch` | Vult het venster en schaalt beide assen onafhankelijk. |
| `Fill` | Vult het venster proportioneel en snijdt het overschot aan beide zijden af. De muisconversie houdt rekening met de uitsnede. |

Met `PixelViewport::with_mode(432, 240, 1920, 1080, ScaleMode::Fit)` kun je dezelfde indeling vooraf berekenen.

## Schaal, kleur en dekking

De schaal werkt rond de pivot. Een waarde van 1,5 met camerazoom 2 geeft drie schermpixels per bronpixel. Veyra rondt pas de geprojecteerde randen af. Een schaal van nul of lager slaat de sprite over.

```rust,no_run
use veyra::{AssetStore, Camera2D, Canvas, Color, Sprite, SpriteDraw, Vec2};

fn teken(store: &AssetStore, canvas: &mut Canvas, camera: &Camera2D, sprite: Sprite) {
    let item = SpriteDraw::new(sprite, Vec2::new(80.0, 60.0))
        .with_scale(1.5)
        .with_tint(Color::rgb(120, 200, 255))
        .with_transparency(0.5)
        .with_flip_x(true);
    canvas.draw_sprite_with_camera(store, item, camera);
}
```

De tint vermenigvuldigt de kleurkanalen van de bron. Wit behoudt de originele kleuren. Het argument van `with_transparency` is de **dekking**. Bij 1 blijft de oorspronkelijke alfa behouden, bij 0,5 halveert die en bij 0 blijft het canvas onaangeroerd. Ook de alfa van de tint telt mee.

Gebruik `canvas.draw_sprite_item(store, item)` voor schermcoördinaten. Dezelfde opdracht past in de wachtrij van `draw_sprites_sorted` en `draw_sprites_sorted_with_camera`. De standaardwaarden zijn schaal 1, wit en dekking 1.
