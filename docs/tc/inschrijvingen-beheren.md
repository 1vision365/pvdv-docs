# Inschrijvingen beheren

Ga naar **Inschrijvingen → Inschrijvingen** (de pagina heet *KNLTB-inschrijvingen*). Elke regel is één inschrijving van een lid of team.

## Wat zie je in de lijst?

<!-- agent:begin registration-columns -->

| Kolom | Betekenis |
|---|---|
| **Competitiecode / Code voor het type competitie** | Waarvoor is ingeschreven. |
| **Soort registratie** | *Team* of *Individueel*. |
| **Naam van de registrant** | Het lid dat heeft ingeschreven (bij een team: meestal de captain). |
| **Teamcode** | De code van het team. Een team houdt zijn code in alle competities. |
| **Wijzigcode** | De code waarmee het lid kan wijzigen of intrekken. |
| **Status** | *Bevestigd*, *Gewijzigd*, *Geannuleerd* of *Vervangen*. |
| **Uitgeloot** | Het team is bij het uitloten aangewezen als uitgeloot. |
| **Aantal spelers** | Inclusief de registrant. Leeg bij individuele inschrijvingen. |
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

Open een regel voor alle details: competitie, soort, status, registrant, rol, contactgegevens, de spelers, jeugdgegevens (captain benaderen, gewenste teamgenoten), opmerkingen en het moment van aanmaken en laatste wijziging. Onder **KNLTB-import** staan de gegevens uit de KNLTB-bladen: klasse, teamnaam en afdeling. Met **Uitnodigingen** en **Spellen** ga je naar de bijbehorende KNLTB-gegevens.

## Bevestiging opnieuw versturen

Selecteer één of meer regels en kies **Bevestiging opnieuw verzenden**. Geannuleerde en vervangen inschrijvingen worden overgeslagen.

!!! warning "Geen bevestiging verstuurd?"
    Een bevestiging kan alleen worden verstuurd als de registrant een e-mailadres heeft in de ledenlijst, of als de inschrijving een afwijkend adres bevat. Is het verzenden mislukt, kijk dan in de e-mailuitbox van Business Central voor de foutmelding.

## Captains, export en e-mailkopie

In **Competities** vind je acties per competitie:

- **Captains**: alle captains van de actieve teams met naam, telefoon, e-mailadres, competitiesoort en dagdeel, zodat je ze kunt benaderen. Contactgegevens die bij de inschrijving zijn ingevuld, gaan voor die uit de ledenlijst.
- **Inschrijvingen exporteren naar Excel**: alle bevestigde en gewijzigde inschrijvingen van de competitie, met alle velden en contactgegevens.

## Leden

Onder **Leden** staat de KNLTB-ledenlijst met nummer, naam, geboortedatum, contactgegevens en rangen (enkel, dubbel, padel, Tenniskids). Een vinkje **Vrijwilliger** markeert vrijwilligers van de club; dat speelt een rol bij het [uitloten](uitloten.md). De lijst wordt dagelijks bijgewerkt, zie [KNLTB-import en ledensync](knltb-import-en-ledensync.md). Je kunt ook handmatig importeren met **Importeren vanuit Excel**.
