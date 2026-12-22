# 2D Raster (`grid.rs`)

De module `veyra::grid` biedt een generieke `Grid<T>`: een cache-vriendelijk 2D-raster in één aaneengesloten `Vec<T>` met wereld-naar-vakje omrekening, zichtbaarheidsselectie (`overlapping_region`) en veilige buur-iteratie (`neighbors_4`).

---

## Waarom een generiek `Grid<T>`?

Omdat `Grid<T>` geen genrespecifieke tegeltypes afdwingt, gebruik je hetzelfde fundament door je hele game heen:
- **`Grid<Option<Sprite>>`** voor tilemaps en vloer-/muurlagen.
- **`Grid<bool>` of `Grid<u8>`** voor loopbaarheid, muren en pathfinding-kosten.
- **`Grid<Option<Meubel>>` of `Grid<Gewas>`** voor kamerinrichting, kantoren, puzzelborden of akkers.

Bovendien ondersteunt `Grid<T>` een optionele **`origin: Vec2`** (standaard `(0.0, 0.0)`), zodat je naast een volledige wereldkaart ook een kleiner sub-grid midden in een kamer of op een specifiek stuk land kunt plaatsen.

---

## 1. Een wereld- of kamer-grid opbouwen

```rust,no_run
use veyra::{Camera2D, Grid, Vec2};

#[derive(Clone, Copy, PartialEq, Debug)]
enum Vloer {
    Gras,
    Pad,
    Water,
}

// 1. Maak een 60x40 kaart van 16x16 pixels, standaard gevuld met Gras
let mut wereld = Grid::new(60, 40, 16.0, Vloer::Gras);

// 2. Schilder rechthoekige gebieden in (wordt automatisch veilig geclampt aan de rand)
wereld.fill_region(10, 18, 40, 3, Vloer::Pad);
wereld.fill_region(42, 12, 10, 8, Vloer::Water);

// 3. Koppel de wereldgrens (960 x 640) direct aan je Camera2D
let camera = Camera2D::from_size(480, 320).with_bounds(wereld.world_bounds());
```

*(Heb je cellen die géén `Clone` implementeren? Gebruik dan `Grid::from_fn(cols, rows, tile_size, |col, row| ...)` of `Grid::from_default(...)`.)*

---

## 2. Wereldposities, muis-kliks en buren

```rust,no_run
use veyra::{Grid, Vec2};

let mut akker = Grid::new(8, 5, 16.0, false).with_origin(Vec2::new(256.0, 192.0));

// Muispositie in de wereld (bijv. uit camera.window_to_world(...)) omzetten naar (col, row)
let klik_wereld = Vec2::new(275.0, 212.0);
if let Some((col, row)) = akker.world_to_cell(klik_wereld) {
    akker.set(col, row, true);

    // Omdat neighbors_4 geen borrow op &akker vasthoudt (+ use<T>),
    // kun je akker binnen dezelfde loop gewoon aanpassen:
    for (nc, nr) in akker.neighbors_4(col, row) {
        akker.set(nc, nr, true);
    }
}
```

---

## 3. Zichtbare cellen opvragen (`overlapping_region`)

Voor grote kaarten wil je alleen de tegels verwerken die de camera of een hitbox daadwerkelijk raken. `overlapping_region(rect)` geeft een geclampte `Region { x, y, width, height }` in cel-coördinaten terug (of `None` als de rechthoek buiten het grid valt):

```rust,no_run
use veyra::{Camera2D, Canvas, Color, Grid};

fn teken_zichtbare_cellen(grid: &Grid<bool>, cam: &Camera2D, canvas: &mut Canvas) {
    let Some(regio) = grid.overlapping_region(cam.visible_rect()) else {
        return;
    };

    for row in regio.y..regio.y + regio.height {
        for col in regio.x..regio.x + regio.width {
            if grid.get(col, row) == Some(&true) {
                let scherm_rect = cam.world_rect_to_screen(grid.cell_rect(col, row));
                canvas.fill_bounds(scherm_rect, Color::GREEN);
            }
        }
    }
}
```

---

## Overzicht van de API

| Type / Methode | Beschrijving |
|---|---|
| `Grid::new(cols, rows, tile_size, waarde)` | Vult een `cols × rows` grid met `waarde` (`T: Clone`). |
| `Grid::from_fn(cols, rows, tile_size, init)` | Bouwt een grid per `(col, row)` via een closure (vereist géén `Clone`). |
| `Grid::from_default(cols, rows, tile_size)` | Vult een grid met `T::default()`. |
| `grid.with_origin(pos)` / `set_origin(pos)` | Verschuift de wereld-oorsprong van het grid (standaard `(0, 0)`). |
| `grid.get(col, row)` / `get_mut(col, row)` | Veilige toegang tot een cel (`Option<&T>` / `Option<&mut T>`). |
| `grid.set(col, row, waarde)` | Schrijft `waarde` naar `(col, row)` en geeft `false` buiten het bereik. |
| `grid.fill(waarde)` / `fill_region(c, r, w, h, w)` | Vult het hele grid of een geclampt rechthoekig gebied (`T: Clone`). |
| `grid.iter_cells()` | Itereert over alle cellen als `(col, row, &T)`. |
| `grid.world_size()` / `world_bounds()` | Totale afmeting (`Vec2`) en wereldrechthoek (`Rect`) van het grid. |
| `grid.cell_top_left(c, r)` / `cell_center(c, r)` | Linkerbovenhoek of middelpunt van cel `(c, r)` in wereldcoördinaten. |
| `grid.cell_rect(c, r)` | De `Rect` van cel `(c, r)` in wereldcoördinaten. |
| `grid.world_to_cell(pos)` / `get_at_world(pos)` | Vertaalt een wereldpositie naar `Option<(usize, usize)>` of `Option<&T>`. |
| `grid.overlapping_region(rect)` | Geeft het vakjesbereik (`Option<Region>`) dat overlapt met `rect`. |
| `grid.neighbors_4(col, row)` | Geeft de geldige directe buren (Noord, Oost, Zuid, West) terug zonder borrow op `&self`. |

Ook bij extreme coördinaten controleren de toegangsmethoden eerst de grenzen.

```rust,no_run
let mut grid = veyra::Grid::new(2, 2, 16.0, 0);
assert_eq!(grid.get(0, usize::MAX), None);
assert!(!grid.set(usize::MAX, 0, 1));
```

## Cellen doorzoeken

`iter_region` begrenst de regio tot het raster. `iter_cells_mut` geeft iedere cel precies één keer mutabel door. `find_cell` zoekt rij voor rij. `neighbors_8` levert de aangrenzende cellen inclusief diagonalen. `cells_in_radius` gebruikt de afstand tot het celmidden in wereldcoördinaten, ook bij een verschoven oorsprong.

```rust,no_run
use veyra::{Grid, Region, Vec2};

let mut grid = Grid::new(4, 4, 8., false).with_origin(Vec2::new(-8., -8.));
for (x, y, cel) in grid.iter_cells_mut() {
    *cel = x == y;
}
assert_eq!(grid.find_cell(|cel| *cel), Some((0, 0)));
assert_eq!(grid.neighbors_8(0, 0).count(), 3);
assert_eq!(grid.iter_region(Region::new(3, 3, 2, 2)).count(), 1);
assert_eq!(grid.cells_in_radius(Vec2::new(-4., -4.), 0.).count(), 1);
```
