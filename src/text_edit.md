# Een tekstveld bewerken

`TextEdit` bewaart één regel tekst met een cursor, selectie en horizontale scrollpositie. Laat je menu bepalen welk veld focus heeft. Alleen dat veld ontvangt `update`. De engine tekent de selectie en laat de cursor knipperen als je bij `draw` de focus en de verstreken seconden doorgeeft.

## Een naam invoeren

```rust,no_run
use veyra::{Canvas, Color, FontStore, Input, Rect, TextEdit, TextStyle};

fn frame(veld: &mut TextEdit, input: &Input, canvas: &mut Canvas,
         fonts: &FontStore, focus: bool, seconden: f32) {
    let vak = Rect::new(16.0, 20.0, 180.0, 28.0);
    if focus {
        let resultaat = veld.update_field(input, fonts, vak, TextStyle::default());
        if resultaat.changed { println!("Gewijzigd"); }
        if resultaat.submitted { println!("Bevestigd {}", veld.text()); }
    }
    canvas.fill_bounds(vak, Color::hex(0x282640));
    veld.draw(canvas, fonts, vak, TextStyle::default(), focus, seconden);
}

fn main() {
    let mut naam = TextEdit::new("Studio", 18);
    naam.select(0, naam.len());
    naam.insert("Café Noord");
    assert_eq!(naam.text(), "Café Noord");
    let mut canvas = Canvas::new(220, 70);
    frame(&mut naam, &Input::new(), &mut canvas, &FontStore::default(), true, 0.1);
}
```

Bewaar het veld tussen frames. De limiet in `new`, de indices in `select(anker, cursor)`, `cursor()` en `len()` tellen grafeemclusters. `selected()` geeft de geselecteerde tekst. `insert` vervangt de selectie en filtert besturingstekens. `backspace` wist links en `delete` rechts. Bij een selectie wissen beide de hele selectie.

| Toets | Bewerking |
| --- | --- |
| Links, rechts | Eén zichtbaar teken verplaatsen |
| Home, End | Naar het begin of einde |
| Shift met een van deze toetsen | Selectie uitbreiden of verkleinen |
| Ctrl+A of Cmd+A | Alles selecteren |
| Ctrl+C, X, V of Cmd+C, X, V | Kopiëren, knippen en plakken met de feature `clipboard` |

De optionele feature gebruikt `arboard` voor tekst. Als het systeemklembord onbereikbaar is, blijft de selectie bij knippen behouden. De game regelt annuleren, focus en de actie na bevestiging. Gebruik per frame één van de drie invoermethoden.

- `update` verwerkt het toetsenbord.
- `update_result` geeft ook aan of de inhoud veranderde en of Enter werd ingedrukt.
- `update_field` gebruikt daarnaast de positie van de linkermuisknop. Klik om de cursor te plaatsen of sleep om te selecteren. Geef dezelfde rechthoek, lettertypen en stijl door als bij `draw`. De muis en het veld moeten hetzelfde coördinatenstelsel gebruiken.

Pijltjes, Backspace en Delete herhalen na 0,4 seconden elke 0,05 seconde. Houd Ctrl vast om per woord te bewegen of te wissen. Op macOS werken hiervoor Command en linker Option. Shift breidt de selectie uit. De cursor springt over hele grafemen, ook bij samengestelde emoji en losse accenttekens. Een eigen IME-compositievenster is nog niet ingebouwd.
