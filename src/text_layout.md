# Tekst indelen en hergebruiken

Een dialoog, knop of scorebord hoeft zijn regels alleen opnieuw te berekenen als de inhoud, de beschikbare breedte of de stijl verandert. Bewaar de `TextLayout` bij je speltoestand. De lay-out bezit zijn tekengegevens en leent de oorspronkelijke tekst niet. Gebruik bij het tekenen dezelfde `FontStore` die de lettertypen en pictogrammen bevat.

## Een dialoog laten verschijnen

```rust,no_run
use veyra::{Canvas, Color, FontStore, Rect, TextLayout, TextOverflow, TextStyle};

fn dialoog(fonts: &FontStore) -> TextLayout {
    let stijl = TextStyle::new(Color::WHITE)
        .with_scale(2)
        .with_overflow(TextOverflow::Ellipsis)
        .with_max_lines(2)
        .with_clip_bounds(true);
    fonts.layout("Welkom in het café. Neem gerust plaats aan het raam.", Some(240.0), stijl)
}

fn main() {
    let fonts = FontStore::default();
    let mut canvas = Canvas::new(280, 100);
    let mut tekst = dialoog(&fonts);
    let vak = Rect::new(20.0, 20.0, 240.0, 60.0);
    let afmeting = tekst.size();
    assert!(tekst.line_count() <= 2);
    for zichtbaar in 0..30 {
        canvas.clear(Color::BLACK);
        tekst.set_visible(Some(zichtbaar));
        canvas.draw_layout(&fonts, &tekst, vak, 0.0);
        assert_eq!(tekst.size(), afmeting);
    }
    tekst.set_visible(None);
}
```

Roep in een spel per frame één keer `set_visible` en `draw_layout` aan. De tijd in de laatste parameter is in seconden. De engine telt zichtbare tekens als grafeemclusters. Een letter en een gecombineerd accent verschijnen samen. De volledige tekst bepaalt de uitlijning, ook als je nog maar één teken ziet.

## Wat gebeurt er aan de rand?

| Modus | Gedrag |
| --- | --- |
| `Wrap` | Breekt bij woorden af. Een te lang woord splitst op grafeemgrenzen. Dit is de standaard. |
| `Clip` | Houdt de tekst op één regel per expliciet regeleinde en snijdt buiten het kader af. |
| `Ellipsis` | Reserveert ruimte voor drie punten wanneer de tekst niet past. Standaard één regel. Met `with_max_lines(2)` wordt eerst afgebroken. Als zelfs de punten niet passen blijft die regel leeg. |
| `ShrinkToFit` | Verkleint de tekst tot de opgegeven breedte. De minimale aanvraag is 4 px. Een bitmapletter blijft minstens één rastereenheid groot. Wat dan nog uitsteekt wordt afgeknipt. |

Gebruik `Some(breedte)` bij het voorbereiden van een lay-out voor een tekstvak. Geef bij het tekenen een vak met dezelfde breedte mee. Een andere positie of animatietijd vraagt geen nieuwe lay-out. Met `None` blijft de breedte vrij. `with_max_lines` begrenst het aantal regels. De hoogte van het kader bepaalt het zichtbare gebied bij clipping. Voor `Wrap` zet je clipping expliciet aan.

## Kleuren, animatie en pictogrammen

```rust,no_run
use veyra::{AssetStore, Canvas, Color, FontStore, Rect, TextStyle, Texture};

fn main() -> Result<(), String> {
    let mut assets = AssetStore::default();
    let mut fonts = FontStore::default();
    let goud = Color::hex(0xffcc44).to_argb_u32();
    let id = assets.insert_texture(Texture {
        width: 3, height: 3,
        pixels: vec![0, goud, 0, goud, goud, goud, 0, goud, 0],
    });
    fonts.register_icon("munt", &assets, assets.full_sprite(id, (0, 0))?)?;
    let stijl = TextStyle::new(Color::WHITE)
        .with_outline(Color::BLACK)
        .with_outline_width(2);
    let tekst = fonts.layout_rich(
        "[bold]Buit[/bold] [icon=munt] [wave][color=#ffcc44]250[/color][/wave]",
        Some(300.0), stijl,
    );
    let mut canvas = Canvas::new(340, 80);
    canvas.draw_layout(&fonts, &tekst, Rect::new(20.0, 16.0, 300.0, 48.0), 0.4);
    Ok(())
}
```

Registreer een sprite eenmaal bij het laden van de assets. `register_icon` bewaart een kopie in de fontstore en schaalt die mee met de tekst. Gebruik `[size=24]groot[/size]`, `[shake]alarm[/shake]` of combineer opmaak door de binnenste tag eerst te sluiten. Een dubbele openingshaak `[[` toont één letterlijke haak. Voor onbewerkte spelersnamen gebruik je `layout`. Onbekende tags blijven zichtbaar.

`Canvas::draw_rich_text` is de korte route voor ingebouwde letters zonder animatieklok. Geef voor animaties de verstreken seconden door aan `draw_layout`. Met `with_gradient(Color::CYAN)` verloopt de kleur horizontaal per letter op elke regel. De randbreedte is begrensd op acht stappen van het letterraster. Laat ruimte vrij voor schaduw, randen en beweging.

## Maten, kerning en cache

- `layout_spans` accepteert de bestaande gekleurde `TextSpan`-waarden. `glyphs()` geeft de geplaatste tekens met lokale positie, kleur, font, grootte, grafeemindex en horizontale stap. De uitlijning in het doelvak en de effecten volgen bij het tekenen.
- `caret_x(i)` geeft de lokale x-positie op de eerste regel. De regelhoogte van bitmapletters volgt de afgeronde tekenschaal. Een aangevraagde grootte van 12 px voor het 5×8-font levert 16 px op. De gemeten grootte beschrijft het tekstvak zonder effecten.
- Voor TTF gebruikt Veyra de stijg- en daalhoogte en de beschikbare kerningparen van het font. `with_fallback(FontId::DEFAULT)` probeert het opgegeven reservefont bij een ontbrekend teken. Volledige schriftvorming en bidirectionele opmaak blijven toekomstig werk.
- Meten vult de bitmapcache niet. `glyph_cache_usage()` geeft het aantal bitmaps en het aantal bytes dekkingsdata. Per store gelden maximaal 8.192 items en 16 MiB dekkingsdata. De minst recent gebruikte glyph verdwijnt eerst. `clear_glyph_cache()` maakt de cache leeg.

Probeer het [bewerkbare tekstveld](./text_edit.md) om deze modi zelf te vergelijken.
