# Veyra Tools installeren

[Veyra-Tools](https://github.com/gideonmkp98/Veyra-Tools) bevat het bouwscript `portable.py` en de tests in `test_portable.py`. Je gebruikt ze op de ontwikkelcomputer. Een speler hoeft Python of Cargo niet te installeren.

## Kies je startpunt

- **Je hebt alleen deze documentatie.** Volg eerst [Repositorystructuur en workspace](./workspace.md).
- **Je hebt een werkende Cargo-workspace zonder tools.** Open een terminal in de map met de gezamenlijke `Cargo.toml` en voer de volgende opdracht uit.

```sh
git clone https://github.com/gideonmkp98/Veyra-Tools.git tools
```

- **Je hebt al een map `tools/`.** Controleer met `git -C tools status --short --branch` welke versie je gebruikt. Bekijk lokale wijzigingen voordat je een update ophaalt. Als de werkmap schoon is, kun je bijwerken met `git -C tools pull --ff-only`.

De laatste parameter van de clone-opdracht geeft de map de naam `tools`. Het script bepaalt de workspace aan de hand van zijn eigen locatie. Zet de map direct naast `veyra/`, `examples/` en `docs/`.

## Controleer de installatie

Voor het bouwen heb je Git, Rust met Cargo en Python 3.11 of hoger nodig. De Python-scripts gebruiken alleen de standaardbibliotheek. Voer de commando’s uit vanuit de projectroot.

**Windows · PowerShell**

```powershell
git --version
rustc -V
cargo -V
py -3 --version
py -3 tools/portable.py --help
```

**macOS · Terminal**

```sh
git --version
rustc -V
cargo -V
python3 --version
python3 tools/portable.py --help
```

De hulptekst toont het argument `package`. Daarmee weet je dat Python het script kan starten. Controleer vervolgens of [de game klaar is voor verpakking](./workspace.md#controleer-de-combinatie) en voer de [tests](./tools_testing.md) uit.

## Eerste pakket

Gebruik op Windows `py -3 tools/portable.py sprite_example` of op macOS `python3 tools/portable.py sprite_example`. Kies de naam uit `[package].name` van de game. Voor Clover Crossing is dat `sprite_example`. Na een geslaagde build toont het script het volledige pad naar de ZIP.

Zie [Portable builds](./portable.md) voor de mapindeling en configuratie van je eigen game. Het voorbeeld [dev_tools](./dev_tools.md) demonstreert een grafisch ontwikkelpaneel in Rust en staat los van deze Python-scripts.
