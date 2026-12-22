# Agent & Ontwikkelrichtlijnen

Deze regels gelden altijd binnen deze workspace voor zowel **Veyra Engine** (`veyra/`) als de voorbeeldgames (`examples/*`) en documentatie (`docs/`). De korte regellijst staat in `AGENTS.md` op de hoofdmap; dit hoofdstuk werkt ze uit met Nederlandstalige toelichting en voorbeelden.

Plaats uitvoerbare voorbeelden, demo’s en voorbeeldgames uitsluitend in `examples/<naam>/` in de projectroot. Houd `veyra/` vrij van voorbeeldprojecten. Codefragmenten voor het handboek horen in `docs/src/`.

---

## 1. Documentatie altijd bijhouden (`docs/`, mdBook)

Bij elke nieuwe feature, module of API-wijziging in `veyra` MOET de mdBook-documentatie in `docs/src/` direct mee worden bijgewerkt:

1. Voeg de uitleg toe aan een bestaand hoofdstuk of maak een nieuw hoofdstuk in `docs/src/`.
2. Registreer het hoofdstuk in `docs/src/SUMMARY.md`.
3. Vink het hoofdstuk af in `docs/src/roadmap.md`.
4. Schrijf de uitleg in het Nederlands, met praktische, werkende voorbeeldcode.
5. Houd de `.rs`-broncode strak — uitgebreide uitleg en voorbeelden horen in `docs/src/`, niet als lange `///`-lappen tekst in de code.

### Voorbeeld: korte code, documentatie in `docs/`

```rust,ignore
// Goed: de functie doet één ding en de commentaar is kort.
// Meer uitleg: docs/src/sprites.md
pub fn draw_sprite(&mut self, assets: &AssetStore, sprite: Sprite, pos: Vec2, flip_x: bool) {
    // ...
}

// Minder goed: de broncode zelf hoeft geen handleiding te bevatten.
```

### Snelcheck bij een bijdrage

1. Code wijzigen onder `veyra/src/` of `examples/*`
2. `docs/src/*.md` bijwerken (aanvullen of nieuw hoofdstuk)
3. `docs/src/SUMMARY.md` en `docs/src/roadmap.md` aanpassen
4. `cargo test --workspace` en `cargo clippy --workspace --all-targets` uitvoeren

---

## 2. Architectuur & Ontwerpprincipes

- **Genre-onafhankelijke 2D/2.5D/3D gereedschapskist:** ontwerp modules en voorbeelden algemeen bruikbaar voor allerlei soorten games (simulaties zoals *Byte Club*, RPG's, farming, actie, arcade en later hybride 2.5D/3D). Spelinhoud en genrespecifieke regels horen in de game, niet in `veyra`.
- **GPU-ready ontwerp (`wgpu` & 3D op de roadmap):** GPU-rendering en 3D-ondersteuning komen er 100% in. Houd publieke API's daarom nu al renderer-onafhankelijk (werk met handles zoals `TextureId` en nette tekenprimitieven in plaats van games te verplichten direct in rauwe CPU-pixelarrays te prikken).
- **Één overzichtelijke `veyra`-crate met kleine modules:** geen over-engineering, geen onnodige sub-crates en geen zware abstracties (zoals ECS of een globale `ServiceLocator`) tenzij expliciet gevraagd.
- **Minimale dependencies:** voeg alleen lichte, bewezen crates toe wanneer echt nodig.
- **Cross-platform:** houd altijd rekening met zowel **Windows** als **macOS**.

### Voorbeeld: handle-gebaseerde teken-API

```rust,no_run
use veyra::{AssetStore, Canvas, TextureId, Vec2};

fn teken(assets: &mut AssetStore, canvas: &mut Canvas) -> Result<(), String> {
    let id: TextureId = assets.load("sprites/held.png")?;
    let speler = assets.full_sprite(id, (0, 0))?;
    canvas.draw_sprite(assets, speler, Vec2::new(100.0, 200.0), false);
    Ok(())
}
```

`TextureId` is een handle — de game hoeft niet te weten hoe de pixels in het geheugen of op de GPU staan. Dat maakt een toekomstige `wgpu`-backend wisselbaar zonder de gamecode aan te raken.

---

## 3. Werkwijze & Kwaliteit

- **Stap voor stap & gerichte wijzigingen:** bespreek technische keuzes vooraf, leg kort uit *waarom* bepaalde Rust-patronen (ownership, traits, visibility) gebruikt worden, en pas bestaande bestanden gericht aan in plaats van ongevraagd hele bestanden te herschrijven.
- **Verificatie vóór afronding:** draai bij codewijzigingen altijd, vanuit de workspace-root:

```powershell
cargo test --workspace
cargo clippy --workspace --all-targets
```

Los test- en clippy-waarschuwingen op voordat je een wijziging als afgerond markeert.

## Voorbeeldcode controleren

Voer `cargo test -p veyra --doc` uit voor de handboekvoorbeelden. De workspace-tests doen dit ook. Een volledig Rust-blok met `rust,no_run` wordt gecompileerd zonder venster of externe assets te openen. Gebruik `rust,ignore` alleen voor een los fragment dat context uit een ander bestand nodig heeft. Neem nieuwe hoofdstukken met Rust-code ook op in `veyra/src/handbook.rs` en in de inhoudsopgave.
