# Venster & Configuratie

De module `veyra::window` regelt hoe je venster opent en hoe snel de game-loop tikt via `WindowConfig`, `run_game` en `run_window`.

---

## `WindowConfig`

`WindowConfig::new(title, width, height)` maakt een configuratie met veilige standaardwaarden:
- **`target_fps`**: `Some(60)` (60 frames per seconde)
- **`close_on_escape`**: `true` (drukken op `Escape` sluit het venster direct)

Met de builder-methodes pas je deze eenvoudig ketenend aan zonder `mut`:

```rust
use veyra::WindowConfig;

// Standaard (60 FPS, Escape sluit het venster)
let standaard = WindowConfig::new("Sandbox", 960, 640);

// Aangepast voor een volledige game (Escape opent straks je eigen pauzemenu!)
let farming_config = WindowConfig::new("Clover Farm", 1440, 810)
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

```rust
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

```rust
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
