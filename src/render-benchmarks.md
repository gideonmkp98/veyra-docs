# CPU-rendering meten

Voer vanuit de workspace deze benchmark uit op een verder rustige machine.

```powershell
cargo bench -p veyra --bench render
```

Cargo bouwt geoptimaliseerd. Per aantal sprites warmt de benchmark één seconde op en meet daarna minstens vijf seconden. De uitvoer is CSV. Bewaar een meting vóór en na een wijziging met dezelfde Rust-versie, hardware en energie-instellingen.

```powershell
cargo bench -p veyra --bench render > voor.csv
# Voer na de wijziging dezelfde meting uit.
cargo bench -p veyra --bench render > na.csv
```

## Wat telt mee?

De benchmark gebruikt een vaste scène met sprites van 16 × 16 pixels. De texture bevat doorzichtige, halfdoorzichtige en dekkende pixels. De helft van de sprites is horizontaal gespiegeld. De posities liggen vooraf vast en de buffers worden hergebruikt.

- **draw_ms** omvat het wissen van het canvas, het kopiëren van de opdrachten, sorteren op diepte en tekenen. De kopie herstelt de oorspronkelijke volgorde, omdat de sorteermethode de wachtrij zelf wijzigt.
- **scale_ms** meet de schaling met `Canvas::present_to` van 480 × 320 naar 1440 × 960 pixels in geheugen.
- **total_ms** is de verstreken meettijd gedeeld door het aantal voltooide frames. **cpu_fps** is het aantal frames per seconde binnen deze meetlus.

Deze functie laat zien hoe je dezelfde tekenroute met je eigen opdrachten gebruikt. Geef een werkbuffer mee die even lang is als de invoer.

```rust,no_run
use veyra::{AssetStore, Canvas, Color, SpriteDraw, Vec2};

fn teken_frame(
    assets: &AssetStore,
    opdrachten: &[SpriteDraw],
    wachtrij: &mut [SpriteDraw],
    canvas: &mut Canvas,
    doel: &mut Canvas,
) {
    canvas.clear(Color::rgb(20, 30, 40));
    wachtrij.copy_from_slice(opdrachten);
    canvas.draw_sprites_sorted(assets, wachtrij, Vec2::ZERO);
    canvas.present_to(doel, Color::BLACK);
}
```

## Nulmeting op Windows

Veyra `148d6db` met de benchmark van `feat/render-benchmarks`, AMD Ryzen 7 7800X3D, rustc 1.100.1. De tijden zijn gemiddelden in milliseconden per frame uit één meetronde.

| Sprites | Frames | Tekenen | Schalen | Totaal | CPU-FPS |
| ------: | -----: | ------: | ------: | -----: | ------: |
| 0 | 15.947 | 0,0138 | 0,2997 | 0,3136 | 3.189,3 |
| 500 | 6.822 | 0,4329 | 0,3001 | 0,7330 | 1.364,2 |
| 5.000 | 1.058 | 4,3282 | 0,4000 | 4,7282 | 211,5 |

Bij 0 sprites zie je de vaste kosten van wissen en schalen. Bij 5.000 sprites kost het tekenen inclusief sorteren ongeveer 92% van de totale tijd. Herhaal de meting enkele keren om te bepalen of een verschil groter is dan de normale spreiding.

## Vergelijking met de renderwachtrij

De benchmark gebruikt nu [RenderQueue en Renderer](./renderer.md). Voor de vergelijking is de oude code van `402ceee` opnieuw gemeten op dezelfde Windows-machine. De tabel toont per versie de mediaan van drie gemiddelde frametijden in milliseconden. De laatste kolom geeft het bereik van de drie nieuwe metingen.

| Sprites | Voor | Met RenderQueue | Bereik met RenderQueue |
| ------: | ----: | --------------: | --------------------: |
| 0 | 0,3094 | 0,3757 | 0,3319–0,4223 |
| 500 | 0,7354 | 0,7390 | 0,7252–0,7956 |
| 5.000 | 4,7030 | 4,4904 | 4,1604–4,9966 |

Bij 0 sprites liep vooral de tijd voor schalen op. De mediaan van die stap steeg van 0,2950 naar 0,3608 ms. De schaalcode bleef gelijk. Bij 5.000 sprites varieerde de oude versie tussen 4,5486 en 5,7159 ms. De spreiding maakt een algemene conclusie over snelheidswinst voorbarig.

De meetlus slaat spelcode, interface en presentatie naar het venster over. Gebruik voor de volledige frametijd ook [Performance in sprite_example](./roadmap.md#prestaties-van-de-cpu-renderer-meten).

## Meting in Clover Crossing

De Performance-scène draaide in een Windows x86_64-releasebuild op een AMD Ryzen 7 7800X3D met rustc 1.100.1, een venster van 1440 × 960 fysieke pixels en zonder FPS-limiet. Een tijdelijke meetbuild wisselde tussen de oorspronkelijke `Canvas::draw_sprites_sorted`-lus uit de bewaarde broncode en `RenderQueue::sorted` met `Renderer::render_sprites`. Beide paden gebruikten dezelfde spelcode, sprites en vensterpresentatie.

Per aantal sprites en tekenroute waren er drie runs met telkens twee seconden opwarmen en vier seconden meten. De meting omvat de volledige tijd tussen twee game-updates, inclusief de presentatie van het frame. De tabel toont de medianen.

| Sprites | Oude tekenlus (FPS) | RenderQueue (FPS) | Oude tekenlus (ms) | RenderQueue (ms) |
| ------: | ------------------: | ----------------: | -----------------: | ---------------: |
| 0 | 1.022,8 | 1.096,3 | 0,978 | 0,912 |
| 500 | 332,9 | 294,6 | 3,004 | 3,394 |
| 5.000 | 45,46 | 45,06 | 21,998 | 22,194 |

Bij 5.000 sprites liggen de medianen ongeveer 0,2 ms uit elkaar. Bij 500 sprites was de RenderQueue in alle drie meetparen trager, met verschillen van ongeveer 0,01 tot 0,48 ms per frame. Bij 0 sprites verschilde de frametijd vooral tussen runs. Deze meting toont geen algemene snelheidswinst aan door de overstap naar RenderQueue.
