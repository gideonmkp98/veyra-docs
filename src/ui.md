# Interface, focus en scrollen

Start vanuit de projectroot met `cargo run -p ui_showcase`. De [landschapsstudio](#de-landschapsstudio) laat zien hoe je knoppen, een tekstveld, een schuifregelaar en een scrollbare lijst in één scherm gebruikt.

## Een scherm opbouwen

Bewaar één `Ui` per zelfstandige interface. De game bewaart de instellingen, de tekst en de scrollpositie. Gebruik per element een vaste, unieke `UiId`. Een veranderend label of een andere positie verandert die identiteit niet.

Bereken de rechthoeken op één plek. Geef de actieve elementen in `Game::update` aan `Ui::update` en lees vervolgens de resultaten uit. Teken in `Game::draw` met dezelfde rechthoeken. Het onderstaande programma gebruikt fysieke vensterpixels.

```rust,no_run
use veyra::{Canvas, Game, Input, Rect, Ui, UiControl, UiLayout, UiTheme, WindowConfig, run_game};

#[derive(Default)]
struct Menu {
    ui: Ui,
    licht: bool,
    volume: f32,
    stoppen: bool,
}

fn knoppen() -> [UiControl; 3] {
    let mut rij = UiLayout::vertical(Rect::new(28., 60., 244., 140.))
        .with_padding(8.).with_spacing(12.);
    [
        UiControl::new(1, rij.next_rect(28.)),
        UiControl::new(2, rij.next_rect(24.)),
        UiControl::new(3, rij.next_rect(32.)),
    ]
}

impl Game for Menu {
    fn update(&mut self, _: f32, input: &Input) {
        let controls = knoppen();
        self.ui.update(input, &controls);
        if self.ui.update_checkbox(controls[0], &mut self.licht) {
            self.ui.set_theme(if self.licht { UiTheme::light() } else { UiTheme::dark() });
        }
        self.ui.update_slider(controls[1], &mut self.volume, 0., 1.);
        self.stoppen = self.ui.clicked(3);
    }

    fn draw(&mut self, c: &mut Canvas) {
        let [licht, volume, stop] = knoppen();
        c.clear(self.ui.theme.background);
        self.ui.window(c, Rect::new(16., 16., 268., 196.), "Instellingen");
        self.ui.checkbox(c, licht, "Licht thema", self.licht);
        self.ui.slider(c, volume, self.volume, 0., 1.);
        self.ui.button(c, stop, "Afsluiten");
    }

    fn exit_requested(&self) -> bool { self.stoppen }
}

fn main() {
    run_game(WindowConfig::new("Menu", 300, 228), Menu::default());
}
```

Met `UiLayout::horizontal` bepaalt `next_rect` de breedte. Bij `vertical` bepaalt de methode de hoogte. `space` reserveert extra ruimte. `remaining` geeft de resterende maat terug. Een layout snijdt niets af. Gebruik daarvoor [Canvas::with_clip](canvas.md) of een scrollgebied.

## De interface schalen

Stel de schaal in vóór `Ui::update` en houd hem gelijk tot het tekenen klaar is. Bij `1.5` wordt een knop van 100 bij 24 logische eenheden 150 bij 36 canvaspixels. De spelwereld behoudt haar eigen schaal. De standaard is `1.0`. Positieve waarden worden begrensd tussen `0.5` en `4.0`. Ongeldige waarden herstellen de standaard. Een nieuw thema of `reset()` behoudt de schaal.

```rust
use veyra::{Canvas, Input, Rect, Ui, UiControl};

let mut canvas = Canvas::new(960, 540);
let mut ui = Ui::new();
ui.set_scale(1.5);
let formaat = ui.logical_size(&canvas);
let knop = UiControl::new(1, Rect::new(formaat.x - 116., 16., 100., 24.));
assert_eq!(ui.canvas_rect(knop.bounds), Rect::new(786., 24., 150., 36.));

// Gebruik in Game::update de ontvangen invoer.
ui.update(&Input::new(), &[knop]);
ui.button(&mut canvas, knop, "Menu");
```

Laat de maten in `UiLayout` en `UiControl` logisch. Gebruik `logical_size` om elementen na een schaal- of vensterwijziging opnieuw uit te lijnen. Een vaste lay-out kan bij vergroting buiten het scherm vallen. Voor eigen tekenopdrachten leveren `ui.canvas_rect(rect)` en `ui.text_style()` de geschaalde maten. De ingebouwde bitmapletters ronden af op hele pixelstappen. Houd bij tussenliggende schalen extra ruimte vrij voor labels.

Bij `update_with_viewport` zet Veyra eerst vensterposities om naar canvaspixels en daarna naar logische eenheden. `ui.mouse_position()` geeft die logische positie terug. De zwarte balken buiten het canvas blijven buiten de interface.

Gebruik voor geschaalde lijsten `draw_scaled` en `scrollbar_scaled`. De uitsnede en schuifbalk schalen mee. De callback krijgt de inhoud nog steeds in logische eenheden. De bestaande `draw` en `scrollbar` werken in canvaspixels.

```rust
use veyra::{Canvas, Rect, ScrollState, Ui};

let mut ui = Ui::new();
ui.set_scale(2.);
let mut canvas = Canvas::new(640, 360);
let mut lijst = ScrollState::new();
let vak = Rect::new(10., 10., 200., 100.);
lijst.update(&ui, vak, 240., 24.);
lijst.draw_scaled(&ui, &mut canvas, vak, 240., |c, inhoud| {
    for i in 0..10 {
        let rij = Rect::new(inhoud.x, inhoud.y + i as f32 * 24., 190., 24.);
        ui.label(c, rij, &format!("Regel {}", i + 1));
    }
});
lijst.scrollbar_scaled(&ui, &mut canvas, vak, 240.);
```

## Focus en lagen

- Tab gaat naar het volgende beschikbare element. Shift+Tab gaat terug. Enter en spatie activeren een knop. Links en rechts wijzigen een schuifregelaar in stappen van één procent.
- Een klik vereist indrukken en loslaten op hetzelfde element. Een schuifregelaar blijft tijdens een sleepbeweging actief buiten zijn rechthoek. Escape en focusverlies annuleren de actieve bediening. Kies `with_close_on_escape(false)` in de vensterconfiguratie als Escape in je menu moet blijven.
- Registreer elementen in tekenvolgorde. Bij overlap krijgt het laatste element voorrang. Een uitgeschakeld element met `with_enabled(false)` blokkeert een onderliggende knop. Een volledig afgeknipt element krijgt geen focus.
- Gebruik `wants_pointer()` en `wants_keyboard()` om invoer voor spelacties te onderdrukken. Alleen geregistreerde elementen doen mee aan de muiscontrole. Een paneel is op zichzelf decoratief.
- `dialog` tekent de donkere achtergrond en een venster met titel. Voor een modale dialoog geef je alleen de dialoogknoppen aan de update door. Roep bij het openen `reset()` en bijvoorbeeld `set_focus(annuleren.id)` aan. Sla de update van de achterliggende interface en spelwereld over zolang het venster open is.

## Tekstvelden op een virtueel canvas

Bewaar een [TextEdit](text_edit.md) en een `FontStore` in de game. Bereken in `window_changed` de [PixelViewport](sprites.md) opnieuw met dezelfde schaalmodus als bij het tekenen. Bij gebruik van `update_with_viewport` zet Veyra ook de muispositie van het tekstveld om. Klikken in de zwarte balken selecteert geen element.

```rust,no_run
use veyra::{Canvas, FontStore, Input, PixelViewport, Rect, TextEdit, Ui, UiControl};

const NAAM: UiControl = UiControl::new(8, Rect::new(12., 12., 196., 30.));

fn invoer(ui: &mut Ui, input: &Input, view: PixelViewport, fonts: &FontStore, naam: &mut TextEdit) {
    ui.update_with_viewport(input, &[NAAM], view);
    let status = ui.update_text_field(input, fonts, NAAM, naam);
    if status.submitted {
        println!("Naam gekozen {}", naam.text());
        ui.clear_focus();
    }
}

fn teken(ui: &Ui, c: &mut Canvas, fonts: &FontStore, naam: &mut TextEdit, seconden: f32) {
    ui.text_field(c, fonts, NAAM, naam, seconden);
}
```

Gebruik voor een tekstveld `submitted` voor Enter en `changed` voor veranderingen. Laat `TextEdit` zelf de spaties verwerken. Geef voor de knipperende cursor de verstreken tijd in seconden mee.

## De landschapsstudio

In `examples/ui_showcase/src/main.rs` verandert het kleurenpalet met een klik. Het muiswiel verplaatst de lijst. Een `ScrollState` bewaart de verticale verschuiving. Gebruik `clipped` voor zowel het tekenen als de muiscontrole van gedeeltelijk zichtbare knoppen. De schuifbalk geeft de positie weer. Je kunt hem niet verslepen.

```rust,no_run
use veyra::{Canvas, Input, Rect, ScrollState, Ui, UiControl, UiLayout};

const LIJST: Rect = Rect::new(12., 12., 180., 96.);
const HOOGTE: f32 = 8. * 30.;

fn rijen(scroll: &ScrollState) -> [UiControl; 8] {
    let mut layout = UiLayout::vertical(scroll.content_rect(LIJST, HOOGTE)).with_spacing(2.);
    std::array::from_fn(|i| UiControl::new(i as u64, layout.next_rect(28.)).clipped(LIJST))
}

fn update(ui: &mut Ui, input: &Input, scroll: &mut ScrollState) {
    ui.update(input, &rijen(scroll));
    scroll.update(ui, LIJST, HOOGTE, 30.);
}

fn draw(ui: &Ui, c: &mut Canvas, scroll: &ScrollState) {
    scroll.draw(c, LIJST, HOOGTE, |c, _| {
        for rij in rijen(scroll) {
            ui.button(c, rij, &format!("Rij {}", rij.id + 1));
        }
    });
    scroll.scrollbar(c, &ui.theme, LIJST, HOOGTE);
}
```

## In de praktijk met Clover Crossing

Start `cargo run -p sprite_example`. Het hoofdmenu en de hulp gebruiken `UiLayout`. Met O wijzig je de spelopties via selectievakjes. F3 opent twee `TextEdit`-velden. Bevestig met Apply en sla met F5 op om de namen in dat vak te bewaren. De inventaris (I) en de winkel gebruiken dezelfde `ScrollState` voor de zichtbare rijen en de klikgebieden. Gebruik het muiswiel of de pijltjestoetsen en sluit met Tab.
