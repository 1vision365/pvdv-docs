# Inschrijvingen beheren

Ga naar **Inschrijvingen → Inschrijvingen** (de pagina heet *KNLTB-inschrijvingen*). Elke regel is één inschrijving van een lid of team.

## Wat zie je in de lijst?

<!-- agent:begin registration-columns -->

| Kolom | Betekenis |
|---|---|
| **Competitiecode / Code voor het type competitie** | Waarvoor is ingeschreven. |
| **Soort inschrijving** | *Team* of *Individueel*. |
| **Naam inschrijver** | Het lid dat heeft ingeschreven (bij een team: meestal de captain). |
| **Teamcode** | De code van het team. Een team houdt zijn code in alle competities. |
| **Wijzigcode** | De code waarmee het lid kan wijzigen of intrekken. |
| **Status** | *Bevestigd*, *Gewijzigd*, *Geannuleerd* of *Vervangen*. |
| **Uitgeloot** | Het team is bij het uitloten aangewezen als uitgeloot. |
| **Aantal spelers** | Inclusief de inschrijver. Leeg bij individuele inschrijvingen. |
| **Niet compleet** (kolom *Niet com…*) | Het team heeft minder spelers dan gewenst, dus individuele inschrijvingen kunnen er nog bij. |
| **Lid van meerdere teams** | Een speler staat ook in een ander team van dezelfde competitie. |

<!-- agent:end registration-columns -->

<figure markdown="span">
  ![Lijst met KNLTB-inschrijvingen](../assets/img/tc-inschrijvingenlijst.png)
  <figcaption>De lijst met inschrijvingen: status, <em>Niet compleet</em> en de teamcode. Namen en codes zijn onherkenbaar gemaakt.</figcaption>
</figure>

### Statussen

- **Bevestigd**: de inschrijving is binnen.
- **Gewijzigd**: het lid heeft de inschrijving daarna nog aangepast.
- **Geannuleerd**: het lid heeft de inschrijving ingetrokken.
- **Vervangen**: er is een nieuwere inschrijving van hetzelfde lid voor dezelfde competitie en soort. Alleen de nieuwste telt. Vervangen en geannuleerde inschrijvingen tellen niet mee voor teams, uitloten en bevestigingen.

## De inschrijvingskaart

Open een regel voor alle details: competitie, soort, status, registrant, rol, contactgegevens, de spelers, jeugdgegevens (captain benaderen, gewenste teamgenoten), opmerkingen en het moment van aanmaken en laatste wijziging. Onder **KNLTB-import** staan de gegevens uit de KNLTB-bladen: klasse, teamnaam en afdeling. Met **Uitnodigingen** en **Wedstrijden** ga je naar de bijbehorende KNLTB-gegevens.

<!-- agent:begin registration-card-registrant -->
In het blok **Inschrijver** staan onder meer de **Naam inschrijver**, de **Rol inschrijver** en de wijzigcode. Het lidnummer (**Lidnummer inschrijver**) staat bovenaan in het blok algemeen, naast de inschrijving-ID. Nieuw zijn **Ranglijst enkel inschrijver** en **Ranglijst dubbel inschrijver**: de enkel- en dubbelranglijst van de inschrijver uit de ledenlijst. Je kunt ze niet aanpassen op de kaart.

Screenshot nodig: inschrijvingskaart (blok **Inschrijver**).
<!-- agent:end registration-card-registrant -->

## Bevestiging opnieuw versturen

Selecteer één of meer regels en kies **Bevestiging opnieuw verzenden**. Geannuleerde en vervangen inschrijvingen worden overgeslagen.

!!! warning "Geen bevestiging verstuurd?"
    Een bevestiging kan alleen worden verstuurd als de registrant een e-mailadres heeft in de ledenlijst, of als de inschrijving een afwijkend adres bevat. Is het verzenden mislukt, kijk dan in de e-mailuitbox van Business Central voor de foutmelding.

## Captains, export en e-mailkopie

In **Competities** vind je acties per competitie:

- **Captains**: alle captains van de actieve teams met naam, telefoon, e-mailadres, competitiesoort en dagdeel, zodat je ze kunt benaderen. Contactgegevens die bij de inschrijving zijn ingevuld, gaan voor die uit de ledenlijst.
- **Inschrijvingen exporteren naar Excel**: alle bevestigde en gewijzigde inschrijvingen van de competitie, met alle velden en contactgegevens.

<!-- agent:begin export-courts-sheet -->
De Excel-export bevat ook een blad **Courts** met de baanbeschikbaarheid in de indeling van de KNLTB-stap voor baanbeschikbaarheid. Het blad heeft de kolommen **Weekdag**, **Dagdeel** en **Aantal banen**, met één regel per weekdag en dagdeel die je bij [Baanbeschikbaarheid](baanschema.md#baanbeschikbaarheid) hebt ingesteld. Is er nog niets ingesteld, dan staat er de melding *Geen baanbeschikbaarheid ingesteld (Baanbeschikbaarheid).*

Eerder toonde dit blad alleen het aantal overdekte en buitenbanen uit de baaninstellingen; dat is vervangen door de beschikbaarheid per dag en dagdeel.

TODO: verify with developer: de Nederlandse kolomkop voor **Dagdeel** in het blad (het veld *Day Part* heet in de nl-NL-vertaling van de app nu *Dagdeel*) en of de kopteksten in de export worden vertaald.
<!-- agent:end export-courts-sheet -->

## Leden

Onder **Leden** staat de KNLTB-ledenlijst met nummer, naam, geboortedatum, contactgegevens en rangen (enkel, dubbel, padel, Tenniskids). Een vinkje **Vrijwilliger** markeert vrijwilligers van de club; dat speelt een rol bij het [uitloten](uitloten.md). De lijst wordt dagelijks bijgewerkt, zie [KNLTB-import en ledensync](knltb-import-en-ledensync.md). Je kunt ook handmatig importeren met **Importeren vanuit Excel**.
