# Scènes en overgangen

Een `SceneStack<S>` bewaart de scènes van je game en één gedeelde waarde van type `S`. De bovenste scène ontvangt `update`. Een menu kan de wereld eronder zichtbaar laten en toch de simulatie pauzeren. De stapel implementeert [Game](architecture.md), dus je kunt hem rechtstreeks aan `run_game` geven.

## Twee werelden proberen

Start vanuit de projectroot met `cargo run -p scene_showcase`. De code staat in `examples/scene_showcase/`. Je begint in Zonvallei. Loop met **WASD** of de **pijltjestoetsen** naar de poort rechtsboven. Druk op **E** zodra de bestemming verschijnt. In Maanbaai brengt de poort je terug.

Met **Escape** open je het pauzemenu. Kies met de muis of Tab en Enter een ander overgangseffect. De reisteller en effectkeuze blijven bewaard omdat ze in de gedeelde spelstatus staan. De camera, positie en loopanimatie horen bij de huidige locatie. Het pauzemenu bedekt die locatie zonder haar te vervangen.

## Een speelbare scène en een pauzelaag

Dit voorbeeld werkt zonder bestanden. Druk op spatie om te tellen, op Escape om te pauzeren en op Q om vanuit de pauzelaag af te sluiten. Schakel automatisch afsluiten met Escape uit zodat de game die toets ontvangt.

```rust,no_run
use veyra::{Canvas, Color, Input, Key, Scene, SceneAction, SceneStack,
            Transition, Vec2, WindowConfig, run_game};

struct Wereld;
struct Pauze;

impl Scene<u32> for Wereld {
    fn update(&mut self, score: &mut u32, _: f32, input: &Input) -> SceneAction<u32> {
        if input.is_key_just_pressed(Key::Escape) {
            return SceneAction::push(Pauze);
        }
        if input.is_key_just_pressed(Key::Space) {
            *score += 1;
        }
        SceneAction::stay()
    }

    fn draw(&mut self, score: &u32, c: &mut Canvas) {
        c.clear(Color::hex(0x24445a));
        c.draw_text(&format!("Score {score}"), Vec2::new(20., 20.), Color::WHITE);
    }
}

impl Scene<u32> for Pauze {
    fn is_overlay(&self) -> bool { true }

    fn update(&mut self, _: &mut u32, _: f32, input: &Input) -> SceneAction<u32> {
        if input.is_key_just_pressed(Key::Escape) {
            return SceneAction::pop();
        }
        if input.is_key_just_pressed(Key::Q) {
            return SceneAction::clear().with_transition(Transition::fade_out(0.3));
        }
        SceneAction::stay()
    }

    fn draw(&mut self, _: &u32, c: &mut Canvas) {
        c.fill_rect(0., 0., c.width as f32, c.height as f32, Color::BLACK.with_alpha(150));
        c.draw_text("Pauze   ESC verder   Q stoppen", Vec2::new(20., 80.), Color::WHITE);
    }
}

fn main() {
    let mut scenes = SceneStack::new(0_u32);
    scenes.push(Wereld);
    run_game(WindowConfig::new("Mijn game", 640, 360).with_close_on_escape(false), scenes);
}
```

De stapel bezit de scènes. Daardoor mogen ze verschillende Rust-typen hebben en kunnen ze hun eigen gegevens bewaren. Gebruik voor gedeelde gegevens een eigen struct, bijvoorbeeld met een inventaris en geladen assets. Zonder gedeelde gegevens volstaan `SceneStack::new(())`, `impl Scene` en `SceneAction`. De stapel biedt ook `shared()`, `shared_mut()`, `len()` en `is_empty()`.

## Wat er bij een wissel gebeurt

Geef in `Scene::update` één `SceneAction` terug. De engine past het verzoek toe zodra de methode klaar is. De nieuwe scène krijgt haar eerste update op zijn vroegst in het volgende frame. Zo verwerkt een knop die een menu opent dezelfde klik maar één keer. Een ingedrukte muisknop blijft voor de volgende scène verborgen tot en met het loslaten. Een nieuwe druk binnen datzelfde frame blijft werken. Gebruik voor eenmalige toetsen zoals Escape en E `is_key_just_pressed`. Vastgehouden bewegingstoetsen blijven beschikbaar na de wissel.

| Actie | Volgorde van de optionele methoden |
| --- | --- |
| `stay()` | De actieve scène blijft actief. |
| `push(nieuw)` | De vorige scène krijgt `on_pause`, daarna krijgt de nieuwe `on_enter`. |
| `pop()` | De bovenste scène krijgt `on_exit`, daarna krijgt de vorige `on_resume`. |
| `replace(nieuw)` | De bovenste scène krijgt `on_exit` en de nieuwe `on_enter`. Onderliggende scènes blijven gepauzeerd. |
| `clear()` | Alle scènes krijgen van boven naar beneden `on_exit`, zonder tussentijds hervatten. |

