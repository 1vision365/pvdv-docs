# Onderhoud van deze handleiding

## Werkwijze

- Wijzigingen lopen altijd via een pull request. De check `build` (`mkdocs build --strict`) moet slagen en de repo-eigenaar merget.
- Een merge naar `main` publiceert de site automatisch (`docs.yml`, GitHub Pages).
- Lokaal bekijken: `pip install -r requirements.txt`, daarna `mkdocs serve`.
- Schermafbeeldingen: PNG in `docs/assets/img/`, alleen fictieve of onherkenbaar gemaakte gegevens.

## Automatisch bijhouden door Mouse

De agent Mouse (`1vision-docswriter`) stelt PR's voor als de KNLTB-app (`1vision365/1vision-knltb`) wijzigt. Mouse merget nooit en pusht nooit naar `main`.

- Mouse past alleen tekst aan **tussen** `<!-- agent:begin <id> -->` en `<!-- agent:end <id> -->`. Dat zijn tabellen die direct uit de app volgen (velden, kolommen, menu's, opties).
- Alles daarbuiten (uitleg, tips, FAQ, contact, schermafbeeldingen) is handwerk. Mouse laat het ongemoeid.
- Verwijder of hernoem een marker niet zonder ook de Mouse-instructies aan te passen.
- Nieuwe of gewijzigde schermen waarvoor een screenshot nodig is, meldt Mouse als `TODO` in de PR.

| Marker | Pagina | Inhoud |
|---|---|---|
| `role-center-tiles`, `role-center-menu` | `tc/index.md` | Tegels en menu van het rolcentrum |
| `competition-fields`, `competition-type-fields` | `tc/competitie-opzetten.md` | Velden van competitie en competitiesoort |
| `registration-columns` | `tc/inschrijvingen-beheren.md` | Kolommen van de inschrijvingenlijst |
| `draw-setup-fields`, `draw-options` | `tc/uitloten.md` | Uitlootinstellingen en opties |
| `schedule-settings`, `schedule-actions` | `tc/baanschema.md` | Baanschema-instellingen en acties |
| `import-types` | `tc/knltb-import-en-ledensync.md` | Types KNLTB-import |

Veldnamen komen uit de Nederlandse vertaling van de app (`Translations/1Vision-KNLTB.nl-NL.xlf`).
