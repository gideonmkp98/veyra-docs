# Muziek en geluidseffecten

Schakel de feature `audio` in bij de bestaande Veyra-dependency in het Cargo-bestand van je game. Vanuit een game onder `examples/` ziet dat er zo uit.

```toml
[dependencies]
veyra = { path = "../../veyra", features = ["audio"] }
```

## Geluiden laden en afspelen

Maak één `Audio` bij het starten en bewaar die in je game. Dit object houdt de uitvoer naar het standaardapparaat open. Als het apparaat ontbreekt geeft `Audio::new()` een fout terug. Je kunt de game dan zonder geluid starten zoals in `sprite_example`.

```rust,no_run
use veyra::{Audio, Settings, Sound};

struct Geluid {
    audio: Audio,
    klik: Sound,
}

impl Geluid {
    fn start(opties: &Settings) -> Result<Self, String> {
        let mut audio = Audio::new()?;
        audio.apply_settings(opties);
        let thema = Sound::load("assets/thema.ogg")?;
        let klik = Sound::load("assets/klik.wav")?;
        audio.play_music(&thema, true);
        Ok(Self { audio, klik })
    }

    fn bevestig(&mut self) {
        self.audio.play_sfx(&self.klik);
    }
}
```

Gebruik eigen mono- of stereobestanden in WAV (PCM) of Ogg Vorbis. Met `Sound::from_bytes` kun je ook bytes van `include_bytes!` laden. Veyra decodeert het hele geluid in het geheugen. Laad het daarom één keer. De speler deelt de samples bij hergebruik. Je kunt een lokale variabele zoals `thema` na het starten laten vervallen.

Met `play_music(&thema, true)` herhaalt het nummer. Kies `false` voor eenmalige weergave. Een nieuw nummer vervangt de vorige track. Gebruik `pause_music()`, `resume_music()` en `stop_music()` voor de bediening. `music_playing()` is tijdens pauze onwaar. Het pauzeren van [SimClock](./time.md) heeft geen automatisch effect op muziek.

Roep `play_sfx` één keer per gebeurtenis aan. Maximaal 32 effecten kunnen tegelijk spelen. Daarna maakt het oudste effect plaats voor het nieuwe. `active_sfx()` telt lopende effecten en `stop_sfx()` stopt ze samen. De muziek loopt daarbij door.

## Volumes en instellingen

Het hoorbare volume per kanaal is het hoofdvolume maal het kanaalvolume. Pas de [instellingen](./save.md) opnieuw toe na wijzigingen. Voor een tijdelijke aanpassing kun je ook direct `set_master_volume`, `set_music_volume` en `set_sfx_volume` aanroepen. De mixer begrenst deze waarden tot 0–1 en behandelt niet-eindige waarden als stilte. Een wijziging werkt ook door op geluiden die al spelen. Laat bij veel gelijktijdige effecten ruimte over om vervorming te voorkomen.

```rust,no_run
use veyra::{Audio, Settings, SaveError};

fn wijzig_muziek(audio: &mut Audio) -> Result<(), SaveError> {
    let pad = "profiel/instellingen.json";
    let mut opties = Settings::load(pad)?;
    opties.music_volume = 0.4;
    opties.save(pad)?;
    audio.apply_settings(&opties);
    Ok(())
}
```

## Testen zonder luidsprekers

`Audio::offline()` levert een mixer en een iterator met afwisselend links en rechts op 44.100 Hz. De afspeelpositie schuift op wanneer je samples leest. De iterator kan eindigen wanneer alle geluiden klaar zijn. Beperk het aantal samples bij herhalende muziek.

```rust
use veyra::{Audio, Sound};

let (mut audio, mut uitvoer) = Audio::offline();
let samples = (0..4410)
    .map(|i| (std::f32::consts::TAU * 440.0 * i as f32 / 44100.0).sin() * 0.1)
    .collect();
let toon = Sound::from_samples(1, 44100, samples).unwrap();
audio.play_music(&toon, true);
audio.play_sfx(&toon);
assert!(uitvoer.by_ref().take(44100).any(|s| s.abs() > 0.15));
audio.stop_sfx();
assert!(audio.music_playing());
```

Start `cargo run -p sprite_example` om de muzieklus en verschillende geluiden bij kruiden plukken, kristallen delven en vissen te horen. De game maakt de tonen zelf in `examples/sprite_example/src/soundtrack.rs`.
