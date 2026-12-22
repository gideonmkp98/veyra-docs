# Botsingen & Interactie (`collision.rs`)

De module `veyra::collision` verzorgt 2D/2.5D botsingsdetectie, soepele *move-and-slide*-beweging langs muren, meubels en solide [`Grid`](./grid.md)-tegels, zichtlijn-raycasts en interactie-/triggerzones voor deuren, objecten en NPC's.

---

## Wat zit er in `collision.rs`?

- **Soepele *Move-and-Slide* (`move_and_slide` & `move_and_slide_grid`):** Lost X- en Y-beweging afzonderlijk op met een subtiele skin-marge (`0.001px`), zodat personages bij schuin lopen vloeiend langs muren en bureaus glijden zonder vast te haken op `f32`-afrondingen.
- **Geen *tunneling* door dunne obstakels:** Elke as controleert de volledige geveegde bewegingsstrook (*swept corridor*), waardoor een speler zelfs tijdens een frame-drop nooit dwars door een dun hekje van `2px` of `5px` schiet.
- **Plaatsings- & Vormhelpers (`Circle`, `aabb_overlap`, `is_rect_free`, `is_grid_rect_free`):** Ideaal voor meubels plaatsen, explosie-/aura-cirkels en objecten uit elkaar duwen.
- **Raycasts & Zichtlijnen (`raycast_rect`, `raycast_obstacles`, `segment_hits_any`):** Voor projectielen en AI-zichtlijnen (*"ziet de bewaker of zombie de speler achter de muur?"*).
- **Triggers & Slimme Interactie (`TriggerZone<Id>`, `overlapping_triggers`, `nearest_interactable`):** Meet afstand tot het **dichtstbijzijnde punt** op een object (zodat brede balies, bedden en dubbele deuren over hun hele breedte werken) en houdt optioneel rekening met de kijkrichting (`facing`) van de speler.

---

## 1. Speler laten bewegen en glijden langs muren & meubels

Combineer een logisch terrein-[`Grid`](./grid.md) (bijv. water of muren) met vrij geplaatste `Rect`-obstakels (zoals bureaus, kasten of bomen):

```rust,no_run
use veyra::{Grid, Rect, Vec2, move_and_slide_grid};

#[derive(Clone, Copy, PartialEq)]
enum Cel {
    Vloer,
    Water,
}

let mut kaart = Grid::new(40, 30, 16.0, Cel::Vloer);
kaart.fill_region(20, 10, 6, 6, Cel::Water);

// Vrije obstakels in wereldcoördinaten (bijv. een bureau en een kast)
let meubels = [
    Rect::new(120.0, 96.0, 48.0, 22.0),
    Rect::new(200.0, 80.0, 24.0, 20.0),
];

// Voeten-hitbox van de speler (bijv. 12x8 pixels rond de enkels voor 2.5D diepte)
let speler_hitbox = Rect::new(110.0, 100.0, 12.0, 8.0);
let gewenste_stap = Vec2::new(16.0, 12.0); // Schuin naar rechtsonder tegen het bureau

let resultaat = move_and_slide_grid(
    speler_hitbox,
    gewenste_stap,
    &meubels,
    &kaart,
    |&cel| cel == Cel::Water,
    Some(kaart.world_bounds()),
);

// X botst tegen het bureau, maar Y glijdt vloeiend naar beneden!
assert!(resultaat.hit_x);
assert!(!resultaat.hit_y);
let nieuwe_hitbox = resultaat.rect;
```

*(Heb je alleen losse `Rect`-obstakels zonder `Grid`? Gebruik dan het kortere `move_and_slide(hitbox, delta, &meubels, world_bounds)`.)*

---

## 2. Objecten, deuren en NPC's activeren (`TriggerZone`)

Met `TriggerZone<Id>` koppel je je eigen enum of ID (`Copy`) aan een rechthoek in de wereld:

```rust,no_run
use veyra::{Rect, TriggerZone, Vec2, nearest_interactable, overlapping_triggers};

#[derive(Clone, Copy, Debug, PartialEq, Eq)]
enum Interactie {
    GebruikPc,
    OpenKast,
    DeurNaarWinkel,
}

let zones = [
    TriggerZone::new(Interactie::GebruikPc, Rect::new(120.0, 96.0, 48.0, 22.0)),
    TriggerZone::new(Interactie::OpenKast, Rect::new(128.0, 148.0, 24.0, 16.0)),
    TriggerZone::new(Interactie::DeurNaarWinkel, Rect::new(240.0, 16.0, 32.0, 12.0)),
];

// 1. Actieve "Druk op E"-interactie binnen 24px in de kijkrichting van de speler:
let speler_voeten = Vec2::new(136.0, 130.0);
let kijkrichting = Some(Vec2::UP);

if let Some(actie) = nearest_interactable(speler_voeten, 24.0, kijkrichting, &zones) {
    // Geeft Interactie::GebruikPc terug omdat de speler omhoog naar het bureau kijkt!
    assert_eq!(actie, Interactie::GebruikPc);
}

// 2. Stap-triggers (zoals deurdrempels of drukplaten):
let speler_box = Rect::new(248.0, 18.0, 12.0, 8.0);
for trigger in overlapping_triggers(speler_box, &zones) {
    if trigger.id == Interactie::DeurNaarWinkel {
        // Wissel naar de winkel-scène!
    }
}
```

