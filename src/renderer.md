# Sprites verzamelen en tekenen

Maak één `RenderQueue` per tekenlaag die je apart wilt sorteren. Bewaar de wachtrij in je game. Met `begin()` wis je de opdrachten van het vorige frame en behoud je de gereserveerde ruimte. De teruggegeven vector kun je doorgeven aan bestaande functies die sprites verzamelen.

Met `sorted()` sorteer je de opdrachten op oplopende diepte. Standaard is dat de y-positie. Bij gelijke diepte blijft de volgorde van toevoegen behouden. Dat is belangrijk als halfdoorzichtige sprites elkaar overlappen.

## Eén scène op twee doelen

In dit voorbeeld krijgt de speler een normaal beeld en een ingezoomd beeld van dezelfde sprite. De twee renderers lenen dezelfde gesorteerde lijst. Rust voorkomt dat je de wachtrij wijzigt terwijl een volgende tekenopdracht die lijst nog gebruikt.

```rust
use veyra::{
    AssetStore, Camera2D, Canvas, Color, RenderQueue, Renderer,
    SpriteDraw, SpriteView, Texture, Vec2,
};

let mut assets = AssetStore::default();
let id = assets.insert_texture(Texture {
    width: 1,
    height: 1,
    pixels: vec![Color::GREEN.to_argb_u32()],
});
let sprite = assets.full_sprite(id, (0, 0)).unwrap();
let mut queue = RenderQueue::new();
let mut scherm = Canvas::new(8, 8);
let mut detail = Canvas::new(8, 8);
let camera = Camera2D::from_size(8, 8).with_zoom(2.0);

// Herhaal dit gedeelte per frame.
scherm.clear(Color::BLACK);
detail.clear(Color::BLACK);
queue.begin();
queue.push(SpriteDraw::new(sprite, Vec2::new(3.0, 3.0)));
let lijst = queue.sorted();
scherm.render_sprites(&assets, lijst, SpriteView::Offset(Vec2::ZERO));
detail.render_sprites(&assets, lijst, SpriteView::Camera(&camera));

assert_eq!(scherm.pixels[3 * 8 + 3], Color::GREEN.to_rgb_u32());
assert_eq!(detail.pixels[2 * 8 + 2], Color::GREEN.to_rgb_u32());
```

## Coördinaten en volgorde

- `SpriteView::Offset(offset)` trekt de op hele pixels afgeronde offset af van de positie. Gebruik `Vec2::ZERO` voor schermcoördinaten.
- `SpriteView::Camera(&camera)` projecteert de wereld via [Camera2D](./camera.md), inclusief zoom. Geef de sprite dan zijn oorspronkelijke wereldpositie.
- `Renderer::render_sprites` tekent in de aangeleverde volgorde en laat de bestaande achtergrond staan. Geef rechtstreeks `&queue` door om de huidige volgorde te gebruiken. Na `sorted()` is de wachtrij zelf gesorteerd.

De trait ontvangt een gedeelde `AssetStore` en een slice met opdrachten. Elke opdracht verwijst via `Sprite` en `TextureId` naar de bijbehorende texture. Momenteel tekent `Canvas` op de CPU. De bestaande methoden `draw_sprites_sorted` en `draw_sprites_sorted_with_camera` blijven beschikbaar en gebruiken dezelfde sortering en renderer.

In Clover Crossing voegen de akker, de wereld en de speler hun opdrachten aan dezelfde wachtrij toe. De game tekent eerst de grond, daarna de gesorteerde sprites en tot slot de belichting, deeltjes en interface. De [CPU-benchmark](./render-benchmarks.md) gebruikt dezelfde wachtrij.
