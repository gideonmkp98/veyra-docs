# Input: Actions & Commands

Naast directe hardware-checks op [`Input`](./input.md) biedt `veyra::actions` twee hogere bouwblokken die het bouwen van een grotere game veel overzichtelijker maken:

1. **`InputMap<A>` (Action Mapping):** Koppel meerdere toetsen én muisknoppen aan logische acties en lees in één regel een genormaliseerde 2D-bewegingsvector (`axis_2d`) uit.
2. **`Commands<S, A>` (Command Pattern):** Koppel closures of herbruikbare `Command`-structs aan knoppen of actie-namen en voer ze automatisch uit met `commands.dispatch(&mut state, dt, input)`.

> **Welke gebruik je waarvoor?**
> - **Continue 2D-beweging (lopen / camera):** Gebruik **`InputMap::axis_2d`**. Met 4 losse callbacks zouden twee tegelijk ingedrukte toetsen (`W` + `A`) niet van elkaar weten dat je schuin loopt en loop je `1.41×` te snel. `axis_2d` normaliseert dat automatisch.
> - **Losse acties, tools, hotbar & debug-toggles:** Gebruik **`Commands`**. Daarmee voorkom je een lange muur van `if`-statements in `update()` en kun je per spelmodus (bijv. *boerderij* vs. *inventaris*) een eigen `Commands`-set gebruiken.

---

## 1. `InputMap` — Acties binden & 2D-beweging

Je kunt een eigen `enum` gebruiken als actie-type (aanrader: type-veilig, de compiler vangt elke typfout af), óf simpelweg `&str` strings zoals `"move_up"`.

Dankzij `Binding` kun je `Key`, `MouseButton` en [`GamepadButton`](./gamepad.md) aan dezelfde actie koppelen.

```rust,no_run
use veyra::{Canvas, Color, Game, Input, InputMap, Key, MouseButton, Rect, Vec2};

#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
enum FarmAction {
    MoveLeft,
    MoveRight,
    MoveUp,
    MoveDown,
    UseTool,
}

struct SpelerMetInputMap {
    controls: InputMap<FarmAction>,
    pos: Vec2,
}

impl SpelerMetInputMap {
    fn new() -> Self {
        let mut controls = InputMap::new();
        controls
            // Zowel WASD als pijltjes laten de speler lopen
            .bind(FarmAction::MoveLeft, Key::A)
            .bind(FarmAction::MoveLeft, Key::Left)
            .bind(FarmAction::MoveRight, Key::D)
            .bind(FarmAction::MoveRight, Key::Right)
            .bind(FarmAction::MoveUp, Key::W)
            .bind(FarmAction::MoveUp, Key::Up)
            .bind(FarmAction::MoveDown, Key::S)
            .bind(FarmAction::MoveDown, Key::Down)
            // Zowel Spatie als Linkermuisklik gebruikt je gereedschap
            .bind(FarmAction::UseTool, Key::Space)
            .bind(FarmAction::UseTool, MouseButton::Left);

        Self {
            controls,
            pos: Vec2::new(400.0, 300.0),
        }
    }
}

impl Game for SpelerMetInputMap {
    fn update(&mut self, dt: f32, input: &Input) {
        let dir = self.controls.axis_vec2(
            input,
            FarmAction::MoveLeft,
            FarmAction::MoveRight,
            FarmAction::MoveUp,
            FarmAction::MoveDown,
        );

        self.pos += dir * 240.0 * dt;

        if self.controls.is_just_pressed(input, FarmAction::UseTool) {
            // Schoffel of gieter gebruiken!
        }
    }

    fn draw(&mut self, canvas: &mut Canvas) {
        canvas.clear(Color::hex(0x101727));
        canvas.fill_bounds(Rect::centered(self.pos, Vec2::splat(32.0)), Color::hex(0x70F4DA));
    }
}
```

*(Wil een speler een toets in een instellingenmenu aanpassen? Roep `controls.clear_action(FarmAction::UseTool).bind(FarmAction::UseTool, nieuwe_toets)` aan.)*

---

### Eén actie vasthouden met meerdere knoppen

Standaard telt elke gebonden knop afzonderlijk. Houd je W vast en laat je A los, dan kunnen `is_down` en `is_just_released` voor dezelfde actie allebei waar zijn. Met `set_combined` begint de actie bij de eerste druk en eindigt ze bij het loslaten van de laatste knop.

```rust,no_run
use veyra::{Commands, Key, MouseButton, Trigger};

let mut commands = Commands::<[u32; 2]>::new();
commands.bind("richten", Key::W).bind("richten", MouseButton::Right);
commands.map_mut().set_combined("richten", true);
commands.on_action("richten", Trigger::JustPressed, |tellers, _, _| tellers[0] += 1);
commands.on_action("richten", Trigger::JustReleased, |tellers, _, _| tellers[1] += 1);
```

Gebruik op een losse `InputMap` dezelfde methode. Een snelle tik kan beide overgangen binnen één frame geven. Commands draaien in registratievolgorde, maximaal één keer per registratie per dispatch. Voor doorlopende toestand kun je elk frame `commands.map().is_down(input, "richten")` lezen. Bij focusverlies wist de engine de invoer zonder loslaatcommando. Lees daarom bij hervatten de actuele toestand opnieuw.

Rechtstreekse knopcontroles via `Input` en `Commands::on` blijven afzonderlijk werken. Met `set_combined("richten", false)` herstel je het standaardgedrag.

## 2. `Commands` — Het Command Pattern (Closures én Structs)

`Commands<S, A>` bevat intern óók een `InputMap<A>` (bereikbaar via `.bind(...)` en `.map()`), en voert geregistreerde commands uit op jouw game-state `S`.

