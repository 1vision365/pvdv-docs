# Een competitie opzetten

Voordat leden zich kunnen inschrijven, maak je de competitie aan en leg je vast welke competitiesoorten er zijn. Het formulier leest deze gegevens uit Business Central: wat je hier invult, zien leden direct.

## 1. De competitie aanmaken

Ga naar **Instellingen → Competitie-instellingen → Competities** en maak een nieuwe regel.

<!-- agent:begin competition-fields -->

| Veld | Wat vul je in |
|---|---|
| **Code** en **Naam** | Bijvoorbeeld `VOORJAAR2027`. De naam zien leden in de keuzelijst. |
| **Startdatum / einddatum** | De periode van de competitie. |
| **Startdatum inschrijving** | Eerste dag waarop leden kunnen kiezen voor deze competitie. Leeg: direct open. |
| **Uiterste inschrijfdatum** | Laatste dag (tot en met) waarop leden kunnen inschrijven. |
| **Uiterste aanpassingsdatum** | Laatste dag waarop leden hun inschrijving via het formulier kunnen wijzigen of intrekken. Leeg: dezelfde datum als de inschrijfdeadline. Daarna liggen de inschrijvingen vast bij de KNLTB. |
| **Actief** | Alleen actieve competities zijn in het formulier te kiezen. |
| **Leeftijdscategorie** | *Senior* of *Jeugd*. Dit bepaalt hoe het formulier eruitziet (zie [Jeugdinschrijving](../leden/inschrijven-jeugd.md)). |
| **Toegestane registratietypen** | *Team en individueel*, *Alleen team* of *Alleen individueel*. |
| **Themacode** | De kleuren en achtergrond van het formulier voor deze competitie. |
| **CC-e-mail** | Adres(sen) die een kopie krijgen van elke bevestigingsmail. Meerdere adressen scheid je met een puntkomma. |
| **Vergoedingen en kosten** | *KNLTB-contributie: vrijdagteams*, *KNLTB-bijdrage andere teams*, schoonmaakkosten per team, prijs en aankoopprijs per blikje. Ze worden gebruikt bij de [teambijdragen](teambijdragen.md). |

<!-- agent:end competition-fields -->

<figure markdown="span">
  ![Competitiekaart](../assets/img/tc-competitiekaart.png)
  <figcaption>De competitiekaart. Onder <em>Inschrijvingen</em> zie je direct hoeveel actieve registraties, teams, individuele inschrijvingen en uitgelote teams er zijn.</figcaption>
</figure>

!!! warning "Let op de volgorde"
    Zet **Actief** pas aan als de competitiesoorten klaarstaan. Anders kunnen leden zich inschrijven voor een competitie waarin nog niets te kiezen valt.

## 2. Competitiesoorten

Ga naar **Competitiesoorten** en maak per competitie de soorten aan waaruit leden kunnen kiezen, bijvoorbeeld een speeldag met samenstelling en leeftijdscategorie.

<!-- agent:begin competition-type-fields -->

| Veld | Betekenis |
|---|---|
| **Code** en **Naam** | De naam zien leden in het formulier. Zet de wedstrijdopzet tussen haakjes, bijvoorbeeld *(DD-HD-2GD)*: het systeem leest daar het aantal enkels en dubbels uit. |
| **Dagdeel** en **Samenstelling** | Worden gebruikt bij het uitloten. |
| **Min. spelers** | Het minimum aantal spelers voor een team, inclusief de inschrijver. |
| **Gewenste spelers** | Het gewenste teamgrootte. Een team met minder spelers is in de lijst *Niet compleet*. Leeg: het minimum geldt. |
| **Aantal enkels / dubbels** | Voor het baanschema. |
| **Max. banen** | Aantal banen dat een team bij de start tegelijk mag gebruiken als er ruimte is. Leeg of 0: 2. |
| **Thema** | Eventueel een eigen thema. |

<!-- agent:end competition-type-fields -->

### Competitiesoorten kopiëren

Een volgend seizoen begin je niet opnieuw. Maak de nieuwe competitie aan en kies in **Competitiesoorten** de actie **Competitiesoorten kopiëren**. Kies bij *Kopiëren van competitie* het vorige seizoen en bij *Kopiëren naar competitie* de nieuwe. Die moet al bestaan. Soorten die er al staan, blijven ongewijzigd.

## 3. Competitieformaten

Onder **Competitieformaten** staan de vaste gegevens per soort competitie: korte naam, het aantal blikken per thuiswedstrijd, of de vrijdagbijdrage geldt, de rapportgroep en de wedstrijdsamenstelling zoals die op het baanschema komt te staan.

## 4. Uitlootinstellingen

Bepaal per competitie hoeveel teams er per dagdeel en samenstelling maximaal mee mogen doen. Zie [Uitloten](uitloten.md). Net als bij competitiesoorten kun je ze naar een nieuwe competitie kopiëren met **Uitlootinstellingen kopiëren**.

## 5. Formulierthema's

Met een **Formulierthema** geef je het inschrijfformulier een eigen uiterlijk per competitie: een kleurenpalet, een achtergrondafbeelding en de doorzichtigheid van de laag erover. Het thema dat als *standaard* is gemarkeerd, geldt zolang leden nog geen competitie hebben gekozen.

## 6. Controleer het formulier

Open [competitie.pvdv.app](https://competitie.pvdv.app/) in een privévenster en controleer:

- de competitie staat in de keuzelijst met de juiste deadline;
- alle competitiesoorten staan erbij;
- bij een seniorencompetitie verschijnen spelers en rollen, bij jeugd het vakje over de captain;
- een testinschrijving komt in **Inschrijvingen** terecht en de bevestigingsmail komt aan.

Verwijder of annuleer de testinschrijving daarna.
