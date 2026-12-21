# Een tekstveld bewerken

`TextEdit` bewaart één regel tekst met een cursor, selectie en horizontale scrollpositie. Laat je menu bepalen welk veld focus heeft. Alleen dat veld ontvangt `update`. De engine tekent de selectie en laat de cursor knipperen als je bij `draw` de focus en de verstreken seconden doorgeeft.

Start vanuit de workspace het interactieve voorbeeld. Bewerk de titel en gebruik Tab om de vier [weergavemodi](./text_layout.md) te vergelijken.

```sh
cargo run -p veyra --example text_lab --features clipboard
```

## Een naam invoeren

```rust
use veyra::{Canvas, Color, FontStore, Input, Rect, TextEdit, TextStyle};

fn frame(veld: &mut TextEdit, input: &Input, canvas: &mut Canvas,
         fonts: &FontStore, focus: bool, seconden: f32) {
    if focus {
        veld.update(input);
    }
    let vak = Rect::new(16.0, 20.0, 180.0, 28.0);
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

De optionele feature gebruikt `arboard` voor tekst. Als het systeemklembord onbereikbaar is, blijft de selectie bij knippen behouden. De game regelt bevestigen, annuleren en wisselen van focus. Het veld ondersteunt toetsenbordselectie en programmatische selectie. Muisselectie en een eigen IME-compositievenster zijn nog niet ingebouwd.
