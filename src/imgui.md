# Dear ImGui in Veyra

De optionele Cargo-feature `imgui` geeft je ontwikkelvensters boven de
game. De gewone [spelinterface](./ui.md) en de [F6-debugweergave](./debug.md)
blijven ook zonder deze feature beschikbaar. Gebruik in de map van je game
een dependency zoals deze als je game in `examples/my_game` staat.

```toml
[features]
imgui = ["veyra/imgui"]

[dependencies]
veyra = { path = "../../veyra" }
```

Bouw met een C++-compiler voor Dear ImGui, bijvoorbeeld MSVC op Windows
of de Xcode Command Line Tools op macOS. Voor een distributiebuild kun je
de feature weglaten. Bouw dan specifiek het gamepakket. Bij een volledige
workspace-build activeert [Orbit Lab](./dev_tools.md) de feature ook.

## Probeer de panelen in Clover Crossing

```powershell
cargo run --release -p sprite_example --features imgui
```

Druk op **F10** om het venster te openen of te sluiten. Je kunt het aan de
titelbalk verplaatsen en aan de hoek groter maken.

ImGui gebruikt logische vensterpunten voor de lay-out. Op een Retina-scherm
met schaalfactor 2 krijgt een paneel van 450 punten 900 fysieke pixels.
De cursor wordt naar dezelfde logische coördinaten omgerekend.

| Tab | Gebruik |
| --- | --- |
| Scene | Bekijk de actieve scène, stapeldiepte en aantallen objecten en sprites. |
| Objects | Selecteer de speler of een decorstuk. Wijzig de spelerpositie, automatisch rennen, minikaart of routehulp. De game weigert geblokkeerde posities. |
| Assets | Filter de geladen texturen op naam en klik op een regel voor een voorbeeld. |
| Animation | Speel de huidige speleranimatie apart af, pauzeer of kies een frame. |
| Camera | Schakel vloeiend volgen in of wijzig het cameramiddelpunt met Free camera. Clover Crossing gebruikt een vaste pixelschaal. |
| Profiler | Kies frame, update, draw of present. Bevries de grafiek of wis de metingen. |
| Console | Typ `help`, `pos`, `fps` of `guide` en druk op Enter. |

Live wijzigingen aan de speltoestand kunnen bij het opslaan in een save
terechtkomen. De console geeft tekst terug aan de game. Alleen de game
bepaalt welke opdrachten ze accepteert.

## Een eigen inspector

Maak één `Gui` per actief programma op de thread van je gamelus.
Een tweede gelijktijdige Dear ImGui-context is standaard niet mogelijk.
De context wordt vrijgegeven bij het laten vallen van `Gui`.
Gebruik `Gui::new` voor een eigen stijl of lettertypen vóór het opbouwen
van de lettertypeatlas. `veyra::imgui` exporteert de gebruikte ImGui-versie.

```rust
use std::time::Duration;
use veyra::{Canvas, Color, Game, Input, Key, Profiler, WindowConfig};
use veyra::devtools::{Gui, Panels, game_input};
use veyra::imgui::Condition;

#[derive(Default)]
struct Spel {
    gui: Gui,
    panels: Panels,
    profiler: Profiler,
    size: [usize; 2],
    x: f32,
    exit: bool,
}

impl Game for Spel {
    fn window_changed(&mut self, w: u32, h: u32, _: bool) {
        self.size = [w as usize, h as usize];
    }

    fn profiler(&mut self) -> Option<&mut Profiler> {
        Some(&mut self.profiler)
    }

    fn update(&mut self, dt: f32, input: &Input) {
        let ui = self.gui.begin(input, Duration::from_secs_f32(dt), self.size);
        let spel = game_input(input, ui.io());
        self.exit = spel.is_key_just_pressed(Key::Escape);
        if spel.is_key_down(Key::Right) {
            self.x += 50.0 * dt;
        }
        ui.window("Inspector").size([360., 320.], Condition::FirstUseEver).build(|| {
            self.panels.scene(ui, "Wereld", 1, 1);
            self.panels.object(ui, &["Speler"], |_, ui| {
                ui.slider("X", 0., 600., &mut self.x);
            });
            self.panels.profiler(ui, &mut self.profiler);
        });
    }

    fn draw(&mut self, canvas: &mut Canvas) {
        canvas.clear(Color::BLACK);
        canvas.fill_rect(self.x, 350., 20., 20., Color::CYAN);
        self.gui.render(canvas, None);
    }

    fn exit_requested(&self) -> bool { self.exit }
}

let config = WindowConfig::new("Inspector", 640, 400)
    .with_close_on_escape(false)
    .with_fullscreen_key(None);
let mut spel = Spel::default();
spel.window_changed(config.width, config.height, true);
spel.update(1. / 60., &Input::new());
spel.draw(&mut Canvas::new(640, 400));
```

Start de interactieve versie met `veyra::run_game(config, Spel::default())`
in plaats van de handmatige test vanaf `let mut spel`. De gamelus start
elk frame met `begin`. Gebruik daarna `game_input` voor je spelbesturing.
Het filter laat toetsenbord en muis afzonderlijk door. Het onderdrukt ook
tekst, scrollen, slepen en actiegebeurtenissen voor een overgenomen apparaat.
Automatische venstertoetsen worden vóór de update verwerkt. Schakel ze uit
als je Escape en volledig scherm zelf via de gefilterde invoer wilt afhandelen.

## Sprites en animaties

Geef bij het tekenen dezelfde `AssetStore` mee als bij het maken van de
panelen. De viewer gebruikt de bronregio van de sprite en de eigen
frameduren van de clip. De spelanimatie loopt onafhankelijk door.

```rust
use std::time::Duration;
use veyra::{Animation, AssetStore, Canvas, Input, Texture};
use veyra::devtools::{Gui, Panels};

let mut store = AssetStore::default();
let id = store.insert_texture(Texture {
    width: 2, height: 1, pixels: vec![0xffffcc00, 0xff00ccff],
});
let sprite = store.full_sprite(id, (0, 0)).unwrap();
let clip = Animation::new(vec![sprite], 6.).unwrap();
let mut gui = Gui::default();
let mut panels = Panels::default();
let mut canvas = Canvas::new(720, 480);
let ui = gui.begin(&Input::new(), Duration::from_millis(16), [720, 480]);
ui.window("Assets").build(|| panels.assets(ui, &store));
ui.window("Sprite").build(|| panels.sprite(ui, &store, sprite));
ui.window("Animation").build(|| panels.animation(ui, &store, &clip));
gui.render(&mut canvas, Some(&store));
```

## Andere renderers

Sluit elk geopend frame één keer af. Gebruik `Gui::render` voor de
CPU-renderer of `Gui::draw_data` om de tekenlijsten zelf te verwerken.
De panelen werken met `imgui::Ui` en hebben geen toegang tot canvaspixels.
De CPU-renderer gebruikt textuur-ID 1 voor de lettertypeatlas en daarna
de index in de opgegeven assetstore plus 2. Hij zet posities en clipgebieden
via de framebuffer-schaal om naar fysieke canvaspixels en slaat eigen
rendercallbacks over. Geef aan `Gui::begin` de fysieke canvasafmetingen,
zoals de maten uit `Game::window_changed`.
De daadwerkelijke `wgpu`-backend staat gepland voor fase 4.