---

## 3. Zichtlijnen, Raycasts & Meubels plaatsen

```rust,no_run
use veyra::{Rect, Vec2, is_rect_free, raycast_obstacles, segment_hits_any};

let muren = [Rect::new(80.0, 0.0, 16.0, 120.0)];

// 1. Mag de speler hier een nieuw bureau van 32x16 neerzetten?
let nieuw_bureau = Rect::new(32.0, 32.0, 32.0, 16.0);
if is_rect_free(nieuw_bureau, &muren, Some(Rect::new(0.0, 0.0, 320.0, 240.0))) {
    // Plek is helemaal vrij en binnen de kamer!
}

// 2. Zichtlijn-check tussen NPC en speler:
let heeft_vrij_zicht = !segment_hits_any(Vec2::new(20.0, 40.0), Vec2::new(140.0, 40.0), &muren);
assert!(!heeft_vrij_zicht);

// 3. Exacte inslagpositie + normaalvector opvragen (bijv. voor kogel of laser):
if let Some((_muur_idx, hit)) = raycast_obstacles(Vec2::new(20.0, 40.0), Vec2::RIGHT, 200.0, &muren) {
    // hit.point == (80.0, 40.0), hit.normal == (-1.0, 0.0), hit.distance == 60.0
}
```

---

## Overzicht van de API

| Type / Methode | Beschrijving |
|---|---|
| `move_and_slide(box, delta, obstacles, bounds)` | Beweegt `box` met `delta` en glijdt soepel langs `&[Rect]` en `bounds`. |
| `move_and_slide_grid(box, delta, obs, &grid, solid, bounds)` | Zelfde als `move_and_slide`, inclusief solide cellen uit een `Grid<T>`. |
| `MoveResult` | Bevat `rect` (nieuwe hitbox), `applied` (`Vec2`), `hit_x`, `hit_y` en `.collided()`. |
| `is_rect_free(rect, obstacles, bounds)` | Controleert of `rect` geen enkel obstakel raakt en binnen `bounds` past. |
| `is_grid_rect_free(rect, &grid, is_solid)` | Controleert of `rect` geen enkele solide cel in `grid` overlapt. |
| `aabb_overlap(a, b)` | Geeft de kortste scheidingsvector (`Option<Vec2>`) om `a` uit `b` te duwen. |
| `Circle::new(center, radius)` | Cirkel met `.contains(p)`, `.intersects_circle(c)` en `.intersects_rect(r)`. |
| `raycast_rect(origin, dir, max_dist, rect)` | Schiet een straal op één `Rect` en geeft `Option<RaycastHit>` (`point`, `normal`, `distance`). |
| `raycast_obstacles(origin, dir, max_dist, obs)` | Vindt de dichtstbijzijnde treffer (`Option<(usize, RaycastHit)>`) in een lijst obstakels. |
| `segment_hits_any(from, to, obstacles)` | Snelle zichtlijn-check (`true` als een obstakel het lijnstuk tussen `from` en `to` blokkeert). |
| `TriggerZone::new(id, bounds)` | Koppelt een eigen `id` aan een wereld-`Rect`. |
| `overlapping_triggers(actor, triggers)` | Itereert over alle `TriggerZone`s waar `actor` momenteel in staat. |
| `nearest_interactable(pos, radius, facing, triggers)` | Kiest het beste interactie-doel binnen `radius` (met optionele kijkrichting `facing`). |

## Botsingsvormen en stralen controleren

Gebruik de camera waarmee je de wereld tekent. De lijnen zijn één canvaspixel breed. `debug_ray` verwacht twee wereldposities. Gebruik bij een treffer het snijpunt als eindpositie.

```rust,no_run
use veyra::{Camera2D, Canvas, Circle, Color, Grid, Rect, Vec2, raycast_rect};

let mut canvas = Canvas::new(320, 180);
let cam = Camera2D::from_size(320, 180).with_zoom(2.);
let muur = Rect::new(150., 80., 16., 32.);
let start = Vec2::new(110., 90.);
canvas.debug_grid(&cam, &Grid::new(20, 12, 16., ()), Color::BLUE);
canvas.debug_rect(&cam, muur, Color::RED);
canvas.debug_circle(&cam, Circle::new(start, 5.), Color::WHITE);
if let Some(hit) = raycast_rect(start, Vec2::new(1., 0.), 100., muur) {
    canvas.debug_ray(&cam, start, hit.point, Color::YELLOW);
}
```
