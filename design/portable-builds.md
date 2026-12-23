# Veyra · Portable builds

**Ontwerp voor fase 2 · Implementatie beschikbaar · Windows x86_64 automatisch getest**

De actuele [handleiding](../src/portable.md) beschrijft de commando’s en de resterende platformcontroles. De pakketcontrole gebruikt een tijdelijke map buiten de repository. Alleen de tijdelijke ZIP en het eindarchief staan in de Cargo-doelmap, zodat het script het archief in één stap kan vervangen.

## Opdracht

Maak van `sprite_example` (Clover Crossing) een verplaatsbare game voor Windows en macOS. De speler pakt één archief uit, verplaatst de game desgewenst en start die zonder Cargo, Python, broncode of handmatig assetpad. Bouw en test per ondersteund besturingssysteem en processorarchitectuur. Veyra ondersteunt op macOS alleen Apple Silicon; Intel-Macs vallen buiten de ondersteuning en testscope. Gebruik de bestaande projectregels in `AGENTS.md`.

**Belangrijkste acceptatietest** — Kopieer uitsluitend het uitgepakte pakket naar een willekeurige map buiten de repository. Start vanuit een andere werkmap zonder `--assets`. De game moet een snapshot kunnen maken. Verwijder vervolgens in een wegwerpkopie één vereiste sprite. Diezelfde start moet nu falen, ook op de ontwikkelmachine waar de originele sprite nog staat.

## 1. Verdeling van verantwoordelijkheden

| Onderdeel | Verantwoordelijkheid | Grenzen |
|---|---|---|
| `veyra/src/paths.rs` | Van de locatie van de actieve executable naar de resourcebasis | Geen gamenamen, CLI, opslag, kopieerwerk of zoekactie door de schijf |
| `examples/sprite_example/src/main.rs` | CLI, keuze van ontwikkelpad of pakketpad, profielmap en opstartfouten | De bestaande betekenis van `--assets` blijft behouden |
| `examples/sprite_example/src/catalog.rs` | De relatieve namen en uitsneden van de sprites | Geen platformlogica |
| `examples/sprite_example/Cargo.toml` | Pakketnaam, bronmappen en doelmappen | Geen distributieregels in de engine |
| `tools/portable.py` | Native release bouwen, pakket samenstellen, controleren en archiveren | Alleen op de bouwmachine. Gebruik Python 3.11+ met de standaardbibliotheek |
| `game/storage.rs` en `game/session.rs` | Bestaande gebruikersinstellingen, saves en autosave | Blijven buiten het pakket |

De Rust-engine blijft één crate. Het bouwscript is gereedschap voor de workspace. Uitvoerbare games blijven onder `examples/<naam>/`. Voeg geen tweede game, voorbeeld of packager-crate toe onder `veyra/`.

### Gegevensstroom

```text
Bouwmachine
  Cargo.toml ──► tools/portable.py ──► cargo build --release --locked
  sprites/ ────────────┘                       │
                          nieuw tijdelijk pakket ◄── executable
                                    │
                         snapshot → zip → uitpakken → snapshot
                                    │
                           target/portable/...zip

Speler
  current_exe() → resourcebasis → assets/sprites → Village → Catalog → AssetStore
  profielmap    → settings.json en slot-0.json t/m slot-3.json
```

## 2. Pakketindeling

**Windows**

```text
Clover Crossing/
  CloverCrossing.exe
  assets/
    sprites/
      Tilesets/Grass_free.png
      Enviroment/...
      READ ME.txt
      ...
  README.txt
```

**macOS**

```text
Clover Crossing/
  Clover Crossing.app/
    Contents/
      Info.plist
      MacOS/CloverCrossing
      Resources/assets/sprites/...
  README.txt
```

Behoud de exacte schrijfwijze van de bronbestanden, inclusief `Enviroment`. Kopieer de volledige opgegeven spriteboom. De game berekent de muziek en effecten zelf in `soundtrack.rs` en gebruikt het ingebouwde lettertype. Voor deze game zijn er dus geen audio- of fontmappen nodig.

