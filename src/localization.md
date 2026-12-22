# Lokalisatie en taalkeuze

Bewaar een `Localization` in je game. Geef elke tekst een vaste sleutel, zoals `menu.play`. De taal mag veranderen terwijl het menu openstaat. De knop behoudt zijn eigen `UiId` en daarmee zijn focus.

## Een menu vertalen

Laad de teksten bij het starten en vraag het label bij het tekenen op. `text` leent de tekst uit de geladen vertalingen. Met `insert` voeg je één tekst toe of overschrijf je een bestaande tekst.

```rust
use veyra::{Canvas, Localization, Rect, Ui, UiControl};

let mut taal = Localization::new("en");
taal.load_json("en", r#"{"menu.play":"Play","menu.quit":"Quit"}"#)?;
taal.load_json("nl", r#"{"menu.play":"Spelen"}"#)?;
taal.insert("nl-BE", "menu.quit", "Afsluiten");
taal.set_locale("nl-BE");

let ui = Ui::new();
let mut canvas = Canvas::new(320, 180);
let knop = UiControl::new(1, Rect::new(20., 20., 180., 36.));
ui.button(&mut canvas, knop, taal.text("menu.play"));
assert_eq!(taal.text("menu.play"), "Spelen");
assert_eq!(taal.text("menu.quit"), "Afsluiten");

taal.set_locale("nl-NL");
assert_eq!(taal.text("menu.quit"), "Quit");
assert_eq!(taal.get("menu.help"), None);
assert_eq!(taal.text("menu.help"), "menu.help");
# Ok::<(), serde_json::Error>(())
```

Voor elke sleutel zoekt Veyra eerst in de gekozen taalvariant, daarna in steeds kortere varianten en ten slotte in de standaardtaal en diens varianten. Zo zoekt `nl-BE` met standaardtaal `en` achtereenvolgens in `nl-be`, `nl` en `en`. Een lege vertaling blijft leeg. Sleutels zijn hoofdlettergevoelig.

`locale()` geeft de gekozen taalcode in kleine letters met koppeltekens. `NL_be` en `nl-BE` verwijzen dus naar dezelfde taal. Gebruik `locales()` voor een alfabetisch gesorteerde lijst van geladen taalcodes. Je game kan de gekozen code bewaren in een [savegame](./save.md).

## Taalbestanden laden

Gebruik per taal een UTF-8-bestand met één JSON-object. Alle waarden zijn tekenreeksen. Een punt in een sleutel hoort bij de naam. Een voorbeeld voor `assets/lang/nl.json` is hieronder te zien.

```json
{
  "menu.play": "Spelen",
  "score": "{naam} heeft {punten} punten."
}
```

Voor een portable build met een map `assets` naast de executable of in de resources van de app kun je het pad als volgt opbouwen.

```rust,no_run
use veyra::{Localization, paths::resource_dir};

let mut taal = Localization::new("nl");
taal.load_file("nl", resource_dir()?.join("assets/lang/nl.json"))?;
# Ok::<(), std::io::Error>(())
```

Een succesvolle aanroep van `load_json` of `load_file` vervangt alle teksten voor die taal. Bij een leesfout of ongeldige JSON blijven de vorige teksten beschikbaar.

## Namen en getallen invullen

Met benoemde parameters kan iedere vertaling een eigen woordvolgorde gebruiken. Onbekende parameters blijven zichtbaar. Veyra verwerkt ingevoegde waarden één keer.

```rust
use veyra::Localization;

let mut taal = Localization::new("nl");
taal.insert("nl", "score", "{naam} heeft {punten} punten.");
let punten = 42;
let bericht = taal.format("score", &[("naam", "Sam"), ("punten", &punten.to_string())]);
assert_eq!(bericht, "Sam heeft 42 punten.");
```

Je game kiest zelf de juiste enkelvouds- of meervoudstekst en de getalopmaak. Gebruik een [lettertype](./text.md) dat de tekens van de gekozen taal bevat en controleer bij langere vertalingen de ruimte in je [interface](./ui.md).
