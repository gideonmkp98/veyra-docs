# Canvas & Tekenen

De `Canvas`-struct in `veyra::canvas` is het hart van de software-renderer: een platte 2D-pixelbuffer in het werkgeheugen (`Vec<u32>`).

---

## Kleurformaat (`0x00RRGGBB`)

Elke pixel is een `u32` in hexadecimaal RGB-formaat:

| Kleur | Hex-waarde | Uitleg |
|---|---|---|
| Zwart | `0x000000` | Rood = `00`, Groen = `00`, Blauw = `00` |
| Wit | `0xFFFFFF` | Rood = `FF`, Groen = `FF`, Blauw = `FF` |
| Helder rood | `0xFF0000` | Alleen rood kanaal aan |
| Veyra cyaan | `0x70F4DA` | Zacht neon-cyaan |
| Donkerblauw | `0x101727` | Fijne achtergrondkleur |

Handige hulpfunctie als je losse `r, g, b` (`u8`) waarden wilt combineren:

```rust
const fn rgb(r: u8, g: u8, b: u8) -> u32 {
    ((r as u32) << 16) | ((g as u32) << 8) | (b as u32)
}
```

---

## Basis-tekenfuncties

| Methode | Beschrijving |
|---|---|
| `Canvas::new(width, height)` | Maakt een nieuw, los canvas aan (bijv. voor off-screen pixel-art rendering). |
| `canvas.clear(color)` | Vult het hele scherm met één effen kleur. |
| `canvas.set_pixel(x, y, color)` | Tekent 1 pixel op `(x: isize, y: isize)`. Buiten de randen wordt veilig genegeerd. |
| `canvas.fill_rect(x, y, w, h, color)` | Tekent een gevulde rechthoek met `f32`-coördinaten. |
| `canvas.stroke_rect(x, y, w, h, dikte, color)` | Tekent een kader (naar binnen vanaf de buitenmaat `w × h`). |

### Voorbeeld: Gezondheidsbalk & paneel tekenen

```rust
use veyra::Canvas;

fn teken_hud(canvas: &mut Canvas, hp: f32, max_hp: f32) {
    // Paneel met rand
    canvas.fill_rect(20.0, 20.0, 220.0, 36.0, 0x121C2D);
    canvas.stroke_rect(20.0, 20.0, 220.0, 36.0, 2.0, 0x2B384F);

    // Gezondheidsbalk binnenin
    let ratio = (hp / max_hp).clamp(0.0, 1.0);
    let balk_breedte = 200.0 * ratio;
    canvas.fill_rect(30.0, 30.0, 200.0, 16.0, 0x070D19);
    canvas.fill_rect(30.0, 30.0, balk_breedte, 16.0, 0x70F4DA);
}
```

---

## Patroon voor Pixel-Art Games (Off-screen virtueel canvas)

Voor een `16×16` pixel-art farming game wil je vaak op een vaste lage resolutie tekenen (bijv. **`480×270`** = 30×17 tiles) en dat scherp met *nearest-neighbor* opschalen naar het echte venster (bijv. `1440×810` = exact `3×`), inclusief zwarte randen (*letterboxing*) als het venster een andere verhouding krijgt:

```rust
use veyra::Canvas;

pub fn present_pixel_art(virtueel: &Canvas, scherm: &mut Canvas) {
    scherm.clear(0x080D17);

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

> **Waarom directe slice-indexering hier zo snel is:** Door per rij `bron_rij` en `doel_rij` vooraf uit te rekenen schaalt zelfs een `1920×1080` venster moeiteloos op 60+ FPS.
