# Math & Color

De modules `veyra::color` en `veyra::math` vormen de gedeelde bouwstenen voor kleuren, transparantie, vectoren, rechthoeken en collision-checks door de hele engine heen.

---

## 1. `Color` (`veyra::Color`)

Elke tekenfunctie op [`Canvas`](./canvas.md) werkt met `Color` (`r`, `g`, `b`, `a` als `u8`, totaal 4 bytes). Alle constructors zijn `const fn`, dus je kunt kleurenpaletten gewoon als `const` bovenin je bestanden definiëren zonder runtime-kosten.

### Aanmaken van kleuren

```rust,no_run
use veyra::Color;

const ACHTERGROND: Color = Color::hex(0x101727);        // 24-bit RGB (alpha = 255)
const OVERLAY: Color     = Color::hex_rgba(0x000000A0); // 32-bit RGBA met alpha
const WATER: Color       = Color::rgba(64, 164, 223, 180);
const GRAS: Color        = Color::rgb(119, 173, 101);
const WIT: Color         = Color::WHITE;
```

**Standaardconstanten:** `Color::TRANSPARENT`, `BLACK`, `WHITE`, `RED`, `GREEN`, `BLUE`, `YELLOW`, `CYAN`, `MAGENTA`.

### Handige kleurmethodes
- **`color.with_alpha(128)`** — Geeft dezelfde kleur terug met een nieuwe doorzichtigheid (`0` = onzichtbaar, `255` = volledig dekkend).
- **`color.scale_rgb(factor)`** — Maakt een kleur lichter (`> 1.0`) of donkerder (`< 1.0`) met automatische begrenzing op `0..=255` en behoud van `a`.
- **`color.blend_over_rgb(dst_u32)`** — Snelle integer straight-alpha blending op een achtergrondpixel (`0x00RRGGBB`).

---

## 2. `Vec2` (`veyra::Vec2`)

2D-vector (`x: f32, y: f32`) voor posities, richtingen en snelheden, inclusief echte reken-operatoren (`+`, `-`, `*`, `/`, `+=`, `-=`, `*=`):

| Constante / Methode | Beschrijving |
|---|---|
| `Vec2::ZERO` / `Vec2::ONE` | `(0.0, 0.0)` en `(1.0, 1.0)` |
| `Vec2::UP`, `DOWN`, `LEFT`, `RIGHT` | Schermrichtingen (`UP = (0.0, -1.0)`) |
| `Vec2::new(x, y)` / `Vec2::splat(v)` | Maakt `(x, y)` of `(v, v)` |
| `v.length()` / `v.length_squared()` | Lengte van de vector |
| `v.normalized()` | Eenheidsvector met lengte `1.0` (geeft veilig `Vec2::ZERO` bij lengte `0`) |
| `v.distance_to(other)` | Afstand tussen twee punten |
| `v.lerp(target, t)` | Lineaire interpolatie tussen twee posities |
| `v.clamp(min, max)` | Begrenst zowel `x` als `y` binnen twee hoekpunten |
| `v.floor()` / `v.round()` | Rondt beide assen af voor pixel-uitlijning |

---

## 3. `Rect` & `Region`

- **`Rect { x, y, w, h: f32 }`**: Rechthoek in wereld- of schermruimte (UI-knoppen, speler-hitboxes, camera-grenzen).
  - `Rect::new(x, y, w, h)`, `Rect::from_pos_size(pos, size)`, `Rect::centered(center, size)`
  - `rect.contains(point: Vec2) -> bool` (ideaal voor muisklik op een knop!)
  - `rect.intersects(other: Rect) -> bool` (AABB collision-check tussen twee objecten!)
- **`Region { x, y, width, height: usize }`**: Exacte pixel-uitsnede in een spritesheet of tileset (`Region::new(16, 0, 16, 16)`).

---

## Compleet voorbeeld: Beweging, AABB-collision en transparante highlight

```rust,no_run
use veyra::{
    Canvas, Color, Game, Input, InputMap, Key, Rect, Vec2, WindowConfig, run_game,
};

#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
enum Actie {
    Links,
    Rechts,
    Omhoog,
    Omlaag,
}

struct CollisionDemo {
    controls: InputMap<Actie>,
    speler_pos: Vec2,
    rots: Rect,
}

impl CollisionDemo {
    fn new() -> Self {
        let mut controls = InputMap::new();
        controls
            .bind(Actie::Links, Key::A)
            .bind(Actie::Rechts, Key::D)
            .bind(Actie::Omhoog, Key::W)
            .bind(Actie::Omlaag, Key::S);

        Self {
            controls,
            speler_pos: Vec2::new(200.0, 200.0),
            rots: Rect::new(360.0, 180.0, 80.0, 80.0),
        }
    }
}

impl Game for CollisionDemo {
    fn update(&mut self, dt: f32, input: &Input) {
        let richting = self.controls.axis_vec2(
            input,
            Actie::Links,
            Actie::Rechts,
            Actie::Omhoog,
            Actie::Omlaag,
        );
        let stap = richting * 220.0 * dt;

        // Probeer X en Y apart zodat je langs obstakels kunt glijden
        let volgende_x = Vec2::new(self.speler_pos.x + stap.x, self.speler_pos.y);
        if !Rect::centered(volgende_x, Vec2::splat(32.0)).intersects(self.rots) {
            self.speler_pos.x = volgende_x.x;
        }

        let volgende_y = Vec2::new(self.speler_pos.x, self.speler_pos.y + stap.y);
        if !Rect::centered(volgende_y, Vec2::splat(32.0)).intersects(self.rots) {
            self.speler_pos.y = volgende_y.y;
        }
    }

    fn draw(&mut self, canvas: &mut Canvas) {
        canvas.clear(Color::hex(0x101727));

        // Obstakel
        canvas.fill_bounds(self.rots, Color::hex(0x4C635B));
        canvas.stroke_bounds(self.rots, 2.0, Color::WHITE.with_alpha(120));

        // Speler met zachte transparante schaduw eronder
        let schaduw = Rect::centered(self.speler_pos + Vec2::new(0.0, 14.0), Vec2::new(28.0, 10.0));
        canvas.fill_bounds(schaduw, Color::BLACK.with_alpha(110));

        let speler = Rect::centered(self.speler_pos, Vec2::splat(32.0));
        canvas.fill_bounds(speler, Color::hex(0x70F4DA));
    }
}

fn main() {
    run_game(WindowConfig::new("Math & Color Demo", 800, 500), CollisionDemo::new());
}
```
