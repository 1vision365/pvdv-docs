# Baanschema

Het baanschema laat per speeldag en ronde zien welk team op welke baan speelt. Het wordt gemaakt uit de **thuiswedstrijden** van de clubteams. Daarvoor zijn de [KNLTB-bladen](knltb-import-en-ledensync.md) *Uitnodigingen* en *Wedstrijden* nodig, aan de teams gekoppeld.

## Eenmalig instellen

### Banen

Ga naar **Instellingen → Baanschema → Banen**. Met **Standaardbanen aanmaken** krijg je de acht banen van de club: baan 1, 2, 7 en 8 buiten en baan 3 t/m 6 overdekt. Bestaande banen blijven ongewijzigd. Per baan kun je aangeven of hij overdekt is.

### Baanbeschikbaarheid

<!-- agent:begin court-availability -->
Naast de banen zelf stel je in hoeveel banen de club per dag en dagdeel beschikbaar maakt voor de competitie. Dat is de baanbeschikbaarheid die je bij de KNLTB invult bij het inschrijven van teams.

Ga naar **Instellingen → Baanschema → Banen** en kies **Baanbeschikbaarheid**. Per regel vul je in:

| Veld | Wat vul je in? |
|---|---|
| **Weekdag** | De dag van de week waarop de banen beschikbaar zijn (maandag t/m zondag). |
| **Dagdeel** | Het deel van de dag: *Ochtend*, *Middag*, *Avond* of *Hele dag*. |
| **Beschikbare banen** | Hoeveel banen de club op deze dag en in dit dagdeel beschikbaar stelt. Het minimum is 0. |

Met **Standaard baanbeschikbaarheid aanmaken** maak je de gebruikelijke beschikbaarheid aan: donderdagavond 2, vrijdagavond 8, zaterdagavond 2, zaterdag de hele dag 8 en zondag de hele dag 4. Bestaande regels blijven ongewijzigd. Na afloop zie je hoeveel regels zijn aangemaakt.

De baanbeschikbaarheid komt terug in de Excel-export van de inschrijvingen, zie [Captains, export en e-mailkopie](inschrijvingen-beheren.md#captains-export-en-e-mailkopie).

TODO: verify with developer: de exacte menuplek van **Baanbeschikbaarheid** (de actie staat in de lijst Banen; het menupad is niet bevestigd in de app). Screenshot nodig: Baanbeschikbaarheid.
<!-- agent:end court-availability -->

### Baanschema-instellingen

<!-- agent:begin schedule-settings -->

| Instelling | Betekenis |
|---|---|
| **Lettertype** | Het lettertype van het schema. |
| **Groepering** | Welke starttijden van één dag samen in één overzicht staan, bijvoorbeeld dag en avond apart. |
| **Avond begint om** | Vanaf deze tijd hoort een starttijd bij de avond. Leeg: 17:00. |
| **Max. teams alleen overdekt** | Bij zoveel thuisteams of minder worden alleen overdekte banen gebruikt, zodat er bij slecht weer gespeeld kan worden. |
| **Mededeling** | Tekst onderaan het schema met de regels van de dag. |
| **Pagina met regels / Tekst van de regels** | De regelspagina van het afdrukbare document. Leeg: de standaardregels van de TC. |

<!-- agent:end schedule-settings -->

Onder **Sponsors** stel je de sponsorlogo's in die op het schema komen.

!!! warning "Controleer de competitiesoorten"
    Voor elke competitiesoort moeten het aantal enkels en dubbels bekend zijn. Staat de opzet in de naam tussen haakjes (bijvoorbeeld *(DD-HD-2GD)*), dan leest het systeem die zelf uit. Anders krijg je een melding en vul je ze in bij **Competitiesoorten**.

## Schema's maken

1. Ga naar **Competities**, kies de competitie en kies **Baanschema's maken**. Het systeem maakt de schema's voor alle speeldagen, op volgorde van datum. Je kunt kiezen om dagen met een bestaand schema over te slaan.
2. Open een schema met **Baanschema** in de lijst of in het rolcentrum. Met **Vorige dag** en **Volgende dag** blader je door de speeldagen.

<figure markdown="span">
  ![KNLTB-baanschema](../assets/img/tc-baanschema.png)
  <figcaption>Het baanschema van één speeldag: per starttijd en baan staat welk team speelt. Teamnamen zijn onherkenbaar gemaakt.</figcaption>
</figure>

### Hoe verdeelt het systeem de banen?

- Een team speelt eerst de enkels en daarna de dubbels. Een gemengd dubbel mag tegelijk met de enkels starten.
- Elke ronde worden zo veel mogelijk banen gebruikt. Eerst krijgt elk team één baan, daarna worden de overige banen verdeeld.
- Overdekte banen gaan eerst naar de teams die op eerdere speeldagen het vaakst buiten speelden, zodat het eerlijk verdeeld wordt.

### Aanpassen

<!-- agent:begin schedule-actions -->

| Actie | Wat doet het |
|---|---|
| **Opnieuw genereren** | Maakt het schema van de dag opnieuw. Vergrendelde regels blijven staan. |
| **Dag vergrendelen / ontgrendelen** | Vergrendelde regels blijven gelijk bij opnieuw genereren. |
| **Baanschema bewerken** | Bewerk de regels handmatig. |
| **Team naar een andere baan verplaatsen** | Kies *Van baan*, *Naar baan* en *Vanaf ronde*. Alle latere rondes op die baan worden meeverplaatst. De baan moet in die rondes vrij zijn. |
| **Team verwijderen** | Haalt een team uit het schema. |

<!-- agent:end schedule-actions -->

### Melding "te veel teams"

Staan er meer thuisteams op een speeldag en starttijd dan er banen zijn, dan kan er geen schema worden gemaakt en krijg je een melding met aantallen.

## Bij slecht weer

Kies **Herplan voor slecht weer**. Alleen de overdekte banen worden gebruikt. Elk team dat speelt krijgt één overdekte en één buitenbaan; de overige teams moeten hun wedstrijd later **inhalen**, eerlijk geloot. Vergrendelde regels worden vervangen. De te spelen inhaalwedstrijden staan bij **Wedstrijden inhalen**.

## Delen

- **HTML voor narrowcast**: downloadt het schema voor het scherm in het clubhuis. Open het bestand in een teksteditor, kopieer de inhoud en plak die in de bron (Broncode) van de narrowcastpagina in de KNLTB Club App.
- **HTML voor afdrukken of PDF**: een webpagina voor A4 liggend. Open hem in de browser en print; kies *Opslaan als PDF* om een PDF te krijgen.

## VCL

Bij elk overzicht wijst het systeem willekeurig een captain aan als **VCL** (verenigingscompetitieleider) van een van de teams die spelen. Captains die in deze competitie minder vaak VCL waren, gaan voor, zodat iedereen aan de beurt komt voordat iemand opnieuw komt. Een aanwijzing blijft staan zolang dat team nog speelt.
