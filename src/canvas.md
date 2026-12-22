# Canvas & Tekenen

De `Canvas`-struct in `veyra::canvas` is het hart van de software-renderer: een platte 2D-pixelbuffer in het werkgeheugen (`Vec<u32>` in `0x00RRGGBB`-formaat voor directe presentatie via `softbuffer`), aangestuurd met het [`Color`](./math_and_color.md)- en [`Rect`](./math_and_color.md)-type.

---

## Basis-tekenfuncties

Alle tekenfuncties (behalve `clear`) ondersteunen automatisch **transparantie (alpha-blending)** wanneer `color.a < 255`:

| Methode | Beschrijving |
|---|---|
| `Canvas::new(width, height)` | Maakt een nieuw, los canvas aan (bijv. voor off-screen pixel-art rendering). |
| `canvas.clear(color)` | Vult het hele scherm met één effen [`Color`](./math_and_color.md). |
| `canvas.set_pixel(x, y, color)` | Tekent/blendt 1 pixel op `(x: isize, y: isize)`. Buiten de randen wordt veilig genegeerd. |
| `canvas.fill_rect(x, y, w, h, color)` | Tekent een gevulde rechthoek met `f32`-coördinaten. |
| `canvas.fill_bounds(rect, color)` | Tekent een gevulde [`Rect`](./math_and_color.md). |
| `canvas.stroke_rect(x, y, w, h, dikte, color)` | Tekent een kader naar binnen (zonder dubbele overlap in de hoeken bij transparantie). |
| `canvas.stroke_bounds(rect, dikte, color)` | Tekent een kader rondom een [`Rect`](./math_and_color.md). |

### Voorbeeld: Half-transparant HUD-paneel & gezondheidsbalk

```rust,no_run
use veyra::{Canvas, Color, Rect};

fn teken_hud(canvas: &mut Canvas, hp: f32, max_hp: f32) {
    let paneel = Rect::new(20.0, 20.0, 220.0, 36.0);

    // Donker paneel met lichte doorkijk (alpha = 210)
    canvas.fill_bounds(paneel, Color::hex(0x121C2D).with_alpha(210));
    canvas.stroke_bounds(paneel, 2.0, Color::hex(0x2B384F));

    // Gezondheidsbalk binnenin
    let ratio = (hp / max_hp).clamp(0.0, 1.0);
    canvas.fill_rect(30.0, 30.0, 200.0, 16.0, Color::hex(0x070D19));
    canvas.fill_rect(30.0, 30.0, 200.0 * ratio, 16.0, Color::hex(0x70F4DA));
}
```

---

## Patroon voor Pixel-Art Games (Off-screen virtueel canvas)

Voor een `16×16` pixel-art farming game teken je op een vast, klein virtueel `Canvas` (bijv. **`480×270`** = 30×17 tiles) en presenteer je dat met de ingebouwde methode **`virtueel.present_to(scherm, rand_kleur)`** naar het venster:

```rust,no_run
use veyra::{Canvas, Color};

let wereld = Canvas::new(480, 270);
let mut venster = Canvas::new(960, 540);
let viewport = wereld.present_to(&mut venster, Color::hex(0x080D17));
```

`present_to` gebruikt automatisch scherpe gehele schaalfactoren met gecentreerde *letterbox*-randen én geeft een `PixelViewport` terug waarmee je muiscoördinaten terugrekent. Zie **[2.5D Sprites & Pixel-Art Schaling](./sprites.md)** voor een compleet voorbeeld.

## Een tijdelijk tekengebied

`with_clip` snijdt het opgegeven gebied af op de huidige grenzen. Bij geneste aanroepen geldt de doorsnede. Na de closure geldt het vorige gebied weer. Ook `clear`, tekst, sprites, tegels en het presenteren naar dit canvas volgen de uitsnede. Rechtstreeks schrijven in `pixels` omzeilt de begrenzing. Gebruik voor de uitsnede canvaspixels.

```rust,no_run
use veyra::{Canvas, Color, Rect, Vec2};

let mut c = Canvas::new(200, 120);
c.with_clip(Rect::new(10., 10., 180., 100.), |paneel| {
    paneel.clear(Color::BLUE);
    paneel.with_clip(Rect::new(20., 30., 160., 60.), |lijst| {
        lijst.draw_text("Regel 1", Vec2::new(22., 26.), Color::WHITE);
    });
});
c.set_pixel(0, 0, Color::RED);
```
