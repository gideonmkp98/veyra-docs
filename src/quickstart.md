# Snelstart & Eerste Game

In dit hoofdstuk zet je in een paar minuten een nieuw spelproject op binnen de Veyra-workspace en bouw je er een losse `.exe` van.

Heb je de projectmappen nog niet? Begin dan bij [Repositorystructuur en workspace](./workspace.md). Voor een ZIP met alle spelbestanden heb je ook [Veyra Tools](./tools.md) nodig.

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

```rust,no_run
#![cfg_attr(not(debug_assertions), windows_subsystem = "windows")]

use veyra::{Canvas, Color, Game, Input, Key, Vec2, WindowConfig, run_game};

struct MijnGame {
    speler_pos: Vec2,
}

impl MijnGame {
    fn new() -> Self {
        Self {
            speler_pos: Vec2::new(460.0, 300.0),
        }
    }
}

impl Game for MijnGame {
    fn update(&mut self, dt: f32, input: &Input) {
        let mut dir = Vec2::ZERO;

        if input.is_key_down(Key::A) || input.is_key_down(Key::Left) {
            dir += Vec2::LEFT;
        }
        if input.is_key_down(Key::D) || input.is_key_down(Key::Right) {
            dir += Vec2::RIGHT;
        }
        if input.is_key_down(Key::W) || input.is_key_down(Key::Up) {
            dir += Vec2::UP;
        }
        if input.is_key_down(Key::S) || input.is_key_down(Key::Down) {
            dir += Vec2::DOWN;
        }

        self.speler_pos += dir.normalized() * 240.0 * dt;
    }

    fn draw(&mut self, canvas: &mut Canvas) {
        canvas.clear(Color::hex(0x101727));
        canvas.fill_rect(self.speler_pos.x, self.speler_pos.y, 40.0, 40.0, Color::hex(0x70F4DA));
        canvas.stroke_rect(self.speler_pos.x, self.speler_pos.y, 40.0, 40.0, 2.0, Color::hex(0xE5F3FF));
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

Op Windows vind je de executable bij de standaardinstellingen op het volgende pad.

```text
target\release\mijn_game.exe
```

> **Tip (`windows_subsystem`):** De regel `#![cfg_attr(not(debug_assertions), windows_subsystem = "windows")]` bovenaan `main.rs` zorgt ervoor dat je tijdens `cargo run` wél gewoon terminal-output ziet, maar dat bij dubbelklikken op de release-`.exe` geen zwart CMD-venster achter je game opent. Op macOS wordt dit attribuut automatisch genegeerd.

## 4. Een game met assets delen

Cargo kopieert externe sprites en andere losse bestanden niet automatisch mee. Installeer [Veyra Tools](./tools.md) en probeer eerst Clover Crossing, dat de pakketconfiguratie en snapshotfunctie demonstreert.

```powershell
py -3 tools/portable.py sprite_example
```

Op macOS gebruik je `python3 tools/portable.py sprite_example`. De ZIP komt standaard in `target/portable/`. Volg voor `mijn_game` eerst [Portable builds](./portable.md) om de feature, assetpaden, metadata en snapshotfunctie toe te voegen.
