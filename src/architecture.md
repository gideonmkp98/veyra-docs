# Architectuur & Frame-Loop

Veyra draait bovenop de platform-eventloop van `winit` (zodat zowel **Windows** als **macOS** soepel resizen en slepen zonder dat het OS-venster bevriest) en presenteert pixels via `softbuffer`.

---

## De levenscyclus van één frame

Elk frame doorloopt de engine in `game.rs` exact deze vaste volgorde:

```text
  [1. OS Events] ──► Input bijwerken (toetsen, muis, scroll, focus)
         │
         ▼
  [2. Frame Pacing] ─► Wacht rustig (0% CPU) tot next_frame tijdstip (bijv. 60 FPS)
         │
         ▼
  [3. Tijd & Grootte] ► Bereken dt (begrensd op max 0.1s) & synchroniseer Canvas-grootte
         │
         ▼
  [4. Game::update] ──► Werk spelwereld bij met (dt, &Input) / InputMap / Commands
         │
         ▼
  [5. Game::draw] ────► Teken huidige wereld op &mut Canvas -> kopieer naar scherm
         │
         ▼
  [6. Input::end_frame] ► Wis tijdelijke vlaggen (just_pressed, just_released, scroll)
```

---

## Belangrijke ontwerpkeuzes in de loop

### 1. Waarom `update` en `draw` gescheiden zijn
De kern van de `Game`-trait staat hieronder. De [optionele venstermethoden](window.md) geven vóór `update` de afmetingen en focus door en verwerken daarna een afsluitverzoek, titel of schermmodus.

```rust,ignore
pub trait Game {
    fn update(&mut self, dt: f32, input: &Input);
    fn draw(&mut self, canvas: &mut Canvas);
    fn frame_limit(&self, configured: Option<u32>) -> Option<u32> {
        configured
    }
}
```

- **`update`** krijgt `&Input` en `dt` mee en past alleen je game-state aan (posities, timers, inventaris, collisions). Doordat `update` géén venster nodig heeft, kun je jouw game-logica ook rechtstreeks vanuit `#[test]` unit-tests aanroepen met een losse `Input::new()`!
- **`draw`** krijgt `&mut Canvas` mee en tekent puur de huidige state naar pixels.

### 2. Delta-time begrenzing (`MAX_DT_SECONDS = 0.1`)
Als een speler het venster een halve seconde met de muis vasthoudt of het OS even hapert, zou een ongefilterde `dt` van `0.5` of `2.0` seconden ervoor zorgen dat entiteiten dwars door muren teleporteren. Veyra begrenst `dt` daarom automatisch op maximaal **`0.1` seconde** (`100 ms`).

### 3. Energiezuinige FPS-cap zonder *spiral of death*
In plaats van een drukke `while`-loop of `thread::sleep` gebruikt Veyra `ControlFlow::WaitUntil(next_frame)`:
- Tussen twee frames slaapt het proces op **0% CPU**.
- Als een frame ooit langer duurt dan `1 / target_fps`, reset de klok netjes naar `now + interval` in plaats van achterstallige frames in een snelle burst in te halen.

### 4. Timing van `end_frame()`
Toetsaanslagen en muisklikken komen *tussen* twee frames binnen vanuit het besturingssysteem. Daarom worden `just_pressed`, `just_released` en `scroll_delta` aan het einde van elke framepoging gewist, ook bij een mislukte resize of een afsluitverzoek, terwijl `is_key_down` en `mouse_pos` gewoon behouden blijven.

### 5. FPS-limiet tijdens het spelen

Veyra vraagt bij het starten en na iedere `update` via `Game::frame_limit` naar de gewenste limiet. De standaardimplementatie gebruikt de oorspronkelijke waarde uit `WindowConfig`. Geef `None` terug om zonder softwarelimiet te draaien. Bij een wijziging berekent Veyra het volgende frametijdstip opnieuw. Het werkelijke aantal beelden per seconde hangt ook af van de computer en de schermweergave.

Druk in dit voorbeeld op F om tussen 60 en 144 FPS te wisselen. De achtergrondkleur geeft aan welke limiet actief is.

```rust,no_run
use veyra::{Canvas, Color, Game, Input, Key, WindowConfig, run_game};

struct Demo { snel: bool }

impl Game for Demo {
    fn update(&mut self, _dt: f32, input: &Input) {
        if input.is_key_just_pressed(Key::F) {
            self.snel = !self.snel;
        }
    }

    fn frame_limit(&self, configured: Option<u32>) -> Option<u32> {
        if self.snel { Some(144) } else { configured }
    }

    fn draw(&mut self, canvas: &mut Canvas) {
        canvas.clear(if self.snel { Color::GREEN } else { Color::BLUE });
    }
}

fn main() {
    let config = WindowConfig::new("FPS", 800, 450).with_target_fps(Some(60));
    run_game(config, Demo { snel: false });
}
```

## Framestatistieken

Roep `FrameStats::record` één keer per tekenbeurt aan met een echt tijdstip. Sprite Example en Game Dev Sim gebruiken deze meting. De eerste aanroep zet het beginpunt. Na minimaal een halve seconde komen de gemiddelde milliseconden en fps van dezelfde meetperiode beschikbaar. Tot dan geven beide methoden `None`. Begin bij een andere belasting met `FrameStats::default()`. De cijfers meten de frequentie van tekenbeurten, niet de tijd op de GPU.

```rust,no_run
use std::time::Instant;
use veyra::FrameStats;

fn meet(stats: &mut FrameStats) {
    stats.record(Instant::now());
    if let (Some(fps), Some(ms)) = (stats.fps(), stats.frame_ms()) {
        println!("{fps:.1} fps, {ms:.2} ms");
    }
}
```
