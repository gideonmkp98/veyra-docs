# 2D-particles

Bewaar een `ParticleEmitter` in je game of scène. De emitter reserveert bij het aanmaken ruimte voor een vast aantal deeltjes. Met `burst` maak je er in één keer een aantal aan. De retourwaarde vertelt hoeveel er pasten. Standaard is de continue uitstoot uitgeschakeld.

## Vonken bij een botsing

Zet de emitter op het raakpunt en roep `burst` één keer aan per botsing. Bestaande deeltjes blijven hun eigen baan volgen als je de emitter verplaatst of de instellingen wijzigt.

```rust
use std::f32::consts::FRAC_PI_2;
use veyra::{Canvas, Color, ParticleConfig, ParticleEmitter, Vec2};

let mut vonken = ParticleEmitter::new(128, ParticleConfig {
    direction: -FRAC_PI_2,
    spread: FRAC_PI_2,
    speed: (40.0, 100.0),
    lifetime: (0.3, 0.8),
    acceleration: Vec2::DOWN * 180.0,
    start_color: Color::YELLOW,
    end_color: Color::RED.with_alpha(0),
    start_size: 4.0,
    end_size: 0.0,
    ..Default::default()
}).with_seed(42);

vonken.position = Vec2::new(160.0, 120.0);
assert_eq!(vonken.burst(24), 24);

// In Game::update gebruik je de dt van de game.
vonken.update(1.0 / 60.0);
// In Game::draw gebruik je het canvas van de game.
let mut canvas = Canvas::new(320, 180);
vonken.draw(&mut canvas, None);
```

De hoeken zijn in radialen. Nul wijst naar rechts en positieve hoeken draaien op het scherm met de klok mee. De totale openingshoek `spread` ligt symmetrisch rond `direction`. De standaardwaarde is een volledige cirkel. De emitter kiest per deeltje een snelheid in eenheden per seconde en een levensduur in seconden uit de opgegeven intervallen. Met dezelfde seed en dezelfde reeks aanroepen kun je een effect herhalen.

## Een doorlopend effect in de wereld

`rate` bepaalt hoeveel deeltjes er per seconde ontstaan. Roep `update(dt)` eenmaal per simulatiestap aan. De emitter onthoudt fracties tussen stappen en laat nieuwe deeltjes binnen de stap alvast bewegen vanaf hun geboortetijd. Bij ruimtegebrek vervallen overtollige deeltjes zonder wachtrij.

```rust
use veyra::{Camera2D, Canvas, ParticleConfig, ParticleEmitter, Vec2};

let mut bron = ParticleEmitter::new(64, ParticleConfig {
    rate: 20.0,
    ..Default::default()
});
bron.position = Vec2::new(500.0, 300.0);
let camera = Camera2D::from_size(320, 180).with_center(bron.position);
let mut canvas = Canvas::new(320, 180);

bron.update(0.25);
assert_eq!(bron.particles().len(), 5);
bron.draw(&mut canvas, Some(&camera));

bron.config.rate = 0.0;
bron.update(1.0);
assert!(bron.particles().is_empty());
```

Met `None` teken je in schermpixels. Met `Some(&camera)` schaalt de camera ook de zijde van elk vierkant mee. Grootte en RGBA-kleur verlopen lineair over de levensduur. Voor eigen sprites kun je over `bron.particles()` lopen en per deeltje `position`, `size()`, `color()` en `progress()` gebruiken.

Zet `rate` op nul om de bestaande deeltjes te laten uitdoven. Met `clear()` verwijder je ze direct en wis je de opgebouwde fractie. De instellingen blijven behouden.
