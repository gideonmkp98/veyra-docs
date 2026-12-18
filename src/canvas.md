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

```rust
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

```rust
use veyra::{Canvas, Color};

// In je Game::draw(&mut self, window_canvas: &mut Canvas):
let viewport = self.virtueel_canvas.present_to(window_canvas, Color::hex(0x080D17));
```

`present_to` gebruikt automatisch scherpe gehele schaalfactoren met gecentreerde *letterbox*-randen én geeft een `PixelViewport` terug waarmee je muiscoördinaten terugrekent. Zie **[2.5D Sprites & Pixel-Art Schaling](./sprites.md)** voor een compleet voorbeeld.
