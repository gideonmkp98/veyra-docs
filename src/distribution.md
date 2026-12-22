# Toekomstige distributietools

Veyra Tools kan nu een lokale ZIP maken voor Windows of macOS. Voor Steam is nog geen bouw- of uploadscript beschikbaar. De [roadmap](./roadmap.md) houdt de geplande platformintegraties bij.

## Wat je vandaag kunt testen

Bouw op Windows met `py -3 tools/portable.py sprite_example` of op macOS met `python3 tools/portable.py sprite_example`. Pak de ZIP uit en controleer met de [platformtest](./portable.md#controle-per-platform) of de game onafhankelijk van je ontwikkelmap werkt.

## Voorstel voor Steam

Een toekomstige Steam-tool kan de bestaande stappen voor compileren, verzamelen van assets en testen hergebruiken. Daarna kan de tool de gecontroleerde spelmap en configuratie voor SteamPipe voorbereiden. Het maken van een lokale build en het publiceren naar een distributieplatform blijven afzonderlijke acties.

Functies zoals achievements en Steam Cloud horen bij de integratie van de game met het platform. De distributietool kan die functies niet automatisch toevoegen aan een game. Houd platformgegevens en toegangsgegevens buiten de spelersbestanden.
