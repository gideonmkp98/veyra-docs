# Tekst & Fonts (`text.rs`)

De module `veyra::text` verzorgt haarscherpe 2D-tekstweergave op [`Canvas`](./canvas.md): van directe 1-regel tekst zonder configuratie tot een volledige `FontStore` met **3 ingebouwde pixel-fonts**, echte **`.ttf` / `.otf` fonts** (via `fontdue` met automatische glyph-cache) én **gekleurde PNG sprite-fonts**.

---

Voor vaste labels en dialogen kun je de [lay-out bewaren en opnieuw tekenen](./text_layout.md). Voor een bewerkbare naam of zoekbalk gebruik je [TextEdit](./text_edit.md).

Bestaande aanroepen met `TextStyle::new` en de builders blijven werken. Gebruik bij een eigen structliteral `..TextStyle::default()` om de extra stijlvelden in te vullen.

## Wat zit er in `text.rs`?

- **3 direct ingebouwde fonts (`FontId`, zonder bestanden):**
  - `FontId::DEFAULT` — Proportioneel `5×8` pixel-font (smalle `i`, `l`, `.` en `!` voor rustige, natuurlijke UI en dialogen, inclusief kleine letters met staartjes en NL-tekens als `é`, `ë`, `ï`, `ö`, `ü`, `€`, `×`).
  - `FontId::MONO` — Vaste-breedte `5×8` font (ideaal voor klokken, scores, terminals, code-schermen en debug-overlays).
  - `FontId::COMPACT` — Supercompact `3×5` mini-font voor minimaps, inventory-getallen en kleine badges.
- **Echte `.ttf` & `.otf` fonts (`FontStore::load_ttf` / `load_ttf_bytes`):**
  - Ondersteunt zowel vloeiende anti-aliasing (`TextRenderMode::Smooth`) als strakke pixel-drempel weergave (`TextRenderMode::Pixel`) zonder wazige randjes.
- **PNG Sprite-fonts (`FontStore::add_sprite_font`):** Gebruik voorgekleurde letter-sheets uit je [`AssetStore`](./assets.md) achter exact hetzelfde `FontId`-systeem.
- **Rijke opmaak (`TextStyle` & `TextSpan`):** Horizontale (`Left`/`Center`/`Right`) én verticale (`Top`/`Middle`/`Bottom`) uitlijning, `.with_bold(true)`, `.with_shadow(...)`, `.with_outline(...)`, automatische *word-wrap*, paneel-clipping en `.with_max_chars(n)` voor stabiele typewriter-dialogen.

---

## 1. Direct tekenen op `Canvas` (zonder `FontStore`)

Voor de 3 ingebouwde fonts kun je meteen op `Canvas` tekenen en tekst opmeten:

```rust,no_run
use veyra::{Canvas, Color, FontId, Rect, TextStyle, Vec2, measure_text};

fn teken_hud(canvas: &mut Canvas) {
    // 1. Snelle 1-regel tekst (standaard 16px = 2x schaal op FontId::DEFAULT)
    canvas.draw_text("Dag 4 — Lente", Vec2::new(12.0, 10.0), Color::WHITE);

    // 2. Monospace klok/FPS met zwarte schaduw én 1-unit outline
    let hud_stijl = TextStyle::new(Color::YELLOW)
        .with_font(FontId::MONO)
        .with_scale(2)
        .with_outline(Color::BLACK)
        .with_shadow(Color::rgba(0, 0, 0, 160), Vec2::new(2.0, 2.0));
    canvas.draw_text_styled("FPS: 60 | € 1.250", Vec2::new(12.0, 34.0), hud_stijl);

    // 3. Tekst exact in het midden van een knop centreren (horizontaal + verticaal!)
    let knop = Rect::new(160.0, 120.0, 160.0, 36.0);
    canvas.fill_bounds(knop, Color::rgb(48, 76, 70));
    canvas.draw_text_in_rect(
        "Start Spel",
        knop,
        TextStyle::new(Color::WHITE).centered().with_bold(true),
    );

    // 4. Afmetingen opvragen (bijv. om een tooltip passend te maken)
    let afmeting = measure_text("Start Spel", TextStyle::default().with_bold(true));
    assert!(afmeting.x > 0.0 && afmeting.y > 0.0);
}
```

---

## 2. Eigen `.ttf` / `.otf` fonts, meerkleurige `TextSpan`s & Typewriter-dialogen

Wil je eigen lettertypes laden of meerkleurige dialoogtekst met automatische *word-wrap* tekenen, maak dan één `FontStore` aan in je game-state:

