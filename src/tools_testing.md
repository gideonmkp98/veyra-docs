# De tools testen

Gebruik de kleinste controle die bij je wijziging past. Begin met de Python-tests na een aanpassing aan het script. Draai daarnaast een echte pakketbuild voordat je een ZIP deelt.

## 1. Het bouwscript controleren

Voer vanuit de projectroot één van de volgende opdrachten uit.

```powershell
py -3 -m unittest discover -s tools -v
```

```sh
python3 -m unittest discover -s tools -v
```

In de map `tools/` zelf gebruik je `py -3 -m unittest -v test_portable` of `python3 -m unittest -v test_portable`. Deze tests gebruiken tijdelijke mappen en testbestanden. Ze controleren onder meer de Cargo-metadata, namen en paden, pakketindeling, ZIP-inhoud en het behoud van de vorige ZIP bij een fout. Controleer dat de uitvoer tests uit `test_portable` noemt en eindigt met `OK`. Bij nul gevonden tests heb je de tool nog niet gecontroleerd.

## 2. De game en het pakket controleren

```sh
cargo test -p sprite_example --features portable
cargo clippy -p sprite_example --features portable --all-targets
```

Bouw daarna het [portable pakket](./portable.md#bouwen-met-één-commando). Bij Clover Crossing test het script eerst de samengestelde spelmap en daarna de uitgepakte ZIP. Het start de game vanuit een andere werkmap, controleert de afbeelding van 1440 × 960 pixels en probeert zowel een geldig als een ongeldig assetpad. De test voor een ontbrekende sprite gebruikt een wegwerpkopie.

De snapshot opent geen spelvenster of audioapparaat. Voer voor een release ook de [platformcontrole](./portable.md#controle-per-platform) uit.

## Problemen oplossen

| Wat zie je? | Wat controleer je? |
|---|---|
| Python vindt `tools/portable.py` niet | Open de projectroot. Controleer of het script direct onder `tools/` staat. |
| Cargo vindt geen manifest | Controleer de [gezamenlijke Cargo.toml](./workspace.md) één niveau boven `tools/`. |
| Cargo wil het lockbestand aanpassen | Controleer eerst of de manifests en `Cargo.lock` bij elkaar horen. Maak alleen bij een nieuwe installatie zonder lockbestand een nieuw bestand aan. |
| Feature of pakketmetadata ontbreekt | Controleer de gekozen game en de [portable-configuratie](./portable.md). |
| De snapshot mislukt | Bekijk het genoemde pad, de exacte bestandsnaam en de hoofdletters. Controleer of de game `--snapshot` zonder venster kan uitvoeren. |
| Er staat nog een oude ZIP | Kijk of de laatste bouwopdracht slaagde. De tool bewaart de eerdere ZIP bij een mislukte controle. |
