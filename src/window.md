# Venster & Configuratie

De module `veyra::window` regelt hoe je venster opent en hoe snel de game-loop tikt via `WindowConfig`, `run_game` en `run_window`.

---

## `WindowConfig`

`WindowConfig::new(title, width, height)` maakt een configuratie met veilige standaardwaarden:
- `fullscreen` is standaard `false`. Start met `with_fullscreen(true)` direct in volledig scherm of gebruik [opgeslagen instellingen](./save.md).
- `fullscreen_key` is standaard `Some(Key::F11)`. Kies een andere toets met `with_fullscreen_key(Some(Key::F2))` of schakel de sneltoets uit met `with_fullscreen_key(None)`.
- **`target_fps`**: `Some(60)` (60 frames per seconde)
- **`close_on_escape`**: `true` (drukken op `Escape` sluit het venster direct)

Met de builder-methodes pas je deze eenvoudig ketenend aan zonder `mut`:

```rust,no_run
use veyra::WindowConfig;

// Standaard (60 FPS, Escape sluit het venster)
let standaard = WindowConfig::new("Sandbox", 960, 640);

// Aangepast voor een volledige game (Escape opent straks je eigen pauzemenu!)
let farming_config = WindowConfig::new("Clover Farm", 1440, 810)
    .with_fullscreen(true)
    .with_target_fps(Some(60))
    .with_close_on_escape(false);

// Ongelimiteerde framerate (voor performance-benchmarks)
let benchmark_config = WindowConfig::new("Benchmark", 960, 640)
    .with_target_fps(None);
```

---

## `run_game` vs. `run_window`

### 1. `run_game(config, game)` — *Voor echte, interactieve games*
Gebruik `run_game` wanneer je game beweegt, tijd (`dt`) bijhoudt of op toetsenbord en muis reageert via de `Game`-trait:

```rust,no_run
use veyra::{Canvas, Color, Game, Input, Key, WindowConfig, run_game};

struct MijnSpel {
    gepauzeerd: bool,
}

impl Game for MijnSpel {
    fn update(&mut self, _dt: f32, input: &Input) {
        // Omdat close_on_escape uit staat, kunnen we Escape zelf voor pauze gebruiken!
        if input.is_key_just_pressed(Key::Escape) {
            self.gepauzeerd = !self.gepauzeerd;
        }
    }

    fn draw(&mut self, canvas: &mut Canvas) {
        let achtergrond = if self.gepauzeerd {
            Color::hex(0x2A1E35)
        } else {
            Color::hex(0x101727)
        };
        canvas.clear(achtergrond);
    }
}

fn main() {
    let config = WindowConfig::new("Pauze Voorbeeld", 800, 600)
        .with_close_on_escape(false);

    run_game(config, MijnSpel { gepauzeerd: false });
}
```

### 2. `run_window(config, closure)` — *Voor snelle visuele tests & posters*
Wil je alleen snel uitproberen hoe iets op het `Canvas` getekend wordt zonder eerst een eigen `struct` en `impl Game` aan te maken? Gebruik dan `run_window`:

```rust,no_run
use veyra::{Color, WindowConfig, run_window};

fn main() {
    run_window(WindowConfig::new("Canvas Studie", 640, 480), |canvas| {
        canvas.clear(Color::hex(0x080D17));
        canvas.fill_rect(80.0, 80.0, 200.0, 120.0, Color::hex(0xAA8CFF));
        canvas.stroke_rect(80.0, 80.0, 200.0, 120.0, 3.0, Color::hex(0xE5F3FF));
    });
}
```

---

## Automatische venster-resize

Wanneer de speler het venster groter of kleiner sleept, past Veyra `canvas.width` en `canvas.height` automatisch aan naar het exacte aantal fysieke pixels van het venster **voordat** `update` en `draw` draaien. Je hoeft zelf nooit `canvas.resize(...)` voor het hoofdvenster aan te roepen.

### Herstel na vensterfouten

Als het aanpassen van het vensteroppervlak mislukt, behoudt het canvas zijn vorige afmetingen. Veyra slaat dan `update` en `draw` over en probeert het bij de volgende tekenaanvraag opnieuw. Als het ophalen van de buffer of het presenteren mislukt, is de game al bijgewerkt. Veyra draait die stap niet terug.

De terminal toont de mislukte bewerking en de oorspronkelijke fout op stderr. Dezelfde fout verschijnt pas opnieuw na herstel of een andere fout.

Elke framepoging wist tijdelijke invoer zoals tekst, scrollen en druk- en loslaatgebeurtenissen. F11 wisselt daardoor ook bij herhaalde fouten maar één keer per druk van venstermodus. Ingedrukte knoppen blijven beschikbaar. Gebruik voor doorlopende beweging bijvoorbeeld deze functie in `update`.

```rust,no_run
use veyra::{Input, Key};

fn beweeg(x: &mut f32, input: &Input, dt: f32) {
    if input.is_key_down(Key::D) {
        *x += 120.0 * dt;
    }
}
```

## Het venster vanuit de game bedienen

Na elke geslaagde synchronisatie roept Veyra `window_changed` aan, ook als de afmetingen gelijk bleven. De breedte en hoogte zijn fysieke pixels. Herbereken hier de viewport voor muisklikken in de eerstvolgende `update`. De focus is ook beschikbaar via `input.is_focused()`.

In dit voorbeeld zet F2 de game op volledig scherm, herstelt F3 het venster en sluit Q de game. De standaardtoets F11 is hier uitgeschakeld.

```rust,no_run
use veyra::{Canvas, Color, Game, Input, Key, WindowConfig, WindowRequests, run_game};

#[derive(Default)]
struct Demo {
    requests: WindowRequests,
    stoppen: bool,
    focus: bool,
    formaat: (u32, u32),
}

impl Game for Demo {
    fn window_changed(&mut self, w: u32, h: u32, focus: bool) {
        self.focus = focus;
        if self.formaat != (w, h) {
            self.formaat = (w, h);
            self.requests.title = Some(format!("Demo {w} × {h}"));
        }
    }

    fn update(&mut self, _: f32, input: &Input) {
        self.stoppen = input.is_key_just_pressed(Key::Q);
        if input.is_key_just_pressed(Key::F2) {
            self.requests.fullscreen = Some(true);
        } else if input.is_key_just_pressed(Key::F3) {
            self.requests.fullscreen = Some(false);
        }
    }

    fn take_window_requests(&mut self) -> WindowRequests {
        std::mem::take(&mut self.requests)
    }

    fn exit_requested(&self) -> bool {
        self.stoppen
    }

    fn draw(&mut self, canvas: &mut Canvas) {
        canvas.clear(if self.focus { Color::BLUE } else { Color::BLACK });
    }
}

fn main() {
    let config = WindowConfig::new("Demo", 960, 540).with_fullscreen_key(None);
    run_game(config, Demo::default());
}
```

Na `update` controleert Veyra eerst het afsluitverzoek. Bij afsluiten vervalt de tekenbeurt en stopt de eventloop zodat Rust de gamestate opruimt. Anders haalt de engine de vensterverzoeken op. Met `std::mem::take` draag je de titel en schermkeuze één keer over. Een veld met `None` laat de huidige instelling ongemoeid. De drie extra methoden van `Game` zijn optioneel.
