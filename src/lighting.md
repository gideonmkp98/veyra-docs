# 2D-belichting en schaduwen

Teken eerst de wereld, pas daarna één keer per frame de belichting toe en teken tot slot de interface. Bewaar `Lighting2D` in je scène zodat de engine de lichtbuffer kan hergebruiken. Teken de wereld elk frame opnieuw, want `apply` past de kleuren op het canvas direct aan.

## Van dag naar avond

Je game bepaalt het tijdstip. Geef `ambient_between` een voortgang van 0 voor de eerste tint tot 1 voor de tweede tint. Waarden buiten dit bereik worden begrensd. Wit behoudt de oorspronkelijke kleuren en zwart maakt alles buiten het bereik van lampen donker. Voor omgevingslicht tellen alleen de RGB-kanalen.

```rust
use veyra::{Canvas, Color, Lighting2D};

let mut canvas = Canvas::new(320, 180);
let mut licht = Lighting2D::default();
let avond = Color::rgb(65, 105, 155);
let tint = Lighting2D::ambient_between(Color::WHITE, avond, 0.5);
canvas.clear(Color::WHITE);
licht.apply(&mut canvas, None, tint, &[], &[]);
assert_eq!(tint, Color::rgb(160, 180, 205));
```

## Een lamp naast een muur

Met `Some(&camera)` geef je de positie, straal en obstakels in wereldeenheden op. Gebruik bij `None` schermpixels. Ook een lamp buiten het scherm kan de zichtbare wereld verlichten. De engine beperkt het tekenen tot het actieve knipgebied van het canvas.

```rust
use veyra::{Camera2D, Canvas, Color, Lighting2D, PointLight, Rect, Vec2};

let mut canvas = Canvas::new(320, 180);
let camera = Camera2D::from_size(320, 180)
    .with_center(Vec2::new(500.0, 300.0));
let mut licht = Lighting2D::default();
let muur = Rect::new(510.0, 280.0, 8.0, 40.0);
let lamp = PointLight::new(
    Vec2::new(480.0, 300.0), 96.0, Color::rgba(255, 190, 100, 220),
);

canvas.clear(Color::rgb(150, 165, 140));
canvas.fill_bounds(camera.world_rect_to_screen(muur), Color::WHITE);
licht.apply(&mut canvas, Some(&camera), Color::rgb(45, 50, 80), &[lamp], &[muur]);
// De statusbalk blijft helder.
canvas.fill_rect(8.0, 8.0, 80.0, 4.0, Color::GREEN);
```

De alfa van een lamp bepaalt haar sterkte. De bijdrage neemt lineair af tot nul aan de rand. De engine telt per kleurkanaal alle bijdragen bij het omgevingslicht op tot maximaal 255 en vermenigvuldigt daarmee de kleur van de wereld. Zwarte delen blijven zwart. Teken een lichtgevende kern of vonken na de belichting als die zelf helder moeten blijven.

Een rechthoek blokkeert het directe licht op en achter de muur. Het omgevingslicht blijft daar zichtbaar. Plaats de lamp buiten de blokkerende rechthoeken. Geef een lege lijst door voor licht zonder schaduwen. De CPU controleert voor pixels binnen de lichtstraal welke obstakels het licht tegenhouden. Houd de straal en het aantal nabijgelegen obstakels daarom beperkt.