### Waarom een los `state`-veld zo fijn werkt in Rust (*Split Borrowing*)
Door je spelwereld in `self.state` te bewaren en je bindings in `self.commands`, ziet de Rust borrow-checker dat het twee losse velden zijn. Daardoor kun je in één regel veilig schrijven:

```rust,ignore
self.commands.dispatch(&mut self.state, dt, input);
```
Helemaal zonder `RefCell` of globale `ServiceLocator`!

### Compleet voorbeeld: Named actions, closures, `Command`-structs en `CommandId`

```rust,no_run
use veyra::{
    Canvas, Color, Command, CommandId, Commands, Game, Input, Key, MouseButton, Trigger, Vec2,
};

struct FarmWorld {
    player_pos: Vec2,
    selected_tool: usize,
    tilled_spots: Vec<Vec2>,
    show_debug: bool,
}

// Een herbruikbare Command-struct (handig voor grotere spelacties, AI of macro's)
struct SelectToolCommand {
    slot: usize,
}

impl Command<FarmWorld> for SelectToolCommand {
    fn execute(&mut self, world: &mut FarmWorld, _dt: f32, _input: &Input) {
        world.selected_tool = self.slot;
    }
}

struct FarmDemo {
    world: FarmWorld,
    commands: Commands<FarmWorld>, // Standaard met &str actie-namen!
    debug_cmd_id: CommandId,
}

impl FarmDemo {
    fn new() -> Self {
        let mut commands = Commands::<FarmWorld>::new();

        // 1. Bind fysieke knoppen aan logische actie-namen
        commands
            .bind("move_left", Key::A)
            .bind("move_left", Key::Left)
            .bind("move_right", Key::D)
            .bind("move_right", Key::Right)
            .bind("move_up", Key::W)
            .bind("move_up", Key::Up)
            .bind("move_down", Key::S)
            .bind("move_down", Key::Down)
            .bind("till_soil", Key::Space)
            .bind("till_soil", MouseButton::Left);

        // 2. Closure op een named action (vuurt max 1x per frame, ook als Spatie + Klik tegelijk gaan!)
        commands.on_action("till_soil", Trigger::JustPressed, |world, _dt, _input| {
            world.tilled_spots.push(world.player_pos);
        });

        // 3. Echte Command-structs direct op hotbar-toetsen 1, 2, 3
        commands.on_command(Key::Digit1, Trigger::JustPressed, SelectToolCommand { slot: 0 });
        commands.on_command(Key::Digit2, Trigger::JustPressed, SelectToolCommand { slot: 1 });
        commands.on_command(Key::Digit3, Trigger::JustPressed, SelectToolCommand { slot: 2 });

        // 4. Snelle directe closure op F3 (bewaar het CommandId als je hem ooit wilt unbinden)
        let debug_cmd_id = commands.on_pressed(Key::F3, |world, _, _| {
            world.show_debug = !world.show_debug;
        });

        Self {
            world: FarmWorld {
                player_pos: Vec2::new(480.0, 320.0),
                selected_tool: 0,
                tilled_spots: Vec::new(),
                show_debug: false,
            },
            commands,
            debug_cmd_id,
        }
    }
}

impl Game for FarmDemo {
    fn update(&mut self, dt: f32, input: &Input) {
        // Continue beweging via de ingebouwde InputMap van Commands:
        let dir = self.commands.map().axis_vec2(
            input,
            "move_left",
            "move_right",
            "move_up",
            "move_down",
        );
        self.world.player_pos += dir * 220.0 * dt;

        // Discrete acties uitvoeren via het Command Pattern:
        self.commands.dispatch(&mut self.world, dt, input);

        // Optioneel: een los command verwijderen met zijn ID
        if input.is_key_just_pressed(Key::F10) {
            self.commands.remove(self.debug_cmd_id);
        }
    }

    fn draw(&mut self, canvas: &mut Canvas) {
        canvas.clear(Color::hex(0x101727));

        for &spot in &self.world.tilled_spots {
            canvas.fill_rect(spot.x - 14.0, spot.y - 14.0, 28.0, 28.0, Color::hex(0x5C3D2E));
        }

        let tool_colors = [Color::hex(0x70F4DA), Color::hex(0xF4D887), Color::hex(0xAA8CFF)];
        let color = tool_colors[self.world.selected_tool];
        canvas.fill_rect(
            self.world.player_pos.x - 12.0,
            self.world.player_pos.y - 12.0,
            24.0,
            24.0,
            color,
        );

        if self.world.show_debug {
            canvas.stroke_rect(
                8.0,
                8.0,
                canvas.width as f32 - 16.0,
                canvas.height as f32 - 16.0,
                2.0,
                Color::hex(0xF5AE8E),
            );
        }
    }
}
```

---

## Meerdere spelmodi (bijv. Veld vs. Inventaris)

Omdat `Commands` geen globale singleton is maar een gewone struct, kun je meerdere instanties naast elkaar gebruiken en alleen degene `dispatch`-en die bij de huidige modus hoort:

```rust,ignore
if self.world.inventory_open {
    self.inventory_commands.dispatch(&mut self.world, dt, input);
} else {
    self.field_commands.dispatch(&mut self.world, dt, input);
}
```
Zo hoef je bij het openen of sluiten van een menu nooit handmatig toetsen te *unregisteren*.

## Een actuele toetsaanwijzing

`bindings` leent de koppelingen in registratievolgorde. Een onbekende actie geeft een lege slice. Lees de lijst opnieuw nadat de speler een toets heeft gewijzigd.

```rust,no_run
use veyra::{Binding, InputMap, Key};

let mut acties = InputMap::new();
acties.bind("springen", Key::Space);
acties.clear_action("springen").bind("springen", Key::W);
assert_eq!(acties.bindings("springen"), &[Binding::Key(Key::W)]);
```
