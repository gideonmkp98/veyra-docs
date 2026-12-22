# Navigatie met A* en BFS

Gebruik `find_path` als je het doel kent en de goedkoopste route wilt.
Met `find_nearest` zoek je een bereikbaar doel in zo min mogelijk stappen.
Beide functies lenen een [Grid](./grid.md). Je kunt dus met dezelfde kaart
verschillende routes berekenen voor bijvoorbeeld een voetganger en een zwemmer.

Een `GridPos` is een paar `(kolom, rij)` van twee `usize`-waarden.
Een gevonden `GridPath` bevat in `cells` zowel de start als het doel.
Is de start al het doel, dan krijg je één cel en kost de route nul.
De route volgt uitsluitend horizontale en verticale buren. Bij een ongeldige
of geblokkeerde start of een onbereikbaar doel krijg je `None`.

## A* met verschillende loopkosten

De game geeft voor elke cel de kosten van het betreden terug als `u32`.
Nul blokkeert de cel. De start moet begaanbaar zijn en telt niet mee in
de totale kosten (`cost`, een `u64`). Houd de kosten tijdens één zoekopdracht
gelijk, want A* kan dezelfde cel meermaals opvragen.

```rust
use veyra::{Grid, Vec2, find_path};

let mut kaart = Grid::new(3, 2, 16.0, 1_u32);
kaart.set(1, 0, 9); // Modder
let start = kaart.world_to_cell(Vec2::new(8.0, 8.0)).unwrap();
let pad = find_path(&kaart, start, (2, 0), |_, &kosten| kosten).unwrap();
assert_eq!(pad.cells, [(0, 0), (0, 1), (1, 1), (2, 1), (2, 0)]);
assert_eq!(pad.cost, 4);

let (x, y) = pad.cells[1];
assert_eq!(kaart.cell_center(x, y), Vec2::new(8.0, 24.0));
```

In een game kun je met `pad.cells.iter().skip(1)` alle volgende cellen
aflopen. Controleer bij een bewegend obstakel of de route nog vrij is.
De game bepaalt hoeveel ruimte het personage nodig heeft.

## BFS om een doorgang te controleren

Elke stap kost één. BFS bezoekt bij gelijke afstand de buren in de volgorde
noord, oost, zuid, west. Hieronder testen we of er na plaatsing van een
kast nog een uitgang bereikbaar is. De kaart blijft ongewijzigd.

```rust
use veyra::{Grid, find_nearest};

let mut kamer = Grid::new(5, 1, 16.0, '.');
kamer.set(0, 0, 'U');
kamer.set(4, 0, 'U');
let kast = (1, 0);
let route = find_nearest(
    &kamer, (2, 0),
    |positie, &tegel| positie != kast && tegel != '#',
    |_, &tegel| tegel == 'U',
).unwrap();
assert_eq!(route.cells, [(2, 0), (3, 0), (4, 0)]);
assert_eq!(route.cost, 2);
```

## Meerdere startpunten en eenrichtingsverkeer

Bij `find_nearest_from` keurt de game de startcellen vooraf goed. Elke
geldige start telt als nul stappen en kan zelf een doel zijn. Dubbelen
en posities buiten het raster worden overgeslagen. Bij gelijke afstand
heeft de eerste start in de invoer voorrang. De stapfunctie ontvangt de
vorige en de volgende cel, zodat je de looprichting kunt beperken.

```rust
use veyra::{Grid, find_nearest_from};

let gang = Grid::new(5, 1, 8.0, ());
let route = find_nearest_from(
    &gang, [(0, 0), (3, 0)],
    |van, naar| naar.0 > van.0,
    |cel| cel == (4, 0),
).unwrap();
assert_eq!(route.cells, [(3, 0), (4, 0)]);
```

Het Q-spoor van Clover Crossing gebruikt deze variant. De speler kan tussen
rasterpunten staan. De game controleert eerst welke nabije punten vrij
bereikbaar zijn en controleert ook het laatste stukje naar het exacte doel.