Genereer `Info.plist` via `plistlib` met minstens `CFBundleExecutable`, `CFBundleIdentifier`, `CFBundleName`, `CFBundlePackageType = APPL`, `CFBundleVersion` en `CFBundleShortVersionString`. Laat de executable exact overeenkomen met de naam in `MacOS/`. Behoud het uitvoerrecht. Volg [Apple’s beschrijving van applicatiebundels](https://developer.apple.com/library/archive/documentation/CoreFoundation/Conceptual/CFBundles/BundleTypes/BundleTypes.html).

## 3. Kleine publieke API

Exporteer via `veyra/src/lib.rs` de module `paths` met één publieke functie. Onderstaande signaturen zijn een voorstel voor de implementatie.

```rust,ignore
pub fn resource_dir() -> std::io::Result<std::path::PathBuf>
fn resource_dir_for(exe: &std::path::Path) -> std::io::Result<std::path::PathBuf>
```

- `resource_dir()` leest `std::env::current_exe()?` en geeft het pad door aan de private helper. De helper is puur en daardoor met gewone unit-tests te controleren.
- Herken een bundel aan de volledige structuur `<naam>.app/Contents/MacOS/<bestand>`. Geef dan `Contents/Resources` terug. Alle andere executables gebruiken hun bovenliggende map. Alleen het voorkomen van `MacOS` in een pad is onvoldoende.
- Gebruik `Path`, `PathBuf`, `parent`, `file_name`, `extension` en `join`. Geef bij ontbrekende bovenliggende map of ongeldig invoerpad een fout terug. Geen `unwrap` in het productiepad. Bouw geen paden door strings met scheidingstekens aan elkaar te plakken.
- De functie bepaalt een basis. De game voegt zelf `assets/sprites` toe en controleert of die map leesbaar is. Zo kan een andere game dezelfde API voor bijvoorbeeld een andere indeling, fonts of audio gebruiken.
- Behoud `AssetStore::new(root)`, `Village::load(&root)` en `Catalog::load(root)`. Hun bestaande contract past al bij de gekozen architectuur. Verander de globale werkmap nooit.

### Beslisvolgorde bij opstarten

| Prioriteit | Voorwaarde | Te gebruiken spritepad |
|---|---|---|
| 1 | De gebruiker gaf `--assets PAD` op | Exact die map. Een relatief argument is relatief aan de werkmap van de gebruiker |
| 2 | Game is gebouwd met de feature `portable` | `veyra::paths::resource_dir()?.join("assets").join("sprites")` |
| 3 | Normale ontwikkelbuild, inclusief `cargo run --release` | Huidige `CARGO_MANIFEST_DIR/sprites` van de voorbeeldgame |

Maak deze keuze één keer na het parsen van argumenten en vóór `Village::load`. Gebruik `std::env::args_os` voor padargumenten en converteer alleen tekstopties zoals FPS. Laat `--help` werken zonder assets. Behoud `--snapshot`, `--fps`, `--profile` en alle bestaande invoer.

**Geen stille terugval.** Compileer de ontwikkeltak alleen met `#[cfg(not(feature = "portable"))]`. Een ongeldige override en een beschadigd pakket moeten beide falen. Een releaseprofiel alleen vertelt niet of een game verpakt is. Daarom komt de feature op het gamepakket. Laat de huidige audioconfiguratie intact.

Voorbeeld van een bruikbare foutmelding bij een onvolledig pakket:

```text
Clover Crossing kon de sprites niet laden.
Bron: portable pakket
Map: D:\Games\Clover Crossing\assets\sprites
Bestand: Tilesets\Grass_free.png
Oorzaak: bestand ontbreekt
Pak het volledige archief opnieuw uit of kies --assets <spritemap>.
```

Gebruik de bestaande foutketen van de loader. Schrijf naar stderr en beëindig met een foutcode. Laat profiel- en snapshotpaden onaangeroerd. Controleer bij de dubbelkliktest of de melding ook buiten een terminal bruikbaar is.

## 4. Configuratie per game

Voeg dit toe aan het bestaande manifest van `sprite_example`. Voeg samen met eventueel al aanwezige secties. Behoud versie en dependencies.

```toml
[features]
portable = []

[package.metadata.veyra.portable]
display_name = "Clover Crossing"
binary = "sprite_example"
executable = "CloverCrossing"
bundle_id = "local.veyra.clovercrossing"
asset_dirs = [
    { source = "sprites", destination = "assets/sprites" }
]
```

Het bundle-ID is een lokaal voorstel. Kies vóór publieke distributie een definitieve identificatie die de uitgever beheert. Gebruik de pakketversie uit Cargo. Houd deze onafhankelijk van de saveversie.

Los `source` op vanaf de map van het game-manifest. Los `destination` op vanaf de resourcebasis van het pakket. De bouwtool leest de configuratie uit Cargo-metadata. De Rust-runtime hoeft geen TOML te laden. De pakkettest bewaakt dat de ingestelde bestemming overeenkomt met de keuze in de game.

## 5. Bouwscript

Gewenste interface vanaf de projectroot na implementatie:

```powershell
py -3 tools/portable.py sprite_example
```

```sh
python3 tools/portable.py sprite_example
```

1. Vind de workspace vanaf het script zelf. Lees `cargo metadata --format-version 1 --no-deps --locked`. Selecteer exact één workspacepackage met de gevraagde naam. Controleer de metadata, feature en bin-target vooraf.
2. Gebruik een native build op de huidige host. Lees de host-triple uit `rustc -vV`. Geef die expliciet door met `--target`, zodat een lokaal ingestelde andere target de pakketnaam niet kan vervalsen. Ondersteun eerst Windows en macOS. Meld een andere host als niet ondersteund.
3. Draai `cargo build --locked --release -p sprite_example --bin sprite_example --features portable --target <host> --message-format=json-render-diagnostics`. Start processen met argumentlijsten. Toon compilerfouten en stop bij een foutcode. Selecteer uit de [Cargo-berichten](https://doc.rust-lang.org/cargo/reference/external-tools.html) het `compiler-artifact` met het juiste package-ID, bin-target en een geldig `executable`-veld. Raad geen `target/release`-pad.
4. Maak onder de door Cargo gemelde `target_directory/portable/` een unieke tijdelijke map. Bouw daarin de structuur uit §2. Kopieer alleen de geselecteerde executable en gedeclareerde assetmappen. Genereer een korte spelershandleiding met startinstructies, versie, profielpad, bediening en credits.
5. Valideer paden vóór het kopiëren. Weiger absolute bron- en doelpaden, `..`, lege paden, stationsletters, UNC-paden, links of junctions, conflicterende doelen en bestandsnamen die alleen in hoofdletters verschillen. Controleer dat bron én doel binnen hun bedoelde map blijven. Zorg dat een mapnaam of executable-naam nooit zelf een pad kan zijn.
6. Laat de oorspronkelijke indeling en meegeleverde credits intact. Neem geen profielbestanden, compileruitvoer, debug-symbolen, broncode, testafbeeldingen of tijdelijke bestanden mee. Kopieer nooit de volledige workspace of releasefolder.
7. Draai de positieve snapshotcontrole op het tijdelijke pakket. Maak daarna een tijdelijk ZIP-bestand. Gebruik `zipfile` om de bovenliggende spelmap in te pakken met correcte UTF-8-bestandsnamen. Gebruik op macOS `ditto` bij het uitpakken om het uitvoerrecht te behouden. Pak het archief in een tweede lege tijdelijke map uit en herhaal de controles uit §6. Controleer op macOS na uitpakken het uitvoerrecht en de plist.
8. Publiceer het lokale bestand pas na succes onder `<target_directory>/portable/CloverCrossing-<versie>-<host>.zip`. Gebruik een tijdelijke naam op hetzelfde volume en een laatste vervangingsstap. Laat een eerdere geslaagde build bij fouten staan. Ruim alleen tijdelijke mappen op die deze uitvoering zelf heeft gemaakt.

## 6. Acceptatietests

| Test | Handeling | Verwacht resultaat |
|---|---|---|
| Padlogica | Test normale executable, echte bundel, losse map met naam MacOS, spaties, Unicode en ongeldig pad | Steeds de juiste basis of een gerichte fout |
| Ontwikkeling | Start met en zonder `--release` en laat beide een snapshot maken | Huidige ontwikkelworkflow blijft werken |
| Verplaatsbaarheid | Pak uit onder `Test spellen/Één dorp/`. Start het absolute pad naar de executable vanuit een andere lege map met `--snapshot <absoluut-pad>` | Exitcode 0 en een nieuw geldig PNG-bestand van 1440 × 960. Geen venster, audiodevice of profiel nodig |
| Geen terugval | Verwijder uitsluitend in de uitgepakte testkopie `assets/sprites/Tilesets/Grass_free.png` | Niet-nul exitcode en fout met ontbrekende bestandsnaam, ook als de broncheckout bestaat |
| Override | Geef de beschadigde testkopie met `--assets` een intacte spritemap. Probeer daarna een ongeldig pad bij een intact pakket | Eerst succes, daarna expliciete fout |
| Opslag | Speel vanuit een alleen-lezen spelmap, kies een apart testprofiel, sla op met F5, verplaats het pakket en laad opnieuw | Saves, profielnamen en instellingen blijven in dezelfde profielmap beschikbaar |
| Werkelijke start | Open de uitgepakte game via Verkenner of Finder op een schone machine zonder ontwikkeltools | Venster, invoer, sprites en geluid werken. Zonder audioapparaat blijft de game speelbaar |
| Bouwfout | Test een ontbrekende bron, foutieve metadata, een link buiten de bron en een falende snapshot | Foutcode, geen onvolledig eindarchief, voorgaande ZIP blijft intact |

Gebruik voor elke snapshot een nieuwe bestandsnaam buiten het pakket, een timeout en controle van de PNG-signatuur en afmetingen. Een oude afbeelding mag de test niet laten slagen. Verplaats of verwijder nooit de originele sprites om een fout te simuleren.

Behoud de bestaande profielmappen op Windows onder `%LOCALAPPDATA%/Veyra/CloverCrossing` en op macOS onder `~/Library/Application Support/Veyra/CloverCrossing`. `--profile` blijft de expliciete override. Portable slaat hier op de installatie. Spelersgegevens reizen alleen mee als de gebruiker die zelf kopieert.

## 7. Oplevering in vier stappen

- [x] **A — Engine.** Padfunctie, unit-tests en handboek.
- [x] **B — Clover Crossing.** Metadata, gamefeature, padkeuze, CLI en handleiding.
- [x] **C — Bouwtool.** Pakket, ZIP, controles, tests en spelershandleiding.
- [ ] **D — Verificatie.** Rapporteer per ondersteund platform en architectuur (op macOS alleen Apple Silicon) welke controles echt zijn uitgevoerd, het pad naar elk archief en openstaande punten. Vink de portable regel in `docs/src/roadmap.md` pas af als de vereiste platformcontroles geslaagd zijn.

Voer na implementatie minimaal deze controles uit:

```sh
cargo test --workspace
cargo clippy --workspace --all-targets
cargo test -p sprite_example --features portable
cargo clippy -p sprite_example --features portable --all-targets
mdbook build docs
```

Voer ook de tests van het bouwscript en de volledige pakketcontrole op beide hosts uit. Een Windows-test met een nagebootst bundelpad bewijst alleen de padlogica. Meld ontbrekende macOS-verificatie expliciet.

## 8. Afbakening en publicatie

De eerste oplevering is een lokaal testbaar distributiepakket voor Clover Crossing. Poortwachter gebruikt eveneens een ontwikkelpad en is een goede tweede gebruiker. Games die alle bestanden al via `include_bytes!` inbedden kunnen hun eigen werkwijze houden. Bouw geen installer, updater, eigen archiefformaat of extra runtime voor deze stap.

Controleer vóór publieke verspreiding de voorwaarden voor de sprites en overige meegeleverde bestanden. De aanwezige `sprites/READ ME.txt` bevat een bedanktekst van Josee en geeft op zichzelf geen duidelijk antwoord over losse herdistributie. Neem de credits mee. Behandel ondertekening en [Apple-notarisatie](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution) als aparte publicatiestappen. Vraag geen sleutels op en upload niets tijdens de lokale bouwtest.
