# Snelstart & Eerste Game

In dit hoofdstuk zet je in een paar minuten een nieuw spelproject op binnen de Veyra-workspace en bouw je er een losse `.exe` van.

---

## 1. Nieuw game-project toevoegen aan de workspace

Maak vanuit de hoofdmap een nieuw binary-project aan in `examples/`:

```powershell
cargo new examples/mijn_game --bin
```

Voeg `"examples/mijn_game"` toe aan `members` in de hoofd-`Cargo.toml` en koppel `veyra` in `examples/mijn_game/Cargo.toml`:

```toml
[package]
name = "mijn_game"
version = "0.1.0"
edition = "2024"

[dependencies]
veyra = { path = "../../veyra" }
```

---

## 2. Minimale interactieve game (`main.rs`)

Implementeer de `Game`-trait met een `update`- en `draw`-methode en start het venster via `run_game`:

```rust
#![cfg_attr(not(debug_assertions), windows_subsystem = "windows")]

use veyra::{Canvas, Game, Input, Key, WindowConfig, run_game};

struct MijnGame {
    speler_x: f32,
    speler_y: f32,
}

impl MijnGame {
    fn new() -> Self {
        Self {
            speler_x: 460.0,
            speler_y: 300.0,
        }
    }
}

impl Game for MijnGame {
    fn update(&mut self, dt: f32, input: &Input) {
        let snelheid = 240.0;

        if input.is_key_down(Key::A) || input.is_key_down(Key::Left) {
            self.speler_x -= snelheid * dt;
        }
        if input.is_key_down(Key::D) || input.is_key_down(Key::Right) {
            self.speler_x += snelheid * dt;
        }
        if input.is_key_down(Key::W) || input.is_key_down(Key::Up) {
            self.speler_y -= snelheid * dt;
        }
        if input.is_key_down(Key::S) || input.is_key_down(Key::Down) {
            self.speler_y += snelheid * dt;
        }
    }

    fn draw(&mut self, canvas: &mut Canvas) {
        canvas.clear(0x101727);
        canvas.fill_rect(self.speler_x, self.speler_y, 40.0, 40.0, 0x70F4DA);
        canvas.stroke_rect(self.speler_x, self.speler_y, 40.0, 40.0, 2.0, 0xE5F3FF);
    }
}

fn main() {
    run_game(
        WindowConfig::new("Veyra | Mijn Eerste Game", 960, 640),
        MijnGame::new(),
    );
}
```

Start de game vanuit de workspace-root met:

```powershell
cargo run -p mijn_game
```

---

## 3. Bouwen naar een losse `.exe`

Gebruik altijd `--release` voor een geoptimaliseerde binary (de software-renderer op `Canvas` is in release-modus 10× tot 30× sneller dan in debug-modus):

```powershell
cargo build --release -p mijn_game
```

Je kant-en-klare executable staat daarna op:

```text
target\release\mijn_game.exe
```

> **Tip (`windows_subsystem`):** De regel `#![cfg_attr(not(debug_assertions), windows_subsystem = "windows")]` bovenaan `main.rs` zorgt ervoor dat je tijdens `cargo run` wél gewoon terminal-output ziet, maar dat bij dubbelklikken op de release-`.exe` geen zwart CMD-venster achter je game opent. Op macOS wordt dit attribuut automatisch genegeerd.
