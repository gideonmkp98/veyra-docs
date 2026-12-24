# Portable builds

Begin bij [Veyra Tools installeren](./tools.md) als `tools/portable.py` ontbreekt. Controleer bij problemen de [workspace](./workspace.md) en de [tests van het bouwscript](./tools_testing.md).

Een portable build is een map die je kunt zippen, naar een andere computer kunt kopiëren en daar kunt starten. De speler heeft geen Rust, Cargo, Python of broncode nodig. Veyra levert hiervoor één kleine functie, `veyra::paths::resource_dir()`. Het bouwscript `tools/portable.py` stelt het pakket samen, test het en maakt er een ZIP van.

## De resourcemap vinden

`resource_dir()` gebruikt de locatie van de draaiende executable, niet de werkmap. Zo werkt de game ook bij een dubbelklik, een snelkoppeling of een start vanuit een andere terminalmap.

| Situatie | Executable | `resource_dir()` |
|---|---|---|
| Windows of losse executable | `D:\Games\Mijn Spel\MijnSpel.exe` | `D:\Games\Mijn Spel` |
| macOS-bundel | `Mijn Spel.app/Contents/MacOS/MijnSpel` | `Mijn Spel.app/Contents/Resources` |
| Map die toevallig `MacOS` heet | `Spel/MacOS/spel` | `Spel/MacOS` |

Een bundel herkent Veyra alleen aan de volledige structuur `<naam>.app/Contents/MacOS/<bestand>`. Een los mapje met de naam `MacOS` is dus geen bundel. Spaties en Unicode in paden werken, omdat alles met `Path` en `PathBuf` gaat. Als de executable geen bovenliggende map heeft, krijg je een `std::io::Error` terug. De functie panict nooit.

```rust,no_run
use std::path::PathBuf;

fn sprites_dir() -> std::io::Result<PathBuf> {
    let base = veyra::paths::resource_dir()?;
    Ok(base.join("assets").join("sprites"))
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let root = sprites_dir()?;
    let mut store = veyra::AssetStore::new(&root);
    let grass = store.load("Tilesets/Grass_free.png")?;
    println!("{:?} geladen uit {}", grass, root.display());
    Ok(())
}
```

De engine kiest alleen een basismap. Welke submappen een game gebruikt (sprites, fonts, audio, levels), bepaalt de game zelf. `AssetStore::new(root)` blijft zoals het was.

## Ontwikkelen én verpakken met een feature

Tijdens het ontwikkelen moet `cargo run` de assets uit de broncode gebruiken, en de verpakte game de assets uit het pakket. Een releaseprofiel zegt niet of een build verpakt is. Daarom krijgt de game een eigen Cargo-feature `portable`. Een game kiest het assetpad één keer bij het opstarten:

1. Als de speler `--assets PAD` opgeeft, gebruikt de game precies die map.
2. Met de feature `portable` gebruikt de game `resource_dir()/assets/...`.
3. Anders gebruikt de game `CARGO_MANIFEST_DIR/...` uit de broncode.

```rust,no_run
use std::path::PathBuf;

#[cfg(feature = "portable")]
fn default_assets() -> std::io::Result<PathBuf> {
    Ok(veyra::paths::resource_dir()?.join("assets").join("sprites"))
}

#[cfg(not(feature = "portable"))]
fn default_assets() -> std::io::Result<PathBuf> {
    Ok(PathBuf::from(env!("CARGO_MANIFEST_DIR")).join("sprites"))
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut args = std::env::args_os().skip(1);
    let root = match (args.next(), args.next()) {
        (Some(flag), Some(path)) if flag == "--assets" => PathBuf::from(path),
        _ => default_assets()?,
    };
    if !root.is_dir() {
        return Err(format!("Assetmap ontbreekt: {}", root.display()).into());
    }
    let _store = veyra::AssetStore::new(&root);
    Ok(())
}
```

De ontwikkeltak wordt alleen gecompileerd met `#[cfg(not(feature = "portable"))]`. Een beschadigd pakket valt daardoor **nooit** stil terug op de projectmap, ook niet op de machine waar de broncode nog staat. Lees padargumenten met `std::env::args_os`, zodat Unicode-paden ook buiten UTF-8 werken.

Saves en instellingen horen niet in het pakket. Bewaar ze in de gebruikersmap, bijvoorbeeld `%LOCALAPPDATA%\Veyra\<Game>` op Windows en `~/Library/Application Support/Veyra/<Game>` op macOS. Dan blijft de voortgang behouden als de speler de game verplaatst of vervangt door een nieuwe versie.

## Configuratie in Cargo.toml

Elke game beschrijft zijn pakket in zijn eigen manifest. De Rust-runtime leest deze sectie niet. Alleen het bouwscript gebruikt haar.

```toml
[features]
portable = ["gamepad"]
gamepad = ["veyra/gamepad"]
imgui = ["veyra/imgui"]
development = ["imgui"]

[package.metadata.veyra.portable]
display_name = "Clover Crossing"         # mapnaam en naam van de .app
binary = "sprite_example"                # Cargo bin-target
executable = "CloverCrossing"            # naam van de executable in het pakket
bundle_id = "local.veyra.clovercrossing" # macOS CFBundleIdentifier
asset_dirs = [
    { source = "sprites", destination = "assets/sprites" },
]
# Optioneel:
profile = "Veyra/CloverCrossing"         # voor de spelers-README
snapshot_size = [1440, 960]              # verwachte grootte van de testsnapshot
required_probe = "assets/sprites/Tilesets/Grass_free.png"
controls = ["WASD: lopen"]
credits = ["Sprites: ..."]
```

