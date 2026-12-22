# Savegames en instellingen

Gebruik een eigen bestand per opslagvak en een apart bestand voor instellingen. De game kiest de paden. Kies voor distributie een schrijfbare gebruikersmap op Windows of macOS. Een relatief pad begint in de huidige werkmap.

## Spelstatus bewaren

Voeg in de game onder `[dependencies]` van `Cargo.toml` de regel `serde = { version = "1", features = ["derive"] }` toe. Met `Serialize` en `Deserialize` beschrijf je welke gegevens je wilt bewaren. Sla stabiele waarden op, zoals de naam van een level. Laad textures en andere tijdelijke enginegegevens na het herstellen opnieuw.

```rust,no_run
use serde::{Deserialize, Serialize};
use veyra::{SaveError, SaveFile};

#[derive(Default, Serialize, Deserialize)]
struct Voortgang {
    level: String,
    punten: u32,
}

fn main() -> Result<(), SaveError> {
    let slot = SaveFile::new("profiel/slot-1.json", 1);
    let mut spel: Voortgang = slot.load_or_default()?;
    spel.level = "haven".into();
    spel.punten = spel.punten.saturating_add(10);
    slot.save(&spel)?;

    let hersteld: Voortgang = slot.load()?;
    assert_eq!(hersteld.punten, spel.punten);
    Ok(())
}
```

Het tweede argument van `SaveFile::new` is de verwachte bestandsversie. Het JSON-bestand bevat `version` en `data`. De engine leent de spelstatus tijdens het opslaan. Na het laden bezit de game de herstelde waarden. Gebruik eindige getallen en tekenreeksen als sleutels van JSON-objecten. Controleer spelspecifieke grenzen voordat je de actieve spelstatus vervangt.

Veyra maakt ontbrekende mappen aan, schrijft de gegevens naar een nieuw tijdelijk bestand in dezelfde map, synchroniseert dit en vervangt daarna het doelbestand. Opslaan gebeurt synchroon. Kies daarom een opslagmoment zoals een checkpoint. Een expliciete aanroep van `save` vervangt ook een bestaande versie. Bewaar bij een migratie de oude save totdat je de nieuwe hebt gecontroleerd.

## Oude versies herkennen

Alleen bij een ontbrekend bestand gebruikt `load_or_default` de standaardwaarde. Bij onleesbare bestanden krijg je `SaveError::Io`, bij ongeldige JSON of een afwijkend gegevenstype `SaveError::Json`. Een andere versie geeft `SaveError::Version` voordat de spelstatus wordt omgezet. De game bepaalt hoe oude gegevens worden vertaald.

```rust,no_run
use veyra::{SaveFile, SaveError};

fn laad_punten() -> Result<u64, SaveError> {
    let pad = "profiel/punten.json";
    match SaveFile::new(pad, 2).load::<u64>() {
        Err(SaveError::Version { found: 1, .. }) => {
            let oud: u32 = SaveFile::new(pad, 1).load()?;
            Ok(u64::from(oud))
        }
        resultaat => resultaat,
    }
}
```

## Venster, geluid en bediening

`Settings` werkt zonder eigen Serde-code in de game. Bij de eerste start krijg je een venster van 1280 bij 720 met een limiet van 60 FPS. De drie volumes staan op 1,0. Ontbrekende velden krijgen hun standaardwaarde. Onbekende velden leveren een fout op om te voorkomen dat instellingen bij het opslaan ongemerkt verdwijnen.

```rust,no_run
use veyra::{InputMap, Key, MouseButton, SaveError, Settings};

fn main() -> Result<(), SaveError> {
    let pad = "profiel/instellingen.json";
    let mut opties = Settings::load(pad)?;

    // Na bevestiging in het instellingenmenu.
    opties.width = 1600;
    opties.height = 900;
    opties.fullscreen = true;
    opties.target_fps = Some(120);
    opties.master_volume = 0.8;
    opties.music_volume = 0.5;
    opties.sfx_volume = 0.9;
    opties.bindings.insert("gebruik".into(), vec![Key::E.into(), MouseButton::Left.into()]);
    opties.save(pad)?;

    // Bij het opstarten.
    let bewaard = Settings::load(pad)?;
    let config = bewaard.window_config("Mijn game");
    let mut acties = InputMap::new();
    acties.bind("gebruik", Key::Space);
    bewaard.apply_binding("gebruik", &mut acties, "gebruik");
    assert!(config.fullscreen);
    assert_eq!(acties.bindings("gebruik").len(), 2);
    Ok(())
}
```

Geef de configuratie bij het starten door aan [run_game](./window.md). De vensterafmetingen gelden in venstermodus. Volledig scherm gebruikt de huidige monitor zonder vensterrand. Een FPS-limiet van `None` schakelt de begrenzing uit. Geef de volumes met `audio.apply_settings(&opties)` door aan de [audiomodule](./audio.md). Breedte, hoogte en een ingestelde FPS-limiet moeten positief zijn. Volumes moeten tussen 0 en 1 liggen. Laden en opslaan controleren deze grenzen met `validate()` en geven bij een overtreding `SaveError::InvalidSettings`.

De eerste parameter van `apply_binding` is de opgeslagen naam, de laatste is de actie uit jouw `InputMap`. Dat kan ook een enum zijn. Een ontbrekende naam laat de standaardknoppen staan. Een lege lijst maakt de actie vrij. De optie `set_combined` blijft behouden. Werk bij een wijziging zelf de instellingen bij en roep `save` aan.

## Clover Crossing

Start `cargo run -p sprite_example -- --profile target/clover-testprofiel` voor een apart testprofiel. Kies Start Game, verzamel een kruid en sla op via F5. Laad het vak opnieuw om de voortgang te controleren. Het automatische vak staat los van de drie handmatige vakken. F2 regelt geluid, venstermodus en zes toetsen. O opent de overige spelopties. Met min en = wijzig je de snelheid van de kalender en de gewassen.

De game bewaart `Settings` samen met eigen opties in een versiegebonden `SaveFile`. Bij het laden worden de boerderij, de klok en de positie eerst gecontroleerd en daarna als geheel teruggezet.
