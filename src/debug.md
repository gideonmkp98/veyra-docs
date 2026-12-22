# Debugweergave en profiler

In Clover Crossing wissel je met **F6** tussen de volgende standen.
De debugweergave begint uit. Je kunt dezelfde onderdelen in een eigen
game gebruiken en zelf de toetsen kiezen.

| Stand | Wat je ziet |
| --- | --- |
| Timings | Actieve scène, FPS, frame-interval, tijden per fase en een grafiek |
| Collision | Ook de voeten van de speler in groen, obstakels in rood en water in cyaan |
| Sprites | De gesorteerde tekenlijst, diepte, spritesheet, brongebied en pivot |
| Animation | De actieve speleranimatie en het huidige of vastgehouden frame |
| Off | De weergave en de metingen staan uit |

Met **F7** en **F8** selecteer je de vorige of volgende sprite of het
vorige of volgende animatieframe. **F9** volgt weer de spelanimatie of
gaat terug naar de eerste sprite. Het vasthouden van een frame verandert
de `Animator` van de game niet.

## De profiler aansluiten

Laat `Game::profiler` een tijdelijke, veranderbare verwijzing naar de
profiler van je game teruggeven. De gamelus leent hem kort vóór de update
en na een geslaagde presentatie. Zo blijft de meetgeschiedenis bij de game.
Zonder profiler doet de gamelus geen extra klokmetingen.

```rust
use veyra::{Canvas, Color, DebugOverlay, Game, Input, Key, Profiler};

#[derive(Default)]
struct Spel {
    debug: DebugOverlay,
}

impl Game for Spel {
    fn profiler(&mut self) -> Option<&mut Profiler> {
        self.debug.profiler()
    }

    fn update(&mut self, _dt: f32, input: &Input) {
        if input.is_key_just_pressed(Key::F6) {
            self.debug.cycle();
        }
    }

    fn draw(&mut self, canvas: &mut Canvas) {
        canvas.clear(Color::BLACK);
        self.debug.draw_stats(canvas, "Wereld");
    }
}

let mut spel = Spel::default();
assert!(spel.profiler().is_none());
spel.debug.cycle();
assert!(spel.profiler().is_some());
```

De naam mag uit een [SceneStack](./scene.md) komen. Gebruik
`stack.active_name().unwrap_or("-")` voor de bovenste scène.
Met `Scene::debug_name` kun je de standaardnaam vervangen.

```rust
use veyra::{Canvas, Input, Scene, SceneAction, SceneStack};

struct Winkel;
impl Scene for Winkel {
    fn debug_name(&self) -> &str { "Winkel" }
    fn update(&mut self, _: &mut (), _: f32, _: &Input) -> SceneAction<()> {
        SceneAction::stay()
    }
    fn draw(&mut self, _: &(), _: &mut Canvas) {}
}

let mut stack = SceneStack::new(());
assert_eq!(stack.active_name(), None);
stack.push(Winkel);
assert_eq!(stack.active_name(), Some("Winkel"));
```

## De tijden lezen

De grafiek toont de laatste 120 voltooide frames, met het nieuwste rechts.
Elke pixel hoogte staat voor ongeveer één milliseconde. Boven 19 ms wordt
de balk afgekapt. De cijfers erboven zijn gemiddelden over de hele
meetperiode zonder afkapping. Wisselen van stand wist de geschiedenis.

- **UPD** in cyaan meet `Game::update`.
- **DRAW** in geel meet `Game::draw`, inclusief de debugweergave zelf.
- **PRES** in groen meet hoelang het presenteren van de canvas op de CPU
  duurt, inclusief eventueel wachten in de presentatiefunctie.

Het frame-interval loopt van framestart tot framestart en omvat ook de
FPS-begrenzing en vensterafhandeling. Daardoor kan het groter zijn dan
de som van de drie fasen. De profiler meet geen GPU-timestamps.
De overlay toont de metingen tot en met het vorige voltooide frame.
Gebruik `FrameStats` als je alleen FPS en gemiddelde frametijd nodig hebt.

```rust
use std::time::Duration;
use veyra::{FrameTimings, Profiler};

let mut metingen = Profiler::default();
metingen.record(FrameTimings {
    interval: Duration::from_millis(16),
    update: Duration::from_millis(2),
    draw: Duration::from_millis(5),
    present: Duration::from_millis(1),
});
assert_eq!(metingen.average().unwrap().draw, Duration::from_millis(5));
assert_eq!(metingen.frames().len(), 1);
metingen.clear();
assert!(metingen.average().is_none());
```

## Botsingen en assets tekenen

Teken de debuglagen na de spelwereld op dezelfde canvas. Geef de
gesorteerde lijst van `draw_sprites_sorted` en dezelfde camera-offset
door. Het gele kader markeert de bronregio en het roze kruis het
draaipunt. De viewer toont de originele sprite zonder tint of spiegeling.
De game kiest de botsingsvlakken en de animatie die je wilt bekijken.

```rust
use veyra::{Animation, Animator, AssetStore, Camera2D, Canvas, Color,
    DebugMode, DebugOverlay, Rect, SpriteDraw, Texture, Vec2};

let mut canvas = Canvas::new(480, 320);
let mut store = AssetStore::new(".");
let id = store.insert_texture(Texture {
    width: 8, height: 8, pixels: vec![0xffffffff; 64],
});
let sprite = store.full_sprite(id, (4, 8)).unwrap();
let clip = Animation::new(vec![sprite], 6.0).unwrap();
let animator = Animator::new();
let mut lijst = [SpriteDraw::new(sprite, Vec2::new(320., 120.))];
let camera = Camera2D::from_size(480, 320);
let offset = camera.pixel_offset();
canvas.draw_sprites_sorted(&store, &mut lijst, offset);

let mut debug = DebugOverlay::default();
debug.cycle();
debug.cycle();
if debug.mode() == DebugMode::Collision {
    canvas.debug_rect(&camera, Rect::new(316., 116., 8., 4.), Color::GREEN);
}
debug.cycle();
debug.draw_sprites(&mut canvas, &store, &lijst, offset);
debug.cycle();
debug.step(1, clip.len(), animator.frame_index(&clip));
debug.draw_animation(&mut canvas, &store, &clip, &animator);
debug.follow();
```

`step` begint bij het opgegeven huidige nummer en loopt rond aan beide
uiteinden. Bij een lege lijst vervalt de selectie. De tekenlijst kan
per frame veranderen. De selectie volgt de plaats in de tekenvolgorde.
