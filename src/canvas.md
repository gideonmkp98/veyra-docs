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

Voor een `16×16` pixel-art farming game teken je vaak op een vaste lage resolutie (bijv. **`480×270`** = 30×17 tiles) en schaal je dat scherp met *nearest-neighbor* op naar het echte venster (bijv. `1440×810` = exact `3×`), inclusief zwarte randen (*letterboxing*):

```rust
use veyra::{Canvas, Color};

pub fn present_pixel_art(virtueel: &Canvas, scherm: &mut Canvas) {
    scherm.clear(Color::hex(0x080D17));

    let schaal = (scherm.width / virtueel.width)
        .min(scherm.height / virtueel.height)
        .max(1);

    let doel_w = (virtueel.width * schaal).min(scherm.width);
    let doel_h = (virtueel.height * schaal).min(scherm.height);
    let left = (scherm.width - doel_w) / 2;
    let top = (scherm.height - doel_h) / 2;

    for y in 0..doel_h {
        let bron_rij = (y * virtueel.height / doel_h) * virtueel.width;
        let doel_rij = (top + y) * scherm.width + left;
        for x in 0..doel_w {
            let bron_x = x * virtueel.width / doel_w;
            scherm.pixels[doel_rij + x] = virtueel.pixels[bron_rij + bron_x];
        }
    }
}
```
