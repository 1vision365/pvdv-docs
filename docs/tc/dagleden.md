# Dagleden

Een **daglid** is een lid met een daglidmaatschap. Dagleden mogen niet in elke competitie meedoen. Je stelt zelf in voor welke competities dagleden worden uitgesloten. Het systeem weigert ze dan op het inschrijfformulier en meldt ze in Business Central.

<!-- agent:begin day-members-setup -->

## Uitsluiting instellen

1. Ga naar **Instellingen → KNLTB-koppeling → KNLTB-instellingen**.
2. Kies bij **Dagleden uitsluiten voor** wanneer een daglid niet mag meedoen.

| Keuze | Betekenis |
|---|---|
| **Geen** | Dagleden mogen overal meedoen. Er wordt niets gecontroleerd. |
| **Junioren** | Dagleden mogen niet meedoen aan competities met de **Leeftijdscategorie** jeugd. |
| **Senioren** | Dagleden mogen niet meedoen aan competities met de **Leeftijdscategorie** senior. |
| **Allen** | Dagleden mogen aan geen enkele competitie meedoen. |

De **Leeftijdscategorie** stel je in bij de competitie, zie [Een competitie opzetten](competitie-opzetten.md).

### Velden voor de daglidimport

Voor de import van de daglidkaarten (zie hieronder) vul je in het blok **Middleware** op dezelfde pagina twee velden in:

| Veld | Omschrijving |
|---|---|
| **Basis-URL van MiddleWare** | Het basisadres van de KNLTB-functie-app die het PDF-bestand uitleest. |
| **MiddleWare-functiesleutel** | De sleutel voor die koppeling. Na het opslaan zie je alleen sterretjes. Vul een nieuwe sleutel in om de bestaande te vervangen. |

<!-- agent:end day-members-setup -->

<!-- agent:begin day-members-import -->

## Dagleden importeren

De KNLTB-ledenlijst bevat niet wie daglid is. Daarom lees je de kaarten van de dagleden in vanuit een PDF-bestand. De nachtelijke ledensync verandert het vinkje **Daglid** nooit.

1. Ga naar **Leden** en kies **Dagleden importeren (PDF)**.
2. Selecteer het PDF-bestand met de kaarten van de dagleden.
3. Je ziet hoeveel lidnummers in het bestand staan, hoeveel pagina's niet konden worden gelezen en hoeveel leden nu daglid zijn. Kies of je doorgaat.
4. Lees het resultaat: hoeveel leden nu daglid zijn, hoeveel nieuw, hoeveel het niet meer zijn en hoeveel lidnummers niet op de ledenlijst staan.

!!! warning "Alle leden worden eerst teruggezet"
    Bij elke import worden **eerst alle leden ingesteld als geen daglid**. Daarna krijgen de leden in het PDF-bestand het vinkje **Daglid**. Importeer dus altijd het volledige, actuele bestand. Wordt er geen lidnummer gevonden, dan verandert er niets.

Het vinkje **Daglid** zie je in de ledenlijst en op de ledenkaart.

TODO: verify with developer — of je het vinkje **Daglid** ook met de hand mag aan- of uitzetten.

<!-- agent:end day-members-import -->

<!-- agent:begin day-members-checks -->

## Wat gebeurt er bij een daglid?

**Op het inschrijfformulier.** Kiest een lid een competitie waarvoor dagleden zijn uitgesloten en vult hij een daglid in (als inschrijver of als speler), dan toont het formulier een rode melding met de naam van het lid. De knop **Versturen** blijft grijs tot het lid uit de inschrijving is gehaald. Zie [Inschrijven met een team](../leden/inschrijven-team.md).

**In Business Central.** Hier blokkeert het systeem niets, je krijgt alleen een melding:

- Vul je een daglid in als inschrijver of als speler van een team, dan meldt het systeem dat het lid niet mag deelnemen aan de competitie.
- Na het importeren van een KNLTB-blad en na het maken van een baanschema meldt het systeem hoeveel leden in teams niet mogen deelnemen.
- Met de actie **Ongeldige leden** in de lijst *Competities* open je een overzicht per competitie. Per regel zie je **Competitiecode**, **Teamnaam**, **Lidnummer**, **Naam van het lid** en **Rol**. Kies de **Teamnaam** om de inschrijving te openen. Alleen leden in bevestigde of gewijzigde inschrijvingen komen in de lijst.

<!-- agent:end day-members-checks -->
