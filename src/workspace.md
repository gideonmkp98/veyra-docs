# Repositorystructuur en workspace

Veyra gebruikt vier Git-repositories in één lokale projectmap. Git houdt per map een eigen geschiedenis bij. Cargo koppelt de Rust-pakketten via een gezamenlijk manifest.

| Lokale map | GitHub | Inhoud |
|---|---|---|
| `veyra/` | [Veyra-Engine](https://github.com/gideonmkp98/Veyra-Engine) | Herbruikbare Rust-engine |
| `examples/` | [veyra-examples](https://github.com/gideonmkp98/veyra-examples) | Games, bijbehorende assets en tests |
| `tools/` | [Veyra-Tools](https://github.com/gideonmkp98/Veyra-Tools) | Bouwscript en Python-tests |
| `docs/` | [veyra-docs](https://github.com/gideonmkp98/veyra-docs) | Nederlandstalig mdBook |

## Een nieuwe projectmap maken

Gebruik deze opdrachten alleen voor een nieuwe installatie. Heb je al een workspace, behoud dan je bestaande bestanden en [voeg alleen de ontbrekende tools toe](./tools.md).

```sh
mkdir "Project Veyra"
cd "Project Veyra"
git clone https://github.com/gideonmkp98/Veyra-Engine.git veyra
git clone https://github.com/gideonmkp98/veyra-examples.git examples
git clone https://github.com/gideonmkp98/Veyra-Tools.git tools
git clone https://github.com/gideonmkp98/veyra-docs.git docs
```

De bestanden `Cargo.toml` en `Cargo.lock` in de projectroot staan buiten de vier repositories. Gebruik de bijbehorende workspacebestanden als die beschikbaar zijn. Maak anders voor een eerste test met Clover Crossing het volgende minimale bestand aan als `Project Veyra/Cargo.toml`.

```toml
[workspace]
members = ["veyra", "examples/sprite_example"]
resolver = "2"
```

Voeg andere games later aan `members` toe. De mappen `tools/` en `docs/` zijn geen Cargo-pakketten. De game verwijst vanuit `examples/sprite_example/Cargo.toml` via `../../veyra` naar de engine.

Voer alleen als `Cargo.lock` ontbreekt eenmalig `cargo generate-lockfile` uit vanuit de projectroot. De bouwtool gebruikt `--locked` om onverwachte wijzigingen in afhankelijkheden tijdens het verpakken te voorkomen.

## Controleer de combinatie

De repositories kunnen op verschillende momenten bijgewerkt zijn. Controleer vóór de eerste build welke commits en lokale wijzigingen je gebruikt.

```sh
git -C veyra status --short --branch
git -C examples status --short --branch
git -C tools status --short --branch
git -C docs status --short --branch
cargo metadata --format-version 1 --no-deps --locked
cargo check --locked -p sprite_example --features portable
```

Voor Clover Crossing moet de engine `veyra::paths::resource_dir()` aanbieden. Het gamemanifest moet zowel de feature `portable` als de tabel `[package.metadata.veyra.portable]` bevatten. Controleer bij een ontbrekende feature eerst de versies van de game en engine. Alleen het bouwscript bijwerken voegt die onderdelen niet toe.

De documentatietests van de engine zoeken het handboek in de naastgelegen map `docs/src/`. Staat je checkout in `veyra-docs/`, dan gebruiken ze `veyra-docs/src/` als `docs/src/` ontbreekt. Draai vanuit de projectroot de tests en Clippy.

```sh
cargo test --workspace
cargo clippy --workspace --all-targets
```

Krijgen bestandstests op Windows `Access is denied` in de tijdelijke map? Gebruik dan voor de testrun een schrijfbare map in de workspace. Voer dit vanuit de projectroot uit in een aparte PowerShell-sessie.

```powershell
$testTemp = Join-Path (Get-Location).Path ('target\test-temp-' + [guid]::NewGuid().ToString('N'))
New-Item -ItemType Directory -Path $testTemp -Force | Out-Null
$env:TEMP = $testTemp
$env:TMP = $testTemp
cargo test --workspace
```

## Wijzigingen beheren

Controleer de gewijzigde bestanden per repository. Met `git -C tools diff` bekijk je bijvoorbeeld aanpassingen aan het bouwscript. Een commit in `tools/` bevat geen wijzigingen aan het handboek of het gamemanifest. Bewaar voor reproduceerbare releases ook de gebruikte Git-revisies en het gezamenlijke lockbestand.
