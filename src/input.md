# Input: Basis (Hardware)

De module `veyra::input` levert elk frame een `&Input` aan `Game::update(dt, input)`. Dit is de onderste, directe laag van het input-systeem: ideaal voor snelle checks, muiscoördinaten en het scrollwiel.

> Zoek je rebindable actie-namen, genormaliseerde `WASD`-assen of het Command Pattern? Bekijk dan het volgende hoofdstuk: **[Input: Actions & Commands](./actions.md)**. Beide lagen zijn ook gewoon tegelijk te gebruiken!

---

## Beschikbare types

- **`Key`**: Eigen toetsenbord-enum (`Key::A` t/m `Key::Z`, `Digit0`..`Digit9`, `Up`/`Down`/`Left`/`Right`, `Space`, `Enter`, `Escape`, `Tab`, `Backspace`, `Delete`, `Home`, `End`, `SuperLeft`, `SuperRight`, `Minus`, `Equal`, `ShiftLeft`/`Right`, `ControlLeft`/`Right`, `AltLeft`/`Right`, `F1`..`F12`).
- **`MouseButton`**: `Left`, `Right`, `Middle`, `Back`, `Forward`.
- **[`GamepadState`](./gamepad.md)** geeft via `input.gamepad()` toegang tot knoppen, sticks en triggers.
- **`Input`**: Houdt de actuele én per-frame status bij.

---

## Overzicht van `Input`-methodes

### Toetsenbord
| Methode | Wanneer `true`? | Typisch gebruik |
|---|---|---|
| `input.is_key_down(key)` | Zolang de toets ingedrukt blijft | Lopen, sprinten, opladen |
| `input.is_key_just_pressed(key)` | **Alleen in het 1e frame** dat je hem indrukt (negeert OS key-repeat!) | Springen, menu openen, tool slaan |
| `input.is_key_just_released(key)` | **Alleen in het frame** dat je hem loslaat | Opgeladen gieter/boog loslaten |

### Muis & Scrollwiel
| Methode | Terugkeerwaarde | Beschrijving |
|---|---|---|
| `input.is_mouse_down(button)` | `bool` | Muisknop wordt ingedrukt gehouden |
| `input.is_mouse_just_pressed(button)` | `bool` | Muisknop is dit frame net aangeklikt |
| `input.is_mouse_just_released(button)` | `bool` | Muisknop is dit frame net losgelaten |
| `input.mouse_vec()` | `Vec2` | Huidige cursorpositie als [`Vec2`](./math_and_color.md) |
| `input.mouse_pos()` | `(f32, f32)` | Huidige `(x, y)` cursorpositie in canvas-pixels |
| `input.window_scale_factor()` | `f32` | Fysieke pixels per logisch vensterpunt. Buiten een venster is de waarde `1.0`. |
| `input.mouse_x()` / `input.mouse_y()` | `f32` | Losse X- of Y-coördinaat van de cursor |
| `input.scroll_vec()` | `Vec2` | Scroll-hoeveelheid dit frame als [`Vec2`](./math_and_color.md) |
| `input.scroll_delta()` | `(f32, f32)` | Scroll-hoeveelheid `(dx, dy)` in **dit frame** (werkt op muiswiel én macOS trackpad) |
| `input.scroll_y()` | `f32` | Verticale scroll dit frame (`> 0.0` omhoog, `< 0.0` omlaag) |

*(Verliest het venster focus door bijvoorbeeld `Alt+Tab`, dan laat `Input` automatisch alle ingedrukte toetsen en muisknoppen los zodat je speler nooit "blijft plakken".)*

---

## Voorbeeld: Directe `WASD`, muisklik en hotbar-scroll

```rust,no_run
use veyra::{Canvas, Color, Game, Input, Key, MouseButton, Rect, Vec2};

struct DirectInputVoorbeeld {
    pos: Vec2,
    hotbar_slot: i32, // 0..9
    doel_marker: Option<Vec2>,
}

impl Game for DirectInputVoorbeeld {
    fn update(&mut self, dt: f32, input: &Input) {
        // 1. Directe WASD-beweging met diagonale normalisatie via Vec2
        let mut dir = Vec2::ZERO;
        if input.is_key_down(Key::A) { dir += Vec2::LEFT; }
        if input.is_key_down(Key::D) { dir += Vec2::RIGHT; }
        if input.is_key_down(Key::W) { dir += Vec2::UP; }
        if input.is_key_down(Key::S) { dir += Vec2::DOWN; }

        self.pos += dir.normalized() * 220.0 * dt;

        // 2. Hotbar wisselen met het muiswiel
        if input.scroll_y() > 0.0 {
            self.hotbar_slot = (self.hotbar_slot - 1).rem_euclid(10);
        } else if input.scroll_y() < 0.0 {
            self.hotbar_slot = (self.hotbar_slot + 1).rem_euclid(10);
        }

        // 3. Klikken plaatst een marker op de muispositie
        if input.is_mouse_just_pressed(MouseButton::Left) {
            self.doel_marker = Some(input.mouse_vec());
        }
    }

    fn draw(&mut self, canvas: &mut Canvas) {
        canvas.clear(Color::hex(0x101727));
        if let Some(marker) = self.doel_marker {
            canvas.stroke_bounds(Rect::centered(marker, Vec2::splat(16.0)), 2.0, Color::hex(0xF4D887));
        }
        canvas.fill_bounds(Rect::centered(self.pos, Vec2::splat(32.0)), Color::hex(0x70F4DA));
    }
}
```

## Tekst typen

Gebruik `Input::text()` in `update` voor een naamveld of zoekbalk. De geleende tekst bevat de afdrukbare tekens uit de toetsenbordgebeurtenissen van dit frame, inclusief herhaling. Veyra wist de buffer aan het einde van het frame en bij focusverlies. Bewaar de inhoud van het veld zelf. Verwerk toetsen zoals Backspace en Enter apart. De buffer is geen volledige IME-editor.

```rust,no_run
use veyra::{Input, Key};

fn wijzig_naam(naam: &mut String, input: &Input) {
    if input.is_key_just_pressed(Key::Backspace) {
        naam.pop();
    }
    naam.push_str(input.text());
}
```

In het [voorbeeld met imgui-rs](dev_tools.md) verwerkt Dear ImGui zelf de tekst en de bewerkingstoetsen.

Zie [Tekstvelden](./text_edit.md) voor een bewerkbare regel met selectie en klembord.

## Knoppen vasthouden en slepen

`held_seconds` telt vanaf het eerste frame van de druk. `key_presses` telt de eerste druk één keer en daarna alle verstreken herhalingen, ook bij een lang frame. De vertraging en het interval zijn in seconden. Alleen de echte druk zet `is_key_just_pressed`. De herhaling gebruikt de verstreken tijd vóór begrenzing van de simulatiestap.

`shift` en `ctrl` lezen beide kanten van het toetsenbord. `shortcut` gebruikt Command op macOS en elders Ctrl zonder rechter Alt, zodat AltGr tekst kan invoeren. `mouse_delta` is de verplaatsing in vensterpixels sinds het vorige frame. Na het overschrijden van de drempel blijft `is_dragging` actief tot loslaten of focusverlies.

```rust,no_run
use veyra::{Input, Key, MouseButton, Vec2};

fn bedien(input: &Input, rij: &mut usize, positie: &mut Vec2) {
    *rij += input.key_presses(Key::Down, 0.4, 0.08);
    if input.is_dragging(MouseButton::Left, 4.0) {
        *positie += input.mouse_delta();
    }
}
```
