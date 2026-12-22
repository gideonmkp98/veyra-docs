# Sprite-animaties (`animation.rs`)

De module `veyra::animation` verzorgt tijdgebaseerde sprite-animaties: van herhalende loop-animaties (wandelen, idle, water) tot eenmalige acties (zoals een zwaai met een pikhouweel of zwaard).

---

## Ontwerp: Gedeelde `Animation` vs. eigen `Animator`

Veyra splitst een animatie bewust in twee kleine onderdelen:

1. **`Animation` (de gedeelde clip in je catalogus):**
   Bewaart de lijst met `Sprite`-frames, de afspeelsnelheid in `fps` en het afspeelgedrag (`PlaybackMode::Loop` of `PlaybackMode::Once`). Je maakt elke clip één keer aan bij het opstarten.
2. **`Animator` (de afspeelstatus per object, `Copy`):**
   Bewaart per speler, NPC of vijand alleen de verstreken tijd (`elapsed`), snelheidsfactor (`speed`, standaard `1.0`) en `paused`. Omdat `Animator` **géén referentie (`&Animation`)** vasthoudt, krijg je nooit lifetime-conflicten in je `Game`-struct en kunnen tientallen vijanden probleemloos dezelfde `Animation` delen.

---

## 1. Animatie-clips laden vanuit een `Atlas`

Met `AssetStore::load_atlas` en `Atlas::row` laad en snijd je een animatiestrip in een paar regels:

```rust,no_run
use veyra::{Animation, AssetStore};

let mut store = AssetStore::new("sprites");

// 1. Herhalende loop-animatie (standaard PlaybackMode::Loop, 9 FPS)
let walk_atlas = store.load_atlas("Character/walk_down.png", (32, 32), (16, 28))?;
let walk_down = Animation::new(walk_atlas.row(&store, 0, 6)?, 9.0)?;

// 2. Eenmalige actie-animatie (PlaybackMode::Once, blijft op het laatste frame staan)
let swing_atlas = store.load_atlas("Character/pickaxe_down.png", (48, 48), (24, 36))?;
let pickaxe_swing = Animation::once(swing_atlas.row(&store, 0, 4)?, 12.0)?;
# Ok::<(), String>(())
```

---

## 2. Afspelen in `update` en `draw`

Geef elk bewegend personage een eigen `Animator`. Verhoog die elke frame met `dt` (zodat een animatie bij 30 FPS en 144 FPS exact even snel loopt) en vraag tijdens het tekenen het huidige `Sprite`-frame op:

```rust,no_run
use veyra::{Animation, Animator, AssetStore, Canvas, Color, Game, Input, Key, Vec2};

struct Speler {
    pos: Vec2,
    loop_anim: Animator,
    hak_anim: Animator,
    is_aan_het_hakken: bool,
}

struct MijnGame {
    store: AssetStore,
    walk_clip: Animation,
    swing_clip: Animation,
    speler: Speler,
}

impl Game for MijnGame {
    fn update(&mut self, dt: f32, input: &Input) {
        // Start een eenmalige hak-beweging met Spatie
        if input.is_key_just_pressed(Key::Space) && !self.speler.is_aan_het_hakken {
            self.speler.is_aan_het_hakken = true;
            self.speler.hak_anim.restart();
        }

        if self.speler.is_aan_het_hakken {
            self.speler.hak_anim.update(dt);

            // Zodra alle frames van PlaybackMode::Once geweest zijn: actie afronden!
            if self.speler.hak_anim.is_finished(&self.swing_clip) {
                self.speler.is_aan_het_hakken = false;
            }
            return;
        }

        // Normaal lopen: update de loop-animator alleen tijdens beweging
        let loopt = input.is_key_down(Key::D);
        if loopt {
            self.speler.pos.x += 80.0 * dt;
            self.speler.loop_anim.update(dt);
        } else {
            self.speler.loop_anim.reset();
        }
    }

    fn draw(&mut self, canvas: &mut Canvas) {
        canvas.clear(Color::rgb(28, 36, 32));

        let frame = if self.speler.is_aan_het_hakken {
            self.speler.hak_anim.sprite(&self.swing_clip)
        } else {
            self.speler.loop_anim.sprite(&self.walk_clip)
        };

        canvas.draw_sprite(&self.store, frame, self.speler.pos, false);
    }
}
```

> **Direct samplen zonder `Animator`:** Heb je voor omgevingsanimaties (zoals kabbelend water of fakkels) één globale wereldklok `world_time: f32`? Dan kun je zonder losse `Animator` direct `water_clip.sample(self.world_time)` aanroepen.

---

## Overzicht van de API

| Type / Methode | Beschrijving |
|---|---|
| `PlaybackMode::Loop` / `Once` | Herhaalt eindeloos (`Loop`, standaard) of stopt op het laatste frame (`Once`). |
| `Animation::new(frames, fps)` | Maakt een gecontroleerde loop-animatie (`frames` niet leeg, `fps > 0.0`). |
| `Animation::once(frames, fps)` | Maakt een eenmalige animatie (`PlaybackMode::Once`). |
| `anim.with_mode(mode)` | Past de `PlaybackMode` aan via builder-stijl. |
| `anim.duration()` | Totale duur van één volledige cyclus in seconden (`len / fps`). |
| `anim.sample(elapsed)` | Geeft het `Sprite`-frame op tijdstip `elapsed` (in seconden). |
| `anim.frame_index(elapsed)` | Geeft de huidige frame-index (`0..len`). |
| `anim.is_finished(elapsed)` | `true` wanneer een `Once`-animatie haar volledige duur heeft doorlopen. |
| `Animator::new()` | Nieuwe afspeelstatus op `0.0s`, `speed = 1.0`, niet gepauzeerd (`Default`). |
| `animator.with_speed(factor)` | Stelt een afspeelsnelheidsfactor in (bijv. `1.5` voor sprinten). |
| `animator.update(dt)` | Verhoogt `elapsed` met `dt * speed` (tenzij gepauzeerd). |
| `animator.sprite(&anim)` | Haalt het huidige `Sprite`-frame uit `anim` op. |
| `animator.is_finished(&anim)` | Controleert of een `Once`-clip klaar is met afspelen. |
| `animator.pause()` / `resume()` | Pauzeert of hervat het bijwerken van `elapsed`. |
| `animator.reset()` / `restart()` | Zet `elapsed` terug naar `0.0` (`restart` haalt ook een pauze weg). |

## Clips wisselen en gebeurtenissen verwerken

Bewaar de naam of enum van de actieve clip in de game. `switch` herstart alleen bij een andere waarde. Deel de clip via een referentie tussen spelers. Gebruik per stap óf `advance` óf `update`. De iterator van `advance` levert elk binnengegaan frame, inclusief frame nul bij een nieuwe lus. Bij `Once` volgt één keer `Finished`. Een gepauzeerde animator levert geen gebeurtenissen.

`timed` verwacht één positieve tijdsduur in seconden per frame. `fps()` geeft voor zulke clips het gemiddelde.

```rust,no_run
use veyra::{Animation, AnimationEvent, Animator, Sprite};

fn lopen(frames: [Sprite; 3]) -> Result<(), String> {
    let clip = Animation::timed(frames.to_vec(), &[0.1, 0.2, 0.1])?;
    let mut speler = Animator::new();
    let mut actief = "rust";
    speler.switch(&mut actief, "lopen");
    for event in speler.advance(&clip, 0.35) {
        if event == AnimationEvent::Frame(2) {
            println!("Voetstap");
        }
    }
    Ok(())
}
```
