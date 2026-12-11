# KNLTB-import en ledensync

Gegevens van de KNLTB komen op twee manieren binnen: de **ledenlijst** wordt automatisch bijgewerkt, de **competitiebladen** importeer je zelf.

## Ledenlijst: automatische synchronisatie

Elke nacht (02:00 UTC) haalt een koppeling de ledenlijst van de club op uit MijnKNLTB en werkt de ledenlijst in Business Central bij. Je hoeft hier niets voor te doen.

- Kijk bij **Instellingen → KNLTB-koppeling → KNLTB-synchronisatie-instellingen** naar het moment en resultaat van de laatste synchronisatie.
- Met **Synchronisatielogboek** zie je de geschiedenis van alle runs.
- Staat een nieuw lid nog niet in de lijst, controleer dan eerst of de laatste run geslaagd is. Je kunt ook handmatig importeren: **Leden → Importeren vanuit Excel**.

## KNLTB-bladen importeren

Van de KNLTB-site download je drie Excel-bladen (.xlsx). Elk blad importeer je apart.

<!-- agent:begin import-types -->

| Type import | Inhoud | Wat doet het in BC |
|---|---|---|
| **Registrations** | Alle inschrijvingen van de club bij de KNLTB | Vult klasse, teamnaam en bijbehorende gegevens bij de inschrijvingen. |
| **Invites** | Uitnodigingen met datum, starttijd, aankomst, teams en captain | Koppelt de KNLTB-teams aan jullie inschrijvingen en bevat de starttijden. |
| **Games** | Wedstrijden met datum, tijd en uitslag | Basis voor het [baanschema](baanschema.md) en de bijdrage. |

<!-- agent:end import-types -->

### Stappen

1. Ga naar **Instellingen → KNLTB-koppeling → KNLTB-blad importeren**.
2. Kies de **Competitie** waaraan de gegevens worden gekoppeld.
3. Kies het **Type import**.
4. Kies het bestand en start de import.
5. Lees het resultaat. Het toont onder meer hoeveel regels zijn aangemaakt, bijgewerkt en overgeslagen en waarom (andere competitie, competitiesoort niet ingesteld, onbekende toewijzing of een datum/tijd die niet leesbaar is). Bij een kolom die in het bestand ontbreekt, krijg je een melding met de kolomnaam.

Importeer in de volgorde Registrations, Invites, Games, zodat de koppeling met de teams goed verloopt. Een import is herhaalbaar: bestaande regels worden bijgewerkt.

<figure markdown="span">
  ![KNLTB-blad importeren](../assets/img/tc-import.png)
  <figcaption>Kies de competitie en het type import.</figcaption>
</figure>

<figure markdown="span">
  ![Resultaat van een import](../assets/img/tc-import-resultaat.png)
  <figcaption>Het resultaat toont per categorie hoeveel regels zijn aangemaakt, bijgewerkt of overgeslagen en hoeveel zijn gekoppeld.</figcaption>
</figure>

### Onbekende waarden oplossen

Staat er in het blad een naam die het systeem niet kent (een competitie, competitiesoort of lid), dan wordt die regel overgeslagen en komt de waarde in **Importtoewijzingen**.

1. Open **Instellingen → KNLTB-koppeling → Importtoewijzingen**.
2. Zoek de regels waarvan **Interne code** leeg is.
3. Vul de juiste competitie, competitiesoort of het juiste lid in.
4. Importeer het blad opnieuw.

<figure markdown="span">
  ![Importtoewijzingen](../assets/img/tc-importtoewijzingen.png)
  <figcaption>Een regel met een lege <em>Interne code</em> (bovenaan) is nog niet toegewezen. Vul de juiste code in en importeer opnieuw.</figcaption>
</figure>

## Uitnodigingen en Wedstrijden bekijken

Onder **Competitiebijdrage** staan de lijsten **Uitnodigingen** en **Wedstrijden** met alle geïmporteerde gegevens, inclusief de koppeling met de inschrijving. Ook vanuit een inschrijving kun je er direct naartoe.
