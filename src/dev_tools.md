# Development tools met imgui-rs

Orbit Lab is een los voorbeeld in `examples/dev_tools`. Het gebruikt de crate `imgui` 0.12 voor Dear ImGui en Veyra voor het venster, de invoer en de pixelbuffer. Alleen het voorbeeld heeft de ImGui-afhankelijkheid. Bouw vanuit de workspace met Cargo en een C++-compiler, bijvoorbeeld MSVC op Windows of de Xcode Command Line Tools op macOS.

```sh
cargo run --release -p dev_tools
```

## Probeer het zelf

1. Klik op een planeet of selecteer een naam in **Scene / Inspector**. Verander kleur, straal en baan. De objecten volgen eenvoudige ellipsen.
2. Klik op **Pauzeren**. Pas de hoek aan en klik op **Stap +1/60 s**. De simulatie gaat één stap vooruit met het ingestelde tempo.
3. Open **Hoe werkt dit?** en sleep de zoomregelaar. De zoomwaarde in **Simulatie** verandert mee.
4. Open met F2 de meegeleverde Dear ImGui-demo. Probeer de widgets en sleep vensters aan hun titelbalk.

| Bediening | Effect |
| --- | --- |
| F1 | Alle hulpmiddelen verbergen of tonen |
| F2 | Officiële widgetdemo openen of sluiten |
| F3 | Profiler openen of sluiten |
| F4 | Standaardpositie en grootte van de Veyra-panelen herstellen |
| F11 | Volledig scherm wisselen |
| Muiswiel boven de scène | In- of uitzoomen |

## Eén waarde, twee regelaars

Bij een immediate-mode interface beschrijft de code elk frame welke widgets zichtbaar zijn. De game bewaart de zoomwaarde. De regelaar krijgt via `&mut` tijdelijk toegang om die waarde te wijzigen. Beide vensters kunnen zo dezelfde variabele bewerken.

```rust,ignore
fn zoompanelen(ui: &imgui::Ui, zoom: &mut f32) {
    for titel in ["Simulatie", "Voorbeeld"] {
        ui.window(titel).build(|| {
            if ui.slider("Zoom", 0.35, 2.4, zoom) {
                println!("Nieuwe zoomfactor {zoom:.2}");
            }
        });
    }
}
```

In `src/main.rs` geeft `Game::update` de invoer door aan ImGui. Tekst komt uit `Input::text()`. In `Game::draw` opent `Context::frame()` een nieuw UI-frame. De panelen in `src/panels.rs` wijzigen de scène uit `src/scene.rs`. Als ImGui de muis gebruikt, reageert de scène niet op die klik of scrollbeweging.

Na het tekenen van de scène levert `Context::render()` driehoeken aan `src/renderer.rs`. De CPU tekent die binnen de opgegeven cliprechthoeken op het Canvas. Dit voorbeeld ondersteunt de lettertypeatlas en de ingebouwde vormen van ImGui. Externe texturen, eigen rendercallbacks en meerdere native vensters vallen buiten dit voorbeeld. Wijzigingen gelden voor de huidige sessie.

## Profiler lezen

De grafiek bevat maximaal 150 tussenpozen tussen updates. FPS is gebaseerd op het gemiddelde van de laatste 60 tussenpozen. De twee tekentijden tonen de CPU-kosten van de vorige scène en de ImGui-renderer. De totale frametijd omvat ook andere verwerking, presentatie en wachttijd door de FPS-limiet. Gebruik de releasebuild voor metingen.