```rust,no_run
use veyra::{
    Canvas, Color, FontStore, Rect, TextRenderMode, TextSpan, TextStyle, Vec2,
};

fn teken_dialoog(canvas: &mut Canvas, fonts: &FontStore, zichtbare_tekens: usize) {
    let dialoog_vak = Rect::new(24.0, 210.0, 432.0, 86.0);
    canvas.fill_bounds(dialoog_vak, Color::rgba(20, 24, 32, 230));
    canvas.stroke_bounds(dialoog_vak, 2.0, Color::WHITE);

    let tekst_binnen = Rect::new(36.0, 222.0, 408.0, 62.0);
    let stijl = TextStyle::new(Color::WHITE)
        .with_scale(2)
        .with_clip_bounds(true)            // Lekt nooit buiten het dialoogvak
        .with_max_chars(zichtbare_tekens); // Typewriter zonder verspringende woorden!

    let spans = [
        TextSpan::new("Verkoper: De nieuwe ", Color::WHITE),
        TextSpan::new("CRT-monitor", Color::CYAN),
        TextSpan::new(" kost vandaag ", Color::WHITE),
        TextSpan::new("€ 250", Color::YELLOW),
        TextSpan::new("!", Color::WHITE),
    ];

    canvas.draw_spans_rect(fonts, &spans, tekst_binnen, stijl);
}

fn laad_eigen_fonts() -> Result<FontStore, String> {
    let mut fonts = FontStore::new("assets/fonts");

    // Laad een .ttf of .otf vanaf schijf (of gebruik load_ttf_bytes met include_bytes!)
    let titel_font = fonts.load_ttf("PressStart2P.ttf")?;

    // Gebruik TextRenderMode::Pixel voor retro pixel-TTF's of Smooth voor moderne UI-fonts
    let _titel_stijl = TextStyle::new(Color::WHITE)
        .with_font(titel_font)
        .with_size(24.0)
        .with_render_mode(TextRenderMode::Pixel);

    Ok(fonts)
}
```

---

## Overzicht van de API

| Type / Methode | Beschrijving |
|---|---|
| `FontId::DEFAULT` / `MONO` / `COMPACT` | De 3 direct ingebouwde fonts (proportioneel, monospace en compact `3×5`). |
| `FontStore::new(root)` | Beheert en cachet `.ttf`/`.otf` fonts (met interne glyph-cache) en PNG sprite-fonts. |
| `fonts.load_ttf(pad)` / `load_ttf_bytes(key, bytes)` | Laadt een `.ttf` of `.otf` font en geeft `Result<FontId, String>`. |
| `fonts.add_sprite_font(&store, charset, sprites, spatie)` | Maakt een gekleurd sprite-font vanuit uitgesneden `Sprite`s. |
| `TextStyle::new(color)` | Stijl-builder met `.with_font`, `.with_size`, `.with_scale`, `.with_bold`, `.centered()`. |
| `.with_align(...)` / `.with_valign(...)` | Horizontale (`Left`/`Center`/`Right`) en verticale (`Top`/`Middle`/`Bottom`) uitlijning. |
| `.with_shadow(col, offset)` / `.with_outline(col)` | Voegt een dropshadow en/of 4-richtingen outline toe achter de letters. |
| `.with_render_mode(Smooth \| Pixel)` | Vloeiende anti-aliasing of scherpe pixel-drempel bij `.ttf`/`.otf` fonts. |
| `.with_max_chars(n)` / `.with_clip_bounds(true)` | Typewriter-limiet (met stabiele word-wrap) en pixel-clipping binnen `bounds`. |
| `measure_text(tekst, stijl)` / `fonts.measure(...)` | Meet breedte en hoogte (`Vec2`) zonder te tekenen. |
| `fonts.measure_wrapped(tekst, max_w, stijl)` | Meet de uiteindelijke grootte na automatische regelafbreking. |
| `canvas.draw_text(tekst, pos, kleur)` | Snelle 1-regel weergave met `FontId::DEFAULT`. |
| `canvas.draw_text_styled` / `draw_text_in_rect` | Tekent met `TextStyle` (en *word-wrap* binnen `Rect`) voor ingebouwde fonts. |
| `canvas.draw_text_font` / `draw_text_rect_font` | Zelfde, maar met ondersteuning voor geladen `.ttf`/sprite-fonts uit `&FontStore`. |
| `canvas.draw_spans_rect(&fonts, &spans, rect, stijl)` | Tekent meerkleurige `TextSpan`s met automatische *word-wrap* binnen `rect`. |

## De 5×7-letters van de voorbeeldgames

PixelOffice, Shardfall en Game Dev Sim delen `examples/common/font_5x7.rs`. Hun tekens staan zes kolommen uit elkaar en hebben zeven zichtbare rijen. Een aantal letters en leestekens, waaronder I, N en het dollarteken, wijken af van de ingebouwde 5×8-letters. Een spritefont vraagt een aparte texture. Het gedeelde patroon behoudt ook de oorspronkelijke afronding bij niet-gehele schaalfactoren en laat onbekende tekens leeg.