- `source` is relatief aan de map van het game-manifest, `destination` relatief aan de resourcebasis van het pakket.
- Je mag meerdere `asset_dirs` opgeven, zolang de bestemmingen elkaar niet overlappen.
- Paden gebruiken `/`. Absolute paden, `..`, stationsletters, UNC-paden en links worden geweigerd.
- `required_probe` wijst naar een noodzakelijk bestand binnen een van de opgegeven doelmappen. Het script verwijdert dat bestand in een wegwerpkopie. Het controleert de foutmelding en herstelt de start met `--assets` en de intacte doelmap. Een ongeldige override moet ook bij een intact pakket falen.

De game moet `--snapshot <bestand.png>` ondersteunen. Daarmee rendert de game één beeld en sluit dan af, zonder venster of audioapparaat. Het script test de game op die manier.

Clover Crossing activeert controllerondersteuning via `portable`. De optionele feature `development` bepaalt welke extra functionaliteit de developmentvariant bevat. Bij Clover Crossing is dat het ImGui-paneel onder F10. Andere games kunnen hun eigen ontwikkeltools in `development` opnemen.

## Bouwen met één commando

Vanaf de projectroot (Python 3.11 of nieuwer, alleen de standaardbibliotheek):

```powershell
py -3 tools/portable.py sprite_example
```

```sh
python3 tools/portable.py sprite_example
```

Het script doet het volgende:

1. Het leest `cargo metadata --no-deps --locked`, kiest het pakket en controleert metadata, feature en bin-target.
2. Het leest de host uit `rustc -vV` en bouwt met `cargo build --locked --release --features portable --target <host>`. Het selecteert de executable via de Cargo-berichten en controleert of die bij de gevraagde host en release hoort.
3. Het stelt in een tijdelijke map buiten de repository de structuur samen:
   - **Windows:** `Clover Crossing/CloverCrossing.exe`, `assets/…` en `README.txt`.
   - **macOS:** `Clover Crossing/Clover Crossing.app/Contents/{Info.plist, MacOS/CloverCrossing, Resources/assets/…}` en `README.txt`.
4. Het maakt een snapshot vanuit een lege werkmap en controleert de PNG-signatuur en de afmetingen. Daarna test het de ontbrekende `required_probe`.
5. Het maakt de ZIP met `zipfile`, pakt die opnieuw uit (op macOS met `ditto`) onder `Test spellen/Één dorp` in een tijdelijke map en herhaalt alle controles vanuit een andere werkmap.
6. Pas daarna vervangt het `target/portable/<executable>-<versie>-<host>.zip` in één stap. Mislukt er iets, dan blijft een eerder archief ongewijzigd en worden de tijdelijke mappen opgeruimd.

### Portable developmentbuild

```powershell
py -3 tools/portable.py sprite_example --dev
```

```sh
python3 tools/portable.py sprite_example --dev
```

Met `--dev` schakelt Cargo `portable,development` in en gebruikt het script dezelfde pakketcontroles. De ZIP heet `target/portable/CloverCrossing-<versie>-dev-<host>.zip` en pakt uit naar `Clover Crossing Development`. De twee varianten gebruiken standaard hetzelfde saveprofiel. Start de game desgewenst met `--profile <map>` om met aparte testsaves te werken.

De tests van het script zelf draai je met:

```powershell
py -3 -m unittest discover -s tools
```

## Controle per platform

De portable builds van Clover Crossing werken in de praktijk op Windows en macOS. Op een schone Mac met Apple Silicon zijn starten via Finder, invoer, geluid en het herladen van een save gecontroleerd. Ook het lokaal bouwen van het pakket is bevestigd. De controle op een schone Windows-machine zonder ontwikkeltools staat nog open. Veyra ondersteunt op macOS alleen Apple Silicon; Intel-Macs vallen buiten de ondersteuning en testscope.

Voer op Windows en op macOS met Apple Silicon de bouwopdracht lokaal uit. Met de volgende test controleer je ook het heropenen van instellingen, een handmatige save en de autosave nadat de spelmap is verplaatst. De test gebruikt een eigen tijdelijk profiel.

```sh
cargo test -p sprite_example --features portable profile_survives_moving_the_installation
```

Test daarna dubbelklikken op een schone machine zonder ontwikkeltools. Pak de ZIP uit en open de game vanuit Verkenner of Finder. Controleer invoer, muziek en de vensterinstellingen. Maak met F3 een herkenbaar profiel en sla met F5 in een leeg vak op. Sluit normaal af, verplaats de hele installatie en laad het vak opnieuw. Controleer de profielnaam en de spelvoortgang. Noteer het besturingssysteem, de processor en het resultaat. De automatische snapshot opent geen venster of audioapparaat.

### Testresultaat op Apple Silicon

Op 24 december 2026 slaagden op een Apple M4 met macOS 27.0 de profieltest na verplaatsing en de volledige pakketcontrole, inclusief snapshots na uitpakken. De uitgepakte arm64-app startte via macOS Launch Services op de ontwikkelmachine. Twee tests met accenten in ZIP-bestandsnamen faalden met `ditto` als inpaktool. Sinds de overstap naar `zipfile` voor het inpakken slagen alle 18 tests en de volledige pakketcontrole. De interactieve controle op een schone Mac blijft open.

## Publiceren

Het script maakt een lokale testbuild. Code signing en Apple-notarisatie zijn aparte publicatiestappen. Controleer vóór publieke verspreiding de licenties van alle meegeleverde assets en kies een definitief `bundle_id`.
