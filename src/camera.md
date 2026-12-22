# 2D Camera (`camera.rs`)

De module `veyra::camera` biedt `Camera2D`: een lichte (`Copy`) 2D-camera die vanuit een middelpunt (`center`) werkt, automatisch binnen wereldgrenzen blijft (ook in kleine binnenkamers!), framerate-onafhankelijk volgt en muisposities inclusief zoom en venster-schaling terugrekent naar de spelwereld.

---

## Waarom een middelpunt (`center`) als basis?

In tegenstelling tot een simpele `top_left`-offset bewaart `Camera2D`:
- **`center: Vec2`** — het punt in de spelwereld waar de camera naar kijkt.
- **`viewport: Vec2`** — de breedte en hoogte van je teken-canvas (bijv. `480 × 320`).
- **`zoom: f32`** — vergrotingsfactor (standaard `1.0`; bij `2.0` zie je een 2× kleiner stuk wereld op 2× grootte).
- **`bounds: Option<Rect>`** — optionele kaart- of kamergrens.

Omdat de camera rond `center` draait, blijft je speler of focuspunt bij in-/uitzoomen en bij breedbeeld-aanpassingen automatisch netjes in het midden van het beeld. En is een binnenkamer (zoals een slaapkamer of winkeltje) kleiner dan het scherm? Dan centreert `Camera2D` de hele kamer veilig in beeld zonder `clamp`-panics.

---

## 1. Speler volgen en wereld tekenen

Gebruik een apart virtueel `world_canvas` (bijv. `480 × 320`) voor scherpe pixel-art, laat de camera de speler volgen in `update`, en geef dezelfde camera mee aan `draw_sprites_sorted_with_camera`. Zo schalen de getekende wereld en de muisselectie samen. De oudere route met `pixel_offset()` is bedoeld voor zoom 1.

```rust,no_run
use veyra::{
    AssetStore, Camera2D, Canvas, Color, Game, Input, Key, MouseButton,
    PixelViewport, Rect, Sprite, SpriteDraw, Vec2,
};

struct WereldDemo {
    store: AssetStore,
    speler_sprite: Sprite,
    speler_pos: Vec2,
    camera: Camera2D,
    world_canvas: Canvas,
    last_viewport: PixelViewport,
    geselecteerde_tegel: Option<(i32, i32)>,
}

impl WereldDemo {
    fn new(store: AssetStore, speler_sprite: Sprite) -> Self {
        let speler_pos = Vec2::new(480.0, 320.0);
        let camera = Camera2D::from_size(480, 320)
            .with_bounds(Rect::new(0.0, 0.0, 1600.0, 1200.0))
            .with_center(speler_pos);

        Self {
            store,
            speler_sprite,
            speler_pos,
            camera,
            world_canvas: Canvas::new(480, 320),
            last_viewport: PixelViewport::new(480, 320, 960, 640),
            geselecteerde_tegel: None,
        }
    }
}

impl Game for WereldDemo {
    fn window_changed(&mut self, w: u32, h: u32, _: bool) {
        self.last_viewport = PixelViewport::new(480, 320, w as usize, h as usize);
    }

    fn update(&mut self, dt: f32, input: &Input) {
        // 1. Speler bewegen
        let mut dir = Vec2::ZERO;
        if input.is_key_down(Key::A) { dir.x -= 1.0; }
        if input.is_key_down(Key::D) { dir.x += 1.0; }
        if input.is_key_down(Key::W) { dir.y -= 1.0; }
        if input.is_key_down(Key::S) { dir.y += 1.0; }
        self.speler_pos += dir.normalized() * 120.0 * dt;

        // 2. Zoomen met het muiswiel (bijv. tussen 0.5x en 3.0x)
        if input.scroll_y() != 0.0 {
            let nieuw = (self.camera.zoom() + input.scroll_y() * 0.25).clamp(0.5, 3.0);
            self.camera.set_zoom(nieuw);
        }

        // 3. Camera vloeiend en framerate-onafhankelijk laten volgen
        self.camera.follow(self.speler_pos, 10.0, dt);

        // 4. Klikken op een 16x16 tegel in de wereld (werkt ook na resize, balken & zoom!)
        if input.is_mouse_just_pressed(MouseButton::Left) {
            if let Some(world_pos) = self.camera.window_to_world(self.last_viewport, input.mouse_vec()) {
                let tx = (world_pos.x / 16.0).floor() as i32;
                let ty = (world_pos.y / 16.0).floor() as i32;
                self.geselecteerde_tegel = Some((tx, ty));
            }
        }
    }

    fn draw(&mut self, window_canvas: &mut Canvas) {
        self.world_canvas.clear(Color::rgb(34, 52, 40));

        // Teken 2.5D sprites met dezelfde zoom als de muisselectie
        let mut queue = [SpriteDraw::new(self.speler_sprite, self.speler_pos)];
        self.world_canvas
            .draw_sprites_sorted_with_camera(&self.store, &mut queue, &self.camera);

        // Teken een selectiekader rond de aangeklikte 16x16 wereldtegel
        if let Some((tx, ty)) = self.geselecteerde_tegel {
            let tile_world = Rect::new(tx as f32 * 16.0, ty as f32 * 16.0, 16.0, 16.0);
            let tile_screen = self.camera.world_rect_to_screen(tile_world);
            self.world_canvas.stroke_bounds(tile_screen, 1.0, Color::YELLOW);
        }

        // Schaal haarscherp naar het echte venster en bewaar de PixelViewport voor muis-input
        self.last_viewport = self.world_canvas.present_to(window_canvas, Color::BLACK);
    }
}
```