Ook bij het opruimen van de stapel worden de resterende scènes afgesloten. Een lege stapel vraagt de eventloop te stoppen zodra een eventuele overgang is afgelopen.

Standaard vult een scène zelf het hele canvas. Met `is_overlay() == true` tekent Veyra eerst de dichtstbijzijnde onderliggende, schermvullende scène en daarna de zichtbare lagen van onder naar boven. Alleen de bovenste laag verwerkt invoer. Gebruik voor een pauzemenu bijvoorbeeld [Ui::dialog](ui.md). Laat gameplay en animaties in `update` lopen, zodat tekenen vanuit een pauzelaag de wereld niet verder laat bewegen.

## Een ingang en bestemming kiezen

Geef de startpositie mee aan de constructor van de nieuwe scène. Zo bepaalt de game zelf welke deur bij welke ingang uitkomt. Gebruik `replace` voor een reis waarbij de vorige locatie mag verdwijnen. Gebruik `push` en `pop` om dezelfde locatie met alle lokale gegevens terug te krijgen.

```rust,no_run
use veyra::{Canvas, Color, Input, Scene, SceneAction, SceneStack, SlideDirection, Transition, Vec2};

struct Kamer { ingang: Vec2 }

impl Scene for Kamer {
    fn update(&mut self, _: &mut (), _: f32, _: &Input) -> SceneAction {
        SceneAction::stay()
    }

    fn draw(&mut self, _: &(), c: &mut Canvas) {
        c.clear(Color::BLACK);
        c.fill_rect(self.ingang.x, self.ingang.y, 12., 12., Color::CYAN);
    }
}

fn ga_naar_binnen() -> SceneAction {
    let kamer = Kamer { ingang: Vec2::new(48., 96.) };
    SceneAction::replace(kamer).with_transition(
        Transition::slide(0.4, SlideDirection::Left)
    )
}

fn wissel_van_buitenaf(stapel: &mut SceneStack) {
    stapel.replace_with_transition(
        Kamer { ingang: Vec2::new(80., 24.) },
        Transition::fade(0.5),
    );
}
```

## De overgang kiezen

De duur is in seconden. Nul, negatieve en niet-eindige waarden geven een directe wissel. Gebruik `with_transition` op de gewenste actie, ook bij `push` en `pop`. Buiten een scène kun je `push`, `pop`, `replace`, `replace_with_transition`, `clear` en `apply(actie)` direct aanroepen.

| Effect | Beeld |
| --- | --- |
| `Transition::fade(0.6)` | Het oude beeld wordt in 0,3 seconde zwart. Het nieuwe verschijnt in de volgende 0,3 seconde. |
| `Transition::fade_in(0.3)` | Het nieuwe beeld verschijnt vanuit zwart. |
| `Transition::fade_out(0.3)` | Het oude beeld vervaagt naar zwart. Daarna volgt direct de bestemming of afsluiting. |
| `Transition::crossfade(0.4)` | Het oude beeld vloeit over in het nieuwe. |
| `Transition::slide(0.4, richting)` | Beide beelden schuiven in de gekozen richting. Kies `Left`, `Right`, `Up` of `Down` van `SlideDirection`. |

Bij een overgang met een uitgaand beeld roept de stapel vóór de wissel nog een keer `draw` aan om dat beeld vast te leggen. Vóór de eerste bekende canvasgrootte is het vertrekbeeld zwart. De levenscyclusmethoden lopen bij de wissel zelf. Zolang `is_transitioning()` waar is, verwerkt de stapel de overgangstijd en krijgt geen scène een gameplay-update. De eerste nieuwe update volgt na het afrondende frame. Een nieuwe externe opdracht kan een lopende overgang onderbreken.

## Venster en virtueel canvas

De actieve scène kan `frame_limit` en `take_window_requests` gebruiken zoals bij [Game](window.md). `window_changed` bereikt ook gepauzeerde scènes, zodat een achtergrond bij een resize blijft passen. Bij het openen van een scène geeft de stapel de laatst bekende vensterinformatie na `on_enter` door.

De demo gebruikt een virtueel canvas van 384 × 216. De buitenste `Game` geeft die afmetingen aan de stapel door en bewaart de fysieke [PixelViewport](sprites.md) in de gedeelde status. Het menu gebruikt `Ui::update_with_viewport`. Bij deze opzet moet de buitenste game zelf ook `exit_requested` van de stapel doorgeven.

## Actieve scène inspecteren

Met `stack.active_name()` lees je de naam van de bovenste scène of `None` bij een lege stack. Standaard gebruikt Veyra de Rust-typenaam. Geef met `Scene::debug_name` een herkenbare naam aan schermen die hetzelfde type delen. Zie de [debugweergave](./debug.md).
