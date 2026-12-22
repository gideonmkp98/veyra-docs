# Gamepads

Schakel de Cargo-feature `gamepad` in bij de afhankelijkheden van je game. Behoud eventuele andere features in dezelfde lijst. Voor een game in `examples/<naam>/` ziet de regel er zo uit.

```toml
veyra = { path = "../../veyra", features = ["gamepad"] }
```

`run_game` leest via `gilrs` de controllers uit vóór `Game::update`. Zonder feature of als de hardware niet beschikbaar is, krijg je een neutrale toestand. Je kunt dezelfde code en opgeslagen instellingen blijven gebruiken. Zonder vensterfocus wist Veyra de invoer. Bij terugkeer telt een nog ingedrukte knop opnieuw als ingedrukt.

## Eén actie voor toetsenbord en controller

Maak je `InputMap` eenmaal aan. De namen van de vier actieknoppen volgen hun positie. `South` is de onderste knop, zoals A op Xbox of kruis op PlayStation. Daarnaast zijn er `East`, `North`, `West`, de vier D-pad-richtingen, bumpers, triggers, stickknoppen, `Select`, `Start` en `Mode`.

```rust
use veyra::{GamepadButton, Input, InputMap, Key, Settings};

let mut acties = InputMap::new();
acties.bind("spring", Key::Space)
    .bind("spring", GamepadButton::South)
    .set_combined("spring", true);
let mut instellingen = Settings::default();
instellingen.bindings.insert("spring".into(), acties.bindings("spring").to_vec());

fn update(input: &Input, acties: &InputMap) -> bool {
    acties.is_just_pressed(input, "spring")
}
assert!(!update(&Input::new(), &acties));
```

Met `set_combined` begint de actie bij de eerste druk en eindigt ze wanneer alle gekoppelde knoppen los zijn. Gebruik voor directe controles `input.gamepad().is_down(GamepadButton::Start)`, `is_just_pressed` of `is_just_released`. Na het laden kun je bindings herstellen met `instellingen.apply_binding("spring", &mut acties, "spring")`.

## Analoog bewegen en richten

Beide sticks geven een `Vec2` met lengte van 0 tot 1. Omhoog is negatieve Y. De dode zone geldt rondom het middelpunt. Daarbuiten schaalt Veyra de resterende uitslag naar het volledige bereik. Laat de lengte intact om langzaam te kunnen lopen.

```rust
use veyra::{GamepadButton, Input, Vec2};

fn beweeg(input: &Input, positie: &mut Vec2, dt: f32) {
    let pad = input.gamepad();
    let richting = pad.left_stick(0.15);
    let snelheid = 100.0 + 80.0 * pad.right_trigger();
    *positie += richting * snelheid * dt;
    let doelrichting = pad.right_stick(0.2);
    if pad.is_just_pressed(GamepadButton::RightBumper) {
        println!("Richting {doelrichting:?}");
    }
}
```

`left_trigger()` en `right_trigger()` geven waarden van 0 tot 1. De precieze resolutie hangt af van de controller. Alle aangesloten controllers bedienen samen één speler. Per stick telt de grootste uitslag, per trigger de hoogste waarde. Een knop blijft actief zolang minstens één controller hem vasthoudt. Met `connected_count()` lees je tijdens vensterfocus hoeveel controllers zijn verbonden.