---

## 2. Alleen zichtbare objecten tekenen (`visible_rect`)

Bij grote kaarten wil je geen duizenden tegels of objecten buiten beeld verwerken. Met `camera.visible_rect()` vraag je in één keer de zichtbare rechthoek in wereldcoördinaten op:

```rust,no_run
use veyra::{Camera2D, Rect};

let cam = Camera2D::from_size(480, 320);
let zichtbaar = cam.visible_rect();

let boom_bounds = Rect::new(120.0, 80.0, 32.0, 48.0);
if zichtbaar.intersects(boom_bounds) {
    // Boom is in beeld -> voeg toe aan de SpriteDraw-wachtrij!
}
```

---

## Overzicht van de API

| Type / Methode | Beschrijving |
|---|---|
| `Camera2D::new(viewport)` / `from_size(w, h)` | Maakt een camera met `zoom = 1.0` en `top_left = (0, 0)`. |
| `cam.with_center(p)` / `with_zoom(z)` / `with_bounds(rect)` | Builder-methodes om startpositie, zoom en wereldgrenzen in te stellen. |
| `cam.snap_to(target)` | Zet het middelpunt direct op `target` (begrensd binnen `bounds`). |
| `cam.translate(delta_world)` | Verschuift de camera met `delta_world` (handig voor RTS/map-panning). |
| `cam.follow(target, sharpness, dt)` | Volgt `target` vloeiend en framerate-onafhankelijk (bijv. `sharpness = 10.0`). |
| `cam.set_zoom(zoom)` / `zoom()` | Past de zoomfactor veilig aan (`0.01..=100.0`) en her-clampt binnen `bounds`. |
| `cam.set_viewport(v)` / `set_viewport_size(w, h)` | Werkt de canvasgrootte bij en houdt het middelpunt binnen `bounds`. |
| `cam.set_bounds(Option<Rect>)` / `bounds()` | Stelt wereldgrenzen in (of verwijdert ze met `None`). |
| `cam.visible_size()` / `visible_rect()` | Grootte (`viewport / zoom`) en `Rect` van het zichtbare stuk wereld. |
| `cam.top_left()` / `pixel_offset()` | Linkerbovenhoek in wereldcoördinaten (`pixel_offset()` rondt af op hele pixels). |
| `cam.world_to_screen(pos)` / `world_rect_to_screen(rect)` | Rekent een wereldpositie of `Rect` om naar canvas-/schermcoördinaten. |
| `cam.screen_to_world(screen_pos)` | Rekent een positie op het canvas terug naar wereldcoördinaten. |
| `cam.window_to_world(pixel_viewport, window_pos)` | Combineert `PixelViewport::window_to_canvas` en `screen_to_world` (`None` in zwarte randen). |

## Zoomen rond de muis en volgen met een vrije zone

Zet de vensterpositie eerst met `window_to_canvas` om naar canvaspixels. `zoom_at` houdt het wereldpunt onder die pixel vast zolang de wereldgrenzen dat toelaten. `pan_pixels` verplaatst de camera in schermpixels. `follow_zone` verplaatst de camera alleen als het doel buiten de opgegeven rechthoek op het canvas komt.

```rust,no_run
use veyra::{Camera2D, Grid, Rect, Vec2};

let mut camera = Camera2D::from_size(320, 180);
camera.zoom_at(Vec2::new(80., 45.), 2.);
camera.pan_pixels(Vec2::new(8., 0.));
camera.follow_zone(Vec2::new(150., 80.), Rect::new(100., 60., 120., 60.));
let grid = Grid::new(40, 30, 16., false);
if camera.is_visible(grid.world_bounds()) {
    assert!(camera.visible_cells(&grid).is_some());
}
```
